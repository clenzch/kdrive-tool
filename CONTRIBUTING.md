# Contributing

Bug reports, test reports from other Ubuntu versions and pull requests are welcome.
Please open an [issue](https://github.com/clenzch/kdrive-tool/issues) first for larger changes.

## Reporting a problem
Include:
- the output of `kdrive-tool doctor` (it changes nothing; check it for paths you'd rather not share),
- your Ubuntu version and desktop (`lsb_release -d`, `echo $XDG_CURRENT_DESKTOP $XDG_SESSION_TYPE`),
- the relevant lines from `~/.local/state/kdrive-tool/log`.

**kDrive changed its behavior?** For example a new version no longer rewrites its desktop entries, the
process is no longer called `kDrive_client`, or the `.sha256` files are gone. Then the facts in
[docs/DESIGN.md](docs/DESIGN.md#facts-about-kdrive) need updating. Please say which kDrive version you saw it with.

## Development setup
```sh
sudo apt install shellcheck shfmt bats
make check   # shellcheck + shfmt + bats; must pass before every commit
make fmt     # format with shfmt
```
Tests run with a throwaway `$HOME`, a fake `/etc` and `/proc/sys` (`KDRIVE_SYSROOT`), and stubs for `curl`,
`sudo`, `pgrep` and others in `tests/stubs/` (see `tests/helpers.bash`). They never touch the real machine
or the network. Keep it that way: new system commands get a stub.

## Rules
- **One file at runtime:** the tool is `./kdrive-tool` (bash). No helper scripts, template files or extra
  runtime dependencies. Generated files are heredocs. JSON: `jq` if present, else `python3`.
- **Only its own files:** the tool writes and deletes only the paths in `is_allowed` (listed in
  [docs/DESIGN.md](docs/DESIGN.md#safety)). Every deletion goes through `safe_rm`. Never touch sync folders,
  `~/.config/kDrive`, `~/.config/com.infomaniak.drive.desktopclient` or credentials.
- **No signals to kDrive.** It has no graceful quit except its tray menu.
- **Don't open kDrive's SQLite files directly,** not even read-only: SQLite creates `-wal`/`-shm` files next to
  them. Copy first (see `backup_db`).
- **No automatic cleanup of old installs:** `status` and `doctor` may list leftovers, never remove them.
- **Lock:** anything long-lived started by a mutating command must close the lock fd (`9>&-`).
- **Style:** tabs, `shfmt` defaults, `set -euo pipefail`, subcommands are functions named `cmd_<name>`.
- **Commits:** one logical change per commit, with a test for any behavior change. Add a line to
  [CHANGELOG.md](CHANGELOG.md) for anything users notice.

## Releasing
Bump `VERSION` in `kdrive-tool`, add the CHANGELOG entry, tag `vX.Y.Z`, and attach `kdrive-tool` to the
GitHub release.
