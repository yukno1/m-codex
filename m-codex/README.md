# Codex CLI

[**Codex CLI Documentation**](https://developers.openai.com/codex/cli)

## Building the CLI

Build only the CLI package so workspace crates that need extra native dependencies (such as `codex-voice-host`, which requires GStreamer and `pkg-config` on Windows) are not compiled:

```powershell
cargo build -p codex-cli
```

The binary is written to `target/debug/codex.exe` (use `--release` for a release build). To run it directly:

```powershell
cargo run -p codex-cli -- <args>
```
