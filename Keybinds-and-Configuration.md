# Keybinds and Configuration

Every key, every setting and every default.

[Home](Home) · [Architecture and Routing](Architecture-and-Routing) · [Keybinds and Configuration](Keybinds-and-Configuration) · [Troubleshooting and Telemetry](Troubleshooting-and-Telemetry)

**On this page:** [Keybind reference](#keybind-reference) · [Configuration](#configuration) · [Profiles](#profiles) · [Files and environment](#files-and-environment)

## Keybind reference

All bindings live in [`mpv-config/input.conf`](https://github.com/nihal6886/enhanced-mpv/blob/main/mpv-config/input.conf) and [`player-menus.lua`](https://github.com/nihal6886/enhanced-mpv/blob/main/mpv-config/scripts/player-menus.lua).

### Ten keys worth learning

| Key | Does | Key | Does |
|---|---|---|---|
| <kbd>Alt</kbd>+<kbd>M</kbd> | Launch from the browser | <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>B</kbd> | Return playback to browser |
| <kbd>q</kbd> | Quality menu | <kbd>Shift</kbd>+<kbd>Q</kbd> | Sources and mirrors |
| <kbd>Alt</kbd>+<kbd>S</kbd> | Search cloud subtitles | <kbd>Alt</kbd>+<kbd>Y</kbd> | Auto-sync subtitles |
| <kbd>Alt</kbd>+<kbd>R</kbd> | Reload stream at this time | <kbd>Ctrl</kbd>+<kbd>Q</kbd> | Park the player |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>D</kbd> | Stream inspector HUD | <kbd>Alt</kbd>+<kbd>1</kbd> to <kbd>6</kbd> | Anime4K presets |

### Full list

<details open>
<summary><strong>Playback and window</strong></summary>

| Input | Action |
|---|---|
| <kbd>Alt</kbd>+<kbd>M</kbd> (browser) | Launch the active tab's video in Enhanced MPV |
| <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>B</kbd> | Return playback from an owned mpv window to the originating browser `<video>` element |
| Left click / <kbd>Space</kbd> / <kbd>p</kbd> | Play / pause |
| Double-click / middle click / <kbd>f</kbd> / <kbd>Enter</kbd> / <kbd>Alt</kbd>+<kbd>Enter</kbd> | Toggle fullscreen (`Esc` exits) |
| Wheel / <kbd>9</kbd> / <kbd>0</kbd> | Volume 5 (`Shift+Wheel` for 10) |
| <kbd>m</kbd> | Mute |
| <kbd>t</kbd> | Always on top |
| <kbd>Ctrl</kbd>+<kbd>Q</kbd> | Warm standby quit (saves position, parks the player when `keepWarm` is on) |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Q</kbd> / <kbd>Alt</kbd>+<kbd>F4</kbd> / <kbd>Ctrl</kbd>+<kbd>W</kbd> | Quit mpv |

</details>

<details open>
<summary><strong>Seeking, speed, playlist, and capture</strong></summary>

| Input | Action |
|---|---|
| <kbd>Left</kbd> / <kbd>Right</kbd> | Seek 5 s (horizontal wheel too) |
| <kbd>Ctrl</kbd>+<kbd>Left</kbd> / <kbd>Ctrl</kbd>+<kbd>Right</kbd> / <kbd>;</kbd> / <kbd>l</kbd> | Seek 10 s |
| <kbd>Up</kbd> / <kbd>Down</kbd> | Seek 60 s |
| <kbd>Shift</kbd>+<kbd>Left</kbd> / <kbd>Shift</kbd>+<kbd>Right</kbd> | Exact 1 s seek |
| <kbd>,</kbd> / <kbd>.</kbd> | Frame back / forward |
| <kbd>[</kbd> / <kbd>]</kbd> / <kbd>Backspace</kbd> / <kbd>{</kbd> / <kbd>}</kbd> | Speed x0.91 / x1.1 / reset / x0.5 / x2 |
| <kbd>1</kbd> to <kbd>5</kbd> | Speed presets 0.5x, 1x, 1.25x, 1.5x, 2x |
| <kbd>L</kbd> / <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>L</kbd> | Set A-B loop / clear it |
| <kbd>&lt;</kbd> <kbd>&gt;</kbd> / <kbd>PgUp</kbd> <kbd>PgDn</kbd> / <kbd>n</kbd> <kbd>N</kbd> | Previous / next playlist item |
| <kbd>e</kbd> | Next episode now |
| <kbd>Ctrl</kbd>+<kbd>O</kbd> / <kbd>Ctrl</kbd>+<kbd>L</kbd> / <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>O</kbd> | Open file / URL / subtitle |
| <kbd>Ctrl</kbd>+<kbd>B</kbd> / <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> | Save bookmark / show bookmarks |
| <kbd>s</kbd> / <kbd>S</kbd> / <kbd>Ctrl</kbd>+<kbd>S</kbd> | Screenshot: video / window / with subtitles (saved to `~/Pictures/mpv-shots`) |

</details>

<details open>
<summary><strong>Menus, subtitles, audio, and picture</strong></summary>

| Input | Action |
|---|---|
| <kbd>q</kbd> / <kbd>Shift</kbd>+<kbd>Q</kbd> | Quality tiers menu / sources and mirrors menu (note: `q` does not quit) |
| <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>A</kbd> / <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>S</kbd> | Audio menu / subtitle menu |
| <kbd>F1</kbd> / <kbd>Alt</kbd>+<kbd>P</kbd> / <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>S</kbd> | Main menu / profiles menu / subtitle menu |
| Arrows or <kbd>j</kbd> <kbd>k</kbd>, <kbd>Enter</kbd>, <kbd>Esc</kbd> | Navigate, select, close an open menu |
| <kbd>A</kbd> / <kbd>c</kbd> / <kbd>C</kbd> / <kbd>v</kbd> | Cycle audio / subtitle forward / subtitle back / toggle subtitles |
| <kbd>z</kbd> / <kbd>x</kbd> / <kbd>Ctrl</kbd>+<kbd>Z</kbd> | Subtitle delay -0.1 s / +0.1 s / reset |
| <kbd>Ctrl</kbd>+<kbd>Wheel</kbd> | Subtitle scale 0.05 |
| <kbd>Ctrl</kbd>+<kbd>Up</kbd> / <kbd>Ctrl</kbd>+<kbd>Down</kbd> | Secondary subtitle position |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Left</kbd> / <kbd>Right</kbd> / <kbd>Down</kbd> | Audio delay -50 ms / +50 ms / reset |
| <kbd>Alt</kbd>+<kbd>S</kbd> / <kbd>/</kbd> | Cloud subtitle search / subtitle text search and jump |
| <kbd>Alt</kbd>+<kbd>Y</kbd> / <kbd>Alt</kbd>+<kbd>E</kbd> / <kbd>Alt</kbd>+<kbd>D</kbd> | Auto-sync (`ffsubsync` or `alass`) / quick editor / dual subtitles |
| <kbd>Alt</kbd>+<kbd>N</kbd> / <kbd>Alt</kbd>+<kbd>H</kbd> / <kbd>Alt</kbd>+<kbd>R</kbd> | Night mode / hardware decode toggle / reload stream |
| <kbd>Alt</kbd>+<kbd>1</kbd> to <kbd>Alt</kbd>+<kbd>6</kbd>, <kbd>Alt</kbd>+<kbd>0</kbd> | Anime4K presets A, B, C, A+A, B+B, C+A / clear shaders |

</details>

<details open>
<summary><strong>Debugging</strong></summary>

| Input | Action |
|---|---|
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>D</kbd> | Stream Inspector HUD: active candidate, stream type, relay URL, forwarded header names, codecs, cache state, recent errors |
| <kbd>i</kbd> / <kbd>I</kbd> | mpv stats / stats page 4 |
| <kbd>&#96;</kbd> / <kbd>F12</kbd> | Console |
| <kbd>F8</kbd> / <kbd>F9</kbd> | Show playlist / track list |

</details>

### Mouse and media keys

| Input | Action |
|---|---|
| Left click | Play / pause |
| Double-click, middle click | Toggle fullscreen |
| Wheel up / down | Volume +5 / -5 (<kbd>Shift</kbd>+wheel for 10) |
| Wheel left / right | Seek -5 s / +5 s |
| <kbd>Ctrl</kbd>+wheel | Subtitle scale +/-0.05 |
| Back / forward mouse buttons | Previous / next playlist item |
| `PLAYPAUSE`, `MUTE`, `VOLUME_UP`, `VOLUME_DOWN` | Media keys: pause, mute, volume +/-5 |
| Window close button | Quit mpv |

### Anime4K presets

<kbd>Alt</kbd>+<kbd>1</kbd> to <kbd>Alt</kbd>+<kbd>6</kbd> replace the active shader list with one chain from [`input.conf`](https://github.com/nihal6886/enhanced-mpv/blob/main/mpv-config/input.conf), and <kbd>Alt</kbd>+<kbd>0</kbd> clears it. A toast confirms the mode. All shaders live in `mpv-config/shaders/`.

| Key | Mode | Shader chain, in order |
|---|---|---|
| <kbd>Alt</kbd>+<kbd>1</kbd> | A (Fast) | Clamp_Highlights, Restore_CNN_M, Upscale_CNN_x2_M |
| <kbd>Alt</kbd>+<kbd>2</kbd> | B (Soft) | Clamp_Highlights, Restore_CNN_M |
| <kbd>Alt</kbd>+<kbd>3</kbd> | C (Denoise) | Clamp_Highlights, Denoise_Bilateral_Mode, Upscale_CNN_x2_M |
| <kbd>Alt</kbd>+<kbd>4</kbd> | A+A (HQ) | Clamp_Highlights, Restore_CNN_M, Upscale_CNN_x2_M, Restore_CNN_M |
| <kbd>Alt</kbd>+<kbd>5</kbd> | B+B (HQ) | Clamp_Highlights, Restore_CNN_M, Denoise_Bilateral_Mode, Upscale_CNN_x2_M |
| <kbd>Alt</kbd>+<kbd>6</kbd> | C+A (HQ) | Clamp_Highlights, Denoise_Bilateral_Mode, Upscale_CNN_x2_M, Restore_CNN_M |
| <kbd>Alt</kbd>+<kbd>0</kbd> | Off | Clears the shader list |

## Configuration

`~/.enhanced-mpv/config.json` is shared by the host and the Lua scripts. The extension's **Settings** page edits it, so you rarely touch the file. Set `ENHANCED_MPV_CONFIG_DIR` to relocate it.

<details>
<summary><strong>All config keys and defaults</strong></summary>

#### Language and quality

| Key | Default | What it does |
|---|---|---|
| `preferredSubtitleLanguages` | `["eng","spa"]` | Subtitle language priority |
| `nativeAudioLanguages` | `["eng","en"]` | Audio languages treated as native |
| `videoQuality` | `"best"` | Max quality for yt-dlp page launches (`2160`, `1440`, `1080`, `720`) |
| `ytdlFormat` | `"bestvideo*+bestaudio/best"` | Override the yt-dlp format. The default maps to a non-AV1 chain capped by `videoQuality` |
| `ytdlExtractorArgs` | `"youtube:player_client=default,web;skip=hls,dash"` | Extractor arguments passed to `yt-dlp` |
| `subtitleLangs` | `"en,en-US,en-GB"` | Subtitle language filter for `yt-dlp` launches |

#### Launch behavior

| Key | Default | What it does |
|---|---|---|
| `keepWarm` | `true` | `Ctrl+Q` parks mpv for a faster relaunch |
| `queueMode` / `launchMode` | `"replace"` | Replace or queue on launch |
| `autoIntercept`, `autoInterceptDomains` | `false`, `[]` | Auto-capture on chosen sites |
| `clipboardWatch` | `false` | Watch the clipboard for URLs |
| `pageRung` | `true` | Keep the page as the last failover rung |

#### Stream preparation

| Key | Default | What it does |
|---|---|---|
| `prepareStreams`, `pointerPrewarm` | `true` | Probe ahead of the click |
| `verifiedPrimary`, `verifySegmentFetch` | `true` | Enable primary verification, including a first-segment range check for signed HLS |
| `synthesizedMasterTtlMs` | `30000` | TTL (ms) before generated local master playlists are removed |

#### Performance

| Key | Default | What it does |
|---|---|---|
| `performanceGovernorTier` | `"auto"` | Scales loader and script work to your machine |
| `readaheadRamp` | `false` | Ramp demuxer readahead from `startReadaheadSecs` to `playReadaheadSecs` |
| `startReadaheadSecs`, `playReadaheadSecs` | `1.5`, `15` | Initial and steady-state readahead seconds when `readaheadRamp` is on |

#### Paths, profiles, and accounts

| Key | Default | What it does |
|---|---|---|
| `ytdlpUnpackedDir` | `""` | Custom unpacked `yt-dlp` directory on Windows (empty uses `%LOCALAPPDATA%\EnhancedMPV\yt-dlp`) |
| `profiles` | Anime Upscale, Battery Saver, Cinema HDR | Switchable from the player menu |
| `opensubtitles` | empty | API credentials for hash search |

</details>

## Profiles

The `profiles` setting lists what the player's profiles menu shows (<kbd>Alt</kbd>+<kbd>P</kbd>). Each entry maps a display name to an mpv profile defined in [`mpv.conf`](https://github.com/nihal6886/enhanced-mpv/blob/main/mpv-config/mpv.conf):

```json
"profiles": [
  { "name": "Anime Upscale", "mpvProfile": "anime-upscale" },
  { "name": "Battery Saver", "mpvProfile": "battery-saver" },
  { "name": "Cinema HDR", "mpvProfile": "cinema-hdr" }
]
```

| Profile | What it sets |
|---|---|
| `anime-upscale` | Debanding (2 iterations, threshold 35, range 16), `ewa_lanczossharp` upscaling, `ewa_lanczossoft` chroma, `mitchell` downscaling, correct and linear downscaling, sigmoid upscaling |
| `battery-saver` | `hwdec=auto`, no interpolation, no debanding, bilinear scalers, `video-sync=audio`, `vd-lavc-skiploopfilter=nonkey`, no frame dropping |
| `cinema-hdr` | `hwdec=auto-safe`, HDR peak computation, `bt.2390` tone mapping (parameter 0.5), perceptual gamut mapping, automatic target primaries and transfer, debanding and interpolation on |

`mpv.conf` also defines `enhanced-default`, `night-mode`, `software-fallback` and `dev-diag`. To add your own, define an `[your-profile]` block in `mpv.conf` and add a matching entry to `profiles`.

## Files and environment

Everything lives in `~/.enhanced-mpv/` unless `ENHANCED_MPV_CONFIG_DIR` points elsewhere. A missing or corrupt `config.json` falls back to the defaults, and reading it never writes to it.

| File | Written by | Holds |
|---|---|---|
| `config.json` | Extension Settings page | The keys above. Shared by the host and the Lua scripts |
| `players.json` | Native host | Registry of running mpv players (pid, kind, IPC pipe) |
| `origin-strategies.json` | Native host | Thompson sampling memory: hostname, arm, two numbers per arm |
| `launch-telemetry.jsonl` | Native host | Anonymized per-launch records: first-frame time, failover count, height ratio |
| `last-launch.log` | Native host | Plan source, timing, redacted stream URLs, mpv stderr, exit code |
| `mpv-runtime.log` | `performance-governor.lua` | One line per performance tier change |

| Variable | Effect |
|---|---|
| `ENHANCED_MPV_CONFIG_DIR` | Relocates the directory above |
| `XDG_CONFIG_HOME` | POSIX mpv config directory (`$XDG_CONFIG_HOME/mpv`, defaults to `~/.config/mpv`) used by `install.sh`, `doctor.js`, and `registration.js` |
| `XDG_CACHE_HOME` | POSIX resolve cache directory (`$XDG_CACHE_HOME`, defaults to `~/.cache`) used by `resolve-cache.js` |
| `ENHANCED_MPV_IPC_PATH` | Overrides the mpv IPC pipe or socket path |
| `YT_DLP_PATH` | First choice when the host looks for `yt-dlp` |
| `LUA_BIN` | Lua interpreter for the Lua-backed tests (development only) |

**Precedence.** mpv command-line and per-file options override `mpv.conf`. mpv reads the config directory shown as `mpv config:` in `node native-host/doctor.js`. `config.json` supplies the host's settings, and the performance governor tier is read from the live mpv over IPC when a player is running.
