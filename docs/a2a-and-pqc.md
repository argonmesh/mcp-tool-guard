# A2A `v1.0.1`, Post-Quantum (`NIST FIPS 205`), `x402` v2 & 11-CVE Reference

All enterprise A2A, post-quantum, and payment-mandate checks stay built directly into `argonmesh-mcp-guard` (`dependencies = []`, pure Python stdlib).

## 1. CLI Commands (`mcp-tool-guard` & `a2a-card-guard`)

```bash
# Live A2A v1.0.1 AgentCard + JWKS Ed25519 / SLH-DSA & 11-CVE Lockfile SCA
a2a-card-guard audit https://khoaphan.dev --auto-jwks --strict-v1
a2a-card-guard sca . --agent-card examples/agent_card_v1.json --json
a2a-card-guard delegation-audit examples/a2a_delegation_escalation.json --sarif

# Post-Quantum (NIST FIPS 205 SLH-DSA-SHA2-128f) Keygen, Dual-Hybrid Signing & NIS2/CNSA 2.0 Audit
mcp-tool-guard pqc-keygen --kid a2a-slh-dsa-v1 --sk-out slh.key --jwks-out jwks.json
mcp-tool-guard pqc-sign-card examples/agent_card_v1.json --sk-file slh.key --kid a2a-slh-dsa-v1 -o signed_card.json
mcp-tool-guard pqc-verify-card signed_card.json --jwks jwks.json
mcp-tool-guard pqc-audit signed_card.json --jwks jwks.json
```

<p align="center">
  <img src="../assets/terminal-demo.svg" alt="a2a-card-guard and pqc-audit terminal demo" width="880" />
</p>

## 2. 8-Tool `stdio` MCP Server (`mcp-tool-guard-server`)

| MCP Tool | Scope | `openWorldHint` | What It Verifies |
| :--- | :--- | :---: | :--- |
| `scan_mcp_tools` | MCP `tools/list` | `false` | 5-layer prompt injection, invisible Unicode Tags, homoglyphs, typosquats & dangerous `$ref`/exec schemas |
| `check_mcp_pin_drift` | Stateless Pin / Lockfile | `false` | Stateless SHA-256 baseline pin creation & rug-pull drift across `(name, description, inputSchema, annotations)` |
| `audit_a2a_agent_card` | A2A `v1.0.1` Card | `true` | Inline JSON, local file, or SSRF-pinned HTTPS origin + `jwks.json` Ed25519/SLH-DSA/JCS, `S4-REJECT-005` & 7-vector A2ABreak |
| `scan_a2a_lockfile_cves` | 10 Lockfile Formats | `false` | 11 A2A & MCP SDK CVEs (`package-lock.json`, `pnpm-lock.yaml`, `uv.lock`, `poetry.lock`, `requirements.txt`, `go.sum`, `Cargo.lock`, `pom.xml`) |
| `verify_a2a_mcp_attenuation` | A2A -> MCP Hops | `false` | Monotonic scope & capability attenuation verifier blocking confused-deputy privilege escalation |
| `verify_a2a_x402_mandate` | AP2 / `x402` v2 | `false` | HTTP 402 payment mandate validator enforcing integer minor-unit caps, payee binding, expiry & replay-nonce safety |
| `export_security_sarif` | GitHub Code Scanning | `false` | Converts scan/audit findings into OASIS `SARIF 2.1.0` JSON + `$GITHUB_STEP_SUMMARY` Markdown |
| `audit_pqc_readiness` | Post-Quantum (FIPS 205) | `false` | Gidney-2025 RSA (`<1M` noisy qubits), Shor ECC, Grover bounds, EU NIS2 / CNSA 2.0 & pure-stdlib `SLH-DSA-SHA2-128f` Dual-Hybrid JWS |

## 3. Ground-Truth A2A SDK CVE Coverage (`a2a-sca` / `A2A-08`)

| Advisory ID | Ecosystem & Package | Vulnerable Range | Patched | Class & `A2ABreak` Vector |
| :--- | :--- | :---: | :---: | :--- |
| `CVE-2026-90790` | PyPI `a2a-sdk` | `<= 1.1.3` | `1.1.4` | Push Notification webhook SSRF (`#7`) |
| `CVE-2025-6167` | PyPI `python-a2a` | `< 0.5.6` | `0.5.6` | Workflow identifier path traversal |
| `CVE-2026-118128` | npm `@a2a-js/sdk` (+ aliases) | `<= 1.1.0` | `1.2.0` | Task FSM concurrent status race / TOCTOU (`#6`) |
| `CVE-2026-116478` | Go `github.com/a2aproject/a2a-go(/v2)` | `<= 2.4.0` | `2.5.0` | Internal network error disclosure in push handler (`#7`) |
| `CVE-2026-113706` | Cargo `a2a-rs` / `a2a-lf` / `a2a` | `<= 0.4.3` | `>= 0.4.4` | `historyLength` conversation history leak (`#3`) |
| `CVE-2026-90819` | Maven `io.a2a.sdk:*` | `< 1.3.0` | `1.3.0.Final` | Push `Authorization` header CRLF splitting (`#7`) |
| `CVE-2026-111761` | Maven `io.a2a.sdk:*` (`server-common`) | `< 1.3.0` | `1.3.0.Final` | Unvalidated push webhook SSRF (`#7`) |
| `CVE-2026-111762` | Maven `io.a2a.sdk:*` (`transport-rest`) | `< 1.3.0` | `1.3.0.Final` | Cleartext bearer token logged on Protobuf parse error (`#7`) |
| `CVE-2026-111763` | Maven `io.a2a.sdk:*` (`parent`/`client`) | `< 1.3.0` | `1.3.0.Final` | Cross-domain API key leak via HTTP `30x` redirect (`#1, #2`) |
| `CVE-2026-111764` | Maven `io.a2a.sdk:*` (`server-common`) | `< 1.3.0` | `1.3.0.Final` | Fail-open `InMemoryTaskStore` cross-tenant IDOR (`#3`) |
| `CVE-2026-111765` | Maven `io.a2a.sdk:*` (`http-client-android`) | `< 1.3.2` | `1.3.2.Final` | Synchronous POST cross-authority credential redirect (`#1, #2`) |

## 4. Architecture (`src/mcp_tool_guard/`)

```text
src/mcp_tool_guard/
├── local_config_auditor.py # Offline <50ms Claude/Cursor/Windsurf/VSCode/Antigravity MCP scanner (MCP-LOCAL-001..006)
├── scanner.py              # 5-layer prompt-injection & Unicode homoglyph/Tag smuggling scanner
├── guard.py                # Stateful MCPToolGuard, SHA-256 lockfile I/O & separation-of-duties drift review
├── policy.py               # Monotonic annotation guardrails & HIGH-severity annotation loosening detector
├── typosquat.py            # Damerau-Levenshtein edit-distance-1 & confusable server spoof detector
├── stateless.py            # Stateless MCP 2026-07-28 header-body verifier & multi-replica consensus detector
├── toolbox_audit.py        # Zero-dep Google mcp-toolbox tools.yaml, shell/SQL, MCP Apps & Tasks auditor
├── a2a_guard.py            # A2A v1.0.1 JCS/JWS verifier, SSRF-pinned URL probe, JCS divergence & A2ABreak
├── a2a_sca.py              # Zero-dep 10-manifest A2A SDK CVE & v0.3/v1.0 framework split-brain scanner
├── a2a_attenuation.py      # Cryptographically linked monotonic A2A <-> MCP capability attenuation chain
├── a2a_x402.py             # A2A v1.0.1 /.well-known/agent-card.json generator & exact-Decimal x402 v2 guard
├── pqc_guard.py            # Pure-stdlib NIST FIPS 205 SLH-DSA-SHA2-128f & Gidney-2025/NIS2 PQC auditor
├── sarif.py                # OASIS SARIF v2.1.0, Verified Badge & $GITHUB_STEP_SUMMARY Markdown formatter
├── mcp_server.py           # Zero-dep JSON-RPC 2.0 stdio MCP server (8 read-only tools, 3 prompts, 2 resources)
└── cli.py                  # Zero-dep CLIs (`argonmesh-mcp-guard`, `mcp-tool-guard`, `a2a-card-guard`, `mcp-tool-guard-server`)
```
