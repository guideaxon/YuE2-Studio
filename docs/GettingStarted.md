# Getting Started: security notes for this fork

Notes from a read-only review of this checkout (2026-11-25). Nothing was built, installed or run. This is a source review, not a proof of safety.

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

## Open follow-ups

- Build the frontend in a throwaway directory and check whether the `esm.sh` import map survives into `dist/index.html`.
- Fetch `studio-hub-client` as text and review what telemetry sends.
- Commit the telemetry default change on a branch.
- Possible next topic: feeding YuE2 song output into the `lyric` bundle for a music video.
