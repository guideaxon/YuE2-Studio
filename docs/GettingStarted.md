# Getting Started: security notes for this fork

Notes from a review of this checkout (2026-11-25). The review itself was read-only: source, config and lockfiles read as text, nothing run. Afterwards the app and the engine were built from source and launched (see "What we had to do to build the exe", "Build", "First launch check" and "Engine build from source"). This is a source review, not a proof of safety.

## Verdict

No sign of malicious code, and the design is careful about security. Not proven safe: the model weights, the release installer binary and most transitive dependencies were not reviewed. The engine source (`yue2.cpp` and its `ggml` fork) was reviewed before it was built; see "Security review of the engine source".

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
4. **Not covered (as of the first review):** C++/CUDA engines, model weights, the 525 MB installer, the full `mcp.rs`, and lockfile dependency audits. Since then: the engine source was reviewed and the npm lockfiles audited (see below); the weights, installer, full `mcp.rs` and `cargo audit` remain open.

## Changes made in this fork

- **Telemetry off by default.** `app/components/SetupGate.tsx:967`: the first-run "Send anonymous usage statistics" checkbox state changed from `useState(true)` to `useState(false)`. This takes effect only in a build of this fork, not in a prebuilt release installer. Committed as `1ce20ac1`.
- **Engine refuses web-page and foreign-host requests.** A patch to `yue-server` (see "Engine Origin/Host fix" below). Not committed yet.
- **Build script:** `YUE_VCVARS64` override and engine-patch application in `scripts/build-yue-runtime.ps1`. Not committed yet.
- Every fork change, with its date and what to do about it on an upstream sync, is listed in [fork-upstream.md](../fork-upstream.md).

## Settings to keep

- **Telemetry:** leave it off. For a stronger guarantee, set `STUDIO_TELEMETRY=0` (or `DO_NOT_TRACK=1`) and restart the app. In PowerShell: `setx STUDIO_TELEMETRY 0`. A User-level `STUDIO_TELEMETRY=0` already exists on this account (found 2026-11-26, not set by this session), and the Desktop shortcut sets it for each launch too.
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

## What we had to do to build the exe (summary, in order)

Three separate things make the working app: the **frontend**, the **desktop shell** (`YuE2-Studio.exe`, Rust) and the **engine** (`yue-server.exe`, C++/CUDA). The shell build does not include the engine. Details of each step are in the sections below.

**Already on this machine** (nothing was installed for any of this): Node 26 and npm 11; the Rust stable MSVC toolchain and `cargo-tauri`, both in `%USERPROFILE%\.cargo\bin` (not on the bash PATH, so use PowerShell or add it); VS 2026 Build Tools (MSVC 14.52) for the shell; VS 2022 Build Tools (MSVC 14.44) for the engine; CUDA Toolkit 13.2; CMake (`C:\Program Files\CMake\bin`), Ninja (`D:\msys64\mingw64\bin`) and git.

1. **Frontend.** `cd app`, `npm ci --ignore-scripts`, `npm run build`. Install scripts are skipped on purpose; nothing here needs them.
2. **Desktop shell.** `cd desktop/src-tauri`, `cargo tauri build --no-bundle`. About 9 minutes. It runs step 1 again as its `beforeBuildCommand`. Output: `target/release/YuE2-Studio.exe`, unsigned, no installer.
3. **Engine.** `scripts/build-yue-runtime.ps1` with `YUE_VCVARS64` set (command under "Engine build from source"). It clones `timoncool/yue2.cpp` at the pinned commit, applies the fork patches in `engines/patches/yue2-cpp/`, builds with CMake and Ninja, and copies the result to `target/release/resources/yue2-cpp`. The first build took about 7 minutes; a rebuild after a patch change takes a few.
4. **Models.** In the app's first-run screen, the user presses "Download selected profile". Quality (Q8_0), 5.1 GB, from Hugging Face, hash-checked.
5. **Start the engine.** The app did not notice the newly built engine on its own. `engine_restart` (MCP) started it. See "Things to know about the running app".
6. **Check.** `models_status` shows `engine_ready: true`; `GET http://127.0.0.1:18087/health` answers 200.

**What went wrong, and the fix:**

- **`cargo build --release` is not enough.** It leaves out Tauri's `custom-protocol` feature, so the app would try to load the dev server. Use `cargo tauri build`.
- **The engine is not in the shell build and is not downloaded.** The UI reports "the local engine runtime was not found: yue-server.exe was not found below ...\resources\yue2-cpp" until step 3 is done.
- **`nvcc` crashes on MSVC 14.52.** CUDA 13.2's `cudafe++` dies with ACCESS_VIOLATION on the newest MSVC, even for a one-line kernel. `-allow-unsupported-compiler` does not help. The VS 2022 Build Tools already on D: (MSVC 14.44) work, and the `YUE_VCVARS64` override points the script at them.
- **One-off `EPERM` on `app/dist/assets`.** A shell had its working directory inside that folder. A retry worked once the shell had moved.
- **The engine's exe is locked while it runs.** Before rebuilding the engine, `engine_pause` (MCP), build, then `engine_resume`.
- **Do not delete `D:\Temp\yue2b`.** It holds the engine source clone, its build cache and the build output. The fork patches are applied there, and rebuilds are incremental because of it. Deleting it means a fresh clone and a full CUDA compile. (Kept at the user's request.)
- **The engine build is for this GPU only.** `-CudaArchitecture native` compiles for the RTX 5070 Ti; the binary will not run on other cards.

## Running the app without VS Code (2026-11-26)

A Desktop shortcut, `C:\Users\rahul\Desktop\YuE2 Studio.lnk`, starts the built app. It is local to this machine and not in git.

- **Target:** `cmd.exe /c set "STUDIO_TELEMETRY=0" && start "" /D "<release folder>" "<release folder>\YuE2-Studio.exe"`, minimized, with the exe's icon and the release folder as the working directory (the app keeps its `data` folder beside the exe).
- **Why through `cmd`:** a shortcut cannot set environment variables by itself. Every launch from the shortcut has the telemetry opt-out regardless of what the system has set. Checked: a child started with the same `set`-then-`start` pattern saw `STUDIO_TELEMETRY=0`; a control without the `set` did not.
- **The app starts the engine itself.** `resources\yue2-cpp\yue-server.exe` is started by the app; nothing else needs launching. The app is single-instance: starting it again while it runs brings the running window forward.
- **If it stops working:** the shortcut points into `desktop\src-tauri\target\release`. A rebuild replaces the exe in place, which is fine. `cargo clean` or deleting `target` removes the exe, the built engine and the 5.1 GB `data` folder, so don't.
- **A User-level `STUDIO_TELEMETRY=0` was found on this account** on 2026-11-26. It was not set by this session; the shortcut's own `set` makes the opt-out independent of it.

## Build (2026-11-25)

Built from this fork, unsigned, with no installer:

```
cd app && npm ci --ignore-scripts && npm run build
cd desktop/src-tauri && cargo tauri build --no-bundle
```

- Output: `desktop/src-tauri/target/release/YuE2-Studio.exe` (about 112 MB), release build in about 9 minutes.
- Use `cargo tauri build`, not plain `cargo build --release`: the Tauri CLI adds the `custom-protocol` feature that embeds the frontend. Without it the app tries to load the dev server.
- `build-release.ps1` is not usable here: it needs the author's updater signing key and CUDA.
- Models are not part of this build. The app downloads them on first run, hash-checked.
- **The engine is not part of this build either, and it is not downloaded.** `yue-server.exe` (C++/CUDA, from `timoncool/yue2.cpp` at the commit pinned in `engines/yue2-cpp-source.json`) is built separately by `scripts/build-yue-runtime.ps1` and is staged into `resources/yue2-cpp` beside the exe. Without it the UI says "the local engine runtime was not found: yue-server.exe was not found below ...\resources\yue2-cpp".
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

## Engine build from source (2026-11-26)

The engine (`yue-server.exe`) is not downloaded and not part of the shell build. It is built separately from the commit pinned in `engines/yue2-cpp-source.json`, on this machine, from source only. No prebuilt binary from outside was run.

**Command** (PowerShell, from the repo root):

```
$env:PATH = "C:\Program Files\CMake\bin;D:\msys64\mingw64\bin;$env:PATH"
$env:YUE_ENGINE_BUILD_ROOT = 'D:\Temp\yue2b'   # short path: the ggml tree is deep
$env:YUE_VCVARS64 = 'D:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\VC\Auxiliary\Build\vcvars64.bat'
.\scripts\build-yue-runtime.ps1 -OutputDirectory desktop\src-tauri\target\release\resources\yue2-cpp -RuntimeBackend cuda -CudaArchitecture native
```

**Result.** `yue-server.exe` (3 MB) plus `ggml-cuda.dll` and the runtime DLLs, in `desktop/src-tauri/target/release/resources/yue2-cpp`. Pinned commit `892b9b0`, backend `cuda`, architecture `native` (built for this RTX 5070 Ti only; it will not run on other GPUs). Restarted with the MCP `engine_restart` tool: `engine_ready: true`, listening on `127.0.0.1:18087` only, CUDA self-test passed.

**Why the first attempt failed.** CUDA 13.2's `nvcc` front end (`cudafe++`) crashes with ACCESS_VIOLATION on MSVC 14.52 (the newest, from VS 2026 Build Tools), even for a one-line kernel. `-allow-unsupported-compiler` does not help. The VS 2022 Build Tools already on D: have MSVC 14.44, which works, so nothing needed installing.

**Repo changes** (both in `scripts/build-yue-runtime.ps1`, not committed yet):

- `Get-VcVars64` honours an optional `YUE_VCVARS64` environment variable naming the `vcvars64.bat` to use. Does nothing unless set.
- `Sync-PinnedSource` now does `checkout --force` of the pinned commit and then applies every `engines/patches/yue2-cpp/*.patch` (`git apply --ignore-whitespace`). If a patch does not apply the build stops. The patch names are recorded in `runtime.json` (`patches`).

The command above is unchanged; the patch step runs by itself. The engine that is running now was built with patch 0001.

### Security review of the engine source

Reviewed as read-only archives, nothing built or run until the review was done: `timoncool/yue2.cpp` at `892b9b0311512a1c45e42d6403881d17a991b87c` and its `ggml` submodule (`timoncool/ggml`) at `c0969b76cfd4d7db304182abda21bce31a976d5a`. The checkout that was compiled was verified identical to the reviewed code (git `autocrlf` only changes line endings).

- **First-party code (303 files):** no process execution, no dynamic library loading, no outbound network calls. File writes are limited to audio and data outputs. The only URL is a doc comment.
- **`ggml` fork:** 6 commits ahead of upstream, 10 compute-kernel files (CPU, CUDA, Metal). Changes are numeric: OS-register checks before CPU feature use, a fused snake-activation op, a CUDA flash-attention mask fix, an F32 cuBLAS math-mode fix. No I/O, network or process code.
- **`ggml` tree:** network code only in the RPC backend (`GGML_RPC` defaults OFF, not enabled by the build). `execlp` of `gdb`/`lldb` is a POSIX crash-backtrace helper. The one `file(DOWNLOAD)` fetches LLVM OpenMP behind `GGML_OPENMP_FETCH` with a pinned SHA-256; this build does not use it. The Vulkan shader generator is not built.
- **Build scripts:** `tools/version.cmake` runs `git`; `tools/xxd.cmake` turns a file into a C array. Nothing else executes at build time.
- **Vendored libraries** (`cpp-httplib` 0.44.0, `yyjson`, `minimp3`): no suspicious additions found. Not matched byte-for-byte to an upstream release because the versions differ.
- **Embedded web UI** (`tools/public/index.html.gz`, 165 KB): a Svelte app with no `eval`, no dynamic code loading. The studio does not use it.

**Findings**

1. **Low, fixed in this fork (2026-11-26):** the engine's HTTP server on `127.0.0.1:18087` had no CORS, Origin or Host checks. The studio forces loopback (`validate_loopback_host`), so only software on this computer could reach it, but a local web page could still send it requests (jobs, `/evict`), which can burn GPU time but not expose files: inputs are request bodies, not paths. See "Engine Origin/Host fix" below. Standalone, `yue-server` still defaults to `--host 0.0.0.0`; never run it by hand without `--host 127.0.0.1`.
2. **Not audited:** memory safety of the C++ parsers (GGUF, safetensors, audio). A malicious model or audio file is the realistic attack path. Load models only from the pinned Hugging Face sources.

### Engine Origin/Host fix (2026-11-26)

`engines/patches/yue2-cpp/0001-engine-refuse-web-page-and-foreign-host-requests.patch` adds a pre-routing check to `tools/yue-server.cpp`, so it covers every route:

- When the server listens on loopback (the studio always does): a request whose `Host` is not `127.0.0.1`, `localhost` or `[::1]` gets 403. This stops DNS rebinding, where a web page's own name is pointed at 127.0.0.1.
- An `Origin` header, when present, must be this computer. `Origin: null` is refused. A browser always sends `Origin` on a cross-site POST, so a web page can no longer send jobs or `/evict`.
- No `Origin` header is allowed: the studio, local agents and curl send none. Missing `Host` is allowed (HTTP/1.0 clients).
- On a server the user bound to the network on purpose (standalone `--host 0.0.0.0`), `Host` is not restricted, and an `Origin` must be this computer or the server's own address.

The studio's own probe sends `Host: localhost` with no `Origin`, so it is unaffected, and after the rebuild `models_status` still reports `engine_ready: true`. All nine checks in `fork-upstream.md` gave the expected status codes: plain client and `Host: localhost` returned 200; `Origin: http://evil.example`, `POST /evict` from an evil origin, `Origin: null`, `Host: evil.example`, the same-origin rebinding case and the lookalike `Host: 127.0.0.1.evil.example` returned 403; `Origin: http://localhost:3000` returned 200, on purpose, since another page on this computer is local software.

Limits: this is a check on headers, not authentication. Any program on this computer can still use the engine, as before. Non-browser clients can send any headers, but they are already local software.

If the pin in `engines/yue2-cpp-source.json` moves, the patch may stop applying; see `fork-upstream.md`.

### Things to know about the running app

1. **Keep loaded is off.** `engine` status reports `keep_loaded: False` with the reason `does_not_fit`: the model set needs about 12.7 GB on the card and about 11.6 GB is free (RTX 5070 Ti Laptop, 11.9 GB total). The models are loaded again for each song, so the first step of every song is slower. The KV cache is F16 at the full 24,576-token context.
2. **Restart behaviour.** After the engine was built, the running app kept showing the old "engine not found" error until `engine_restart` (MCP) was called. The cause was not determined: it may be a cached error, or a retry timer that had not fired yet. If the app is closed and reopened, check that it finds the engine on its own.

## Open follow-ups

- Test the Continue path with the env var unset: untick, continue, then check that `/v1/hub/state` shows `acknowledged: true` and `enabled: false`.
- Run `cargo audit` against both `Cargo.lock` files.
- Close and reopen the app and check that it finds the engine on its own (see "Things to know about the running app").
- Commit the uncommitted changes: `docs/GettingStarted.md`, `fork-upstream.md`, `scripts/build-yue-runtime.ps1`, `engines/patches/`. The telemetry default is already committed (`1ce20ac1`).
- Before the first upstream sync: `git fetch upstream` and read `fork-upstream.md`. If `engines/yue2-cpp-source.json` changed, expect the engine patch to need a rebase.
- Possible next topic: feeding YuE2 song output into the `lyric` bundle for a music video.
