# Enhanced MPV Wiki

Click a video in your browser and it plays in mpv with a real UI, auto subtitles and stream failover. This wiki holds the reference material that the [README](https://github.com/nihal6886/enhanced-mpv#readme) keeps short. It documents **v1.8.0**.

[Home](Home) · [Architecture and Routing](Architecture-and-Routing) · [Keybinds and Configuration](Keybinds-and-Configuration) · [Troubleshooting and Telemetry](Troubleshooting-and-Telemetry)

<img src="https://raw.githubusercontent.com/nihal6886/enhanced-mpv/main/docs/media/features.svg" alt="Six features: one-click launch, stream intelligence, protected streams, auto subtitles, real player UI, warm restarts" width="100%" />

## Where to look

| I want to | Go to |
|---|---|
| Install it and launch my first video | [README quick start](https://github.com/nihal6886/enhanced-mpv#60-second-quick-start) |
| Know how a stream is picked, or why the wrong one played | [Architecture and Routing](Architecture-and-Routing) |
| Look up a key or a config setting | [Keybinds and Configuration](Keybinds-and-Configuration) |
| Fix a problem, read the logs or uninstall | [Troubleshooting and Telemetry](Troubleshooting-and-Telemetry) |
| See what is measured and what is not | [README: Measured vs. unverified](https://github.com/nihal6886/enhanced-mpv#measured-vs-unverified) |

## Pages

- **[Architecture and Routing](Architecture-and-Routing).** The four layers, the click-to-first-frame sequence, frame-owned browser handoff and `Ctrl+Alt+B` return, direct reveal vs. Paper & Ink loader behavior, the stream scorer (gates, weights, tiers), discounted Gaussian Thompson sampling with per-rung credit, Universal Title, split audio, instant `sendRelayBody` classification, MSE relay, pre-first-frame HTTP 403 failover, and the subtitle + live-frame caption recovery pipeline.
- **[Keybinds and Configuration](Keybinds-and-Configuration).** Every keybind (including <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>B</kbd> browser return), every `~/.enhanced-mpv/config.json` key with its default, the three mpv profiles, POSIX/XDG paths, and the Anime4K presets.
- **[Troubleshooting and Telemetry](Troubleshooting-and-Telemetry).** `doctor.js`, `last-launch.log`, `summarize-launch-data.js`, the <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>D</kbd> HUD, handoff/caption/403 symptoms and fixes, Windows & POSIX/XDG platform notes, and uninstall.

## How it differs from stock mpv

| Capability | Stock mpv | Browser `<video>` | Enhanced MPV |
|---|---|---|---|
| **Stream capture and auth** | Copy URLs and headers by hand | Locked in the tab | Cross-frame sniffer that keeps per-iframe `Referer`, `Origin`, `Cookie`, `User-Agent` |
| **Split audio and disguised segments** | Manual `--audio-file` | In-tab only | Pairs video-only and audio-only tracks, relays protected streams locally, strips fake image headers. See [how](Architecture-and-Routing#split-audio-and-protected-streams) |
| **Browser handoff & return** | Paste URLs, no return path | Locked in the tab | Frame-owned handoff transfers speed, position, and mute state once moving video is verified; <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>B</kbd> returns playback to the originating `<video>` |
| **Expiring signed URLs** | 403 once the token dies | Tab-bound | `token-horizon.js` skips preparing expiring manifests; pre-first-frame 403s fail over through page extraction and `yt-dlp`, and the page stays as the last rung |
| **Origin routing** | None | Single CDN | `player-taxonomy.js` classifies CDN/player archetypes and feeds discounted Thompson sampling in `origin-strategy.js` to rank playback strategies for that host |
| **Startup and IPC** | Cold process per URL | Instant | Pipelined startup (`probe-race.js`), instant byte-level relay classification (`sendRelayBody`), standby reuse, `ipc-batch.js`, `icc-cache`, and prompt browser pause / MSE mute handling |
| **Subtitles** | Manual load | Site-dependent | Local scan, OpenSubtitles hash lookup, candidate scorer, late-subtitle capture after launch, and live-frame caption recovery (`recoverCaption`). See [how](Architecture-and-Routing#subtitles) |
| **UI, window fit & loading** | Minimal OSC | Site player | ModernZ, thumbfast, HiDPI `window-fit.lua`, Paper & Ink popup deck, direct reveal on synchronized live handoffs, and the 60–144 Hz Paper & Ink loader for paused, cold, and subsequent entries |

## Development and verification

```bash
npm ci
npm test                 # node --test, 848 tests
npm run tokens:check     # token parity across CSS, Lua, HTML, and Inno Setup
npm run lint:js          # ESLint over extension, host, and scripts
npm run lint:manifest    # manifest and icon checks
npm run lint:lua         # luacheck over mpv-config/scripts
npm run package          # build the extension zip and Firefox XPI
node native-host/doctor.js
```

- **Requirements.** Node 18 or newer. There are no runtime npm dependencies; ESLint and its config packages are the only dev dependencies. Some tests need a Lua interpreter (set `LUA_BIN` to point at one), and one needs an `mpv` executable. They skip themselves when the tool is missing.
- **Code standards.** Lua is held to 0 luacheck warnings and a 120 column limit.
- **Design tokens.** Colors and spacing come from [`shared/tokens.json`](https://github.com/nihal6886/enhanced-mpv/blob/main/shared/tokens.json). After editing it, run `npm run tokens:build`.
- **CI.** Runs on Windows, Ubuntu, and macOS: tokens, tests, ESLint, manifest lint, luacheck, installer syntax checks, and packaging.
- **Releases.** Tagged releases build `EnhancedMPV-Setup.exe`, the extension zip, the Firefox XPI, and `SHA256SUMS.txt`.

<details>
<summary><strong>Project layout</strong></summary>

| Path | What lives there |
|---|---|
| `browser-extension/` | MV3 extension: sniffer, scorer, popup, options, MAIN-world hooks |
| `native-host/` | Node native messaging host, stream planner, relay, resolve cache, `doctor.js`, and the test suite |
| `mpv-config/` | `mpv.conf`, `input.conf`, Lua scripts, shaders, sticker assets |
| `shared/` | `tokens.json`, the single source for colors and spacing |
| `installer/` | Inno Setup wizard sources and the onboarding page |
| `scripts/` | Installers, release build, token generator, scorer trainer, live checks |
| `docs/` | Design notes, measurements, platform notes, README media |

</details>

## Docs map

| Doc | What it covers |
|---|---|
| [`CHANGELOG.md`](https://github.com/nihal6886/enhanced-mpv/blob/main/CHANGELOG.md) | Every release, with the files and behavior each one touched |
| [`docs/platform-support.md`](https://github.com/nihal6886/enhanced-mpv/blob/main/docs/platform-support.md) | Browser and OS verification status, plus the manual Firefox test plan |
| [`docs/benchmarks.md`](https://github.com/nihal6886/enhanced-mpv/blob/main/docs/benchmarks.md) and [`docs/phase2-benchmarks.md`](https://github.com/nihal6886/enhanced-mpv/blob/main/docs/phase2-benchmarks.md) | Baselines, frame pacing, and governor results with their limits |
| [`docs/phase3-youtube.md`](https://github.com/nihal6886/enhanced-mpv/blob/main/docs/phase3-youtube.md) and [`docs/design-youtube.md`](https://github.com/nihal6886/enhanced-mpv/blob/main/docs/design-youtube.md) | The YouTube resolver design record and measurements. Written when a launch daemon existed; `resolve-cache.js` replaced it |
| [`docs/phase4-transport-relay.md`](https://github.com/nihal6886/enhanced-mpv/blob/main/docs/phase4-transport-relay.md) | Relay and transport behavior |
| [`docs/phase5-ui-tokens.md`](https://github.com/nihal6886/enhanced-mpv/blob/main/docs/phase5-ui-tokens.md) and [`docs/phase6-loader.md`](https://github.com/nihal6886/enhanced-mpv/blob/main/docs/phase6-loader.md) | Design tokens, telemetry, and the loader's measured cost |
| [`docs/phase7-security-portability.md`](https://github.com/nihal6886/enhanced-mpv/blob/main/docs/phase7-security-portability.md) and [`docs/phase8-verification.md`](https://github.com/nihal6886/enhanced-mpv/blob/main/docs/phase8-verification.md) | Security and portability review, and the verification run |
| [`docs/audit-addendum.md`](https://github.com/nihal6886/enhanced-mpv/blob/main/docs/audit-addendum.md) | The audit baseline, with VERIFIED, INFERRED, and UNKNOWN labels |
