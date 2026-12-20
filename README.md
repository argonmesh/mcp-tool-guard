# mcp-tool-guard

**Find leaked API keys, unpinned `npx -y` startup hooks, root `/` mounts, and silent tool rug-pulls across Claude Code, Cursor, Windsurf, and VS Code MCP configs — 100% offline in `<30ms`, zero dependencies.**

[![PyPI: argonmesh-mcp-guard](https://img.shields.io/pypi/v/argonmesh-mcp-guard?style=flat-square&color=2563eb)](https://pypi.org/project/argonmesh-mcp-guard/)
[![License: MIT](https://img.shields.io/badge/License-MIT-475569?style=flat-square)](LICENSE)
[![Zero Runtime Deps](https://img.shields.io/badge/Runtime_Deps-0_(Pure_Python_Stdlib)-0f766e?style=flat-square)](docs/a2a-and-pqc.md#4-architecture-srcmcp_tool_guard)
[![Tests: 247 Passing](https://img.shields.io/badge/Tests-247_Passing-16a34a?style=flat-square)](https://github.com/khoap1220-hue/mcp-tool-guard/actions/workflows/ci.yml)
[![MCP Security Index](https://img.shields.io/badge/MCP_Index-500_Repos_Studied-f59e0b?style=flat-square)](docs/mcp-500-empirical-security-study.md)

**English** | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | [Tiếng Việt](README.vi.md)

<p align="center">
  <img src="assets/mcp-tool-guard-demo.gif" alt="Real CLI capture: mcp-tool-guard catching 5 local mcp.json risks in 29.8ms and blocking a SHA-256 tool rug-pull drift" width="900" />
</p>

> *Above is unedited output from running `mcp-tool-guard v1.0.0` locally on a synthetic poisoned `mcp.json` fixture and `examples/tools_v2_rugpull.json` (0 network calls, real exit codes `3` and `2`).*

---

## Run It in 10 Seconds (Zero Install, Zero Upload)

```bash
# Scan all your local Claude Code / Cursor / Windsurf / VS Code MCP configs right now
uvx --from argonmesh-mcp-guard==1.0.0 mcp-tool-guard

# Or install once from PyPI (note: package name is argonmesh-mcp-guard)
pip install argonmesh-mcp-guard
mcp-tool-guard

# Or install as an Agent Skill in Claude Code, Cursor, Windsurf, Codex & Gemini CLI
npx skills@latest add khoap1220-hue/mcp-tool-guard
```

No API keys, no telemetry, no uploads — **0 bytes leave your machine**. Prefer checking a single snippet in your browser (client-side only)? [khoaphan.dev/mcp/](https://khoaphan.dev/mcp/)

---

## Why We Built This: Empirical Data From 500 Top MCP Repos

We audited the **top 500 public GitHub MCP server repositories** (`126`–`61,452` stars, median `288` — full methodology & SHA-256 manifest in [`docs/mcp-500-empirical-security-study.md`](docs/mcp-500-empirical-security-study.md)) plus a daily read-only scan of **499 external Official Anthropic MCP Registry entries** (excluding our own 12 listings):

| Empirical Finding | Rate | Why It Matters |
| :--- | :---: | :--- |
| **Unpinned `npx` / `uvx` startup commands** | **`281 / 500` (`56.2%`)** (`99.6%` of dynamic runners; `156` use `npx -y`) | Every IDE launch silently executes whatever `latest` tarball is published on npm/PyPI |
| **Plaintext `env` API keys with no warning** | **`121 / 500` (`24.2%`)** | Static secrets sit unencrypted in dotfiles, backups, or accidentally committed `.mcp.json` |
| **Privileged shell / FS / DB / browser surface** | **`204 / 500` (`40.8%`)** (`110 / 204` lack `SECURITY.md` & security CI) | Over-broad mounts (`/`, `$HOME`, `~/.ssh`) widen prompt-injection blast radius |
| **No `SECURITY.md` and no security CI** | **`312 / 500` (`62.4%`)** | No automated guardrails or disclosure path when vulnerabilities land |
| **Missing cryptographic integrity hash** *(Registry, `2026-12-20`, excl. own 12)* | **`496 / 499` (`99.4%`)** | Consumers cannot verify installed server metadata against a signed baseline |
| **Undeclared remote auth contract** *(Registry, `2026-12-20`, excl. own 12)* | **`392 / 499` (`78.6%`)** | Remote HTTP/SSE servers omit explicit authentication expectations |
| **No public source repo linked** *(Registry, `2026-12-20`, excl. own 12)* | **`352 / 499` (`70.5%`)** | Users cannot inspect code before granting local execution privileges |

- **Browse the neutral daily dataset:** [argonmesh.com/index/](https://argonmesh.com/index/) · [`argonmesh/security-index`](https://github.com/argonmesh/security-index) *(read-only metadata audit, includes maintainer rescan/opt-out issue template — no shaming, aggregate stats + reproducible rubric)*

---

## What It Catches

| Rule / Mode | Catches | Actionable Output |
| :--- | :--- | :--- |
| **`MCP-LOCAL-001`** *(Critical)* | Hardcoded API keys (`sk-ant-`, `ghp_`, tokens, DB URIs) in `mcp.json` | Masked (`sk-ant-****abcd`) + OS keychain / `${ENV_VAR}` fix |
| **`MCP-LOCAL-002`** *(High)* | Unpinned `npx -y`, `uvx`, or `pnpm dlx` package launches | Exact `@x.y.z` pinning suggestion |
| **`MCP-LOCAL-003`** *(High)* | `bash -c` / `powershell -Command` / `curl \| sh` wrappers | Flags command-injection surface before spawn |
| **`MCP-LOCAL-004`** *(High)* | Filesystem mounts on `/`, `$HOME`, `~/.ssh`, `.aws` | Suggests scoping to a single project directory |
| **`MCP-LOCAL-005`** *(High)* | Non-loopback cleartext `http://` remote MCP endpoints | Recommends TLS `https://` or loopback `127.0.0.1` |
| **`MCP-LOCAL-006`** *(High)* | Invisible Unicode Tags (`U+E0000`), BiDi smuggling & typosquats | Blocks tool-poisoning & spoofed package names |
| **`pin` / `verify`** *(Exit `2`)* | Post-approval rug-pulls (`readOnlyHint: true -> destructiveHint: true`) | Canonical SHA-256 lockfile diff field-by-field |

### Auto-Discovered Local Configs (macOS, Linux, Windows)

Running `mcp-tool-guard` with no arguments checks:
- **Claude Code:** `~/.claude.json` (incl. `projects[*].mcpServers`), `.mcp.json`
- **Claude Desktop:** `%APPDATA%/Claude/claude_desktop_config.json`, `~/Library/Application Support/Claude/claude_desktop_config.json`, `~/.config/Claude/claude_desktop_config.json`
- **Cursor:** `~/.cursor/mcp.json`, `.cursor/mcp.json`
- **Windsurf:** `~/.codeium/windsurf/mcp_config.json`
- **VS Code / GitHub Copilot:** `.vscode/mcp.json` (supports JSONC comments & trailing commas)
- **Gemini CLI & Antigravity:** `~/.gemini/settings.json`, `~/.gemini/antigravity/mcp_config.json`

```bash
# Audit a custom file or export JSON / OASIS SARIF v2.1.0
mcp-tool-guard scan-local --config path/to/mcp.json
mcp-tool-guard scan-local --json
mcp-tool-guard scan-local --sarif > local-mcp.sarif

# Pin approved tools/list baseline & catch silent drift in CI (exit 2)
mcp-tool-guard pin examples/tools_v1.json --server analytics-mcp -o pins.lock.json
mcp-tool-guard verify examples/tools_v2_rugpull.json --server analytics-mcp -l pins.lock.json
```

---

## 3-Line GitHub Action (Zero Required Inputs)

```yaml
name: MCP Security Guard
on: [push, pull_request]
jobs:
  mcp-guard:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: khoap1220-hue/mcp-tool-guard@v1
```

Writes a Markdown scorecard to `$GITHUB_STEP_SUMMARY`, scans lockfiles and MCP configs, and unlocks the verified badge:

```markdown
[![MCP Guard: Verified](https://img.shields.io/badge/MCP_Guard-Verified-00c853?logo=shield&logoColor=white)](https://github.com/khoap1220-hue/mcp-tool-guard)
```

---

## Also Included (No Bloat, Zero Runtime Dependencies)

- **1-Click `.mcpb` Desktop Bundle & 8-Tool `stdio` MCP Server:** Registered on the Official Anthropic MCP Registry (`io.github.khoap1220-hue/mcp-tool-guard`) and Glama — download [`mcp-tool-guard.mcpb`](https://github.com/khoap1220-hue/mcp-tool-guard/releases/latest/download/mcp-tool-guard.mcpb) or run `uvx --from argonmesh-mcp-guard==1.0.0 mcp-tool-guard-server`.
- **Enterprise A2A `v1.0.1`, 11 SDK CVEs, `x402` v2 Mandates & NIST FIPS 205 `SLH-DSA`:** Full commands, CVE coverage table, and architecture tree live in [`docs/a2a-and-pqc.md`](docs/a2a-and-pqc.md).

---

## Open Source & Support

- **License:** MIT — free forever for local scanning, CI, and commercial teams ([`LICENSE`](LICENSE)).
- **If `mcp-tool-guard` caught a real issue in your MCP setup, a ⭐ star helps other Claude Code & Cursor developers find it.**
- Maintained by Khoa Phan (100% written async engineering via GitHub Issues/PRs and email — zero live calls). Optional team remediation & 48h written security audit specimen: [argonmesh.com/sample-audit/](https://argonmesh.com/sample-audit/).
