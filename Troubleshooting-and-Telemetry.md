# Troubleshooting and Telemetry

Start with `doctor`, then read the logs, then use the symptom table.

[Home](Home) · [Architecture and Routing](Architecture-and-Routing) · [Keybinds and Configuration](Keybinds-and-Configuration) · [Troubleshooting and Telemetry](Troubleshooting-and-Telemetry)

**On this page:** [Doctor](#doctor) · [Logs and telemetry files](#logs-and-telemetry-files) · [Launch summaries](#launch-summaries) · [Recalibrating the scorer](#recalibrating-the-scorer) · [Stream Inspector HUD](#stream-inspector-hud) · [Common symptoms](#common-symptoms-and-fixes) · [Platform notes](#platform-notes) · [Uninstall](#uninstall)

## Doctor

```bash
node native-host/doctor.js
```

`npm run doctor` runs the same script. It prints a report and exits `0` when native mpv and ModernZ are installed, and `1` otherwise. Run it first for any problem.

| Group | Lines |
|---|---|
| Runtime | `platform`, `mpv`, `node`, `yt-dlp` (with version and age), `yt-dlp JS` runtimes, `hwdec`, `governor tier`, any `WARNING:` lines |
| Tools | `ffmpeg`, `curl`, `iconv` (encoding repair), `ffsubsync`, `alass` |
| Player files | `mpv config` directory, ModernZ script, config, and font, `thumbfast` and its `mpv_path`, player icon, `sub-select`, `smart-sub` |
| Install state | `installed:` compares the install with this checkout and lists `missing:` and `differs:` files |
| Wiring | `ipc:` path and whether it is live, `user config:` path, `config order:`, and one `[ok]` or `[  ]` line per native messaging registration |

While mpv is playing, `ipc:` shows `(live)` and the report adds the real `hwdec` and governor tier from the running player. When mpv is idle, those two lines say unavailable, which is normal.

## Logs and telemetry files

All files are in `~/.enhanced-mpv/` (or `ENHANCED_MPV_CONFIG_DIR`). See [Keybinds and Configuration](Keybinds-and-Configuration#files-and-environment) for the full table.

| File | Read it for |
|---|---|
| `last-launch.log` | Plan source and timing, redacted stream URLs, mpv stderr and exit code for the latest launch |
| `launch-telemetry.jsonl` | First-frame time, failover count and height ratio per launch. Input for the summary and trainer scripts |
| `mpv-runtime.log` | Performance governor tier changes, one line each |

Lines worth searching for in `last-launch.log`:

| Pattern | Meaning |
|---|---|
| `plan decision source=<source> decision_ms=<n>` | Where the launch plan came from and how long deciding took |
| `thin resolve cacheHit=.. inFlightWaited=.. resolve_ms=<n>` | Whether the yt-dlp result was cached, shared with another click, and how long resolving took |
| `planned split audio attached=<n>` | How many paired audio tracks were attached for a split-HLS launch |

## Launch summaries

```bash
node scripts/live/summarize-launch-data.js [dir]
```

Run it from the repo root. It reads `launch-telemetry.jsonl` and `last-launch.log` from `~/.enhanced-mpv` (or `dir`) and prints counts, medians and p95 values. Only labels and numbers reach the output, never a URL, header or token. It groups planned launches by primary kind, failover and first-frame time, and counts no-frame cases by the first failed rung's bounded reason and observed HTTP status. Missing observations stay unknown, and reused standby players contribute an outcome too. The host credits a strategy when the playlist entry identifies which rung rendered.

`node scripts/benchmark-launch.js --runs=25` measures mock transport dispatch only. It is not a launch-latency benchmark.

## Recalibrating the scorer

```bash
node scripts/train-scorer.js --input ~/.enhanced-mpv/launch-telemetry.jsonl \
  --out browser-extension/shared/calibrated-weights.js
```

Zero dependencies. It fits an L2-regularized logistic regression on the delta around the default scorer weights, so a small or one-sided log cannot move a weight by more than half of its prior value. Features with no prior are clamped to +/-30. The output is a source file, so review the diff before committing it.

## Stream Inspector HUD

Press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>D</kbd> in the player. It shows the active candidate, stream type, relay URL, forwarded header names, codecs, cache state and recent errors. It is the fastest way to see which rung is playing and whether headers reached mpv.

## Common symptoms and fixes

| Symptom | Fix |
|---|---|
| Native host "not found" | Re-run the installer, then run `node native-host/doctor.js` |
| YouTube is black or shows `-0:00` EOF | Make sure `yt-dlp` is available and current. Re-run the installer to refresh it |
| The wrong video plays | Press <kbd>Shift</kbd>+<kbd>Q</kbd> for every working link, or pick another ranked stream in the popup. See [how streams are ranked](Architecture-and-Routing#how-it-picks-the-right-stream) |
| DRM or Widevine video | Cannot be decrypted. Use a normal stream URL, or copy the CLI command from the popup |
| Garbled subtitles | `iconv` is missing, or convert the file to UTF-8 |
| No ModernZ UI | Re-run `scripts/install.ps1` or `scripts/install.sh` to fetch ModernZ, thumbfast, and sub-select |
| Queue does nothing | The first window must be an Enhanced MPV instance. `doctor` shows `ipc (live)` while playing |
| Auto-sync fails | Install `ffsubsync` (`pip install ffsubsync`) or `alass`. Local files with external subtitles only |
| Split HLS has no audio | Check `last-launch.log` for `planned split audio attached=` and look at the player's audio track list |
| `Ctrl+Alt+B` shows "Browser playback unavailable" | The originating tab navigated away, the `<video>` element was replaced, the stream is unseekable, or the browser rejected `play()`. mpv keeps playing so you do not lose your place |
| Pre-first-frame 403 / expired link | Enhanced MPV automatically retries via live tab re-capture and the `yt-dlp` page rung when enabled (`pageRung: true`). Use **Fallback via yt-dlp** in the popup if a site rotates tokens faster than the launch |
| Checked subtitle missing after launch | Late subtitles attach after `file-loaded`, `recoverCaption` reads cues from the live frame when a sidecar download fails, and a throttled or empty caption reply is retried before the track is dropped. `last-launch.log` names the gate (`planned subtitle skipped=http-status 429`, `=empty`, `=storyboard`). Encrypted or canvas-rendered captions have no readable text |
| Window too big or tiny on HiDPI displays | `window-fit.lua` applies a one-time VO-scaled resize once decoded dimensions stabilize, while deferring maximized/fullscreen windows and yielding to manual resizes |

## Platform notes

| Platform | Status |
|---|---|
| Windows | Primary target. Installer, one-liner, window chrome, and icon stamping are Windows-only |
| Linux, macOS | Installer script and Unix IPC path exist, and CI runs tests and lint on both. Runtime not verified end to end |
| Chrome, Chromium, Edge, Brave | Supported |
| Firefox | Packaged as an XPI, but service-worker lifetime, `extraHeaders`, and MAIN-world scripts are unverified. Treat as experimental |

Details and the manual Firefox test plan are in [`docs/platform-support.md`](https://github.com/nihal6886/enhanced-mpv/blob/main/docs/platform-support.md).

**Linux and macOS.** Run the CI-equivalent checks yourself and report results with your OS version:

```sh
npm ci
npm test
npm run lint:js
npm run lint:lua
node native-host/doctor.js
bash -n scripts/install.sh
```

`install.sh` was syntax checked on Windows with Git Bash and has not been executed on Linux or macOS. `window-icon.lua` exits unless LuaJIT FFI reports Windows, so the window icon is Windows-only. On POSIX platforms, `install.sh`, `doctor.js`, `registration.js`, and `resolve-cache.js` follow `XDG_CONFIG_HOME` (`~/.config/mpv`) and `XDG_CACHE_HOME` (`~/.cache`), and the native host selects a filesystem IPC socket and per-platform native messaging manifest directories.

**Firefox.** The XPI is packaged, but CI does not launch Firefox. Unverified areas are service-worker lifetime, `extraHeaders` and MAIN-world scripts. To test: install `dist/enhanced-mpv-firefox.xpi`, open `about:debugging`, then try launch, quality switching, `webRequest` header capture and MAIN-world extraction. Record the browser and OS versions with the result. See [`docs/platform-support.md`](https://github.com/nihal6886/enhanced-mpv/blob/main/docs/platform-support.md).

**Verify a download.** The release publishes `install.ps1`, the setup `.exe`, the browser packages and `SHA256SUMS.txt`. Download the file and the checksum list from the same tag and run `scripts\verify-sha256.ps1 -Path <file> -Sums .\SHA256SUMS.txt` before running anything.

## Uninstall

Linux and macOS:

```bash
./scripts/install.sh --uninstall
```

Windows:

```powershell
.\scripts\install.ps1 -Uninstall
```

This restores your most recent `mpv.conf` and `input.conf` backups and removes the native messaging registration.
