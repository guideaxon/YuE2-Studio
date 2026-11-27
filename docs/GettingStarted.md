# Getting Started: security notes for this fork

Notes from a review of this checkout (2026-11-25). The review itself was read-only: source, config and lockfiles read as text, nothing run. Afterwards the app was built and launched once (see "Build" and "First launch check"). This is a source review, not a proof of safety.

## Verdict

No sign of malicious code, and the design is careful about security. Not proven safe: the engines, model weights, installer binary and some dependencies were not reviewed.

## Confirmed in source

- **Signed updates.** `desktop/src-tauri/tauri.conf.json` pins a minisign public key. Updates come only from `github.com/timoncool/YuE2-Studio` releases.
- **Pinned downloads.** `crates/music-server/src/downloads.rs` refuses assets that have no pinned SHA-256, and checks files before recording an install.
- **Local server hardening.** `local_origin` in `crates/music-server/src/mcp.rs` rejects non-loopback Origin headers, which blocks web pages and DNS-rebinding from driving the local MCP server. Requests with no Origin (local agents) are allowed.
- **Benign installer.** `desktop/src-tauri/installer-hooks.nsi` only deletes the `data` folder on uninstall, if the box is ticked.
- **Tame process spawning.** Only `netsh`, `powershell.exe` (GPU query), `explorer.exe` and the app's own engines. System tools are called by full System32 path with fixed arguments.
- **Limited outbound hosts.** Rust code contacts only Hugging Face, GitHub, NVIDIA's CDN, PyPI files and Wikimedia Commons. The frontend also links to `hub.neuro-cartel.com` (the author's news and Hub feed) and `audiomass.co`.
- **No committed binaries.** Only build and CI helper scripts are tracked.
- **No dynamic-code patterns** (`eval`, `new Function`, `innerHTML =`) in non-test frontend code.

## Remaining risks

1. **`esm.sh` import map in `app/index.html`.** React is mapped to `https://esm.sh/react@^19.2.4` (a floating range). React is also a normal bundled dependency, so the Vite build most likely ignores the import map. Not confirmed without a build. If it were active, third-party code would load at runtime into a webview with no CSP. Check the built `dist/index.html`.
2. **Unreviewed external crates.** `studio-hub-client`, `dub-studio` and the engine crates are git dependencies pinned by commit. Telemetry and the Hub feed live in `studio-hub-client`, so what it sends is unverified. It also scans other installed Studio apps' folders to reuse model files (hash-checked before use).
3. **`csp: null` with `withGlobalTauri: true`**, and the `opener` permission allows any http/https URL. A hardening gap, not a backdoor. Worse if risk 1 turns out to be live.
4. **Not covered:** C++/CUDA engines, model weights, the 525 MB installer, the full `mcp.rs`, and lockfile dependency audits.

## Changes made in this fork

- **Telemetry off by default.** `app/components/SetupGate.tsx:967`: the first-run "Send anonymous usage statistics" checkbox state changed from `useState(true)` to `useState(false)`. This takes effect only in a build of this fork, not in a prebuilt release installer. Not committed yet.

## Settings to keep

- **Telemetry:** leave it off. For a stronger guarantee, set `STUDIO_TELEMETRY=0` (or `DO_NOT_TRACK=1`) and restart the app. In PowerShell: `setx STUDIO_TELEMETRY 0`. This has not been run.
- **Network / remote access:** leave it off. It is off by default: `NetworkAccess` in `crates/music-server/src/remote.rs` defaults to `enabled: false`, and the service binds to loopback only. Never switch on the network-access setting in the app.
- **MCP server:** it exposes many tools on `127.0.0.1:8791`, including clicks, typing and screenshots of its own window. Do not connect an agent you don't trust.
- **API keys:** don't paste keys you can't rotate.

## If installing from a release

- Download only from the GitHub Releases page and check the installer against `SHA256SUMS.txt`.
- Turn telemetry off at the start.
- Consider trying it first in Windows Sandbox or a VM.

## Dependency review (2026-11-25)

Read-only: lockfiles, manifests and GitHub source fetched as text. No `npm install`, no `cargo`, no package code run.

- **Cargo sources.** The main workspace lock has 488 packages (479 crates.io, 5 git). The desktop shell lock has 759 (749 crates.io, 5 git). No `[patch]` or `[replace]` overrides.
- **Git crates.** Both pinned to exact commits: `studio-hub-client` (rev `ed1da88`, read in full) and `dub-studio` (rev `ef62573`, file list only). The four `dub-studio` crates used here have no `build.rs`.
- **npm sources.** All 228 packages in `app/package-lock.json` resolve from `registry.npmjs.org` with integrity hashes. No git, file or URL dependencies. `desktop/package-lock.json` has 12, also from the registry.
- **npm install scripts.** Only `core-js` 2.6.12 (a harmless banner) and `fsevents` (macOS native). The project's own `package.json` files have no install hooks.
- **Build-time code.** `desktop/src-tauri/build.rs` only emits `rerun-if-changed` lines and runs the Tauri build. `scripts/changelog.mjs` runs only `git log`.
- **`npm audit --package-lock-only`.** 0 vulnerabilities in `app` (all dependencies and production-only) and in `desktop`. This checks known advisories only, not unknown problems.

### `studio-hub-client` (telemetry and news crate)

- Nothing is sent before the start screen's choice is acknowledged. `DO_NOT_TRACK=1` or `STUDIO_TELEMETRY=0` overrides everything.
- The crate's own default is on if a user acknowledges without choosing. This fork's first-run screen sends an explicit false instead.
- Reports are counts, not content. `scrub.rs` strips quoted text, paths, URLs, emails, IPs and IDs from failure messages.
- The machine ID is an HMAC of the system machine ID, so the raw ID never leaves the computer.
- Hosts: `studio-hub.timoncool.workers.dev` and the `hub.neuro-cartel.com` proxy only.

### Things to know

1. **The hourly feed fetch ignores the telemetry setting.** It requests `/v1/feed/<app>` with an ETag whether telemetry is on or off. It sends the app name and no report. `STUDIO_TELEMETRY=0` does not stop it. Stopping it needs a firewall rule for those two hosts.
2. **A local footprint is written with telemetry off.** On start the app registers itself in `%LOCALAPPDATA%\timoncool\studios.json`, local only, so it can reuse models from the author's other apps. If the system has no machine ID, a random `device-id` file is written there too.
3. **The same ID is shared across the author's apps** when telemetry is on, so the hub counts people rather than installs.

### Not covered

- Source code of the roughly 1,000 transitive packages.
- Rust advisories: no `cargo audit` was run.
- `dub-studio` source beyond its file list.
- Whether the release binaries match this source.

## Build (2026-11-25)

Built from this fork, unsigned, with no installer:

```
cd app && npm ci --ignore-scripts && npm run build
cd desktop/src-tauri && cargo tauri build --no-bundle
```

- Output: `desktop/src-tauri/target/release/YuE2-Studio.exe` (about 112 MB), release build in about 9 minutes.
- Use `cargo tauri build`, not plain `cargo build --release`: the Tauri CLI adds the `custom-protocol` feature that embeds the frontend. Without it the app tries to load the dev server.
- `build-release.ps1` is not usable here: it needs the author's updater signing key and CUDA.
- Engines and models are not part of this build. The app downloads them on first run, hash-checked.
- The built exe has the fork's telemetry default (off). See "First launch check" below.
- **`esm.sh` import map resolved.** It is still present in `app/dist/index.html`, but no bundled file has a bare `react` import or an import from a URL, so nothing loads from `esm.sh` at runtime. Risk 1 above is inert in this build.

## First launch check (2026-11-25)

Launched `YuE2-Studio.exe` once with `STUDIO_TELEMETRY=0` set for that process only (no system setting changed), then closed it.

- **Checkbox default confirmed.** The first-run screen showed "Send anonymous usage statistics" unticked.
- **Hub state.** `GET /v1/hub/state` reported `enabled: false`, `acknowledged: false`, `disabledByEnv: true`, no install ID. Nothing was counted or sent.
- **Loopback only.** The app listened on `127.0.0.1:8791` and nothing else, so network access is off.
- **Nothing clicked.** Only the page was scrolled: no download started and no choice was saved.
- **Data folder.** The app created `desktop/src-tauri/target/release/data` beside the exe. Git ignores it.
- **Not verified:** that clicking Continue with the box unticked saves `telemetry: false` to the hub state. The check ran with the env var set, so the checkbox default was tested but not the save path.
- **Still true:** the hourly news fetch runs regardless of the telemetry setting. To silence it, block `studio-hub.timoncool.workers.dev` and `hub.neuro-cartel.com` in a firewall.

## Open follow-ups

- Test the Continue path with the env var unset: untick, continue, then check that `/v1/hub/state` shows `acknowledged: true` and `enabled: false`.

- Run `cargo audit` against both `Cargo.lock` files.
- Commit the telemetry default change and these notes on a branch.
- Possible next topic: feeding YuE2 song output into the `lyric` bundle for a music video.
