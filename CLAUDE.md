# kdrive-tool: notes for AI coding assistants

Follow [CONTRIBUTING.md](CONTRIBUTING.md): its rules (single runtime file, `safe_rm` allowlist, no signals to
kDrive, no direct SQLite access, no automatic cleanup, `9>&-` for long-lived children, style) are binding.
Design and verified kDrive facts: [docs/DESIGN.md](docs/DESIGN.md). Manual migration: [docs/migration.md](docs/migration.md).

In addition:
- **Never run the tool's mutating commands on the real machine** while developing (`install`, `update`,
  `rollback`, `system`, `uninstall`) unless the user asks. `status` and `doctor` are read-only and safe.
- Tests must never touch the real machine or the network: use the sandbox in `tests/helpers.bash` and the
  stubs in `tests/stubs/`.
- Run `make check` before every commit.
