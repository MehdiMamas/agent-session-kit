# Cursor + Claude Code: Feature Parity, Isolation, and a Practical Extension Architecture

**Research and implementation decision paper | 28 November 2026 | Prepared for Mehdi Mamas**

> **Bottom line.** Keep Cursor as the editor, use the official Claude Code installation wherever subscription access is needed, and build a separate VS Code-compatible extension for capabilities that can legally and technically be implemented. Do **not** promise that third-party code can inject a Claude subscription into Cursor's proprietary native model picker or reproduce every Cursor service. Build a narrowly owned per-window runner and durable history first; make full custom agent orchestration an API-key-backed option, pending the authentication policy gate.

## Abstract

The proposed project replaces the *OmnIDE editor fork* with a *Cursor extension*. It seeks the practical experience users associate with Cursor's Grok-powered agents: agentic file editing, terminal execution, context gathering, changes review, checkpoints, plans, tools, and fast chat navigation. Its distinguishing feature is stricter **window-scoped lifecycle behavior**: a closed Cursor window must leave no extension-owned agent or terminal process running, while keeping conversation records and worktrees available for deliberate reopening.

Three findings shape the plan. First, Grok's coding experience in Cursor is a product of **the Grok model plus Cursor's agent harness and tools**, rather than special abilities an extension can automatically inherit [1][2]. Second, Claude Code's official editor extension already offers many desired features, notably history, checkpoints, review, and interrupted-step recovery [3]; a companion should avoid needless duplication. Third, Anthropic distinguishes the permitted operation of an unmodified, user-authenticated Claude Code binary from third-party products that route use through subscription credentials; a custom Claude Agent SDK application should use API-key authentication unless Anthropic explicitly approves a different arrangement [4].

## 1. Research methodology and evidence boundaries

- Reviewed official product documentation for Cursor, Claude Code, and the public VS Code extension API on 28 November 2026.
- Inspected the public [OmnIDE repository](https://github.com/MehdiMamas/omnide), its README, patch inventory, current issues, and v3 feature inventory (67 reference features). The linked Claude artifact loaded in Mehdi's signed-in browser and showed 316 blueprint artboards, which corroborate that the design work exists; this is **not** a claim that all 316 artboards are production implementations.
- Used the distinction **verified official API / documented behavior / design hypothesis**. Feature claims about Cursor's internal non-public APIs are not presented as established facts.
- This is an engineering research paper, not a legal opinion. If a commercial/public product depends on subscription-authenticated orchestration, obtain written confirmation from Anthropic.

## 2. What “Grok in Cursor” actually provides

As of the research date, Cursor documents Grok 4.7 as a model in its agent environment. Cursor adds a tool harness providing repository search, file reading and editing, shell command execution, web search, browser interaction, image generation, question-asking, and rule retrieval [1]. Cursor's agent also exposes the following UX [2][5][6][7]:

| Capability cluster | Cursor behavior to benchmark | Who supplies it? |
| --- | --- | --- |
| Agent conversation | Agent, Ask, Plan, Debug; tool cards; streaming; steer, queue, stop | Cursor agent harness and UX |
| Code changes | Multi-file edits, diff review, changed-file list, keep/reject, checkpoints | Cursor agent harness and editor |
| Code context | Workspace search, references, attached files, mentions, rules, skills | Cursor editor and agent |
| Terminal | Background command execution, output, approval policy and secure sandbox | Cursor local tools and security layer |
| Coding assistance | Inline selection workflows, Tab completion / next edit prediction | Separate native Cursor features |
| Extended tools | Browser, web, image generation, MCP and subagents | Cursor tool integrations |
| Parallelism | Multiple agents, git worktrees, cloud agents, isolated environments | Cursor agent infrastructure |
| Standard IDE | Explorer, language servers, debugger, version control, editor search, tabs | Cursor/VS Code foundation |
| Model experience | Grok 4.7, effort levels, model switching, billing and routing | Cursor-hosted model catalog |

Important consequence: **selecting Grok in native Cursor is not simply providing an API key and inheriting all Cursor behaviors.** Its tools and orchestration belong to the host product. The public extension surface must be measured independently.

### Cursor sandbox is real security enforcement, not just a closed terminal

Cursor's current Run Modes documentation describes Auto-review, Allowlist, and Run Everything; the sandbox can restrict filesystem and network access for eligible local terminal commands, with platform-specific enforcement [5]. Git worktrees are a different mechanism: they isolate *working directories and file changes*, not process privileges or network reachability [6]. Cloud Agents run on dedicated remote machines and continue independently of the local window [7].

An extension should not call a git worktree an operating-system sandbox. Nor should it assert that Cursor's private sandbox is automatically applied to extension-spawned processes.

## 3. What the official Claude Code integration already does

Claude Code provides its own VS Code extension with an interactive panel, selection awareness, file/context attachments, permissions, diff review, search and resume of local sessions, checkpoints, multiple conversations, and continuation following reload [3]. In particular:

1. Session history can resume conversations and includes collision handling when one is open in another process.
2. After a window reload, a previous editor-tab conversation may be reopened; interrupted steps can continue under documented age and version conditions.
3. Claude Code already has CLI session resume flags and local history [8].
4. Its Bash sandbox is off by default; it applies only to shell commands and their subprocesses, while built-in file tools, hooks, MCP servers, and helper processes can run outside that boundary [9].
5. On **native Windows**, Claude Code documents shell commands as **unsandboxed**. Its OS sandbox works on macOS, Linux, and **Windows through WSL2** [9].

The requested rule “close a Cursor window and kill everything in it, while keeping chat history” is **stricter** than the official extension's reload-continuation semantics. A product must either (A) remain a companion to the official extension, accepting that it cannot reliably kill processes it did not spawn, or (B) own a separate runner and explicitly enforce lifecycle semantics. Option B gives stronger control, but custom Claude invocation under a subscription needs the policy analysis below.

## 4. Authentication and product-policy gate: do not skip

Anthropic's current legal/compliance page makes four material distinctions [4]:

- An end user may authenticate to the **unmodified Claude Code** binary with their own qualifying subscription through Anthropic's flow.
- Developers building integrations or Agent SDK products are directed toward **API-key or supported cloud-provider credentials**.
- A third-party product cannot create a custom Claude.ai login, harvest session tokens, or route inference through subscription credentials on behalf of users.
- Offering Claude Code inside a product may trigger commercial terms and conditions, even when the user authenticates independently.

### Recommended dual-path product design

| Path | User authentication | What can ship | Honest limitation |
| --- | --- | --- | --- |
| **A. Subscription companion (preferred initial path)** | User signs in through the official, unmodified Claude Code CLI / extension | Workspace UX, launch/open convenience, independent session *index*, explicit isolation of processes **we own**, worktree tooling and diagnostics | Cannot control or guarantee shutdown of official extension-owned processes or turn it into Cursor's native Grok agent |
| **B. Managed agent runner (full UX, conditional)** | User-supplied Anthropic API key or other approved provider auth | Dedicated chat UI, controlled subprocess, streaming, permission broker, checkpoints, exact lifecycle | API usage billed separately; not funded by Claude consumer subscription |
| **C. Subscription-powered custom Agent SDK harness** | Consumer subscription | **Do not implement without written approval** | Current policy does not authorize a third-party custom subscription router |

The issue backlog makes completion of this decision gate a dependency of every model-facing feature.

## 5. Feasibility matrix

Legend: **Reuse** = Cursor/official extension already gives it; **Build** = documented extension facilities suffice for our own UI; **Probe** = test real Cursor compatibility; **No native hook** = do not claim integration with proprietary internal feature.

| User request | Feasibility | Plan |
| --- | --- | --- |
| Stay in actual Cursor | **Reuse** | VS Code-compatible extension; test Cursor versions and Open VSX path [10]. |
| Claude subscription | **Reuse with gate** | Official unmodified Claude Code sign-in, no credential forwarding [4]. |
| Grok-like agent chat | **Build, API-key path** | Webview sidebar + typed extension host protocol; official Claude pane remains available for subscription [3][11]. |
| Agent / Ask / Plan | **Build with limitations** | Explicit permission-mode mapping and read-only enforcement; no fake protections. |
| Streaming tool cards and terminal | **Build** | Own process and stream parser, output throttling, scoped terminal/pty. |
| File selection, @mentions, references | **Build** | VS Code editor/workspace APIs; no covert reading of excluded secrets. |
| Multi-file edits + review | **Build** | Hash-checked patches with preview and accept/reject. |
| Chat history | **Build** | Append-only local store per workspace + per-window session IDs, indexed searchable. |
| Checkpoints, rewind | **Build, limited** | Worktree/snapshot-based changes; never touch unrelated dirty files. |
| Kill window-owned processes on close | **Build and verify** | Managed process trees and independent watchdog; abrupt-crash tests on 3 OSes. |
| Pause a running process then shut it down | **Not literally compatible** | Record an interrupted state; terminate safely; offer **resume conversation**, not process continuation. |
| True OS sandbox | **Build/Reuse conditionally** | Claude built-in Bash sandbox on macOS/Linux/WSL2; stronger container boundary separately; native Windows untrusted commands remain a blocker [9]. |
| Cursor Tab prediction and next-edit | **No native hook** | Leave Cursor's native Tab enabled; never promise to replace it. |
| Inject Claude into Cursor's proprietary model picker | **No documented hook** | Own panel or official Claude Code extension; never advertise native replacement. |
| Cursor Cloud Agents / Automations | **External service** | Keep Cursor cloud intact. Local owned sessions explicitly stop on close, unlike clouds. |
| Browser and image generation | **Probe/optional** | Tool-specific integrations requiring their own permissions and providers. |
| Multiagent parallel work | **Build later** | One bounded worktree/process tree per agent; window closes all descendants. |

## 6. Proposed architecture

```
Cursor window (VS Code extension host)
  ├─ Extension commands, sidebar, settings, editor context
  ├─ Session registry: window_instance_id, workspace_id, conversation_id
  ├─ Local store: append-only events + session metadata + checkpoint refs
  └─ Per-window lifecycle supervisor
       ├─ managed CLI / agent runner, owned by this window only
       ├─ terminal subprocess trees with OS process-group / Job Object
       ├─ watchdog: parent-death, heartbeat timeout, forced cleanup
       └─ optional git worktree per conversation

External and intentionally NOT owned:
  Cursor native agents, Cursor Cloud Agents, unrelated terminals,
  official Claude Code extension-owned processes, other windows.
```

### Window-close contract

1. Every process spawned by our extension registers **PID, creation time, parent group, window ID, workspace ID** before entering Running state.
2. Graceful stop requests cancellation, stops new writes, records an interruption, flushes history, then escalates to a forceful **group/tree termination** if necessary.
3. A watchdog survives abnormal extension-host exits long enough to detect parent death/heartbeat timeout and kill that window's known process tree. It must never become a permanently running agent daemon.
4. A different Cursor window, even on the same repository, retains its own window ID and is not killed.
5. On reopening: show the transcript and interrupted marker; restart only after explicit user action. Check file state before any resume or re-apply.
6. Crash or power failure is not guaranteed to leave a live watchdog; on next startup, reconcile stale process records using OS PID identity checks before cleanup. Never kill an unrelated recycled PID.

**Testable guarantee:** “On tested local platforms, closing or crashing a window leaves no extension-owned agent or tool processes running beyond the bounded cleanup deadline.” It does **not** say “kill every process Cursor ever launched.”

### History data model

```
workspaces(id, normalized_uri, repository_identity)
windows(id, workspace_id, opened_at, closed_at, close_reason)
conversations(id, workspace_id, title, mode, agent_provider, created_at)
turns(id, conversation_id, state, created_at, completed_at)
events(id, turn_id, seq, type, payload_ref, timestamp)
processes(id, window_id, turn_id, pid, os_identity, status)
checkpoints(id, conversation_id, turn_id, base_hash, manifest_ref)
worktrees(id, conversation_id, canonical_path, git_ref, status)
```

Use a single-writer or robust transaction strategy; WAL-based SQLite is a viable local implementation. Encrypt tokens only in secure OS credential storage; ideally do **not** store any provider tokens at all. Put logs under extension storage, not in a repository. Use size limits, retention/export controls, and avoid saving raw secrets from tool outputs.

## 7. Sandbox and security model

**Three boundaries must not be confused:**

1. **Lifecycle boundary:** window owns process tree; kill it on close. Stops compute but does not limit filesystem/network access.
2. **Working-copy boundary:** one git worktree per conversation or task. Reduces accidental code conflicts but is not security isolation.
3. **OS security boundary:** sandbox/container/VM explicitly restricts write paths, file reads and network. Requires platform-specific implementation and verification; Claude Code's built-in sandbox excludes several tool categories [9].

Windows 10 Home must be a first-class test target. For true shell isolation, recommend **WSL2-backed Claude runner** initially; the extension should detect and clearly display “native Windows: process isolation only / commands not OS-sandboxed” until a separate Windows enforcement design is demonstrated. No silent fallback from sandboxed to unrestricted execution.

## 8. Build versus reuse from OmnIDE

The public OmnIDE repo contains real evidence of work, not just design mockups: Code OSS pinning and build scripts, patched agent-host scaffolding, run-policy tests, SHA-256 checks, and a detailed permissions issue [12][13].

**Reuse as design/test material:** v3 feature matrix, UI interactions, permission and safety invariants, state-machine logic, test scenarios, version-gated behavior, and case studies.

**Do not transplant directly:** Code OSS core patches, internal Cursor-specific assumptions, branding, upstream build pipeline, unverified SDK authentication path, or private/proprietary UI assets. An extension cannot assume access to the patched host internals that OmnIDE owns.

## 9. Milestones and stop/go gates

| Gate | Concrete exit check |
| --- | --- |
| **G0. Legal + Cursor API proof** | Written auth decision; running spike inside actual Cursor; identify all unavailable APIs. |
| **G1. Lifecycle MVP** | Two simultaneous windows, two child trees; closing one kills only its own; history persists. |
| **G2. Subscription companion** | Official Claude Code install detection + launch guidance; no credential handling; no false promise of third-party agent replacement. |
| **G3. Full managed runner (API key)** | Streaming, permissions, Ask/Plan/Agent, diff review, checkpoints, restoration. |
| **G4. Sandbox** | Threat-model tests on macOS/Linux/WSL2; denied filesystem/network escape, no unsandboxed retry without approval. |
| **G5. Public release** | Cross-platform CI, signed package path where appropriate, privacy/security review and reproducible install. |

### High-value adversarial tests

- Close window during an infinite shell loop; all descendants exit within SLA.
- Simulate extension-host crash, force-kill, and OS reboot; no unowned PID is terminated.
- Open same workspace in two windows; close A, B stays live with distinct history.
- Crash between an edit and event-store flush; reconnect without applying edits twice.
- A file changes externally after checkpoint; restore refuses or prompts rather than clobber.
- WSL2 unavailable; UI explicitly labels unsandboxed execution and defaults to refusal of risky commands.
- Permission-denied and token-expired errors never trigger automatic escalation to unrestricted access.
- A prompt containing a secret is never copied into public GitHub issues, crash reports or analytics.

## 10. Recommendation and immediate next step

**Create a separate public repository**, suggested name **`MehdiMamas/agent-session-kit`**, not a fork of OmnIDE. Start with a truthful README, a feasibility matrix, a security/lifecycle specification and detailed ordered issues. Work on the extension only after the **G0 legal + API probe** is passed. The project can still provide value as a local session-management companion even if Anthropic does not approve subscription-backed third-party orchestration.

## Primary sources

1. [Cursor Grok 4.7 model and tools](https://prod.cursor.com/docs/models/grok-4-7)
2. [Cursor Agent overview](https://cursor.com/docs/agent/overview)
3. [Claude Code in VS Code: history, checkpoints, and reload behavior](https://code.claude.com/docs/en/vs-code)
4. [Anthropic Claude Code legal and compliance](https://code.claude.com/docs/en/legal-and-compliance)
5. [Cursor Run Modes and sandbox](https://cursor.com/docs/agent/security/run-modes)
6. [Cursor worktrees](https://cursor.com/docs/configuration/worktrees)
7. [Cursor Cloud Agents](https://cursor.com/docs/cloud-agent)
8. [Claude Code CLI reference](https://code.claude.com/docs/en/cli-reference)
9. [Claude Code sandbox](https://code.claude.com/docs/en/sandboxing)
10. [Cursor extensions](https://cursor.com/help/customization/extensions)
11. [VS Code extension APIs, webviews and storage](https://code.visualstudio.com/api/extension-guides/webview)
12. [OmnIDE public repository](https://github.com/MehdiMamas/omnide)
13. [OmnIDE permissions implementation discussion](https://github.com/MehdiMamas/omnide/issues/19)
14. [VS Code extension API reference](https://code.visualstudio.com/api/references/vscode-api)

---

*Confidence and caveat:* The API and security findings are grounded in linked first-party documents. Specific cross-version behavior in Cursor, especially whether an extension can affect native agent panels or predict window shutdown in every failure scenario, requires instrumented experiments. The milestone plan intentionally records such items as tests, not promises.
