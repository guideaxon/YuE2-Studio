> **Sync rule:** only pull `upstream/main` (the `timoncool/YuE2-Studio` default branch). Do not merge, cherry-pick or fetch other upstream branches, pull requests or other users' forks. Use `git fetch upstream main` and merge `upstream/main` only.

# Fork changes vs upstream

This fork (`guideaxon/YuE2-Studio`) tracks `timoncool/YuE2-Studio` (remote `upstream`). This file lists every change we made that upstream does not have, with the date, so a sync can keep them. **Add a row here with the date whenever the fork changes something upstream does not have.**

- **Base:** last synced with upstream `upstream/main` at `228f54c5` (merged 2026-12-19, merge commit `eca7a941`). The previous base was `bb6b65df` (2026-11-26). Sync rule: only `upstream/main`; see the note at the top. Sync history is in [docs/fork-history.md](docs/fork-history.md).
- **See our changes at any time:** `git log --oneline upstream/main..HEAD` and `git diff upstream/main..HEAD --stat`. Rows below that are not committed yet say so.
- **Context and security notes:** [docs/GettingStarted.md](docs/GettingStarted.md).

## Changes

| Date | Change | Files | Why | When syncing upstream |
|---|---|---|---|---|
| 2026-11-25 | Telemetry checkbox on the first-run screen defaults to **off** (`useState(false)` instead of `true`). Commit `1ce20ac1`. | `app/components/SetupGate.tsx` (line ~967) | A user who clicks Continue without touching the box is opted out. The telemetry crate's own default is on once the choice is acknowledged. | Likely conflict if upstream edits that component. After merging, check `const [telemetryOn, setTelemetryOn] = useState(false);` is still there. |
| 2026-11-25 | New fork-only document: review notes, build recipe, security findings. Commits `1ce20ac1`, `49708323`, later edits uncommitted. | `docs/GettingStarted.md` | Records the security review and how the exe was built. | No upstream equivalent; keep ours. If upstream ever adds a file at that path, merge by hand. |
| 2026-11-26 | `YUE_VCVARS64` override: an optional environment variable that names the `vcvars64.bat` to build the engine with. Does nothing unless set. **Not committed yet.** | `scripts/build-yue-runtime.ps1` (`Get-VcVars64`) | CUDA 13.2's `nvcc` crashes (`cudafe++` ACCESS_VIOLATION) on the newest MSVC, 14.52 from VS 2026 Build Tools. VS 2022 Build Tools (MSVC 14.44) work. | Small block at the top of `Get-VcVars64`. If upstream rewrites that function, re-add the block. Drop it if upstream gains a way to pick the toolset. |
| 2026-11-26 | The engine build applies this fork's patches: `checkout --force` of the pinned commit, then `git apply` of every `engines/patches/yue2-cpp/*.patch` in name order, stopping the build if one fails; patch names are recorded in `runtime.json`. **Not committed yet.** | `scripts/build-yue-runtime.ps1` (`Sync-PinnedSource`, `$script:enginePatches`, the `$stamp` object) | Lets us carry a fix to the engine without forking `yue2.cpp`. | Re-check these three spots after merging changes to the script. `build-release.ps1` reads the stamp's `commit`, `backend`, `cuda_architecture` and `cuda_builds`; the extra `patches` field does not affect it. |
| 2026-11-26 | Engine patch 0001: `yue-server` refuses web-page and foreign-host requests. A pre-routing check returns 403 for any request whose `Host` is not this computer (DNS rebinding) when the server listens on loopback, and for any `Origin` that is not this computer (or, on a deliberately network-bound server, the server's own address). No `Origin` (the studio, agents, curl) is allowed. **Not committed yet.** | `engines/patches/yue2-cpp/0001-engine-refuse-web-page-and-foreign-host-requests.patch` (applies to `tools/yue-server.cpp` in `timoncool/yue2.cpp`) | The engine on `127.0.0.1:18087` had no Origin or Host checks, so a web page could send it jobs or `/evict`. The studio's own MCP server already has this check (`local_origin` in `crates/music-server/src/mcp.rs`). | **If upstream moves the pin** in `engines/yue2-cpp-source.json`, the build stops with "The fork patch ... does not apply". Then: check out the new commit in the engine clone, re-make the edit (`set_pre_routing_handler` plus the helpers before `main`), regenerate the patch with `git diff -- tools/yue-server.cpp`, replace the file, rebuild, rerun the behaviour checks below. First check whether upstream fixed it natively (`grep set_pre_routing_handler tools/yue-server.cpp`); if so, delete the patch. |
| 2026-11-26 | This file. **Not committed yet.** | `fork-upstream.md` | Keeps the change list in one place. | Ours only. |

### Behaviour checks for engine patch 0001

Run against the running engine (harmless `GET /health`); the expected result is the second column.

| Request | Expected |
|---|---|
| no `Origin`, `Host: 127.0.0.1:18087` (the studio, agents, curl) | 200 |
| `Host: localhost` (the studio's own probe) | 200 |
| `Origin: http://evil.example` | 403 |
| `POST /evict` with `Origin: https://evil.example` | 403 (and nothing evicted) |
| `Origin: null` | 403 |
| `Host: evil.example:18087` | 403 |
| `Host` and `Origin` both `evil.example:18087` (same-origin rebinding) | 403 |
| `Host: 127.0.0.1.evil.example` (lookalike) | 403 |
| `Origin: http://localhost:3000` (another page on this computer) | 200 (allowed on purpose: that is local software) |

All nine gave the expected result on 2026-11-26.

## Left as upstream has them (not patched)

Known gaps we looked at and did not change, so a sync does not need to preserve anything for them:

- Tauri `csp` is `null` with `withGlobalTauri: true`, and the `opener` permission allows any http/https URL (`desktop/src-tauri/tauri.conf.json`, `capabilities/default.json`).
- The hourly news fetch to `studio-hub.timoncool.workers.dev` and `hub.neuro-cartel.com` runs whatever the telemetry setting is (`studio-hub-client`).
- `yue-server` run by hand defaults to `--host 0.0.0.0` (the studio always passes loopback).
- `app/index.html` has an `esm.sh` import map for React that the production bundle does not use.

## Local state that is not in git

Nothing here needs preserving through a sync, but a rebuild needs it:

- `D:\Temp\yue2b` holds the engine source clone, its build cache and the build output. **Keep it:** the patch is applied there and rebuilds are incremental (minutes instead of a full CUDA compile).
- `desktop/src-tauri/target/release/` holds the built shell, `resources/yue2-cpp/` (the built engine) and `data/` (the 5.1 GB model set). All are git-ignored.
- `STUDIO_TELEMETRY=0`: a User-level variable exists on this account (found 2026-11-26, not set by us), and the Desktop shortcut below sets it for each launch.
- `C:\Users\rahul\Desktop\YuE2 Studio.lnk` (2026-11-26) starts the built app with `STUDIO_TELEMETRY=0`. See "Running the app without VS Code" in `docs/GettingStarted.md`. It points into `desktop/src-tauri/target/release`, so it survives a sync and a rebuild, not a `cargo clean`.
