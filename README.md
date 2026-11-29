# Agent Session Kit
n[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/MehdiMamas/agent-session-kit/badge)](https://scorecard.dev/viewer/?uri=github.com/MehdiMamas/agent-session-kit)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/17262/badge)](https://www.bestpractices.dev/projects/17262)

**Window-scoped AI agent sessions and persistent history for Cursor.**

Agent Session Kit is an independent, open-source project exploring a VS Code-compatible extension that works inside **Cursor**, alongside the official **Claude Code** installation. It is designed around a clear lifecycle promise: when a Cursor window closes, every process **started and owned by this extension** stops, while chats and change history remain available for deliberate reopening.

> **Status: research and implementation planning.** No extension package or working model integration is available yet. Start with [the research](docs/research.md) and [the implementation backlog](docs/implementation.md).

## What we're building

- A per-window process supervisor with cancellation, crash recovery and no orphaned **extension-owned** agents.
- Durable, searchable local conversation history, separate from running processes.
- Honest sandbox indicators, worktree-based isolation for parallel tasks, and safe change review.
- A companion for the unmodified official Claude Code install, with no third-party Claude.ai credential collection.
- An optional fully managed agent interface **using separately billed API credentials**, subject to the architecture and policy gates.

## What this does **not** claim

- It does not replace the Cursor-native agent or add a model to Cursor's proprietary model picker.
- It cannot promise to stop arbitrary processes owned by Cursor, the official Claude Code extension, or unrelated terminals.
- Closing an owned runner means **termination**, not process suspension. Chats may be resumable; in-flight processes are not preserved.
- Git worktrees and process cancellation are not full OS security sandboxes.
- It does not turn a Claude subscription into API credits or proxy subscription credentials.

## Windows, macOS and Linux

All three are targeted. Actual OS sandbox coverage depends on the chosen backend and operating system. Anthropic documents that Claude Code shell sandboxing on Windows requires **WSL2**; native Windows execution is unsandboxed. This will be indicated explicitly.

## Project plan

1. [Research paper and evidence](docs/research.md)
2. [Architecture, phases and detailed backlog](docs/implementation.md)
3. [GitHub issues](../../issues), organized as small, testable implementation tasks.

An initial milestone is **window lifecycle + local history**, with no subscription proxy or unapproved credential integration.

## Related work

The design learns from [MehdiMamas/omnide](https://github.com/MehdiMamas/omnide), a separate Code - OSS fork project. This repository does not reuse its build pipeline or require modifications to Cursor's proprietary internals.

## Independence

Not affiliated with or endorsed by Anysphere/Cursor, Anthropic, xAI, Microsoft, or GitHub. Product names are used descriptively. See [SECURITY.md](SECURITY.md) for security boundaries.

## License

MIT. See [LICENSE](LICENSE).
