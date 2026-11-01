# steiner

![Steiner screenshot](screenshot.png)

Steiner is a local-first Go coding agent with bounded context, sandboxed commands and structured tools. It helps you inspect and change a project while keeping execution and approvals under your control.

## Capabilities

- Connect [local and cloud providers and models](user-provider-and-model-setup).
- Delegate work to [sub-agents in worktrees](user-sub-agent-delegation).
- Use reusable [skills](user-skills).
- Switch between [plan and build modes](user-execution-modes).
- Run autonomous tasks with [oneshot](user-oneshot).
- Control [sandboxing and approvals](user-sandboxing).
- Inspect [usage and cache statistics](user-usage).
- Extend structured tools with [MCP](user-mcp) and [LSP](user-lsp).

## Quick start

Install with Go, or see [installation](user-installation) for release binaries:

```bash
go install github.com/luispabon/steiner/cmd/steiner@latest
```

Configure a provider and model using the [quickstart](user-quickstart), then start in your project:

```bash
steiner
```

## Safety

On Linux, commands are sandboxed by default when `bwrap` is available. The sandbox is not a confidentiality boundary, and `--unsafe` disables it. Review the [sandbox and approval rules](user-sandboxing) and [project trust](user-configuration#project-trust) before working on a project.

## Documentation

- [Quickstart](user-quickstart)
- [Manual index](docs-index)
- [Internals](internals-index)
