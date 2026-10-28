# steiner

![Steiner screenshot](screenshot.png)

A minimal, local-first Go coding agent with bounded context and sandboxed execution.

## Quick start

[Install a release binary](user-installation), then see [Getting started](user-getting-started) for the shortest local-model path. [Provider and model setup](user-provider-and-model-setup) covers provider connections and model references. [CLI reference](user-cli) covers one-shot requests, commands, and interactive controls.

## Features

- Local and cloud providers with one configuration shape, including the unofficial Claude subscription provider. See [Configuration](user-configuration) and [Claude subscription](user-claude-subscription).
- Bounded context through delegation, budgets, and compaction, with archived pre-compaction history for interactive and oneshot phase runs. See [Context management](user-context-management).
- Async sub-agents: in interactive sessions `sub_agent` and `follow_up` return an ack immediately and each result arrives later as a separate message, so you can keep talking to the orchestrator while the conversation shows a Waiting state. In async sessions, calls sharing a `group` label deliver their results together; blocking calls return per-call. See [Sub-agent delegation](user-sub-agent-delegation).
- Structured tools, optional language-server and MCP integrations. Read output omits line numbers by default; set `line_numbers: true` to include them. Bash output is previewed within `max_output_bytes`, with the output saved to a private artifact when cut (the artifact may be partial), and grep pages results with `next_offset`. See [Tools](user-tools), [LSP](user-lsp), and [MCP](user-mcp).
- Plan/build execution modes and resumable autonomous runs. See [Execution modes](user-execution-modes) and [Oneshot](user-oneshot).
- Static, read-only security audits of a diff or repository, with adversarial verification. See [Security audit](user-security-audit).
- Sandboxed commands by default. See [Sandboxing](user-sandboxing).
- Model and profile pickers on `alt+m` and `alt+p`, usable with a draft or during a run. Switching models in a conversation asks for confirmation, since it invalidates the prompt cache. See [Provider and model setup](user-provider-and-model-setup).
- Internal error log: recent TUI developer errors, shown with `alt+e` or `/errors`, with a status badge for unseen entries. Optional `internal` diagnostics stream. See [Configuration](user-configuration#diagnostics-block).
- Optional advisor, model discovery, image input, notifications, and cache statistics. See [Optional features](user-optional-features).

## Safety

Review configuration before real work. Commands are sandboxed by default on Linux, but sandboxing is not a confidentiality boundary. `--unsafe` disables the sandbox. See [Sandboxing](user-sandboxing). The first time steiner runs in a project directory, it asks you to trust that project, showing every way its `.steiner/config.yaml` would change your global config. See [Project trust](user-configuration#project-trust).

## Subscription usage dashboard

Press `ctrl+o` or run `/usage` in the interactive TUI to see rate-limit windows and spend budgets for your Codex, Claude subscription, OpenCode Go, OpenRouter, and LiteLLM accounts. Each window with enough history shows a trend toward its limit. The dashboard refreshes on open, from passive provider traffic, and after runs. See [Subscription usage dashboard](user-usage-dashboard).

## Documentation map

- [Documentation home](docs-index)
- [User documentation](docs-index#user-documentation)
- [Internals](internals-index)

## Contributing

Run `make check` before submitting changes. Contributor rules and architecture constraints are in [AGENTS.md](https://github.com/luispabon/steiner/blob/main/AGENTS.md).
