# Introducing TraceLamp v0.2.0: Static, No-Execute Scanning for AI Agents and MCP Configs

*December 25, 2026 | By Cassidy Dobratz*

As AI coding assistants and MCP servers become standard parts of everyday repositories, config files like `.cursor/mcp.json`, `.vscode/mcp.json`, `.mcp.json`, `.warp/.mcp.json`, and `claude_desktop_config.json` now describe real operational privileges. A few lines of JSON can point an agent at a filesystem root, pass an unpinned `npx` or `uvx` package, expose literal secrets in an `env` block, or pair an agent with cloud credentials or Stripe live keys.

Inspecting those setups in CI carries its own risk: you do not want a scanner that executes untrusted pull request code or launches MCP servers just to list their tools.

TraceLamp is an open-source, Apache-2.0 CLI written in Rust that enforces a strict boundary: it reads files and does not execute them.

## What TraceLamp scans

`tracelamp scan` and `tracelamp report` run entirely in process. They never spawn `npx`, `uvx`, shells, or other child processes, and they never open network connections to MCP URLs, package registries, or LLM APIs. That guarantee is enforced in the test suite under `strace`.

TraceLamp uses tree-sitter grammars for Python, JavaScript, TypeScript, Go, and Rust to inspect functions, API endpoints, database connections, and shell calls (flagging `exec.Command` without flagging `db.Exec`), with regex fallback for other languages. Hidden paths like `.cursor/mcp.json` are scanned while honoring `.gitignore`, `.tracelampignore`, and default skips such as `.git`, `node_modules`, and `target`.

Seven built-in rules (prefixed `tracelamp/`) map to the OWASP Top 10 for Agentic Applications 2026 (ASI categories):

- `tracelamp/shell-execution`: real shell or process execution calls
- `tracelamp/mcp-unpinned-package`: unpinned `npx` and `uvx` MCP packages
- `tracelamp/mcp-remote-cve-2025-6514`: `mcp-remote` versions 0.0.5 through 0.1.15
- `tracelamp/mcp-secret-in-env`: literal secrets in MCP `env` blocks (ignoring `${VAR}` references)
- `tracelamp/mcp-filesystem-root`: MCP filesystem roots set to `/` or `~`
- `tracelamp/mcp-shell-without-approval`: MCP shell or exec tools without an approval flag
- `tracelamp/agent-cloud-spend`: cloud credentials, cloud CLI/IaC apply commands, cloud write tools, or Stripe live secret keys (`sk_live_`/`rk_live_` and charge commands, excluding test and publishable keys)

Findings export as terminal output, JSON (with agent, MCP, data store, and credential inventory), SARIF 2.1.0, Mermaid diagrams, or CycloneDX 1.6 JSON (omitting credential values). SHA-256 baselines (`--write-baseline` and `--baseline`) track findings independent of line numbers, and `tracelamp:ignore` supports inline suppressions.

## Trying v0.2.0 locally or in GitHub Actions

Prebuilt single-binary `v0.2.0` archives for Linux (`x86_64`, `aarch64`), macOS (Intel and Apple Silicon), and Windows (`x86_64`), plus `SHA256SUMS`, are on the [GitHub release page](https://github.com/cdobratz/TraceLamp/releases/tag/v0.2.0).

Verify and install on Linux (macOS uses `shasum -a 256 --check`; Windows PowerShell steps are on [tracelamp.dev](https://tracelamp.dev)):

```bash
archive=tracelamp-0.2.0-x86_64-unknown-linux-gnu.tar.gz
grep -E "  ${archive}$" SHA256SUMS | sha256sum --check --strict
tar -xzf "$archive"
mkdir -p "$HOME/.local/bin" && cp tracelamp "$HOME/.local/bin/tracelamp"
export PATH="$HOME/.local/bin:$PATH"
```

Or build from source (HTTP uses `rustls`, so OpenSSL headers are not required):

```bash
git clone https://github.com/cdobratz/TraceLamp.git && cd TraceLamp
git checkout v0.2.0 && cargo build --locked --release
```

Run a scan locally or add the composite GitHub Action (`cdobratz/TraceLamp/action@v0.2.0`), which verifies `SHA256SUMS`, supports baselines, and optionally uploads SARIF:

```bash
tracelamp scan .
tracelamp scan . --format sarif
tracelamp scan . --write-baseline tracelamp-baseline.json
```

```yaml
- uses: cdobratz/TraceLamp/action@v0.2.0
  with:
    path: .
    fail-on: high
    upload-sarif: false
```

`v0.2.0` also includes opt-in LLM analysis (`tracelamp analyze --llm`, local Ollama by default with a $0.25 cap for OpenAI/Anthropic), custom TOML regex skills, and a local MCP server (`tracelamp mcp serve`) that binds `127.0.0.1` only in HTTP mode and supports `TRACELAMP_SCAN_ROOT` for stdio clients like Warp.

## Current scope and limitations in v0.2.0

- Static text analysis only: MCP configs are parsed as files, so dynamic runtime tool lists are not inspected.
- Tree-sitter AST parsing covers Python, JavaScript, TypeScript, Go, and Rust; other languages use regex fallback.
- Binary files and files larger than 1 MiB are skipped by default.
- Release binaries are not code-signed, and the crate is not published on crates.io.
- There is no hosted scan service; the local MCP HTTP server (`127.0.0.1` with host allowlist) has no authentication and is for local workflows.

## Feedback welcome

Try `v0.2.0` on a repo with agent or MCP configs and share feedback or open an issue on GitHub:

- Docs and install steps: [https://tracelamp.dev](https://tracelamp.dev)
- Release and source: [https://github.com/cdobratz/TraceLamp](https://github.com/cdobratz/TraceLamp)
