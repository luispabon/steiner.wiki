# Internals

These pages are the current implementation reference: internal mechanics and design details. User-facing behavior belongs in the [documentation home](docs-index).

Core runtime (start with Architecture):

- [Architecture](internals-architecture)
- [Context management](internals-context-management)
- [Prompt caching](internals-prompt-caching)
- [System prompts](internals-system-prompts)
- [Sub-agent delegation](internals-sub-agent-delegation)
- [Execution modes](internals-execution-modes)
- [Sandboxing](internals-sandboxing)
- [Configuration](internals-configuration)
- [Diagnostics](internals-diagnostics)

Features:

- [Oneshot](internals-oneshot)
- [Advisor](internals-advisor)
- [MCP](internals-mcp)
- [LSP](internals-lsp)
- [ACP](internals-acp)
- [Claude subscription](internals-claude-subscription)
- [Usage dashboard](internals-usage-dashboard)
- [Desktop notifications](internals-desktop-notifications)

See [canon drift checks](maintenance-canon-drift-checks) for the maintainer checks that keep orchestration prose aligned with source and prompt consumers.
