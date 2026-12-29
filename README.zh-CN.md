# Codex CLI（中文指南）

**Codex CLI** 是 OpenAI 推出的、运行在本地计算机上的编码智能体（coding agent）。
它可以直接在终端中阅读代码、修改文件、运行命令、执行测试，并借助沙箱与审批机制
安全地完成软件工程任务。

<p align="center">
  <img src="https://github.com/openai/codex/blob/main/.github/codex-cli-splash.png" alt="Codex CLI splash" width="80%" />
</p>

根据使用场景，Codex 提供多种形态：

- **IDE 插件**：在 VS Code、Cursor、Windsurf 等编辑器中使用，参见
  [在 IDE 中安装 Codex](https://developers.openai.com/codex/ide)。
- **桌面应用**：运行 `codex app`，或访问
  [Codex App 页面](https://chatgpt.com/codex?app-landing-page=true)。
- **云端智能体（Codex Web）**：访问 [chatgpt.com/codex](https://chatgpt.com/codex)。
- **命令行与 SDK**：本仓库的主要内容，即本地运行的 `codex` CLI 以及 Python /
  TypeScript SDK。

> 本文档为中文详细指南；英文原版见 [README.md](./README.md) 与
> [官方 README](https://github.com/openai/codex/blob/main/README.md)。

## 目录

- [核心特性](#核心特性)
- [快速开始](#快速开始)
- [基本用法](#基本用法)
- [配置与扩展](#配置与扩展)
- [SDK 集成](#sdk-集成)
- [仓库结构与架构](#仓库结构与架构)
- [从源码构建与开发](#从源码构建与开发)
- [安全与沙箱](#安全与沙箱)
- [贡献与社区](#贡献与社区)
- [文档索引与许可证](#文档索引与许可证)

## 核心特性

- **本地编码智能体**：理解仓库上下文，使用 `apply_patch` 等工具编辑文件，
  在受控环境中执行 shell 命令并迭代验证结果。
- **多种交互方式**：交互式 TUI、非交互式 `codex exec`、代码审查 `codex review`，
  以及可供编辑器与自动化集成的 `codex app-server`（JSON-RPC over stdio）。
- **沙箱与审批策略**：通过 `execpolicy` 规则、沙箱隔离和审批模式控制命令执行权限，
  相关说明见 [Sandbox & approvals](./docs/sandbox.md)。
- **可扩展能力**：支持 `AGENTS.md` 项目指引、MCP 服务器、插件（plugins）、
  生命周期 hooks、技能（skills）以及斜杠命令（slash commands）。
- **会话与历史管理**：保存、恢复（`resume`）、分叉（`fork`）、向已有会话追加消息
  （`queue`）、归档与删除会话。
- **多语言 SDK**：提供 Python SDK（`openai-codex`）和 TypeScript SDK
  （`@openai/codex-sdk`），便于嵌入应用程序和自动化流程。

## 快速开始

### 安装 Codex CLI

macOS / Linux：

```shell
curl -fsSL https://chatgpt.com/codex/install.sh | sh
```

Windows（PowerShell）：

```shell
powershell -ExecutionPolicy ByPass -c "irm https://chatgpt.com/codex/install.ps1 | iex"
```

独立安装脚本默认从 `https://releases.openai.com/codex` 下载；当元数据或安装包不可用时
会回退到 GitHub Releases。若要强制使用 GitHub Releases，可将环境变量
`CODEX_INSTALLER_USE_RELEASES_OPENAI_COM` 设为 `false`（`0`、`no` 也可接受）：

```shell
curl -fsSL https://chatgpt.com/codex/install.sh | CODEX_INSTALLER_USE_RELEASES_OPENAI_COM=false sh
```

```powershell
$env:CODEX_INSTALLER_USE_RELEASES_OPENAI_COM='false'; irm https://chatgpt.com/codex/install.ps1 | iex
```

也可以通过包管理器安装：

```shell
# npm（全局安装）
npm install -g @openai/codex
```

```shell
# Homebrew（macOS）
brew install --cask codex
```

安装完成后直接运行 `codex` 即可进入交互式界面。

<details>
<summary>从 GitHub Releases 手动下载二进制文件</summary>

你可以前往 [最新 GitHub Release](https://github.com/openai/codex/releases/latest)
下载对应平台的压缩包。常用文件如下：

| 平台 | 架构 | 文件名 |
| --- | --- | --- |
| macOS | Apple Silicon / arm64 | `codex-aarch64-apple-darwin.tar.gz` |
| macOS | x86_64 | `codex-x86_64-apple-darwin.tar.gz` |
| Linux | x86_64 | `codex-x86_64-unknown-linux-musl.tar.gz` |
| Linux | arm64 | `codex-aarch64-unknown-linux-musl.tar.gz` |

每个压缩包内只有一个带有平台后缀的可执行文件（如
`codex-x86_64-unknown-linux-musl`），解压后通常将其重命名为 `codex` 使用。
Release 中还包含名为 `codex` 的 [DotSlash](https://dotslash-cli.com/) 文件，
便于在版本控制中锁定同一版本的可执行文件，保证团队成员环境一致。

</details>

### 登录与鉴权

运行 `codex`，选择 **Sign in with ChatGPT**。推荐使用 ChatGPT 账号登录，
以使用 Plus、Pro、Business、Edu 或 Enterprise 套餐中包含的 Codex 额度，
详见 [ChatGPT 套餐说明](https://help.openai.com/en/articles/11369540-codex-in-chatgpt)。

也可以使用 API Key，但需要额外配置，参见
[使用 API Key 登录](https://developers.openai.com/codex/auth#sign-in-with-an-api-key)
与 [Authentication](./docs/authentication.md)。登录状态可通过 `codex login`、
`codex logout` 管理。

## 基本用法

```shell
# 进入交互式 TUI（可附带初始提示词）
codex
codex "解释一下这个代码库的结构"

# 非交互式执行（别名 `codex e`），适合脚本与 CI
codex exec "修复 failing test 并运行 cargo test"

# 非交互式代码审查
codex review

# 会话管理
codex resume            # 选择历史会话继续
codex resume --last     # 继续最近一次会话
codex fork --last       # 分叉最近一次会话
codex queue "补充任务"   # 向已有会话追加消息
codex archive <id>      # 归档会话
codex delete <id>       # 删除会话
codex unarchive <id>    # 取消归档

# 登录、扩展与环境诊断
codex login
codex logout
codex mcp               # 管理外部 MCP 服务器
codex plugin            # 管理插件
codex doctor            # 诊断安装、配置、鉴权与运行环境
codex completion bash   # 生成 Shell 补全脚本
codex update            # 更新到最新版本

# 实验性命令
codex app               # 启动桌面应用（macOS / Windows）
codex app-server        # 启动供 IDE 与 SDK 使用的应用服务器
codex features          # 查看特性开关
codex sandbox           # 在 Codex 提供的沙箱中运行命令
```

交互式模式支持斜杠命令（见 [Slash commands](./docs/slash_commands.md)）；
非交互模式的详细说明见 [Non-interactive mode](./docs/exec.md)。
使用 `codex --help` 或 `codex <command> --help` 查看完整的参数列表。

## 配置与扩展

- **配置文件**：使用 `config.toml`，完整字段参考
  [Basic config](https://developers.openai.com/codex/config-basic)、
  [Advanced config](https://developers.openai.com/codex/config-advanced) 和
  [Config reference](https://developers.openai.com/codex/config-reference)；
  示例见 [Sample configuration](./docs/example-config.md)。
- **命令行覆盖**：可通过 `-c key=value` 临时覆盖配置项，例如
  `codex -c log_dir=./.codex-log`。
- **项目指引**：在仓库中放置 `AGENTS.md` 向 Codex 描述构建、测试与项目约定，
  见 [AGENTS.md 文档](./docs/agents_md.md)。
- **执行策略**：通过 `execpolicy` 规则约束命令执行，见
  [Execution policy](./docs/execpolicy.md)。
- **hooks、skills、MCP**：支持生命周期 hooks、技能与外部 MCP 工具；管理员可在
  `requirements.toml` 中设置 `allow_managed_hooks_only = true`，仅允许托管 hooks
  （该设置只在 `requirements.toml` 中生效），详见 [Configuration](./docs/config.md)。
- **日志**：TUI 默认在 `$CODEX_HOME/log/tui/` 下写入明文诊断日志；设置 `log_dir`
  后会写入 `<log_dir>/tui/` 并额外生成遵循 `RUST_LOG` 的 `codex-tui.log`。
  非交互式 `codex exec` 默认 `RUST_LOG=error`，日志直接内联输出。详见
  [Installing & building](./docs/install.md#tracing--verbose-logging)。

## SDK 集成

### Python SDK

需要 Python 3.10+；安装时会一并安装匹配版本的 Codex 运行时，无需单独安装 CLI：

```shell
python -m pip install openai-codex
```

```python
from openai_codex import ApprovalMode, Codex, Sandbox

with Codex() as codex:
    thread = codex.thread_start(
        sandbox=Sandbox.read_only,
        approval_mode=ApprovalMode.deny_all,
    )
    result = thread.run("Explain this repository in three bullets.")
    print(result.final_response)
```

详见 [Python SDK README](./sdk/python/README.md) 与
[Python SDK 文档目录](./sdk/python/docs)。

### TypeScript SDK

需要 Node.js 18+；SDK 启动 `@openai/codex` 提供的 `codex app-server`，
通过 stdio 交换 JSON-RPC 消息：

```shell
npm install @openai/codex-sdk
```

```typescript
import { Codex } from "@openai/codex-sdk";

const codex = new Codex();
const thread = codex.startThread();
const turn = await thread.run("Diagnose the test failure and propose a fix");

console.log(turn.finalResponse);
console.log(turn.items);

// 在同一 Thread 上继续对话
const nextTurn = await thread.run("Implement the fix");
```

详见 [TypeScript SDK README](./sdk/typescript/README.md)。

## 仓库结构与架构

这是一个 monorepo，核心实现为 Rust，同时包含 npm 包、SDK、Bazel 规则与 CI 脚本：

| 路径 | 说明 |
| --- | --- |
| `codex-rs/` | Rust Cargo workspace，包含 CLI、核心引擎、TUI、服务端与各功能 crate |
| `codex-cli/` | npm 包 `@openai/codex` 的包装脚本与打包脚本 |
| `sdk/python/`、`sdk/python-runtime/` | Python SDK 及其平台运行时 wheel |
| `sdk/typescript/` | TypeScript SDK（`@openai/codex-sdk`）与示例 |
| `docs/` | 仓库级文档：安装、配置、贡献、安全、斜杠命令等 |
| `bazel/`、`defs.bzl`、`MODULE.bazel` | Bazel 构建规则、平台定义与依赖锁定 |
| `justfile` | 根目录任务入口，默认工作目录为 `codex-rs` |
| `scripts/` | 格式化、打包、MCP 一致性测试、发布辅助脚本 |
| `.github/` | GitHub Actions 工作流、发布脚本、签名与 Issue 模板 |
| `tools/` | 参数注释 lint 等自定义检查工具 |

`codex-rs/` 中部分关键 crate：

| Crate | 职责 |
| --- | --- |
| `cli` | `codex` 可执行入口与子命令定义 |
| `core` / `core-api` | 智能体主循环、模型客户端、工具调度与会话核心 |
| `tui` | 终端交互界面 |
| `protocol` / `app-server-protocol` | 客户端与服务端通信协议定义 |
| `app-server` | 供 IDE、桌面端和 SDK 使用的应用服务端 |
| `exec` / `exec-server` | 非交互式执行与独立执行服务 |
| `config` / `config-schema` | 配置解析与 JSON Schema 生成 |
| `execpolicy` / `sandboxing` / `linux-sandbox` / `windows-sandbox-rs` | 执行策略与平台沙箱 |
| `tools` / `apply-patch` / `codex-mcp` / `hooks` / `skills` | 工具、补丁应用、MCP、hooks 与技能 |
| `rollout` / `state` / `history` | 会话记录、状态存储与历史 |

构建系统并存 Cargo 与 Bazel：日常本地开发以 Cargo + `just` 为主，
发布构建、跨平台二进制和端到端基准测试使用 Bazel；Node 侧包管理使用 pnpm。

## 从源码构建与开发

### 系统要求与工具链

| 项目 | 要求 |
| --- | --- |
| 操作系统 | macOS 12+、Ubuntu 20.04+ / Debian 10+，或 Windows 11（**通过 WSL2** 构建） |
| 内存 | 最低 4 GB，推荐 8 GB |
| Git | 2.23+（推荐，用于内置 PR 辅助功能） |
| Rust | 由 `codex-rs/rust-toolchain.toml` 固定为 `1.99.1`（含 `clippy`、`rustfmt`、`rust-src`） |
| Bazel | 由 `.bazelversion` 固定为 `9.3.3` |
| Node / pnpm | 仓库维护脚本要求 Node `>=24.22.1`、pnpm `>=10.34.5`（见 `package.json` 与 `.nvmrc`） |

安装辅助工具：

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
source "$HOME/.cargo/env"
rustup component add rustfmt clippy

cargo install --locked just
cargo install --locked dotslash   # 首次使用时会获取 buildifier 等固定版本工具
cargo install --locked cargo-nextest
```

### 使用 Cargo 构建并运行

```bash
git clone https://github.com/openai/codex.git
cd codex/codex-rs

cargo build
cargo run --bin codex -- "explain this codebase to me"
```

### 常用 `just` 命令

根目录 `justfile` 默认将工作目录切换到 `codex-rs`；运行 `just -l` 查看全部任务。

| 命令 | 作用 |
| --- | --- |
| `just install` | 检查 Rust 工具链并执行 `cargo fetch` |
| `just codex [args]`（别名 `just c`） | `cargo run --bin codex -- [args]` |
| `just exec [args]` | 运行 `codex exec` |
| `just fmt` / `just fmt-check` | 格式化 / 检查 Rust、Starlark、Python 等代码 |
| `just fix [args]` | `cargo clippy --fix --tests --allow-dirty` |
| `just clippy [args]` | `cargo clippy --tests` |
| `just test [args]` | 用 `cargo nextest run --no-fail-fast` 运行测试（设置 `RUST_MIN_STACK=8 MiB`） |
| `just test-github-scripts` | 运行 `.github/scripts` 下的 Python 单元测试 |
| `just bench` / `just bench-smoke` | 运行 Cargo 基准测试 / 冒烟检查 |
| `just bazel-codex [args]` | 用 Bazel 构建并在当前目录运行 Codex |
| `just bazel-test` | 运行 Bazel 测试（排除 `argument-comment-lint` 标签） |
| `just build-for-release` | 构建 `//codex-rs/cli:release_binaries` |
| `just write-config-schema` | 根据当前配置类型重新生成 `config.toml` JSON Schema |
| `just write-app-server-schema` | 重新生成 app-server 协议 Schema 与 Python SDK 派生代码 |
| `just log` | 查看状态 SQLite 数据库中的日志 |

常规本地测试建议直接指定包（例如 `just test -p codex-tui`），
避免 `--all-features` 以缩短编译时间与磁盘占用。

### 格式化、检查与调试

```bash
just fmt
just fix -p <修改的 crate>
just test -p <修改的 crate>
npm run format:fix        # 根目录 Markdown / JSON / workflow 的 Prettier 格式化
```

需要详细日志时，可设置 `RUST_LOG` 并指定 `log_dir`：

```bash
codex -c log_dir=./.codex-log
tail -F ./.codex-log/codex-tui.log
```

## 安全与沙箱

Codex 的安全边界包括沙箱隔离、命令审批与网络控制，详见
[Agent approvals & security](https://developers.openai.com/codex/agent-approvals-security)
及 [Sandbox & approvals](./docs/sandbox.md)。

若发现安全漏洞，请按照 [SECURITY.md](./SECURITY.md) 通过
[Bugcrowd 漏洞披露计划](https://bugcrowd.com/engagements/openai) 报告，
不要提交公开 Issue。

## 贡献与社区

欢迎通过 [openai/codex issue tracker](https://github.com/openai/codex/issues)
提交 Bug 报告、复现步骤、根因分析、日志与功能建议；提交前请先搜索是否已有相同问题。
需要说明的是，本项目**不接受外部代码贡献或 Pull Request**，代码改动由 Codex 团队负责，
详见 [Contributing](./docs/contributing.md)。社区交流遵循
[Contributor Covenant](https://www.contributor-covenant.org/)，并遵循
[CLA](./docs/CLA.md)。

此外，OpenAI 设立了总额 **100 万美元**的
[Codex 开源基金](./docs/open-source-fund.md)，面向使用 Codex CLI 与其他 OpenAI 模型的
开源项目，单笔资助最高为 **25,000 美元** API 额度，滚动评审。

## 文档索引与许可证

- [Codex 官方文档](https://developers.openai.com/codex)
- [CLI 功能与快速上手](./docs/getting-started.md)
- [安装与从源码构建](./docs/install.md)
- [配置与生命周期 hooks](./docs/config.md)
- [鉴权](./docs/authentication.md) · [沙箱与审批](./docs/sandbox.md) ·
  [执行策略](./docs/execpolicy.md) · [非交互模式](./docs/exec.md)
- [AGENTS.md](./docs/agents_md.md) · [技能](./docs/skills.md) ·
  [斜杠命令](./docs/slash_commands.md) · [示例配置](./docs/example-config.md)
- [贡献指南](./docs/contributing.md) · [安全策略](./SECURITY.md) ·
  [更新日志](./CHANGELOG.md) · [开源基金](./docs/open-source-fund.md)

本仓库采用 [Apache-2.0 许可证](./LICENSE)。
