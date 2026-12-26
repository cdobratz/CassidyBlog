# Groundrig: A Rust Kit for Building Bounded Agent Harnesses

*December 26, 2026 | By Cassidy Dobratz*

Putting an AI model into a real software workflow takes more than a prompt. Teams still have to wire up tools, completion checks, skills, budgets, hooks, and approval gates so automation stays predictable and safe to run against real repositories. [Groundrig](https://groundrig.github.io/Landing/) is a Rust kit built for that layer: the agent harness around a model.

Groundrig is designed for developers and engineering teams who want explicit, inspectable agent automation instead of opaque black-box scripts. Everything centers on one core crate, `groundrig-core`, which is reachable four ways:

- **Rust library (`groundrig-core`):** Embed the harness directly in Rust with `scan_path`, `build_automation`, and `run_harness`.
- **CLI (`groundrig-cli`):** A single `groundrig` binary for local scan, build, run, serve, and MCP workflows.
- **HTTP API (`groundrig-api`):** Start with `groundrig serve` or `groundrig-api`. `/health` is open, while `/v1/*` endpoints require `Authorization: Bearer` or `X-API-Key`.
- **MCP server (`groundrig-mcp`):** Start with `groundrig mcp` or `groundrig-mcp` to speak stdio via `rmcp` with tools such as `scan`, `build`, `run_workflow`, and `approve_run`.

## Scan, build, run, and install

Groundrig breaks repository automation into four explicit steps:

1. **Scan:** `groundrig scan` reads a codebase and outputs `report.md` and `report.json` with real file paths, line numbers, automation opportunities, suggested orchestration patterns, and effort or value estimates.
2. **Build:** Define a harness in `automation.yaml` with required `tasks`, `guidelines`, and `completion` gates (`file exists`, `file contains`, `file not contains`, and `command`), or build directly from a scan opportunity.
3. **Run:** Execute bounded runs with token budgets, approval modes (`auto`, `deny`, `pause`, `prompt`), and built-in tools including `read_skill`, `write_output`, `run_repo_tests`, `open_pull_request`, and `repo_snapshot`.
4. **Install:** `groundrig install` adds `AGENTS.md`, `skills/`, `.harness/`, `.github/workflows/groundrig.yml`, `groundrig.gitlab-ci.yml`, and `.githooks/pre-push` to a repository.

```bash
groundrig scan tests/fixtures/sample_app --output scan-report --provider fake
groundrig build examples/weekly-status.automation.yaml --dir builds
groundrig run builds/weekly-status --provider fake --approval auto
```

## Flexible patterns and built-in guardrails

Harnesses support four named orchestration patterns (`single-loop`, `planner-evaluator`, `fan-out-verify`, and `moe-router`) and work with `anthropic`, `openai`, `openai-compatible`, and `xai` providers, plus a deterministic `fake` provider for local testing.

Safety controls ship with the kit: approval gates, a path guard, a pre-push hook, and an OCI Dockerfile with Docker and Podman support through `scripts/container`. Built-in repository checks also keep `open_pull_request` from pushing or targeting `main` and `master`.

## Explore Groundrig

You can review the full workflow, architecture, and configuration examples on the [Groundrig project site](https://groundrig.github.io/Landing/).
