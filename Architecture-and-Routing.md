# Architecture and Routing

How the pieces fit together and how a stream gets picked. Written for contributors and the curious.

[Home](Home) · [Architecture and Routing](Architecture-and-Routing) · [Keybinds and Configuration](Keybinds-and-Configuration) · [Troubleshooting and Telemetry](Troubleshooting-and-Telemetry)

**On this page:** [Four layers](#four-layers) · [Click to first frame](#click-to-first-frame) · [Frame-owned handoff and browser return](#frame-owned-handoff-and-browser-return) · [How it picks the right stream](#how-it-picks-the-right-stream) · [Discounted Gaussian Thompson sampling](#discounted-gaussian-thompson-sampling) · [Universal Title](#universal-title) · [Split audio and protected streams](#split-audio-and-protected-streams) · [YouTube and yt-dlp sites](#youtube-and-yt-dlp-sites) · [Subtitles](#subtitles)

<img src="https://raw.githubusercontent.com/nihal6886/enhanced-mpv/main/docs/media/flow.svg" alt="Click, plan, play: the popup, Alt+M or context menu launches, the host scores and probes streams and builds a failover ladder, then mpv opens with headers, audio and subtitles" width="100%" />

## Four layers

| Layer | Folder | Role |
|---|---|---|
| 1. Extension | `browser-extension/` | Captures, scores, and dedupes streams in the browser, tracks frame ownership, and hands off over native messaging |
| 2. Native host | `native-host/` | Guards token expiry, pipelines probes (`probe-race.js`), supervises handoff sessions (`handoff-session.js`), relays protected/MSE media (`stream-relay.js`, `mse-relay.js`, `audio-relays.js`), and drives mpv over IPC |
| 3. mpv runtime | `mpv-config/` | Paper & Ink loader (`loading-screen.lua`), handoff & `Ctrl+Alt+B` return (`playback-handoff.lua`), HiDPI `window-fit.lua`, failover and live catch-up, subtitles, and the player UI |
| 4. Design tokens | `shared/` | `tokens.json` is generated into CSS, Lua, the onboarding page, and the installer so every surface matches. CI fails if they drift |

```mermaid
flowchart LR
  WEB(["Web page<br/>video, audio, subs"])
  CDN(["Origin / CDN"])
  OUT(["Onboarding page<br/>Installer"])

  subgraph L1["Layer 1 · Extension (browser-extension/)"]
    CE["content-extractor.js<br/>media-hook.js<br/><i>playerGraphs, manifestBody, MSE init</i>"]
    CS["content.js<br/><i>DOM, inline configs, iframes, ad filter</i>"]
    BG["background.js<br/><i>sniffer, scorer, dedupe, pre-warm</i>"]
    POP["popup.js<br/>options.js"]
  end

  subgraph L2["Layer 2 · Native host (native-host/)"]
    TH["token-horizon.js<br/><i>expiry guard</i>"]
    PC["prepare-cache.js<br/>resolve-cache.js"]
    SP["stream-plan.js · probe-race.js<br/>players.js · origin-strategy.js<br/><i>ladder, standby reuse, Thompson sampling</i>"]
    IPC["ipc-batch.js · handoff-session.js<br/><i>pipelined JSON IPC & handoff</i>"]
    SR["stream-relay.js · mse-relay.js<br/>audio-relays.js · relay-window.js<br/><i>127.0.0.1 auth relay, sendRelayBody,<br/>SSAI, header strip, MSE tee, RAM ring</i>"]
  end

  subgraph L3["Layer 3 · mpv runtime (mpv-config/)"]
    LD["loading-screen.lua<br/><i>direct reveal / Paper & Ink loader</i>"]
    SC["stream-controller.lua · playback-handoff.lua<br/><i>AV watch, 1.025x live catchup,<br/>failover, Ctrl+Alt+B return</i>"]
    SUB["smart-sub-manager.lua<br/>sub-evaluator.lua"]
    UI["modernz.lua · thumbfast.lua<br/>player-menus.lua · window-fit.lua"]
  end

  subgraph L4["Layer 4 · Design tokens (shared/)"]
    TOK["tokens.json<br/><i>single source of truth<br/>CI fails on drift</i>"]
  end

  %% Layer 1 internals
  WEB -.->|"page context"| CE
  CE -.->|postMessage| CS
  CS --> BG
  POP --> BG

  %% Control path
  BG -->|"native messaging<br/>length-prefixed JSON"| TH
  TH --> PC --> SP
  SP -->|"spawn / loadfile"| LD
  SP --> IPC
  SP -->|"gated, SSAI,<br/>or disguised streams"| SR
  IPC <-->|"batched commands<br/>and events"| SC
  IPC -->|"sub-add / audio-add"| SUB
  SC --> UI

  %% Media data path
  CDN ==>|"direct"| SC
  CDN ==> SR
  SR ==>|"relayed HLS / DASH / MP4<br/>stripped segments"| SC

  %% Build-time generation
  TOK -.->|"CSS"| L1
  TOK -.->|"Lua"| L3
  TOK -.->|"HTML + installer"| OUT

  classDef ext fill:#2E302E,stroke:#56CBEF,color:#EFF3F3;
  classDef host fill:#2E302E,stroke:#B6E548,color:#EFF3F3;
  classDef mpv fill:#2E302E,stroke:#F6D649,color:#EFF3F3;
  classDef tok fill:#2E302E,stroke:#F478B8,color:#EFF3F3;
  classDef outside fill:#141514,stroke:#8E928F,color:#EFF3F3;
  class CE,CS,BG,POP ext;
  class TH,PC,SP,IPC,SR host;
  class LD,SC,SUB,UI mpv;
  class TOK tok;
  class WEB,CDN,OUT outside;
```

Legend: solid arrows are control, thick arrows are media data, dotted arrows are in-page messaging or build-time generation.

## Click to first frame

```mermaid
sequenceDiagram
  autonumber
  actor User
  participant Ext as Extension<br/>background.js
  participant Host as Native host<br/>index.js
  participant Plan as Planner<br/>stream-plan.js
  participant MPV as mpv<br/>loading-screen.lua<br/>stream-controller.lua

  rect rgba(86,203,239,0.10)
    Note over User,MPV: Phase 1 · Warm-up, before the click
    User->>Ext: Hover Launch button or active playback
    Ext->>Host: prepare hint, optional standby mpv pre-warm
    Note right of Ext: Skipped if token expiry is near
    Host->>Plan: Detached worker pre-resolves the extractor page, keyed per page
    Plan-->>Host: Plan facts cached until the signed URL expires
  end

  rect rgba(182,229,72,0.10)
    Note over User,MPV: Phase 2 · Click and plan
    User->>Ext: Click Launch or Alt+M
    Ext->>Ext: Bind owning frame/element; pause frame 0 before the host spawns
    Ext->>Host: launchPlan (with handoff metadata when live)
    alt Fresh cached plan
      Host->>Plan: Reuse cached plan
    else Browser manifestBody or live direct
      Host->>Plan: Use captured manifest or live evidence
    else No usable cache
      Host->>Plan: Pipelined probe race, then rank playback strategies
    end
    Plan-->>Host: Ladder + paired audio (HLS, DASH, MP4, or non-DRM MSE relay) + subtitles
  end

  rect rgba(246,214,73,0.10)
    Note over User,MPV: Phase 3 · Launch
    alt Live standby mpv available
      Host->>MPV: Reuse standby over IPC
    else Cold start (or live frame-owned handoff)
      Host->>MPV: Spawn muted for live handoff or visible with --force-window=immediate, icc-cache
    end
    Note over Host,MPV: VTT/TTML to SRT materialization runs in parallel with mpv spawn
    MPV->>MPV: Paper & Ink loader for paused/cold/subsequent entries, suppressed for live handoff
    Note over MPV: A page that already answered the pause reveals at its first ready frame
    Host-->>Ext: event started
  end

  rect rgba(244,120,184,0.10)
    Note over User,MPV: Phase 4 · Attach in parallel & align handoff
    Host->>MPV: Open one persistent IPC session
    par Resume / Handoff
      Host->>MPV: Seek or align live handoff speed/position via playback-handoff.lua
    and Subtitles
      Host->>MPV: Detect language on unlabeled SRTs, prioritize subtitleLangs (<= 8), batch sub-add, recover frame cues on failure
    and Audio
      Host->>MPV: audio-add for split HLS, DASH, MP4 via 127.0.0.1 relay (sendRelayBody) when header-gated, SSAI, or disguised
    end
  end

  rect rgba(142,146,143,0.10)
    Note over User,MPV: Phase 5 · First frame & direct reveal
    MPV-->>Host: First real frame / moving handoff acknowledged
    MPV->>MPV: Direct reveal on live handoff, or Paper & Ink curtain lift
    MPV->>MPV: window-fit.lua applies HiDPI-aware one-time fit
    Host-->>Ext: event first-frame
  end
```

## Frame-owned handoff and browser return

When a playing `<video>` element is selected in the popup, Enhanced MPV keeps the browser playback running smoothly while mpv resolves and aligns the stream in the background:

1. **Frame binding & prompt media yielding.** `background.js` binds the launch port to the originating `frameId` and element (`content.js`). During page extraction, the browser pauses promptly so extraction does not race visible playback. For custom MSE streams, `media-hook.js` and `mse-relay.js` keep the browser producer running and mute only its audio while continuing to tee chunks to the loopback relay.
2. **Moving-video gate & alignment (`handoff-session.js`, `playback-handoff.lua`).** Before cutting over, mpv must report `vo-configured`, `video-frame-info`, and two increasing `time-pos` samples (`sample` in `playback-handoff.lua`). Seekable media aligns to the browser's live timestamp (`seek` + rate transfer); append-only MSE relays align by temporarily pacing or catching up (`delta <= 8 s`). Same-source startup failovers preserve frame ownership across permitted rungs.
3. **Direct reveal vs. Paper & Ink loader (`loading-screen.lua`).** Live frame-owned handoffs suppress the Paper & Ink curtain for that owned entry and reveal the synchronized moving picture directly once committed. Paused launches, cold non-owned launches, and subsequent playlist entries keep the 60–144 Hz Paper & Ink loader and curtain-lift reveal.
4. **Reversible `Ctrl+Alt+B` return.** Pressing <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>B</kbd> in an owned mpv window (`enhanced-mpv-browser-return`) pauses mpv and sends the current timestamp and playback rate back to the originating `<video>`. Once the browser acknowledges playback, mpv quits cleanly. If the tab navigated away, the element was replaced, or browser `play()` is rejected, mpv resumes playback and shows `"Browser playback unavailable"`.
5. **HiDPI window fit (`window-fit.lua`).** `window-fit.lua` observes `video-out-params` (`dw`, `dh`, `rotate`) and `osd-dimensions` margins to compute the exact fitted `current-window-scale` once per dimension change, accounting for backing DPI without fighting maximized/fullscreen windows or later manual resizes.

## How it picks the right stream

Capturing streams is the easy part. Choosing is the hard part. A single page can expose a dozen candidates: the real manifest, ad pods, thumbnails, a trailer, an expired signed URL, a segment that looks like a file. Enhanced MPV compares candidates with what the tab is **actually playing**. The host uses prepared results, a captured manifest or live evidence when available, and probes candidates when needed.

```mermaid
flowchart LR
  A["1 · Capture<br/>webRequest, live player graphs,<br/>manifest bodies, DOM, MSE"] --> B["2 · Gate<br/>DRM, ads, segments,<br/>expired URLs, previews"]
  B --> C["3 · Score<br/>stream-type tier<br/>plus evidence x10"]
  C --> D["4 · Probe<br/>up to 3 video + 2 audio"]
  D --> E["5 · Failover ladder<br/>best, alternates,<br/>page URL last"]

  classDef ext fill:#2E302E,stroke:#56CBEF,color:#EFF3F3;
  classDef host fill:#2E302E,stroke:#B6E548,color:#EFF3F3;
  class A,B,C ext;
  class D,E host;
```

### Gates: what never gets a vote

Anything below is dropped before scoring, so it cannot occupy a probe slot or outrank a real stream.

| Gate | Examples |
|---|---|
| Not media | Scripts, stylesheets, images, fonts, HTML responses, `blob:` and `data:` URLs |
| Not a standalone stream | fMP4 init boxes, numbered segments (`seg-12`, `chunk_00012`), tiny progressive files under 256 KB |
| Unplayable | DRM (Widevine, PlayReady, SAMPLE-AES), HTTP 4xx and 5xx, Smooth Streaming, expired signed URLs (`exp`, `Expires`, `hdnts`, SigV4) |
| Not the content | Ad and tracker URLs, VAST and SSAI ad pods, trailer and preview paths and clips of 15 s or less (unless the tab is really playing them), and VOD streams under 20% of the page's duration on pages longer than 60 s |

### Evidence: what the tab itself tells us

The scorer in [`browser-extension/shared/stream-score.js`](https://github.com/nihal6886/enhanced-mpv/blob/main/browser-extension/shared/stream-score.js) is deterministic and has no browser or Node dependencies, so the extension and the golden tests run the exact same code.

| Signal | Points |
|---|---:|
| The tab is playing this exact stream | +60 |
| A probe verified it | +40 |
| Pixel count is within 4x of the player's | +20 |
| HLS master (DASH +15, HLS media +12, progressive +10) | +20 |
| Duration is within 2% of the page's | +15 |
| Active frame, captured `Referer`/`Origin`/`Cookie`, fast probe (first byte under 300 ms), recency (fades over 60 s) | +10 each |
| Per-site memory from past launches | -10 to +20 |
| Audio-only stream while the page has video | -40 |
| Failed earlier (the penalty fades over 5 min) | -50 |
| Needs auth headers that were not captured | -30 |
| Very low bandwidth (under 300 kb/s) | -20 |
| Live-only stream on a VOD page | -15 |

In the extension, these points are multiplied by 10 and added to a coarse tier for the stream type, so live evidence outweighs URL guesswork:

| Tier | Base score |
|---|---:|
| Page URL for a [yt-dlp site](#youtube-and-yt-dlp-sites) | 11000 |
| Muxed HLS master (audio and video together) | 7000 |
| HLS master | 5000 |
| Live segment traffic from the tab | 4000 |
| DASH manifest | 1200 |
| Progressive file | 800 |

Two adjustments keep the ranking honest. A muxed master gains 1500 when the tab also holds an unpaired video-only rung, so you do not end up with silent video. When a fresh or live capture exists, older captures (over 15 s) lose 1000, so a stale link cannot beat what is playing now. Ties break the same way every time: score, then playing evidence, then duration closeness, then resolution closeness, then recency, then ID order.

#### Complete weight table

These are the defaults in `STREAM_SCORE_CONFIG` ([`stream-score.js`](https://github.com/nihal6886/enhanced-mpv/blob/main/browser-extension/shared/stream-score.js)). Offline calibration can shift them with `node scripts/train-scorer.js` (see [Troubleshooting and Telemetry](Troubleshooting-and-Telemetry#recalibrating-the-scorer)). Out of the box `calibrated-weights.js` carries no deltas.

| Weight | Points | Applies when |
|---|---:|---|
| `playingEvidence` | +60 | The tab is playing this exact stream |
| `probeVerified` | +40 | A probe verified the stream |
| `matchingResolution` | +20 | Pixel count is between one quarter and four times the player's |
| `hlsMaster` | +20 | HLS master playlist |
| `dash` | +15 | DASH manifest |
| `matchingDuration` | +15 | Duration is within 2% of the page's |
| `hlsMedia` | +12 | HLS media playlist |
| `progressive` | +10 | Progressive file |
| `activeFrame` | +10 | Same frame as the playing video |
| `capturedHeaders` | +10 | `Referer`, `Origin` or `Cookie` was captured |
| `fastProbe` | +10 | Verified probe with first byte under 300 ms |
| `fresh` | up to +10 | Recency, fading linearly over 60 s |
| `webmOrMkv` | +6 | WebM or MKV file |
| `siteMemory` | -10 to +20 | Bounded host feedback from past launches (see Thompson sampling below) |
| `liveOnlyOnVod` | -15 | Live-only stream on a VOD page |
| `lowBandwidth` | -20 | Declared bandwidth under 300 kb/s |
| `missingAuthHeaders` | -30 | Needs auth, but no `Cookie` or `Authorization` header was captured |
| `audioOnlyWithVideo` | -40 | Audio-only stream while the page has video |
| `failedEarlier` | up to -50 | Failed earlier, fading linearly over 5 min |

`segmentInit` (-100) also exists in the weight table, but scoring code does not reference it. Init segments never reach scoring because the gates remove them first.

Gate thresholds in the same config: duration under 20% of the page on pages longer than 60 s, clips of 15 s or less, and signed-URL expiry timestamps are only trusted above the year-2000 epoch floor so `?e=1` style parameters cannot false-gate a live URL.

### Proof before playback

- **Probe race.** The host races up to three video candidates and reserves up to two audio slots. The default audio grace is 400 ms. On the signed-HLS verification path, the host checks the chosen variant and requests a range from its first segment.
- **Zero-probe handoff.** Manifest bodies captured from `fetch()` and `XMLHttpRequest` are parsed in memory, and live HLS.js and Shaka graphs supply exact masters, levels, paired audio and subtitle tracks, so many clicks need no HTTP probe at all.
- **Token horizon.** [`token-horizon.js`](https://github.com/nihal6886/enhanced-mpv/blob/main/browser-extension/shared/token-horizon.js) reads the expiry already inside a signed URL and skips preparing anything about to die.
- **Discounted Gaussian Thompson sampling.** The router samples playback strategies using the host’s history and a player/CDN archetype prior during cold start. For a planned launch it discounts history once, scores each attempted rung on its own outcome, and credits the first-frame winner with zero failovers. A repeatedly underperforming synthesized master can lose its pinned first position. [Routing implementation](https://github.com/nihal6886/enhanced-mpv/blob/main/native-host/origin-strategy.js)
- **Failover ladder.** The winner is rung one. If it dies, mpv moves to the next rung, and the page itself stays as the last rung so a fresh signature can be minted.

![Example of per-rung credit after split-HLS failover](https://raw.githubusercontent.com/nihal6886/enhanced-mpv/main/docs/images/rung-credit.svg)

Weights can be recalibrated offline from your own launch telemetry with `node scripts/train-scorer.js`.

**Limits**

| Limit | Value |
|---|---|
| Tracked streams per tab | 50 (LRU) |
| In-flight manifest probes per URL | 1 |
| Probe slots | 3 video, reserved alongside up to 2 split-audio |
| Timeouts | 1 s verification request ceiling, 1.5 s default prepare budget |
| Standby playback supervision | Polls mpv over IPC for playback position and idle state |

### HLS failover and the MSE relay

- **Ladder & pre-first-frame 403 failover.** The winner is rung one. If it dies, mpv moves to the next rung, and the page itself stays as the last rung so a fresh signature can be minted (`pageRung` in the config). When a planned launch hits a pre-first-frame HTTP 403/401/404 or early playback failure, the extension refreshes live tab captures and fails over through page extraction and `yt-dlp`.
- **Split HLS.** Video-only and audio-only tracks are paired, and the pair survives verification, promotion, demotion and MSE quality switches. Split audio is re-bound on quality upgrades via `audio-relays.js`.
- **Instant relay classification (`sendRelayBody`).** `stream-relay.js` classifies in-flight upstream HTTP responses byte-by-byte as HLS playlists or binary media segments (`sendRelayBody`), stripping disguised image headers (`PNG`, `JPEG`, `GIF`, `BMP`) and buffering protected playlists/segments in `relay-window.js` without blocking startup.
- **Custom MSE.** When a page feeds `SourceBuffer.appendBuffer` with zero HTTP URLs and no `mediaKeys`, `media-hook.js` tees the init segment and chunks on demand into a chunked `127.0.0.1` progressive relay (`startMseStreamRelay` in `stream-relay.js` / `mse-relay.js`). It is forward-only, keeps the browser decoder running while muted during handoff, and drops excess chunks past the `16 MiB` `writableLength` cap instead of evicting live paused relays.
- **Live streams.** `stream-controller.lua` applies a `1.025x` catch-up with hysteresis: speed up above 5.0 s of demuxer cache, return to `1.0x` at or below 2.5 s.

## Discounted Gaussian Thompson sampling

Source: [`native-host/origin-strategy.js`](https://github.com/nihal6886/enhanced-mpv/blob/main/native-host/origin-strategy.js). For each host the router chooses which playback strategy (an "arm") to try first.

| Arm | Chosen for |
|---|---|
| `synthesized-master` | A local master playlist the host generated (`hls-synthesized`, `hls-prepared`) |
| `ipc-audio-add` | HLS media or video-only entries that get paired audio files attached over IPC |
| `ytdl-page-rung` | The page URL resolved by yt-dlp |
| `direct-primary` | Everything else, played directly |

**Sampling.** Each arm keeps a discounted pull count and reward sum per host. A sample is `mean + 0.35 * N(0, 1) / sqrt(precision)`, where `precision` is the prior strength plus the host's pulls for that arm. While a host has fewer than 3 observations, the prior is the mean reward of its player and CDN archetype bucket with strength 2. Otherwise the prior is a single pull at zero. With no history at all, the original order is kept. Arms are ranked by sampled score, ties keep the original order.

**Discounting.** Before each launch's outcomes are added, every arm's pulls and rewards are multiplied by 0.9, so pulls converge to about 10 per arm. A CDN that was fixed or broken recently outweighs its older record without the history being thrown away.

**Reward.** Each attempt is scored on its own outcome and clamped to the range -0.65 to 1.15:

| Component | Effect |
|---|---|
| Rendered the first frame | `1 - 0.5 * min(1, firstFrameMs / 4000)`, so faster is better |
| No first frame | 0 |
| Audio missing | -0.45 |
| Any failover happened | -0.2 |
| Delivered height versus target | up to +0.15 |

**Per-rung credit.** A planned launch discounts history once, then scores every rung that was attempted, so a failed rung records its failure and the fallback that renders the first frame gets the credit (with zero failovers). A synthesized master that keeps underperforming (mean reward below 0, or below 0.55 after at least two pulls) can lose its pinned first position.

<img src="https://raw.githubusercontent.com/nihal6886/enhanced-mpv/main/docs/images/rung-credit.svg" alt="Example of per-rung credit after split-HLS failover" width="100%" />

**What is stored.** `~/.enhanced-mpv/origin-strategies.json` holds only a normalized hostname, an arm name and two numbers per arm. No URL path, query, token or header value can reach it. It keeps at most 256 hosts and 64 archetype buckets, a missing or corrupt file reads as empty memory, and a write failure never fails a launch.

**Feedback into the scorer.** The mean reward is mapped onto the scorer's site-memory band of -10 to +20, which is the `siteMemory` row in the weight table above.

## Universal Title

How the pieces fit together, for contributors and the curious. Two views: the four layers, then one click end to end.

The extension associates a title with the selected media in its frame and current route, using the player element, Media Session, page metadata or document title. The host matches the candidate to the playback entry and passes the title through per-file mpv options. During loading, the Lua overlay scopes title hints to the playlist entry and restores the prior window-title template afterward.

## Split audio and protected streams

A video-only HLS, DASH, or progressive stream is paired with the best audio-only (or extensionless `Content-Type`) audio track from the same tab. When two masters need the same variant, the planner can reuse a complete, segment-verified playlist or share an in-flight read within that launch. Reuse requires a matching request context, including headers. The pair survives verification, promotion, demotion, and MSE quality switches, and split audio is re-bound on quality upgrades.

| Situation | What happens |
|---|---|
| Protected audio or video, or disguised segments (fake `PNG`, `JPEG`, `GIF`, or `BMP` headers prepended to MPEG-TS/fMP4) | The host starts an authenticated localhost relay (`stream-relay.js`) that strips the fake headers and attaches header-gated audio with `audio-add` after `file-loaded` (and during `AUDIO_REPAIR`) |
| Protected playlists and first segments | Held in an in-memory segment ring in the relay: 32 MiB, or 8 MiB under 8 GiB RAM |
| SSAI ad pods marked by `#EXT-X-CUE-OUT` or `#EXT-X-DATERANGE` | Stripped within an `EXTINF` duration budget and closed at `#EXT-X-DISCONTINUITY`, so an unclosed marker cannot swallow real content |
| Live streams | `stream-controller.lua` applies `1.025x` hysteresis catchup: speed up above `5.0 s` of demuxer cache, return to `1.0x` at or below `2.5 s` |
| Custom non-DRM MSE (`SourceBuffer.appendBuffer` with zero HTTP URLs and no `mediaKeys`) | `media-hook.js` tees init + chunks on demand through a forward-only (no seeking) chunked `127.0.0.1` progressive relay (`startMseStreamRelay`) |

## YouTube and yt-dlp sites

For pages [yt-dlp](https://github.com/yt-dlp/yt-dlp) supports (YouTube, Instagram, TikTok, Vimeo, Twitch, Reddit, X, Dailymotion, Bilibili, SoundCloud, Niconico), the clean page URL beats raw chunk URLs. The host resolves it once and caches the answer, so the click usually finds the work already done.

- **Resolve ahead of the click.** When the tab's behavior points at a launch (hover, active tab, playing video), the extension asks the host to pre-resolve in a detached worker.
- **One extraction per page.** Lock files with stale-lock detection mean concurrent clicks share a single `yt-dlp` run, and a click that lands mid-resolve joins it (waits up to 2 s) instead of starting another. The cache key is the YouTube video id, or a stable `u_<40hex>` hash of the normalized page URL for every other extractor. A route change or a closed tab cancels that tab's run, while a run another tab still shows survives.
- **Warm clicks.** A click on a page that was pre-resolved opens the cached media in about 0.6 s (measured 595-1100 ms in Brave on Windows, against 8923 ms for the same page on a cold ladder). A YouTube `und` or itag-only audio track is read as the page's own track rather than a dubbed-language pick, so it keeps the warm entry.
- **Cache that knows when to expire.** Results are keyed by video ID, capped at 64 entries, and expire at the signed URL's own deadline minus a 60 s margin.
- **Extractor fallback.** If an extractor configuration fails, the host remembers it for an hour and tries the next one.
- **Direct streams skip it.** Anything that already looks like `.m3u8`, `.mpd`, `.mp4`, `.mkv`, or `.webm` goes straight to mpv with no extraction.
- **Binary lookup.** `YT_DLP_PATH`, then the unpacked copy the Windows installer provisions in `%LOCALAPPDATA%\EnhancedMPV\yt-dlp`, then `PATH`.

On a warm YouTube hit, the host tries cached caption tracks as local sidecars. If all sidecars fail, playback keeps the cached media with `ytdl=no`. Other warm hosts can retry the page with `ytdl=yes`.

The Phase 3 metadata-only extraction benchmark recorded a 4.2 s median for 25 runs on one video. It measured extractor time. [Phase 3 measurements](https://github.com/nihal6886/enhanced-mpv/blob/main/docs/phase3-youtube.md)

## Subtitles

On `file-loaded`, `smart-sub-manager.lua` finds subtitles in this order. Nothing blocks playback.

1. Apply [mpv-sub-select](https://github.com/CogentRedTester/mpv-sub-select) rules.
2. Scan locally with fuzzy name matching.
3. Fall back to an OpenSubtitles hash lookup or release-name parsing.

`sub-evaluator.lua` scores subtitle candidates on coverage, reading speed, character entropy, and language. Downloads land next to the file (or in temp for streams), encodings are repaired through `iconv`, and the next playlist item's subtitles are prefetched.

Cloud lookup is optional. Local files and captured web `vtt` and `srt` can be used without a cloud account. Add a free [OpenSubtitles API key](https://www.opensubtitles.com/en/consumers) in the extension settings to enable hash search.

Browser-captured subtitles preserve DOM/player labels, detect language from dialogue text when URLs are unlabeled, prioritize `subtitleLangs` (capped at 8 tracks), and prepare sidecars in parallel with planned mpv startup. A sidecar reply that is throttled (`429`), 5xx or an empty 200 is retried with a bounded backoff (250/900/2000 ms), YouTube `/api/timedtext` tracks are fetched one at a time instead of as a burst, and cue text already converted in the same host process is reused, so a second click in one session does not depend on the caption CDN. ASS and SSA tracks retain their format. In **v1.8.0**, late subtitles discovered after launch are captured and attached after `file-loaded`, and if a checked HTTP sidecar fails to download or returns empty, `recoverCaption` queries the originating live frame for readable `TextTrack` cues (inline WebVTT up to 256 KiB) before reporting a track unavailable.

Related: [Keybinds and Configuration](Keybinds-and-Configuration) for the subtitle keys and the `preferredSubtitleLanguages` setting, and [Troubleshooting and Telemetry](Troubleshooting-and-Telemetry) for garbled-subtitle and auto-sync fixes.
