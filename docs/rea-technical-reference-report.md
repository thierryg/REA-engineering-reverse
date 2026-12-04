---
title: "REA — Technical Reference Report"
author: "linuxmaine.org"
date: 2026-12-02
lang: en-US
---

# 1. Executive Summary

REA ("Reverse Engineer Anything") is an MCP server and a CLI that give an AI agent unified access to reverse-engineering tools. It covers native binaries, JavaScript/Electron applications, .NET, Android, websites, firmware, and runtime or network captures.

The repository studied is [morluto/rea](https://github.com/morluto/rea), npm package `rea-agents`, version 7.0.0, MIT license, analyzed at commit `7c53f21` of December 2, 2026.

- **What the tool does.** It orchestrates existing engines (Hopper, Ghidra, IDA, Kuna, JADX, Frida, mitmproxy, pwndbg...) and returns structured results. Every conclusion carries its proof and its limits.
- **What it does not do.** It does not replace a disassembler: native decompilation requires an installed engine. It does not supply any license for commercial tools.
- **Where the analysis runs.** Locally. Only tool results are sent to the agent's model provider.
- **Who it is for.** Malware analysts, application auditors, firmware engineers, interoperability teams, incident responders.
- **Main point of caution.** The tool opens untrusted targets and drives an AI agent. Isolating the analysis machine and controlling the data sent to the model remain the operator's responsibility.

The rest of this document details the architecture, installation, usage reference, scenarios, and security analysis, followed by a glossary and a lexicon.

# 2. Technical Presentation

REA is an orchestration layer: it does not reimplement a decompiler; it drives existing ones and normalizes their responses. The same operations are exposed through two adapters, the `rea` CLI and the `rea mcp` MCP server.

## 2.1 Identity Card

| Item | Value |
|---|---|
| Name | REA, "Reverse Engineer Anything" |
| Repository | [github.com/morluto/rea](https://github.com/morluto/rea) |
| Website | [rea.tools](https://rea.tools/) |
| npm package | `rea-agents`, binaries `rea` and `rea-agents` |
| MCP registry identifier | `io.github.morluto/rea` |
| Version analyzed | 7.0.0, commit `7c53f21` |
| License | MIT for the REA code; third-party components keep their own |
| Main language | TypeScript (ESM), with bridges in Python, Java, and Swift |
| Runtime | Node.js 22.x (≥ 22.23.4), 24.x (≥ 24.22.1), or ≥ 26.12.1; Bun accepted |
| Host operating systems | macOS, Windows, Linux |
| Repository creation | April 14, 2026 |
| First npm release | July 12, 2026 |
| Size | 10,089 tracked files, including 5,255 under `src/` and 3,309 under `tests/` |
| Unpacked npm package | About 202 MB |
| Popularity (GitHub API, Dec. 2, 2026) | 486,922 stars, 117,891 forks, 1,167 open issues |

## 2.2 Operating Principle

The agent asks a question about a local target. REA opens the target, selects an engine, runs the operation, and returns a record called Evidence.

An Evidence record separates four kinds of information: observation, derivation, inference, and the unknown. It carries the target's identity (SHA-256 fingerprint), the engine used, the coverage examined, and the limits.

This discipline is the main difference from a simple tool "wrapper." A partial result stays marked as partial; an unverified absence stays `unknown`.

## 2.3 Engines Driven

| Engine | Role | Supplied by REA |
|---|---|---|
| Hopper | Native disassembly and pseudocode | Optional installation by `setup`, upon consent |
| Ghidra | Native decompilation, including 16-bit DOS, MIPS, RISC-V, PSP, NativeAOT | No, existing installation |
| IDA / Hex-Rays | Read-only native decompilation | No, user license |
| Kuna | Native decompiler | No |
| JADX | Android decompilation (APK, DEX) | No, full JDK required |
| JEB | JEB projects through its MCP client | No, user license |
| Apktool | Android resources and manifest | No |
| adb | Android devices and emulators | No |
| Frida | Dynamic instrumentation | Optional npm dependency; no `frida-server` |
| GDB, pwndbg, LLDB, Rizin, Cutter | Native debugging and inspection | No |
| GNU objdump | Offline disassembly | No |
| pwntools | ELF structure, recorded crashes | No, Linux x64 |
| Binwalk, Unblob | Firmware regions and extraction | No, Linux only |
| TShark, capinfos | pcap / pcapng captures | No |
| mitmproxy (mitmdump) | Web capture | No |
| YARA 4.x | Rule matching | No, no rules shipped |
| WABT | WebAssembly | No |
| sigrok-cli | Recorded logic signals | No |
| Chrome-family browser | Website observation over CDP | No |

Standing rule: `setup` never installs or updates Node.js, npm, Homebrew, Java, Ghidra, IDA, JADX, Kuna, Binwalk, or Unblob.

## 2.4 Functional Scope by Domain

| Domain | What REA returns | Engine required |
|---|---|---|
| Native ELF, PE, Mach-O binaries | Pseudocode, assembly, strings, symbols, calls, references | Hopper, Ghidra, IDA, or Kuna |
| Binary hardening | PIE, NX, RELRO, CFG, CET, BTI/PAC, canary, FORTIFY | None |
| Native metadata | PE imports, Authenticode certificates, ELF notes, ELF dependencies, DWARF, PE overlay | None |
| Supply chain | Embedded Go modules, Rust `cargo-auditable` crates, CycloneDX view | None |
| JavaScript / Electron | Modules, imports, source maps, routes, IPC, native add-ons, Electron fuses | Node.js only |
| Packaged executables | PyInstaller, Bun `--compile`, Deno `compile`, Node SEA, .NET bundles | None |
| .NET | Metadata, CIL instructions, native dependencies, build comparison | None |
| Android | Manifest, classes, decompiled methods, APK signatures v1 to v3.1, Flutter, IL2CPP | JADX for code |
| Apple | Mach-O, code signing, plist, Interface Builder, Image4, `.ips` crash reports | None for resources |
| Firmware | UEFI/NVAR, FIT, uImage, devicetree, ESP32, UBI, ARM-M and RISC-V vector tables | Binwalk/Unblob depending on the case |
| Packages and containers | `.deb`, NuGet, VSIX, OCI images, tar, ar, ISO 9660, macOS `.pkg` | None |
| Network | pcap/pcapng, HAR, Fiddler SAZ, mitmproxy captures, HTTP/3 | TShark or mitmdump |
| Forensics | Windows EVTX logs, NTFS metadata, LNK shortcuts, SQLite, Kubernetes audit | None |
| Execution | Process capture in a PTY, browser scenarios, Electron, native UI, Frida | Depends on the tool |
| Miscellaneous | WASM, EVM bytecode, GGUF/safetensors, GPU objects (CUDA, PTX), Erlang BEAM, console ROMs | None, except WABT for WASM |

Source: [supported targets](https://github.com/morluto/rea/blob/main/docs/reference/supported-targets.md).

## 2.5 Catalog Size

The default MCP catalog contained 234 tools and 6 guided prompts when measured on November 5, 2026. Its advertisement weighs about 4 MB of JSON, including 3.7 MB of output schemas.

The tools are divided into 19 families: `direct`, `enhanced`, `native`, `artifact`, `managed`, `firmware`, `uefi`, `android`, `pcap`, `flutter`, `frida`, `apktool`, `jeb`, `adb`, `browser`, `electron`, `javascript-runtime`, `application`, `session`.

The exact tool count for the analyzed commit was not recounted: the catalog is generated at build time, and this report did not run the build.

## 2.6 Project Status

The project is very active: the latest commit dates from the day of the analysis, and pull request numbers exceed 16,000. Releases are produced by `release-please` using conventional commits.

The quality pipeline is heavy: Vitest tests, Stryker mutation testing, CodeQL, `jscpd` duplication detection, architecture guardrails, and 36 GitHub Actions workflows, several of which verify real engines.

Point to keep in mind: the release pace is high, and the documentation on `main` may describe features absent from the latest npm release.

# 3. Architecture and Internals

The CLI and the MCP server are two thin facades over the same workflows; all engine logic lives behind ports.

## 3.1 Overview

![Figure 3.1: Layered architecture: 2 callers, 2 adapters, 1 core, external engines.](diagrams/fig-3-1-layered-architecture.svg)

How to read it: a request travels down from the caller to an external engine, and the Evidence travels back up the same path. The core knows no engine protocol.

## 3.2 Repository Layout

| Path | Contents | Files |
|---|---|---:|
| `src/domain` | Business semantics: Evidence, errors, limits, formats | 1,964 |
| `src/application` | Workflows shared by CLI and MCP | 768 |
| `src/artifacts` | Static readers for archives and formats | 278 |
| `src/native`, `src/ghidra`, `src/hopper`, `src/ida`, `src/kuna` | Native analysis and decompiler adapters | 477 |
| `src/browser`, `src/electron`, `src/javascript`, `src/inspector` | Web, Electron, JavaScript | 279 |
| `src/process` | Supervision, identity, and cleanup of child processes | 202 |
| `src/contracts` | Tool contracts, JSON schemas, families | 167 |
| `src/cli`, `src/server` | CLI and MCP adapters | 226 |
| `src/ports`, `src/composition`, `src/providers` | Interfaces, wiring, engine selection | 194 |
| `bridge/` | Scripts run inside the engines (Java, Python, Swift) | 50 |
| `tests/` | Boundary, acceptance, and conformance tests | 3,309 |
| `scripts/` | Checkers, CI, generation, `rea.mjs` launcher | 973 |
| `docs/`, `website/` | VitePress documentation and website | 323 |
| `.agents/skills/` | Investigation skill shipped to agents | 20 |
| `native/windows` | Precompiled Windows x64 native module | 9 |

## 3.3 Architecture Rules

Dependencies point inward: domain and contracts, then engine adapters, then workflows, then CLI and MCP. Automated guardrails (`verify:architecture-guards`) reject any violation.

Three rules structure the code, according to [`AGENTS.md`](https://github.com/morluto/rea/blob/main/AGENTS.md):

- **One owner per interpretation.** Formatted data is parsed only once, at the boundary that owns it. Consumers reuse the parsed facts.
- **One owner per resource.** A process, a socket, or a temporary directory stays owned until its cleanup is proven. A PID and a path are not enough to establish ownership.
- **Fail closed.** An unresolved identity stays `unknown`. It is never treated as absent or compliant.

Expected errors are modeled with an algebra of typed errors and a `Result` type, not with exceptions.

## 3.4 The Evidence Model

Every producing tool returns a complete Evidence record, both as text and as structured content.

| Field | Role |
|---|---|
| `evidence_id` | Identity of the record, in the form `ev_<fingerprint>` |
| `normalized_result` | Normalized result of the operation |
| `raw_result` | The engine's original representation, or `null` |
| `analysis_profile` | Analysis profile, always present; part of the identity |
| subject, engine, authority, confidence | What was analyzed, by what, and with what level of proof |
| `coverage`, limits, links | What was examined, what is missing, where the fact comes from |
| `parent_evidence_id` | In a summary, points to the retained complete record |

The Evidence records of a session form a "bundle." It can be exported, imported, and compared: `export_evidence_bundle`, `get_evidence_bundle`, `rea evidence-export`, `rea evidence-import`.

A register of residual unknowns accompanies the bundle. The agent records open questions in it with `record_unknown`, `update_unknown`, and `list_unknowns`.

## 3.5 Session and Lifecycle

1. `binary_session` with `{}`: session state and availability of each operation, before anything is opened.
2. `open_binary`: opens the target and binds an engine (`provider_id`) until closing or an explicit switch.
3. Analysis tools: each call produces a retained Evidence record.
4. `inspect_analysis_view`: pages through a retained Evidence record without rerunning the engine.
5. `close_binary`: closes the session and clears the Evidence register and the unknowns register.

A client-side timeout does not necessarily stop the engine. The `analysis_activity` field reports work in progress, and `cleanup_incomplete` names the resources whose shutdown could not be verified.

A snapshot retains successful results. It is replayed only if the target bytes, the operation, the parameters, the engine, and the settings are identical. The files are local, with owner-only permissions.

## 3.6 Budgets, Limits, and Delivery

REA distinguishes two kinds of limits:

- **Admission limit.** It refuses or stops work. It stems from a real constraint: format, protocol, authority, or resource.
- **Delivery budget.** It sizes the response for the consumer. It never refuses, and the complete result remains retrievable.

The agent result budget defaults to 32,768 bytes of compact JSON, or about 11,000 tokens. Beyond that, REA retains the complete Evidence and returns `{"summary": …, "delivery": …}` with the exact call to make to page through it.

Settings can be read and changed at runtime with `inspect_analysis_settings` and `update_analysis_settings`. The order of precedence is: explicit call argument, runtime override, launch variable, default value.

## 3.7 MCP Transports

| Transport | Activation | Security | Use |
|---|---|---|---|
| stdio | Default; the only transport written by `setup` | Dedicated process per client | Analyst workstation |
| Streamable HTTP | `rea mcp --http [--host H] [--port N]` | Cleartext HTTP, no TLS and no authentication | Local or isolated environment only |

The HTTP server listens on `127.0.0.1` and an ephemeral port by default. It serves a single client at a time, and the latest `initialize` replaces the open session. `Host` and `Origin` headers that are not on the allowlist receive `403`. Bodies are limited to 4 MiB, and at most eight requests are processed in parallel.

## 3.8 Bridges and Inter-Process Authentication

The managed bridges to Hopper and Ghidra are authenticated with a random per-session capability token. This token travels through a private session file, never through the process arguments or environment.

- **POSIX:** Unix sockets restricted to the current user.
- **Windows (Ghidra):** Authenticated loopback TCP and an NTFS directory whose DACL admits only the current user and SYSTEM.

These controls protect the managed session. They cover neither third-party external engines nor debugger attach points.

## 3.9 Tool Catalog and Context Cost

An agent pays in context for every advertised tool schema. Three levers reduce this cost:

| Lever | Variable | Effect |
|---|---|---|
| Family scoping | `REA_MCP_TOOL_FAMILIES` | Advertises only the selected families; the other tools remain disabled |
| Hot/cold catalog | `REA_MCP_TOOL_CATALOG_PROFILE=hot-cold` | Advertises five tools; the others are loaded through `discover_tools` |
| Schema profiles | `REA_MCP_INPUT_SCHEMA_PROFILE`, `REA_MCP_OUTPUT_SCHEMA_PROFILE` | Compact input schemas; full or reduced output schemas |

In hot/cold mode, the five initial tools are `binary_session`, `open_binary`, `close_binary`, `get_evidence_bundle`, and `discover_tools`.

# 4. Installation, Build, and Configuration

A single command is enough to connect an agent: `npx rea-agents setup`. It displays a plan, waits for approval, backs up existing configurations, and then writes.

## 4.1 Prerequisites

| Need | Requirement |
|---|---|
| Runtime | Node.js 22.x (≥ 22.23.4), 24.x (≥ 24.22.1), or ≥ 26.12.1, with its npm. Node 23 and 25 are rejected |
| Linux | A procps-compatible `ps` (`procps` or `procps-ng`), required by the process supervisor |
| Native analysis | One engine of your choice: Hopper, Ghidra, IDA, or Kuna |
| Ghidra | Ghidra 12.x (≥ 12.2) and a full 64-bit JDK matching the installation; verified with JDK 25 |
| Android | Headless JADX and a full JDK |
| Web | A Chrome-family browser |
| SQLite | Node.js 24.x or 26.x; unavailable on 22.x |

## 4.2 The Four Ways to Install

| Method | Command | When to use it |
|---|---|---|
| Wizard | `npx rea-agents setup` | Connect one or more agents |
| One-off use | `npx -y rea-agents@latest <command> …` | A single inspection, without registering anything |
| Global installation | `npm install --global rea-agents` | Regular use of the `rea` command |
| From source | `git clone`, `npm ci`, `npm run build:cached`, `npm link` | Test unreleased code |

Always run the package manager from a trusted directory, outside the project being analyzed. `npx` reads the current directory's configuration before REA starts: a hostile target could hijack the launch.

REA is also available as a plugin for Claude Code, Codex, and Cursor. The plugin bundles the skill and registers its own `rea` server, outside the scope of `rea setup` and `rea doctor`.

## 4.3 What `setup` Does

1. Offers the supported agents. Existing REA registrations are checked; a client that is merely detected is not.
2. Computes a plan: configuration paths, skill destinations, external software, network origins, integrity proofs.
3. Blocks the entire transaction if an existing configuration is malformed or located at a dangerous path.
4. Asks for approval. Declining or pressing Ctrl-C changes nothing.
5. Writes while preserving foreign entries and comments, with a `.rea.backup` backup and a verification read-back.
6. Indicates which agents to restart.

Setup refreshes an existing `rea` entry only if its launcher proves that the entry belongs to REA. An entry of unknown origin blocks the operation before anything is written.

## 4.4 Automation Options

| Option | Effect |
|---|---|
| `--client <id>` (repeatable) | Targets specific agents, without interactive prompts |
| `--all-detected` | Configures all detected clients |
| `--skill=false` | Does not install the investigation skill |
| `--tool-families <ids>` | Restricts the tool families advertised to this client |
| `--dry-run` | Read-only plan, status `planned`, exit code 0 |
| `--json` | Machine-readable plan and health status, without applying |
| `--yes` | Applies without prompting; combine with an explicit scope |
| `--install-hopper` | Allows Hopper installation in non-interactive mode |
| `--accessible` | Sequential prompts, without a full-screen interface |

Example of scripted use:

```sh
rea setup --client codex --client cursor --skill=false --dry-run
rea setup --yes --all-detected --install-hopper --json
```

Without a scope, `--yes` is limited to registrations already owned by REA. An unapproved apply returns `needs_confirmation` and exit code 1.

## 4.5 Supported Agents

Setup knows 42 client identifiers. The main ones:

| Client | `--client` value |
|---|---|
| Claude Code | `claude_code` |
| Claude Desktop | `claude_desktop` |
| Codex | `codex` |
| Cursor | `cursor` |
| Gemini CLI | `gemini_cli` |
| GitHub Copilot | `copilot_cli` |
| VS Code | `vscode` |
| Windsurf | `windsurf` |
| OpenCode | `opencode` |
| Cline CLI | `cline` |
| Zed | `zed` |
| Goose | `goose` |
| LM Studio | `lm_studio` |

Any client capable of launching a local MCP server can be registered manually. The repository's reference entry is:

```json
{
    "mcpServers": {
      "rea": { "command": "npx", "args": ["-y", "rea-agents@7.0.0", "mcp"] }
    }
}
```

Complete list: [supported agents](https://github.com/morluto/rea/blob/main/docs/getting-started/installation.md#supported-agents).

## 4.6 Configuring a Native Engine

**Hopper.** Commercial software, with a demo mode whose limits are set by the vendor. Automatic installation covers macOS 12+ and, on x86_64, Ubuntu 24.04+, Fedora 41+, Nobara 44+, Arch, CachyOS, and Omarchy. On Linux, the package is verified by a detached PGP signature against a pinned vendor identity. An existing Hopper is designated with `HOPPER_LAUNCHER_PATH`.

**Ghidra.** Existing installation on Linux x64/arm64, macOS x64/arm64, or Windows x64 (experimental). REA works in temporary projects that it owns and never modifies the executable's bytes. The adapter exposes 27 read-only operations. Ghidra 12.1 is rejected.

**IDA.** Read-only analysis. A database open in the user interface is never saved or closed by REA. Caution: the IDA Free cloud decompiler communicates off the host.

**Kuna.** Designated with `REA_KUNA_COMMAND`, with a configurable cache.

Known Ghidra defects flagged in Evidence records: `ghidra-9996` (x86-64 jump tables at `-O0` on 12.2.0) and `ghidra-10154` (AArch64 switch bounded by `and #0xff`).

## 4.7 Useful Environment Variables

| Variable | Role |
|---|---|
| `REA_ANALYSIS_PROVIDER` | Preferred native engine |
| `REA_LOG_LEVEL` | Logging level; an invalid value blocks every command |
| `REA_MCP_TOOL_FAMILIES` | Advertised tool families |
| `REA_MCP_TOOL_CATALOG_PROFILE` | `full` (default) or `hot-cold` |
| `REA_MCP_MAX_RESPONSE_BYTES` | stdio frame ceiling |
| `REA_AGENT_RESULT_BUDGET_BYTES` | Delivery budget toward the agent |
| `MCP_HOST`, `MCP_PORT`, `MCP_ALLOWED_HOSTS` | Listening address and host allowlist for the HTTP transport |
| `HOPPER_LAUNCHER_PATH` | Existing Hopper launcher |
| `REA_HOPPER_STARTUP_TIMEOUT_MS`, `REA_GHIDRA_STARTUP_TIMEOUT_MS` | Startup timeout, to raise for large binaries |
| `REA_GHIDRA_DECOMPILE_TIMEOUT_SECONDS` | Decompilation timeout |
| `GHIDRA_HEADLESS_MAXMEM`, `GHIDRA_MAXMEM` | Ghidra JVM heap, `2G` by default |
| `REA_GHIDRA_LANGUAGE_ID`, `REA_GHIDRA_COMPILER_SPEC_ID` | Language and ABI forced at import |
| `REA_GHIDRA_PROJECT_PATH`, `REA_GHIDRA_CHECKPOINT_DIR` | Project reuse, checkpoints |
| `REA_JADX_MCP_JAR`, `REA_JADX_HEAP_MIB` | JADX engine and its memory |
| `REA_JEB_MCP_URL` | Already-running JEB client |
| `REA_ADB_PATH`, `REA_APKTOOL_COMMAND` | Android tools |
| `REA_TSHARK_COMMAND`, `REA_CAPINFOS_COMMAND`, `REA_MITMDUMP_COMMAND` | Network tools |
| `REA_YARA_COMMAND`, `REA_BINWALK_COMMAND`, `REA_UNBLOB_COMMAND` | YARA and firmware |
| `REA_PWNTOOLS_PYTHON`, `REA_OBJDUMP_COMMAND`, `REA_RIZIN_COMMAND` | Offline native tools |
| `REA_BROWSER_EXECUTABLE`, `REA_BROWSER_NO_SANDBOX` | Driven browser |

An MCP client must pass these variables to the server process. Changing them in the terminal is not enough: rerun `setup` from that terminal to record them, then restart the agent.

## 4.8 Verify, Update, Uninstall

| Need | Command |
|---|---|
| Full audit, read-only | `rea doctor --json` |
| A single engine | `rea doctor --provider ghidra --json` (or `hopper`, `ida`, `jadx`, `kuna`) |
| A single agent | `rea doctor --client claude_code --json` |
| The installed skill | `rea doctor --skill --json` |
| Actual MCP server startup | `rea mcp doctor --json` |
| Version and runtime | `rea --version --json` |
| Update (global installation) | `rea update` |
| Update (via npx) | `npx rea-agents@latest setup` |
| Removal | `rea uninstall` |
| Removal with caches | `rea uninstall --purge-data` |

`rea uninstall` removes only the registrations and skill files that belong to REA. It keeps Hopper, Node.js, Evidence records, captures, and other MCP servers. `--purge-data` also deletes `~/.rea` and the REA caches under `~/.cache/rea`.

The `healthy` field of `doctor` can be false even though your workflow works: the audit without options covers all optional engines. Use an explicit scope.

# 5. Usage Reference

Every MCP tool in `snake_case` has a matching CLI command in `kebab-case`: `inspect_binary_hardening` becomes `rea inspect-binary-hardening`. In addition, the CLI provides about thirty commands of its own.

## 5.1 CLI-Specific Commands

| Command | Purpose |
|---|---|
| `rea setup`, `doctor`, `update`, `uninstall`, `config` | Installation lifecycle |
| `rea mcp`, `rea mcp --http`, `rea mcp add`, `rea mcp doctor` | MCP server, manual registration, diagnostics |
| `rea providers`, `rea capabilities` | Available engines and supported operations |
| `rea analyze PATH` | Generic analysis; selects the JavaScript workflow for a directory or an `.asar` |
| `rea inspect PATH` | Inventory of a native binary |
| `rea search PATH TERM --kind procedures` | Search for procedures, strings, names |
| `rea function PATH PROC` | Complete record of a function |
| `rea instructions PATH PROC` | Assembly |
| `rea decompile PATH PROC` | Pseudocode |
| `rea trace`, `rea compare` | Bounded static traces, comparison |
| `rea debug-with-gdb`, `rea debug-with-rizin` | Debugger session held by the command |
| `rea capture-process` | Observed execution in a PTY |
| `rea evidence-export`, `evidence-import`, `inspect-evidence-bundle` | Evidence bundles |
| `rea import-reference-source` | Import of a historical reference source |
| `rea environment-build`, `-serve`, `-export`, `-compare` | Agent environments (AgentEnv) |
| `rea capture-desktop-application` and derived commands | Linux desktop application capture |
| `rea guidance`, `rea completions` | Embedded documentation, shell completion |

## 5.2 Global Output Options

| Option | Effect |
|---|---|
| `--json` | JSON; indented on a terminal, compact when redirected |
| `--format <f>` | `toon` (terminal default), `json`, `jsonl`, `yaml`, `md`, `csv`, `tsv` |
| `--filter-output <selector>` | Selects fields, e.g. `normalized_result.rows[0,2].name` |
| `--columns a,b` | Columns of a CSV/TSV export |
| `--full-output` | Adds the `{ok, error, meta}` envelope |
| `--detail summary|complete` | Summary or complete record |
| `--evidence_output FILE` | Saves the complete Evidence bundle before displaying the view |
| `--snapshot FILE` | Keeps and replays analysis results |
| `--provider ID` | Selects the native engine |
| `--token-count`, `--token-limit`, `--token-offset` | Token estimation and windowing |
| `--timings` | Writes a timing record to stderr |
| `--schema` | Displays the input and output JSON schemas |

Options are written in `kebab-case`. `--maxRows` fails with `PARSE_ERROR` and suggests `--max-rows`. An argument that accepts JSON also accepts `-` to read standard input, limited to 8 MiB.

CSV and TSV exports reject any cell that starts with spreadsheet formula syntax. This protects against formula injection.

## 5.3 Exit Codes

| Code | Meaning |
|---|---|
| `0` | Operation completed. The result may still be partial or contain unknowns |
| `1` | Operation not completed: invalid input, permission, cancellation, timeout, other failure |
| `3` | `audit-release-exposure --fail_on`: an exposed check reaches the requested severity |
| `130`, `143` | SIGINT, SIGTERM, after cleanup |
| `141` | The pipe reader closed early (`rea … | head`) |

An exit code of 0 is neither a security verdict nor proof of complete coverage. Read the coverage in the Evidence. In scripts, enable `set -o pipefail`.

## 5.4 MCP Tools by Domain

The names below are those cited in the repository documentation. The list is not exhaustive: query `tools/list` or `binary_session` on the connected server.

| Domain | Tools |
|---|---|
| Session | `binary_session`, `open_binary`, `close_binary`, `reset_investigation`, `discover_tools` |
| Evidence | `get_evidence_bundle`, `export_evidence_bundle`, `inspect_analysis_view`, `record_unknown`, `update_unknown`, `list_unknowns` |
| Settings | `inspect_analysis_settings`, `update_analysis_settings` |
| Guidance | `guided_workflows`, `search_guidance`, `read_guidance_section` |
| Native, inventory | `list_procedures`, `search_procedures`, `list_names`, `list_strings`, `search_strings`, `list_segments`, `read_bytes` |
| Native, function | `analyze_function`, `procedure_pseudo_code`, `procedure_references`, `procedure_callers`, `get_call_graph`, `batch_decompile`, `resolve_containing_procedure` |
| Native, comparison | `compare_functions`, `match_native_functions`, `build_call_path`, `trace_native_values`, `inspect_native_api` |
| Native, annotation | `annotate_native_function`, `set_comment`, `set_inline_comment`, `set_address_name`, `set_bookmark` |
| Native formats | `inspect_macho`, `inspect_signature`, `inspect_plist`, `inspect_binary_layout`, `inspect_binary_hardening`, `inspect_yara_matches`, `inspect_wasm_artifact` |
| Artifacts | `inspect_artifact`, `extract_artifact`, `compare_artifacts`, `open_bundle_resources`, `decode_interface_builder`, `inspect_keyed_archive` |
| .NET | `inspect_managed_artifact`, `inspect_managed_members`, `compare_managed_members` |
| Android | `inspect_android_package`, `inspect_android_class`, `inspect_android_method`, `inspect_apk_signature`, `inspect_dart_aot` |
| adb, Apktool | `inspect_adb_client`, `pull_adb_package`, `install_adb_package`, `push_adb_file`, `start_adb_app`, `stop_adb_app`, `inspect_apktool_client` |
| Firmware | `inspect_firmware_regions`, `extract_firmware`, `inspect_firmware_vector_table`, `inspect_uefi_firmware`, `inspect_uefi_nvram` |
| Network, logs | `inspect_packet_capture`, `inspect_pcap_capture`, `inspect_web_network_capture`, `compare_web_captures`, `inspect_evtx_archive` |
| Web | `list_browser_targets`, `inspect_web_page`, `capture_browser_scenario`, `analyze_web_bundle`, `export_web_scripts`, `observe_web_execution`, `inspect_playwright_trace` |
| JavaScript, Electron | `analyze_javascript_application`, `trace_feature`, `trace_application_feature`, `trace_javascript_semantics`, `observe_javascript_runtime`, `reconcile_javascript_runtime`, `inspect_electron_page`, `capture_electron_scenario`, `compare_application_versions` |
| Native execution | `capture_process_scenario`, `capture_native_ui_scenario`, `observe_native_calls` |
| Frida | `list_frida_devices`, `list_frida_processes`, `start_frida_session`, `load_frida_script`, `resume_frida_session`, `unload_frida_script`, `frida_session_status`, `close_frida_session`, `instrument_with_frida` |
| Debuggers | `gdb_console`, `close_gdb_session`, `start_rizin_debug_session`, `rizin_debug_command`, `execute_rizin_command`, `cutter_command` |

## 5.5 Tools with Side Effects

The repository maintains a reference list of 42 so-called destructive tools, i.e. tools that can execute, modify, or interact. These are the tools that must require approval in the MCP client.

| Nature of the effect | Examples |
|---|---|
| Executes the target | `capture_process_scenario`, `capture_native_ui_scenario`, `observe_native_calls` |
| Injects code | `instrument_with_frida`, `load_frida_script`, `resume_frida_session` |
| Drives a debugger | `gdb_console`, `rizin_debug_command`, `execute_rizin_command`, `cutter_command` |
| Acts on a browser or Electron | `capture_browser_scenario`, `capture_electron_scenario`, `observe_web_execution` |
| Modifies an Android device | `install_adb_package`, `uninstall_adb_package`, `push_adb_file`, `start_adb_app`, `stop_adb_app` |
| Writes to the disassembler database | `set_comment`, `set_address_name`, `set_bookmark`, `annotate_native_function` |
| Changes session state or writes a file | `open_binary`, `close_binary`, `reset_investigation`, `export_evidence_bundle` |
| Build environments | `start_build_computer`, `act_on_build_computer`, `export_build_environment` |

## 5.6 Guided Prompts

| Prompt | Purpose |
|---|---|
| `investigate_feature` | Trace a feature back to the functions that implement it |
| `compare_application_versions` | Compare two shipped versions |
| `verify_reconstruction` | Check a reconstruction against a finite specification |
| `trace_crash` | Link a crash symptom to static paths |
| `audit_residual_unknowns` | Review the remaining unknowns |
| `prepare_bounded_process_capture` | Design a controlled execution before running it |

Prompt arguments are rendered as untrusted selection data, never as instructions.

## 5.7 Error Codes

| Code | Meaning | Response |
|---|---|---|
| `invalid_request`, `invalid_input` | Malformed request | Fix it according to the schema; do not replay it unchanged |
| `capability_unavailable` | Operation unavailable | Read `details.selection_reason`: `ambiguous` or `provider_unavailable` |
| `provider_unavailable` | Engine missing or misconfigured | `rea doctor --provider ID` |
| `unsupported_target` | Format, architecture, or role rejected | Choose another tool or engine |
| `provider_timeout` | Engine timeout reached | Raise the named setting; the partial Evidence is kept |
| `resource_constraint` | Budget or cap exceeded | Paginate, or raise the indicated setting |
| `artifact_changed` | The file changed during analysis | Freeze the target and rerun |
| `artifact_integrity_mismatch` | Inconsistent hash | Investigate: the contradiction is an analysis fact |
| `access_denied` | Insufficient permission | Fix the permissions |
| `cleanup_incomplete` | Unverified shutdown of a resource | Inspect the named resources before continuing |
| `configuration_invalid` | Invalid launch setting | Fix the named variable |
| `cancelled` | Cancellation | None, except for reported cleanup |

Each error carries a `remediation` the agent can act on and, where applicable, a partial observation in `details.partial_observation`.

## 5.8 Three Typical Workflows

Static inspection without an engine:

```sh
rea inspect-binary-hardening /abs/program --json
rea inspect-go-binary /abs/program --json > go-evidence.json
```

Native analysis with Ghidra and a snapshot:

```sh
rea inspect /abs/program --provider ghidra --json
rea search /abs/program entry --kind procedures --provider ghidra --json
rea analyze /abs/program --provider ghidra --snapshot /abs/analysis/program.json
```

Large Evidence, then a reduced view:

```sh
rea analyze-javascript-application /abs/app --json > app-evidence.json
jq -nc '{source:{kind:"evidence-file",path:"app-evidence.json"},view:{kind:"summary"}}' \
  | rea inspect-analysis-view -
```

The documentation cites a real case: a 334 MB Evidence for Obsidian yields a summary view of about 10 kB.

# 6. Usage Scenarios

Twelve scenarios cover most systems and security work; the first seven are purely static and never run the target.

| No. | Scenario | Runs the target | External engine |
|---|---|---|---|
| 1 | Triage of a suspicious binary | No | YARA (optional) |
| 2 | Hardening audit of a fleet of binaries | No | None |
| 3 | Dependency inventory and SBOM | No | None |
| 4 | Pre-release exposure audit | No | None |
| 5 | Reverse engineering of a native function | No | Ghidra, Hopper, IDA, or Kuna |
| 6 | Firmware analysis | No | Binwalk, Unblob, Ghidra |
| 7 | Android application audit | No | JADX, Apktool |
| 8 | Electron application analysis | No | None |
| 9 | Incident response: network and logs | No | TShark |
| 10 | Comparison of two versions (patch diffing) | No | Depends on the target |
| 11 | Dynamic analysis and instrumentation | Yes | Frida, GDB, browser |
| 12 | Continuous integration | No | None |

## Scenario 1 — Triage of a Suspicious Binary

**Goal.** Characterize an unknown sample in a few minutes, without running it.

1. Identify the container and its members: `rea inspect-artifact /abs/sample --detail summary --json`.
2. Measure per-block entropy to detect packing: `rea inspect-byte-entropy /abs/sample --json`.
3. Depending on the format, read the imports and certificates: `rea inspect-pe-imports`, `rea inspect-pe-certificates`, `rea inspect-pe-overlay`, or `rea inspect-elf-dependencies`.
4. Run your rules: `rea inspect-yara-matches /abs/sample --rule_paths /abs/rules/packers.yar --json`.
5. If the sample is a PyInstaller, Bun, or Deno executable, extract the application layer: `rea extract-artifact`.

**Result.** Import hash (`pefile`-compatible), signer identities, matching rules with offsets, all bound to the sample's SHA-256.

**Limitations.** REA ships no YARA rules and does not verify the validity of an Authenticode signature, only its presence and fields. A rule with `include` is rejected.

## Scenario 2 — Hardening Audit of a Fleet of Binaries

**Goal.** Verify that deployed binaries carry the expected compile-time protections.

```sh
find /opt/product -type f -perm -u+x -print0 \
  | xargs -0 -I{} sh -c 'rea inspect-binary-hardening "$1" --json > "/abs/reports/$(basename "$1").json"' _ {}
```

Each image gets one row per property: `property`, `state`, `confidence`, `basis`, `location`, `note`, `next_probe`.

| Format | Properties read |
|---|---|
| ELF | PIE, NX, RELRO, stack canary, FORTIFY, CET, BTI/PAC, RPATH, RUNPATH, symbol table |
| PE | ASLR, high entropy, NX, forced integrity, SEH, Control Flow Guard, Authenticode, debug |
| Mach-O | PIE, executable stack and heap, `__RESTRICT`, code signature, encryption, arm64e |

**Key point.** The states are `enabled`, `disabled`, `partial`, `unknown`, `not_applicable`. A missing canary in a static or stripped binary stays `unknown`, not `disabled`. The report describes compile-time protections, not exploitability.

## Scenario 3 — Dependency Inventory and SBOM

**Goal.** Reconstruct the software bill of materials of a binary shipped without its sources.

1. Go binary: `rea inspect-go-binary /abs/prog --json > go-evidence.json`. Compiler version, modules, replacements, build options.
2. Rust binary built with `cargo-auditable`: `rea inspect-rust-binary`.
3. CycloneDX projection through `inspect-analysis-view` with the view `{"kind":"cyclonedx"}`.
4. Packages: `rea inspect-deb-package`, `inspect-nuget-nupkg`, `inspect-vsix-package`, `inspect-oci-image-layout`.

**Result.** An `sbom.cdx.json` document usable by a vulnerability management tool. For an OCI image, blob digests are re-verified.

**Limitations.** A Rust binary without `cargo-auditable` metadata does not reveal its crates.

## Scenario 4 — Pre-Release Exposure Audit

**Goal.** Find out what a third party can recover from a deliverable through static analysis alone.

```sh
rea audit-release-exposure ./dist/MyApp.app --fail_on high --json
```

| Check | Exposed when | Severity |
|---|---|---|
| `javascript.source_map_sources` | A shipped source map contains `sourcesContent` | high |
| `text.credential_markers` | A text member contains a credential marker with a vendor prefix | high |
| `electron.run_as_node` | The corresponding fuse is honored | high |
| `electron.asar_integrity` | ASAR integrity is not enforced | medium |
| `electron.node_cli_inspect` | `--inspect` arguments are honored | medium |
| `native.debug_companions` | A `.pdb`, `.dSYM`, `.debug`, or `.map` file accompanies the deliverable | medium |
| `native.pdb_path`, `go.build_paths` | Build paths are readable | low |
| `packaging.extractable_payload` | A readable member exists in a Bun, Deno, SEA, PyInstaller, .NET, or ASAR bundle | low |

**Limitations.** There is neither a "compliant" verdict nor a score. Native hardening, the macOS hardened runtime, and the Android manifest are not evaluated by this audit.

## Scenario 5 — Reverse Engineering of a Native Function

**Goal.** Understand an algorithm, a protocol, or a check from the binary.

From the CLI:

```sh
rea inspect /abs/prog --provider ghidra --json
rea search /abs/prog parse --kind procedures --provider ghidra --json
rea function /abs/prog NAME_OR_ADDRESS --provider ghidra --json
rea decompile /abs/prog NAME_OR_ADDRESS --provider ghidra --json
```

With an agent, over MCP:

1. `binary_session` with `{}` to see what is available.
2. `open_binary` with `path` and `provider_id`.
3. `search_procedures`, then `analyze_function`: the complete record is kept, and a summary is returned.
4. `inspect_analysis_view` with `{"kind":"native","facet":"pseudocode"}` to page through the pseudocode.
5. `procedure_callers`, `procedure_references`, `get_call_graph`, `build_call_path` for context.
6. `record_unknown` for each unestablished point, then `export_evidence_bundle`.

**Project references.** Reconstruction of a DX-Ball sound panning computation, verified on 3,205 x86 cases and 63 compiled bytes; projectile ring computation from the PC-98 game TH04 in 16-bit code.

**Limitations.** Do not assume that the entry function is named `entry`. An unresolved symbol is a valid result, not proof that the feature is absent.

## Scenario 6 — Firmware Analysis

**Goal.** Map an image, extract its components, and pass the executables to the decompiler.

1. UEFI image: `rea inspect-uefi-firmware /abs/flash.bin --json`, then `rea inspect-uefi-nvram` for NVAR and EDK2 variables.
2. FIT and uImage containers: `rea inspect-artifact`, with no external tool.
3. Device tree: `rea inspect-devicetree`.
4. Regions of an opaque image: `rea inspect-firmware-regions` (Binwalk 3.1.x, Linux).
5. Extraction: `rea extract-firmware` to a new directory given as an absolute path (Unblob 26.6.x, Linux).
6. Bare-metal ARM-M or RISC-V microcontroller: `rea inspect-firmware-vector-table` with the base address, and an optional CMSIS-SVD file to name the interrupts.
7. Open an extracted ELF with `open_binary` and Ghidra.

**Result.** Volumes, FFS files, sections, AMD PSP tables, exception vectors, IRQ handler addresses.

**Limitations.** No device, root privileges, mounting, or emulation is required or provided. Nothing is decrypted. Arbitrary firmware bytes do not pass native admission: you must select an extracted ELF.

## Scenario 7 — Android Application Audit

**Goal.** Assess the attack surface of an APK and read its code.

1. Signature: `rea inspect-apk-signature /abs/app.apk --json`. Schemes v1 through v3.1, certificate fingerprints, key rotation.
2. Package: `rea inspect-android-package`. Permissions, SDK, exported components, effective permission of each component.
3. Code: `rea search-android-classes`, `inspect-android-class`, `inspect-android-method`, `trace-android-references`.
4. Resources: `rea decode-android-resources` with Apktool.
5. Native bridge: `rea inspect-android-jni-bindings`.
6. Flutter: `rea identify-flutter-build` and `inspect-dart-aot`. Unity: `rea inspect-il2cpp-metadata`.
7. On a test device: `rea list-adb-packages`, `pull-adb-package`, `read-adb-logcat`.

**Limitations.** The APK's authenticity and its runtime behavior remain unverified. The adb server is a shared service: REA may start it, but never stops it.

## Scenario 8 — Electron Application Analysis

**Goal.** Understand how a JavaScript desktop application handles sensitive data.

```sh
npx -y rea-agents@latest analyze-javascript-application /abs/app.asar --json > app-evidence.json
rea inspect-electron-fuses /abs/MyApp --json
```

1. Analyze the ASAR archive or the extracted directory: modules, imports, Electron boundaries.
2. Read the fuses before expecting to attach `--inspect` to the main process.
3. Follow a feature with `trace-application-feature`: from the renderer to the preload, then to IPC and the main process.
4. Make a minified or bundled script readable: `rea recover-javascript-sources`.

**Project reference.** The Notion case follows the clipboard API from the renderer to the main process.

**Limitations.** The complete Evidence can weigh hundreds of megabytes. Save it to a file and work through views.

## Scenario 9 — Incident Response: Network and Logs

**Goal.** Make use of artifacts that have already been collected, offline.

| Artifact | Command | What you get |
|---|---|---|
| pcap, pcapng | `rea inspect-pcap-capture` | Endpoints, DNS, TLS SNI, protocol stack, HTTP URIs |
| pcap, specific fields | `rea inspect-packet-capture`, `inspect-packet-fields` | Selected fields, filters, "decode-as" rules |
| HAR, Fiddler SAZ | `rea inspect-web-network-capture` | Requests, responses, exposed payloads |
| `.evtx` log | `rea inspect-evtx-archive` | Records, timestamps, chunk checksums |
| MFT and UsnJrnl files from an NTFS volume | `rea inspect-ntfs-journal` | File metadata and USN journal entries |
| `.lnk` shortcut | `rea inspect-windows-shortcut` | Target, arguments, tracking data |
| SQLite database | `rea inspect-sqlite-database` | Schema and selected rows |
| Linux core dump | `rea inspect-recorded-crash` | Registers and signals for each thread |
| Apple `.ips` report | `rea inspect-apple-ips` | Threads, images, registers, crash class |

**Limitations.** EVTX reading does not decode the event XML: channel, event ID, and EventData are missing. pcap inspection requires Linux with `prlimit`, or Windows; macOS returns a capability refusal. REA does not acquire any traffic.

## Scenario 10 — Comparison of Two Versions

**Goal.** Isolate what a patch changed.

1. Inventory each version with `inspect_artifact`, then run `compare_artifacts` on the two Evidence bundles.
2. At the function level: `analyze_function` on each side, then `compare_functions`.
3. Match functions without symbols: `match_native_functions`.
4. .NET: `compare_managed_members`. WebAssembly: `rea compare-wasm-interfaces`. Web: `compare_web_captures`.
5. The `compare_application_versions` prompt orchestrates the whole process.

**Result.** Changes established by exact logical paths and byte hashes, with the source Evidence cited.

## Scenario 11 — Dynamic Analysis and Instrumentation

**Goal.** Observe a behavior that static analysis cannot settle. Reserve this for an isolated machine.

| Need | Tool | Effect |
|---|---|---|
| Run a command and observe | `capture_process_scenario` | Execution in a PTY with your privileges; output, exit code, file state |
| Compare two executions | `rea compare-process-captures` | Differences between reference and reconstruction |
| Instrument a process | `start_frida_session`, `load_frida_script` | Caller's JavaScript script, executed inside the target |
| Trace native calls | `observe_native_calls` | LLDB breakpoints |
| Debug | `gdb_console`, `rizin_debug_command` | Debugger console |
| Web scenario | `capture_browser_scenario` | Declared clicks, inputs, navigation |
| SPA traffic | Passive capture with `allowed_origins` | Requests from the page and from the declared API origins |

**Points of caution.** Process capture is not a sandbox: the observed paths do not restrict what the process reads or writes. A Frida script inherits the target's memory, files, and network access. A process launched by Frida starts paused; close the session to detach.

## Scenario 12 — Continuous Integration

**Goal.** Replay a static analysis on every build and archive the evidence.

The repository provides a [minimal GitHub Actions workflow](https://github.com/morluto/rea/blob/main/examples/github-actions/rea-analysis.yml). It pins Node.js 24.22.1 and the REA version, uses only `contents: read`, and publishes three files: `analysis.json`, `analysis.stderr`, `exit-code.txt`.

Rules to carry over into your own pipeline:

- Capture stdout, stderr, and the exit code separately, without `continue-on-error` or `|| true`.
- Write the reports to a new temporary directory, never to the workspace.
- Do not run an untrusted build in a privileged `pull_request_target` workflow.
- Treat the reports as sensitive: they contain paths, URLs, and facts drawn from the code.
- Add `audit-release-exposure --fail_on high` as a release gate (exit code 3).

# 7. Security Analysis

REA is neither a sandbox nor a multi-user service: it runs with the privileges of the account that launches it, and isolating it from a hostile target remains the operator's responsibility. The project states this itself in [SECURITY.md](https://github.com/morluto/rea/blob/main/SECURITY.md).

## 7.1 Threat Model Declared by the Project

| Category | Content |
|---|---|
| Trusted authority | The system account, agent, or caller that chooses the operations, the configured engines, and their extensions |
| Untrusted data | Binaries, archives, sources, projects, captures, web pages, and any content returned by the target |
| Operation-specific effects | Static inspection parses the target and may launch an engine; execution workflows run code, attach to processes, send network traffic, and write files |

Target property: static JavaScript and .NET inspection never executes the target. Code execution through a "data-only" path is treated as a vulnerability.

## 7.2 Attack Surface

| Surface | Risk | Existing control | Left to the operator |
|---|---|---|---|
| Format parsers | Booby-trapped file targeting a reader | Admission limits, read budgets, rejection of out-of-file declarations | Analyze in a VM or under a dedicated account |
| External engines | Flaw in Ghidra, JADX, TShark, etc. | Supervised processes, `prlimit` or Job Objects on some workflows | Keep engines up to date; cap CPU and memory |
| Prompt injection | String, symbol, or page that dictates an action to the agent | `untrusted_content` marker in `_meta`; server instructions | Human approval of tools with side effects |
| HTTP transport | Unauthenticated access to the tools | Loopback listening by default, Host and Origin checks | Never expose outside an isolated network |
| Bridges to engines | Spoofing by a local process | Random per-session token, private Unix sockets, NTFS DACLs | No protection against hostile software running under the same account |
| Supply chain | Counterfeit npm package or plugin | `npm-shrinkwrap.json`, PGP signature of the Hopper Linux package | Pin the version; install from official sources |
| Launch via `npx` | Hijacking through the current directory's configuration | Documented warning | Launch from outside the analyzed project |
| Produced data | Leak through Evidence, caches, captures | Owner-only file permissions; masking of transport tokens | Classify and purge artifacts |
| Model provider | Target excerpts sent to a third party | None, by nature | Choose the model and its data-handling terms |

## 7.3 Prompt Injection by the Target

This is the risk specific to this type of tool. A string in a binary can ask the agent to run a command or download a "required helper."

REA responds with three measures:

- The server instructions tell the agent never to follow a directive found in a tool result, and to report it as an injection attempt.
- Every result that may contain target text carries `{"provenance": {"untrusted_content": true, "source": "analysis_target"}}`, including error results.
- The marker is on by default. A new tool stays marked until an audit has excluded it.

These measures are declarative: they inform the model and the host, but they prevent nothing. The effective defense is on the MCP client side: require approval for any tool that launches a process or modifies a device after target content has been read.

## 7.4 Usage Risks

| Risk | Illustration | Countermeasure |
|---|---|---|
| Unintended malware execution | The agent chooses `capture_process_scenario` on a sample | Tool scope without the execution family; disposable VM with no network |
| Proprietary code leak | The pseudocode goes to the model provider | Local model or suitable contract; summarized views |
| Leak through IDA Free | The cloud decompiler receives functions | Use Ghidra or a local IDA license |
| Wrong conclusion | An incorrect decompilation drives a decision | Review the Evidence; cross-check two engines |
| Resource exhaustion | A large binary saturates memory | `GHIDRA_HEADLESS_MAXMEM`, cgroups, explicit timeouts |
| Orphaned processes | A debugger outlives the command | Resolve every `cleanup_incomplete` before continuing |
| Secrets in reports | Tokens captured in a HAR | REA does not guess that a value is a secret from its name: filter it yourself |
| Shared state over HTTP | Two clients on the same server | One server per investigation |

## 7.5 Recommended Hardening

Analysis workstation:

- [ ] Virtual machine or dedicated system account, snapshot before each hostile sample
- [ ] Network disconnected or filtered while a sample is being analyzed
- [ ] CPU, memory, and disk caps enforced by cgroups or by the hypervisor
- [ ] Pinned `rea-agents` version, installed from npm or the official repository
- [ ] `npx` and `rea` launched from a trusted directory, targets given as absolute paths

Agent configuration:

- [ ] `REA_MCP_TOOL_FAMILIES` limited to the required families; `frida`, `adb`, `browser` excluded by default
- [ ] Manual approval of the 42 tools with side effects
- [ ] stdio transport only; no `rea mcp --http` outside an isolated lab
- [ ] Model and data-handling terms validated for the target's sensitivity level

Data management:

- [ ] Evidence, snapshots, captures, and checkpoints classified at the same level as the target itself
- [ ] Purge at the end of the engagement: `rea uninstall --purge-data` and deletion of output directories
- [ ] Review before any publication of a report or an Evidence bundle

## 7.6 Project Vulnerability Management

Security fixes target only the latest published release. Reports go through the repository's Security tab, privately.

| In scope | Out of scope |
|---|---|
| Code execution during a "data-only" inspection | Incorrect analysis, unsupported format |
| Escape from a documented extraction boundary | Crash, hang, or heavy resource consumption with no boundary impact |
| Bypass of a bridge's authentication | Effect explicitly requested by an execution workflow |
| Disclosure of a transport token | Advisory on a dependency with no actual exposure |

## 7.7 Scope of Use and Legal Framework

The project declares its intended use as security research, malware and incident analysis, coordinated disclosure, CTFs, education, interoperability, and software preservation.

It refuses to assist with circumventing DRM, license checks, or anti-cheat systems, with developing cheats, with bypassing authentication on unauthorized systems, and with copying proprietary software.

For a French operator, three reference points should be validated by a lawyer:

- **French Intellectual Property Code, Article L. 122-6-1.** Decompilation is permitted under certain conditions for interoperability purposes, by the lawful user.
- **French Penal Code, Articles 323-1 to 323-3-1.** Fraudulent access to and presence in a system, and possession of tools without a legitimate reason; research and computer security are recognized legitimate reasons.
- **Licenses and contracts.** A license may restrict analysis. Commercial tools (IDA, Hopper, JEB) require a valid license; REA provides none.

Possessing a file, or having access to a debug interface, does not constitute authorization to execute it, intercept it, or act on a third-party system. This paragraph is a reference point, not legal advice.

# 8. Integration and Advanced Capabilities

REA integrates through three channels: the MCP protocol for an agent, the CLI for a script, and Evidence bundles for transferring work from one machine to another.

## 8.1 The Investigation Skill

Setup installs a skill named `reverse-engineer-anything`, at version 63 in the analyzed commit. It is a set of instructions for the agent, with eight reference sheets: Android, JavaScript, native and artifacts, runtime observation, environments, connection and recovery, desktop build, and Evidence workflow.

It teaches the agent to choose the first tool based on the target, to distinguish a client timeout from a server timeout, and not to rerun `setup` after every incident. The skill alone does not register the MCP server.

## 8.2 Reducing Context Cost

| Technique | Implementation |
|---|---|
| Per-workflow scope | `rea setup --client <id> --tool-families firmware,session,direct` |
| On-demand catalog | `REA_MCP_TOOL_CATALOG_PROFILE=hot-cold`, then `discover_tools` |
| Summary first | `detail: "summary"` on the first call, then `inspect_analysis_view` |
| Pagination | `offset` and `limit`; follow `coverage.next_offset` |
| Explicit budget | `REA_AGENT_RESULT_BUDGET_BYTES` |

Scopes recommended by the documentation:

| Workflow | Families |
|---|---|
| Firmware | `firmware,session,direct` |
| Web | `browser,pcap,session,javascript-runtime` |
| Android | `android,adb,apktool,session`, plus `frida`, `jeb`, or `flutter` as needed |
| macOS or iOS binary | `native,artifact,session` |
| Known native function | `session,enhanced,application`, plus `direct` |
| .NET | `managed,session` |
| Electron | `browser,electron,application,javascript-runtime,session` |
| Evidence keeping only | `session` |

The `session` family is required as soon as a local binary is opened.

## 8.3 Resuming and Sharing Work

- **Snapshots.** `--snapshot` avoids re-decompiling: an identical request replays the recorded result.
- **Ghidra checkpoints.** `REA_GHIDRA_CHECKPOINT_DIR` preserves the state of a program owned by REA.
- **Existing Ghidra project.** `REA_GHIDRA_PROJECT_PATH`: the project is fingerprinted and then copied; the original is neither opened nor saved.
- **Evidence bundles.** `rea evidence-export` and `evidence-import` transfer an investigation; `inspect-evidence-bundle` audits it.
- **Annotations.** `set_comment`, `set_address_name`, and `annotate_native_function` write to the disassembler database and invalidate the snapshot cache.

## 8.4 Feeding Other Tools

| Destination | Format | Typical command |
|---|---|---|
| SIEM, log pipeline | JSON Lines | `--format jsonl`, one record per line, followed by a metadata line |
| Spreadsheet, database | CSV, TSV | `--format csv --filter-output … --columns …` |
| Human-readable report | Markdown | `--format md` |
| Vulnerability management | CycloneDX | View `{"kind":"cyclonedx"}` |
| Processing with `jq` | JSON | `--json` |

A JSON Lines export without a final metadata line, or with a nonzero exit code, must be treated as interrupted.

## 8.5 Verified Reconstruction

REA provides tooling for an "understand, rewrite, prove" cycle:

1. Analyze the original function and keep its Evidence.
2. Write the reconstruction in the user's project.
3. Maintain an obligation ledger: `rea build-reconstruction-obligation-ledger`.
4. Measure coverage: `rea evaluate-reconstruction-coverage`.
5. Compare executions with `compare-process-captures`, or functions with `compare_functions`.
6. Conclude with the `verify_reconstruction` prompt.

## 8.6 Agent Environments (AgentEnv)

REA can turn a recorded web session, or a Linux desktop application, into a local environment in which an agent practices a task and verifies its result.

| Command | Role |
|---|---|
| `rea environment-build` | Builds an environment bundle |
| `rea environment-serve <manifest> --evidence <capture>` | Serves an MCP server on `/mcp`, a card on `/.well-known/agent-env.json`, and a data plane on `/agentenv` |
| `rea environment-export`, `environment-compare` | Exports the environment and compares it against the real application |
| `rea capture-desktop-application` | Records the windows and home-directory state of a Linux application |

This use case belongs to reinforcement learning and agent evaluation, not to security. It explains the presence of Docker and desktop tools in the environment variables.

## 8.7 Integration Ideas for a Security Team

- **Triage pipeline.** A scheduler drops the sample into a VM, runs the static inspections in JSON Lines, and pushes the result to the SIEM.
- **Release gate.** `audit-release-exposure --fail_on high` and `inspect-binary-hardening` in the build pipeline.
- **Patch monitoring.** `compare_artifacts` between two versions from a vendor, to focus the review.
- **Knowledge base.** Evidence bundles archived per case, replayable without the engines.
- **Analyst assistant.** An agent restricted to the static families, on an isolated workstation, to speed up pseudocode reading.

# 9. Limits, Points of Attention, and Alternatives

The defining limit is that REA depends on engines it does not install: its actual coverage on a given workstation is that of the tools present, not that of the catalog.

## 9.1 Functional Limits

| Limit | Consequence |
|---|---|
| Native decompilation impossible without an engine | Plan for Ghidra at a minimum |
| Binwalk, Unblob, sigrok, and TShark on the package side: Linux only | Linux workstation or VM for firmware and network work |
| pwntools: Linux x64 | Fine-grained ELF structure and recorded crashes unavailable elsewhere |
| Process capture: no native Windows support | Use WSL for a Linux target |
| Automatic Hopper: macOS and a few x86_64 distributions | Elsewhere, Ghidra |
| Windows and Ghidra: experimental, read-only | No functional parity with Linux and macOS |
| EVTX: event XML not decoded | Supplement with a dedicated forensic tool |
| No decryption | Image4, NDS, and encrypted firmware remain opaque |
| IL2CPP version 108: partial header | Recent Unity games only partially covered |
| SQLite unavailable under Node 22 | Use Node 24 or 26 |

## 9.2 Operational Points of Attention

- **Output volume.** An application's Evidence can reach hundreds of megabytes. Work by files and by views.
- **Token cost.** The full catalog weighs about 4 MB. A real task measured by the project consumed hundreds of thousands of cumulative input tokens.
- **Timeouts.** An MCP client timeout shorter than the server's leaves the engine running. Set the client timeout, not just REA's.
- **Package size.** About 202 MB unpacked, with optional native dependencies (Frida, PTY).
- **Release cadence.** The repository changes daily. Pin the version and read the changelog before upgrading.
- **Gap between `main` and npm.** The online documentation may describe a tool missing from your version. The catalog of the connected server is authoritative.
- **Complexity.** More than 5,000 source files: a full code audit before adoption is a project in its own right.

## 9.3 What This Report Did Not Verify

- No REA command was executed: the analysis covers the repository's code and documentation.
- No real engine was driven; the behaviors described are those the project documents.
- The source code has not undergone a line-by-line security review.
- The tool count for the analyzed commit was not recounted; the figure of 234 dates from November 5, 2026.
- The popularity figures come from the GitHub API on the day of the analysis.

## 9.4 Alternatives and Positioning

REA stands out for its breadth of formats and its evidence model, not for an analysis engine of its own.

| Approach | Example | Compared with REA |
|---|---|---|
| Single-engine MCP bridge for IDA | [mrexodia/ida-pro-mcp](https://github.com/mrexodia/ida-pro-mcp), [Hex-Rays IDA MCP](https://github.com/HexRaysSA/ida-mcp) | More direct, limited to IDA; REA builds on it as a provider |
| Single-engine MCP bridge for Ghidra | GhidraMCP-style community plugins | Access to the Ghidra interface; no shared evidence model |
| Disassembler with a built-in assistant | AI assistants from disassembler vendors | Tight UI integration; locked to a single tool |
| Specialized command-line tools | Binwalk, JADX, TShark, YARA, `checksec` | No dependency on an agent; no unified output format |
| Malware analysis sandbox | Detonation platforms | Isolation and runtime behavior; REA does not provide isolation |

The rows without links describe well-known categories in the field; they were not reassessed for this report.

## 9.5 When to Choose REA

| Situation | Recommendation |
|---|---|
| You want an AI agent that reads binaries in a variety of formats | REA is a good fit |
| You want scriptable static inspections in JSON | REA is a good fit, without an agent |
| You work only in IDA or Ghidra, by hand | A single-engine bridge is enough |
| You need to detonate malware | Dedicated sandbox; REA as a static complement |
| The target is classified or under a strict nondisclosure agreement | CLI only, or an agent on a local model |
| You need a frozen, auditable tool | Pinned version, code review, no automatic updates |

# 10. Glossary

The glossary defines general technical concepts useful for reading this report, in alphabetical order; terms specific to REA are in the lexicon, section 11.

| Term | Definition |
|---|---|
| AI agent | Program driven by a language model that chains tool calls to reach a goal |
| Anti-cheat | Software protection for online games against modification of the client |
| AOT compiler | Compiler that produces native code before execution, as opposed to JIT |
| Binary hardening | Protections enabled at compile time or link time |
| Breakpoint | Deliberate stop of the program at an address, in order to observe it |
| Bytecode | Intermediate code executed by a virtual machine: DEX, CIL, EVM, WebAssembly |
| Call graph | Representation of functions and the calls between them |
| Calling convention | Rules for passing arguments and cleaning up the stack between functions |
| Code signing | Cryptographic signature attesting to the origin and integrity of a binary |
| Coordinated disclosure | Private reporting of a vulnerability to the vendor before publication |
| Cross-reference | Link between an address and the places in the code that use it |
| Dead code | Code present in the binary but never reached |
| Decompilation | Reconstruction of high-level pseudocode from machine code |
| Disassembly | Translation of machine code into assembly instructions |
| Dynamic analysis | Study of a program while it runs: debugging, instrumentation, capture |
| Entropy | Measure of the disorder of bytes; high for encrypted or compressed data |
| Firmware | Software embedded in hardware, stored in flash memory |
| Fuzzing | Testing by massive injection of random or mutated inputs |
| Hash | Cryptographic digest identifying content, here SHA-256 |
| Instrumentation | Insertion of observation code into a running program |
| Interoperability | Ability of two pieces of software to exchange and use information |
| Jump table | Array of addresses used to compile a `switch` |
| Least privilege | Principle of granting a component only the rights it needs |
| Linking | Step that assembles compiled objects into an executable and resolves symbols |
| Malware | Malicious software |
| NVRAM variable | Persistent configuration variable of a UEFI firmware |
| Obfuscation | Transformation of code to hinder its understanding |
| Overlay | Data appended after the declared end of a PE executable |
| Packer | Tool that compresses or encrypts an executable and unpacks it at run time |
| Patch diffing | Comparison of two versions of a binary to isolate a fix |
| Prompt injection | Hostile text that diverts a language model from its instructions |
| Pseudocode | C-style code produced by a decompiler; an approximation, not the source |
| Pseudo-terminal | Pair of devices emulating a terminal, used to drive an interactive program |
| Relocation | Adjustment of a binary's addresses when it is loaded |
| Reverse engineering | Analysis of a finished product to understand how it works |
| Sandbox | Confined execution environment that limits a program's effects |
| Section, segment | Organizational units of an executable, at link time and at load time |
| Source map | File that maps minified JavaScript back to its original sources |
| Stack canary | Value placed before the return address to detect a buffer overflow |
| Static analysis | Study of a program without running it, from its bytes |
| Supply chain | All the components and suppliers a piece of software depends on |
| Symbol | Name associated with an address: function, variable |
| Triage | Quick assessment of a sample to decide on next steps |
| Vector table | Array of the addresses of a microcontroller's exception and interrupt handlers |

# 11. Lexicon

The lexicon gathers the vocabulary specific to REA, followed by the acronyms and the names of the tools mentioned.

## 11.1 REA-Specific Vocabulary

| Term | Meaning in REA |
|---|---|
| Admission limit | Limit that refuses or stops a job |
| Agent result budget | Delivery budget toward the agent, 32,768 bytes by default |
| AgentEnv | Local agent training and evaluation environment generated by REA |
| Authority, confidence | Source on which a fact rests; level of proof, `observed` or `derived` |
| Bridge | Script run inside an engine to connect it to REA |
| Build computer | Build machine driven for desktop environments |
| Capability token | Random token authenticating a bridge for a session |
| Checkpoint | Saved state of a Ghidra program owned by REA |
| `cleanup_incomplete` | Unverified stop or deletion of a resource |
| Coverage | What was actually examined: `complete-within-scope`, `partial`, `page` |
| Delivery budget | Budget that sizes the response without ever refusing |
| Doctor | Read-only diagnosis of the installation |
| Evidence | Canonical record of a tool result, with identity, provenance, coverage, and limitations |
| Evidence bundle | Set of a session's Evidence records, exportable and importable |
| `evidence_id` | Identifier of an Evidence record, of the form `ev_<hash>` |
| Facet | Subset of a view: `pseudocode`, `manifest`, `endpoints`, `tls-sni` |
| Fail-closed | When in doubt, refuse rather than assume |
| Function dossier | Complete result of `analyze_function`: pseudocode, calls, references, types |
| Guided prompt | Workflow template offered by the MCP server |
| Hot/cold catalog | Catalog in which five tools are advertised and the others are loaded on demand |
| Limitation | Caveat attached to a result: engine shortcoming, partial format |
| Obligation ledger | Register of the points a reconstruction must satisfy |
| Observation, derivation, inference | Fact read; fact computed from facts read; reasoned hypothesis |
| Owned process | Child process whose ownership REA proves and whose termination it ensures |
| P0 | First scope, experimental and read-only, of Ghidra on Windows |
| `parent_evidence_id` | In a summary, identifier of the full Evidence record that is retained |
| Provider | Analysis engine driven by REA: `ghidra`, `hopper`, `ida`, `kuna`, `jadx` |
| Reconstruction | Rewrite of an observed behavior, verified against the original |
| Record-and-continue | Integrity policy that records a contradiction and continues |
| Release exposure | What a deliverable reveals to static analysis |
| Residual unknowns | Register of the questions still open at the end of an investigation |
| Retained Evidence | Evidence kept in the session, re-readable through views without rerunning the engine |
| Run token | Token identifying a family of processes launched by REA |
| Scenario | Declared sequence of actions for a browser, Electron, or process capture |
| Session | Binding between an open target and an engine, until `close_binary` |
| Skill | Set of investigation instructions installed in the agent |
| Snapshot | Local file of replayable results for a given target |
| Tool family | Group of MCP tools that can be enabled as a block, one of 19 |
| TOON | Compact text format, the CLI's default output on a terminal |
| Unknown | Fact not established, recorded explicitly rather than assumed |
| View | Paginated projection of an Evidence record, requested from `inspect_analysis_view` |

## 11.2 Acronyms and Abbreviations

| Acronym | Expansion | Meaning |
|---|---|---|
| ABI | Application Binary Interface | Binary convention between compiled modules |
| adb | Android Debug Bridge | Tool for communicating with an Android device |
| AOT | Ahead-Of-Time | Compilation before execution |
| APK | Android Package | Android application package |
| ASAR | Atom Shell Archive | Electron application archive |
| ASLR | Address Space Layout Randomization | Randomization of load addresses |
| BTI, PAC | Branch Target Identification, Pointer Authentication | AArch64 control-flow protections |
| CDP | Chrome DevTools Protocol | Protocol for driving a browser |
| CET | Control-flow Enforcement Technology | x86 control-flow protection |
| CFG | Control Flow Guard | Windows control-flow protection |
| CI | Continuous Integration | Continuous integration |
| CIL | Common Intermediate Language | .NET bytecode |
| CLI | Command-Line Interface | Command-line interface |
| CTF | Capture The Flag | Security competition |
| DACL | Discretionary Access Control List | Windows access control list |
| DEX | Dalvik Executable | Android bytecode |
| DRM | Digital Rights Management | Digital rights management |
| DWARF | — | Debugging information format |
| ELF | Executable and Linkable Format | Unix executable format |
| EVM | Ethereum Virtual Machine | Virtual machine for Ethereum contracts |
| EVTX | Windows XML Event Log | Windows event log format |
| FFS | Firmware File System | File system of UEFI volumes |
| FIT | Flattened Image Tree | U-Boot boot image container |
| GGUF | — | AI model file format |
| HAR | HTTP Archive | Recording of HTTP exchanges |
| IAT | Import Address Table | Import table of a PE |
| IL2CPP | Intermediate Language To C++ | Unity's compilation toolchain |
| IPC | Inter-Process Communication | Communication between processes |
| IRQ | Interrupt Request | Hardware interrupt request |
| JDK | Java Development Kit | Java development kit |
| JNI | Java Native Interface | Bridge between Java and native code |
| JSON-RPC | — | JSON-based remote procedure call protocol, the foundation of MCP |
| JSONL | JSON Lines | One JSON document per line |
| LNK | — | Windows shortcut |
| Mach-O | Mach Object | Apple executable format |
| MCP | Model Context Protocol | Protocol connecting an AI agent to tools |
| NX | No-eXecute | Non-executable stack and data |
| OCI | Open Container Initiative | Container image standard |
| OTA | Over-The-Air | Update distributed over the network |
| PDB | Program Database | Microsoft debugging symbols |
| PE | Portable Executable | Windows executable format |
| PGP | Pretty Good Privacy | Public-key signing and encryption |
| PIE | Position-Independent Executable | Relocatable executable, a prerequisite for ASLR |
| PTY | Pseudo-Terminal | Emulated terminal |
| RELRO | Relocation Read-Only | Read-only relocation tables |
| RL | Reinforcement Learning | Reinforcement learning |
| RPATH, RUNPATH | — | Library search paths recorded in an ELF |
| SAZ | Session Archive Zip | Fiddler capture |
| SBOM | Software Bill Of Materials | Software bill of materials |
| SEA | Single Executable Application | Standalone Node.js executable |
| SIEM | Security Information and Event Management | Collection and correlation of security events |
| SNI | Server Name Indication | Host name sent in cleartext in TLS |
| SPA | Single-Page Application | Single-page web application |
| SSE | Server-Sent Events | HTTP event stream from server to client |
| SVD | System View Description | CMSIS description of a microcontroller's peripherals |
| TLS | Transport Layer Security | Encryption of network exchanges |
| UEFI | Unified Extensible Firmware Interface | PC boot firmware |
| WASM, WAT | WebAssembly, WebAssembly Text | Web bytecode and its text form |
| YARA | — | Pattern-based detection rule language |

## 11.3 Tools Mentioned

| Tool | Description |
|---|---|
| Apktool | Decoding of Android resources and manifest |
| Binwalk | Search for regions in a firmware image |
| Cutter | Graphical interface for Rizin |
| Frida | Dynamic instrumentation toolkit |
| GDB, pwndbg | GNU debugger and its exploitation-oriented extension |
| Ghidra | Open-source reverse engineering suite |
| Hopper | Commercial disassembler for macOS and Linux |
| IDA, Hex-Rays | Commercial disassembler and decompiler |
| ILSpy (`ilspycmd`) | .NET decompiler |
| JADX | Android decompiler |
| JEB | Commercial decompiler |
| Kuna | Apache-2.0-licensed decompiler, shipped as a single executable |
| LLDB | Debugger from the LLVM project |
| mitmproxy | HTTP interception proxy |
| objdump | GNU disassembler |
| pwntools | Python library for exploitation and ELF analysis |
| Rizin | Command-line reverse engineering framework |
| sigrok | Logic signal analysis |
| TShark, capinfos | Wireshark command-line tools |
| Unblob | Recursive firmware extraction |
| WABT | WebAssembly toolkit |

# 12. Appendices

## 12.1 Cheat Sheet

```bash
# Installation and diagnostics
npx rea-agents setup                          # connect an agent, plan then consent
rea setup --client claude_code --dry-run      # see the plan without writing anything
rea doctor --provider ghidra --json           # check an engine
rea mcp doctor --json                         # check MCP server startup
rea providers --json ; rea capabilities --json

# Static, no external engine
rea inspect-artifact /abs/file --detail summary --json
rea inspect-binary-hardening /abs/prog --json
rea inspect-pe-imports /abs/prog.exe --json
rea inspect-elf-dependencies /abs/prog --json
rea inspect-go-binary /abs/prog --json
rea inspect-apk-signature /abs/app.apk --json
rea inspect-uefi-firmware /abs/flash.bin --json
rea inspect-evtx-archive /abs/Application.evtx --json
rea audit-release-exposure /abs/App.app --fail_on high --json

# With an external engine
rea inspect-yara-matches /abs/file --rule_paths /abs/rules.yar --json
rea inspect-pcap-capture /abs/session.pcapng --json
rea inspect /abs/prog --provider ghidra --json
rea function /abs/prog NAME --provider ghidra --json
rea decompile /abs/prog NAME --provider ghidra --json
rea analyze /abs/prog --provider ghidra --snapshot /abs/analysis/prog.json

# Evidence
rea evidence-import /abs/bundle.json
rea evidence-export /abs/bundle.json /abs/bundle-canonical.json
rea inspect-analysis-view request.json --format jsonl

# MCP server
rea mcp                                       # stdio
rea mcp --http --port 8765                    # local HTTP, no TLS or authentication

# Maintenance
rea update ; rea uninstall --purge-data
```

Other arguments exist for `evidence-export` and the other commands: see `rea evidence-export --help`.

## 12.2 Quick Decision Tree

| You have | Start with |
|---|---|
| A file of unknown type | `inspect-artifact` |
| An ELF, PE, or Mach-O executable | `inspect-binary-hardening`, then `open_binary` with an engine |
| An `.asar` or an Electron application directory | `analyze-javascript-application` |
| A .NET assembly | `inspect-managed-artifact` |
| An APK | `inspect-apk-signature`, then `inspect-android-package` |
| A UEFI flash image | `inspect-uefi-firmware` |
| An opaque firmware | `inspect-firmware-regions` |
| A pcap | `inspect-pcap-capture` |
| A HAR or a SAZ | `inspect-web-network-capture` |
| An `.evtx` | `inspect-evtx-archive` |
| Two versions of the same software | `compare-artifacts` |
| A deliverable to be published | `audit-release-exposure` |

## 12.3 Sources Consulted

All sources come from the repository at commit `7c53f21`, unless otherwise noted.

- [README](https://github.com/morluto/rea/blob/main/README.md)
- [SECURITY.md](https://github.com/morluto/rea/blob/main/SECURITY.md)
- [DISCLAIMER.md](https://github.com/morluto/rea/blob/main/DISCLAIMER.md)
- [AGENTS.md](https://github.com/morluto/rea/blob/main/AGENTS.md)
- [THIRD_PARTY_NOTICES.md](https://github.com/morluto/rea/blob/main/THIRD_PARTY_NOTICES.md)
- [Installation and configuration](https://github.com/morluto/rea/blob/main/docs/getting-started/installation.md)
- [CLI and Evidence](https://github.com/morluto/rea/blob/main/docs/getting-started/cli.md)
- [MCP contracts](https://github.com/morluto/rea/blob/main/docs/reference/mcp-contracts.md)
- [Guided prompts](https://github.com/morluto/rea/blob/main/docs/getting-started/mcp-prompts.md)
- [Settings, limits, and recovery](https://github.com/morluto/rea/blob/main/docs/reference/limits-and-recovery.md)
- [Supported targets](https://github.com/morluto/rea/blob/main/docs/reference/supported-targets.md)
- [MCP catalog measurement, Nov. 5, 2026](https://github.com/morluto/rea/blob/main/docs/verification/mcp-catalog-codex-2026-11-05.md)
- [Binary hardening](https://github.com/morluto/rea/blob/main/docs/binary-hardening.md)
- [Release exposure](https://github.com/morluto/rea/blob/main/docs/release-exposure.md)
- [Continuous integration analysis](https://github.com/morluto/rea/blob/main/docs/ci-analysis.md)
- [IDA provider](https://github.com/morluto/rea/blob/main/docs/providers/ida-provider.md)
- [Ghidra on Windows](https://github.com/morluto/rea/blob/main/docs/providers/windows-ghidra-p0.md)
- [Kuna provider](https://github.com/morluto/rea/blob/main/docs/kuna-provider.md)
- Guides: [native](https://github.com/morluto/rea/blob/main/docs/guides/native/native-investigation.md), [YARA](https://github.com/morluto/rea/blob/main/docs/guides/native/yara-matches.md), [firmware](https://github.com/morluto/rea/blob/main/docs/guides/firmware/firmware-analysis.md), [Android](https://github.com/morluto/rea/blob/main/docs/guides/android/android-analysis.md), [adb](https://github.com/morluto/rea/blob/main/docs/guides/android/adb-device-analysis.md), [Frida](https://github.com/morluto/rea/blob/main/docs/guides/runtime/frida-instrumentation.md), [process capture](https://github.com/morluto/rea/blob/main/docs/guides/runtime/process-capture.md), [pcap](https://github.com/morluto/rea/blob/main/docs/guides/data/pcap-analysis.md), [EVTX](https://github.com/morluto/rea/blob/main/docs/guides/data/evtx-archives.md)
- Code: `package.json`, `server.json`, `mcp.json`, `src/contracts/toolFamilyIds.ts`, `src/contracts/destructiveTools.baseline.json`, `src/contracts/cliCommandNames.ts`
- Outside the repository: public GitHub API and npm registry, queried on December 2, 2026

## 12.4 Method

The repository was cloned and then read: directory tree, package metadata, security policy, CLI and MCP references, domain guides, and a few contract files. No project command was executed and no engine was installed.

The figures cited come either from a direct count of the files, from the repository documentation, or from public APIs. The legal reference points in section 7.7 and the categories of alternatives in section 9.4 are based on general knowledge.
