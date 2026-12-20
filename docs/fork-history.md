# Fork sync history

Sync rule: only pull `upstream/main` (`timoncool/YuE2-Studio`). Every pull gets a security review first. Changes this fork carries are listed in [../fork-upstream.md](../fork-upstream.md).

## 2026-12-19 - upstream/main 228f54c5 (713 commits since bb6b65df)

- Merged cleanly, no conflicts. Fork changes verified present afterwards (telemetry default off, `YUE_VCVARS64`, engine patch step, patch 0001).
- Security review (Rust server, Tauri and frontend, scripts/CI/dependencies): no high or critical findings; targeted, not line by line.
- Notes: the TUF update channel was replaced by one minisign-signed catalogue (same key as the app updater). The `dub-studio` git dependency moved to `f0f3dda` (not reviewed). New third-party host `ffmpeg.martin-riedl.de` (macOS ffmpeg, hash pinned). `csp` is still `null` (pre-existing).
- Engine pin moved to `yue2.cpp` `90bbf9a4`; patch 0001 checked with `git apply --check` and applies cleanly. Upstream has not fixed the Origin/Host check natively, so the patch stays.
- `cargo audit` (root and `desktop/src-tauri`): no vulnerabilities; only unmaintained-crate warnings (chrono, paste, zbus_names, zvariant, zvariant_derive). `windows-sys 0.101.0` resolves from crates.io.
