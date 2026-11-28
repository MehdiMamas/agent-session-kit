# Security boundaries and reporting

Agent Session Kit is in the planning stage and has not shipped a working extension.

## What it will protect

- Each process started by the extension is assigned a single Cursor window owner.
- The owner will stop its processes on close, with a separate watchdog covering abnormal termination where feasible.
- Tool and filesystem permissions will be checked separately from process lifecycle.
- History remains local by default and credentials will not be written to repository files or logs.

## What it does not protect

- Extension-owned process isolation is not equivalent to an OS sandbox.
- Git worktrees isolate source-tree changes but do not restrict arbitrary disk or network access.
- The extension does not supervise unrelated Cursor processes, Cursor Cloud Agents, or official Claude Code extension-owned processes.
- Native Windows Claude Code shell commands are unsandboxed according to Anthropic's documentation; WSL2 or an independently verified containment mechanism is required for a stronger guarantee.

## Reporting

Do not post passwords, API keys, authentication tokens, sensitive logs, or a proof-of-concept exploit in a public GitHub issue. Use GitHub's private vulnerability reporting or a private maintainer contact route if enabled; if no private channel is configured yet, request one without disclosing the vulnerability details publicly.

Detailed threat model and platform tests are tracked in the security issues.
