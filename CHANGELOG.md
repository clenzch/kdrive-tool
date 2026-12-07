# Changelog

## [0.2.1] - 2026-12-07
- `rollback` warns and asks before going back to an older kDrive. Infomaniak does not support running an older
  version after a newer one has run (its database may have been upgraded). Without a terminal and without
  `--yes` it changes nothing.
- README: when rollback is safe, and a trademark notice (unofficial tool, no support from Infomaniak).

## [0.2.0] - 2026-12-07
- `update` asks before a major kDrive upgrade (kDrive 4 is out for Windows and macOS). The new version may
  migrate kDrive's config, so a rollback may not work cleanly. `--yes` proceeds; without a terminal the
  installed version is kept.
- Downloads fail when the transfer stalls (below 1 KB/s for 60 s) instead of hanging.
- `status` lists any launcher script in `~/.local/bin` that starts a `kDrive*.AppImage`, instead of one
  hard-coded name.
- Docs: CONTRIBUTING.md, uninstall section, "tested on", a checklist for when kDrive 4 reaches Linux.
- CI: read-only token.

## [0.1.0] - 2026-10-12
First version.

- `install`: download the latest kDrive (SHA-256 checked against Infomaniak's published checksum, AppImage
  header and CPU architecture checked), or copy a local AppImage with `--from`. Installs to the fixed path
  `~/.local/opt/kdrive/kDrive.AppImage`, installs the tool to `~/.local/bin` and adds an **Update kDrive**
  app entry.
- `update` / `rollback`: swap in place, keeping one previous version. Config backup before every swap (last 3).
  Restart by asking you to quit kDrive from the tray (no signals). An up-to-date `update` offers to start kDrive
  if it isn't running.
- `status` / `doctor`: read-only checks with colored `ok`/`info`/`warn`/`FAIL` marks, including where kDrive
  runs from, where its entries point, prerequisites, and leftovers from manual installs.
- `system`: sudo setup that asks before each step: libfuse2 and gnome-keyring, AppArmor userns profile,
  inotify limit.
- `uninstall`: removes only the tool's own files and system additions. Keeps config backups.
- Safety: every deletion goes through one allowlist (`safe_rm`). Sync folders, kDrive config and the keyring
  are never written. Covered by bats tests in a sandboxed `$HOME`.
