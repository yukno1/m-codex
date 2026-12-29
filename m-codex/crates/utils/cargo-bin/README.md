# codex-utils-cargo-bin

Helpers for locating Cargo-built binaries and test resources.

- `cargo_bin`: reads `CARGO_BIN_EXE_*` environment variables set by Cargo,
  falling back to `assert_cmd::Command::cargo_bin`, and returns an absolute path
  to the built binary.
- `find_resource!`: resolves a test fixture relative to the calling crate's
  `CARGO_MANIFEST_DIR`. Intended for test code only; Codex CLI is a standalone
  binary with no packaged resources.
- `repo_root`: locates `repo_root.marker` in this crate and walks up to the
  workspace root.
