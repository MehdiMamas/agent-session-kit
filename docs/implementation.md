# Agent Session Kit - Public GitHub Issue Backlog

**Target repository:** `MehdiMamas/agent-session-kit` (new, public, MIT, separate from OmnIDE)  
**Source study:** `cursor-claude-research.md`  
**Issue style:** each item is independently actionable. Create in the order shown. Dependencies refer to the ordinal titles below; replace with real GitHub issue numbers after publication.

## Repository skeleton - create after issue 01

```text
agent-session-kit/
  README.md
  LICENSE
  SECURITY.md
  CONTRIBUTING.md
  package.json
  pnpm-lock.yaml
  tsconfig.json
  biome.json
  .github/workflows/ci.yml
  .github/ISSUE_TEMPLATE/{bug.yml,feature.yml}
  docs/
    research.md
    feasibility.md
    authentication.md
    lifecycle.md
    sandbox.md
    data-model.md
    test-matrix.md
  src/
    extension.ts
    commands/
    host/
      instance.ts
      supervisor.ts
      watchdog.ts
      process-tree.ts
    session/
      types.ts
      registry.ts
      history.ts
      migrations/
    provider/
      types.ts
      official-companion.ts
      managed-api.ts
    security/
      policy.ts
      sandbox.ts
    workspace/
      worktrees.ts
      context.ts
      checkpoints.ts
      diffs.ts
    ui/
      sidebar.ts
      webview/
    diagnostics/
  tests/
    unit/
    integration/
    e2e/
    fixtures/
```

Do not create a model-facing `managed-api.ts` implementation before issue 03 passes. The minimal viable release is issue 01 + 02 + 03 + 04 + 05 + 06 + 07 + 17: companion UI, honest history, and controlled **extension-owned** process lifecycle.

## Phase 0 - Evidence and policy

### 00 - P0 - Freeze the feature-parity contract and out-of-scope behaviors

**Why:** Cursor has proprietary agent internals and fast-moving native features. The extension needs an explicit promise that can be tested rather than “EVERY feature” without an API.

**Implementation steps**
1. Put the research paper in `docs/research.md` and add `docs/feasibility.md` with columns: feature, owner (Cursor/Claude/our extension), documented public hook, plan, confidence, release milestone, and test evidence.
2. Group the 67 features from OmnIDE v3 into native IDE, native proprietary, official Claude Code, and extension-owned. Cross-reference Cursor Grok 4.7 tools.
3. Mark proprietary Tab prediction, native Cursor model selector, native Cloud Agents, and native agent transcript mutation as **not integrated** until an actual API is demonstrated.
4. Define terms: window, chat, agent, runner, task, process group, checkpoint, worktree, sandbox. Define “close window” as *extension-owned processes only* and “pause” as *persist + terminate + later conversational resume*.
5. Document Windows 10 Home as a required environment.

**Acceptance:** no ambiguous scope items; every exposed capability has a named test and a source; README avoids “100% native Cursor parity”.
**Verification:** reviewer picks ten features at random and can identify exactly how to implement or explicitly exclude each.
**Depends on:** none.

### 01 - P0 - Scaffold a Cursor-compatible TypeScript extension

**Implementation steps**
1. Create the folder structure above with `package.json` declaring VS Code engine compatibility, `main`, activation events, commands `agentSessionKit.open`, `agentSessionKit.stopWindowAgents`, `agentSessionKit.showHistory`, and an activity-bar or secondary-side-bar view.
2. Use TypeScript strict mode, ESM/CJS packaging appropriate to the extension host, Biome linting, Vitest/node:test, and VS Code extension test harness. Add `pnpm build`, `pnpm lint`, `pnpm test`, `pnpm test:e2e` scripts.
3. Provide `activate` with disposables, a basic command, a test webview, and `deactivate` as best-effort cleanup. Do not assume `deactivate` always runs.
4. Add GitHub Actions matrix for Windows, macOS, Linux; package a VSIX as a CI artifact. Add `LICENSE`, `SECURITY.md`, `CONTRIBUTING.md`, and a third-party trademark disclaimer.
5. No Claude auth, token interception, or model calls in this issue.

**Acceptance:** install a VSIX in current Cursor and see the view; two independent windows activate without conflict; `pnpm lint`, `pnpm test`, `pnpm build` pass; packaged extension contains no secrets.
**Verification:** installation screenshot or automated extension-host log + CI matrix.
**Depends on:** 00.

### 02 - P0 - Spike real Cursor extension APIs and official Claude Code coexistence

**Implementation steps**
1. On a disposable repo in actual Cursor, probe `createWebviewViewProvider`, `workspaceState`, `storageUri`, editor selection, terminal creation/close, workspace folders, chat-related API availability and extension-host reload behavior.
2. Repeat tests with the official Claude Code extension installed, enabled, disabled and no Claude installation. Record version numbers and exact behaviors.
3. Test whether our extension can learn about, close or suspend **official Claude extension-owned** processes or read its internal conversations through supported APIs. Never read private extension storage or scrape tokens.
4. Check Cursor Open VSX install/distribution identity and command/keybinding conflicts. Document fallbacks when APIs are missing.
5. Determine if the official extension's history/rewind makes our separate history redundant in subscription companion mode.

**Acceptance:** `docs/cursor-compatibility.md` has a pass/fail table with commands/logs. It explicitly says what cannot be controlled, especially the native Cursor Agent and official Claude processes.
**Verification:** evidence from current Cursor builds on Windows plus one Unix platform; no private API monkey patch.
**Depends on:** 01.

### 03 - P0 SECURITY/GATE - Define legally supported Claude authentication paths

**Implementation steps**
1. Read Anthropic's live legal/compliance, CLI, Agent SDK, and VS Code pages; quote only short excerpts and link to full policy.
2. Define `official-companion`: user installs and signs in to the unmodified official Claude Code binary/extension through Anthropic's own UI; we never see/store OAuth credentials or impersonate that extension.
3. Define `managed-api`: user explicitly supplies their own API key into `SecretStorage` (if directly needed); provide clear metered billing notice and no subscription-billed promises.
4. Identify any proposed subscription-backed programmatic control of Claude Code SDK/CLI by a third-party UI as **blocked pending written approval**. Record request/response with Anthropic if obtained.
5. Include threat review: auth token storage, log redaction, subprocess environment, secret-containing history, and accidental telemetry.

**Acceptance:** a versioned `docs/authentication.md` names allowed/blocked paths; no custom Claude.ai login; no local credential scraping; managed runner is feature-gated if not authorized.
**Verification:** static search for prohibited token filenames and browser-login flows; manual compliance review before any model-facing PR.
**Depends on:** 00, 02.

## Phase 1 - Lifecycle and durable state

### 04 - P0 - Implement window, workspace and conversation identity plus event store

**Implementation steps**
1. Define branded types `WindowInstanceId`, `WorkspaceId`, `ConversationId`, `TurnId`, and `ProcessRecordId`; normalize URI paths without collapsing distinct worktrees.
2. Create schema in `docs/data-model.md`, migrations under `src/session/migrations/`, and transactional append-only events with monotonic sequence numbers. Use SQLite WAL or another justified transaction store in `context.globalStorageUri`.
3. Persist conversation titles/modes, turns, tool events, checkpoint refs, process identity and close reason. Do not persist provider secrets. Implement redaction and bounded retention/export.
4. Multi-window isolation: each activation receives a random window ID. Same workspace may have multiple active windows without sharing live session ownership.
5. On recovery, validate schema/version; rebuild incomplete turns as `interrupted`; preserve recorded output. Concurrent reader/writer is tested with two windows.

**Acceptance:** opening/closing 100 synthetic sessions retains order without duplicate IDs or corrupt migration; second window cannot claim a live process from first; history survives application restart.
**Verification:** crash at each write boundary and reopen; migration roundtrip; locked DB test.
**Depends on:** 01, 03.

### 05 - P0 - Build per-window process groups and controlled cancellation

**Implementation steps**
1. Implement `src/host/supervisor.ts` and per-OS process-tree abstraction; register child PID plus creation identity *before* marking it Running.
2. Windows: own a Win32 Job Object with kill-on-job-close semantics for child process trees, or document a tested fallback with limitations. Linux/macOS: own process groups with signal escalation; prevent inherited detached grandchildren from escaping ownership when possible.
3. No shell-string interpolation for program invocation; use argument arrays and sanitized environment. Support cancellation tokens and a 2-second graceful stop followed by a bounded forced kill.
4. Keep **one ownership domain per Cursor window**, not one global daemon. Never kill an unrelated Cursor terminal or another window's process.
5. Reflect `starting/running/cancelling/stopped/orphaned/error` in storage.

**Acceptance:** repeatedly spawn a child that creates grandchildren; cancel or close A and see no A descendants after deadline; B's descendants stay live. No PID-reuse false positives.
**Verification:** integration fixtures using a never-ending command, rapid start/close, Windows Job Object and POSIX process-group checks.
**Depends on:** 04.

### 06 - P0 - Survive abnormal window exit with watchdog and safe recovery

**Implementation steps**
1. Implement bounded watchdog with parent PID + creation-time validation and authenticated local heartbeat. It must not make model requests or run tools on its own.
2. On missing heartbeat or parent death, persist interruption and kill only the registered group's OS children. End watchdog once cleanup is complete.
3. Simulate extension host crash, force-kill of Cursor window, and startup during a previous crash. On restart reconcile records; never auto-resume a turn.
4. Distinguish crash, reload, explicit stop, and normal close in history. Deduplicate cleanup requests.
5. Test WSL2, process reparenting, terminal child-of-child, already-exited children, and PID recycling; report limitations when guarantees cannot be met.

**Acceptance:** 100 repeated forced-window-close tests produce zero surviving owned agents at SLA; history is intact; second window is unaffected; watchdog never remains indefinitely.
**Verification:** CI and manual OS-native process listing; fault-injection logs attached to PR.
**Depends on:** 05.

### 07 - P0 - Deliver minimal companion sidebar, history, stop and status

**Implementation steps**
1. Register a focused webview with CSP, local resources only, and typed `postMessage` protocol. UI states: no workspace, official Claude missing, ready, owned running, interrupted, error.
2. Show conversation list searchable by title/date/workspace with status badges; clicking opens stored transcript. Add explicit `Stop owned tasks` button and non-dangerous diagnostic display.
3. Include one action to open/guide the **official Claude Code extension** rather than pretending its UI belongs to us. No subscription-backed custom composer at this stage.
4. Add an accessible warning: other Cursor/Claude extension native processes and background cloud agents are **outside our scope**.
5. Restore view state after reload, but never silently restart work.

**Acceptance:** keyboard navigation, screen reader labels, dark/light themes, stop confirmation where needed, empty-state and cross-window tests.
**Verification:** video/screenshot on Cursor Windows and macOS/Linux; CSP scan and state transition tests.
**Depends on:** 02, 04, 05, 06.

## Phase 2 - Optional full managed runner, API-key route only

### 08 - P1 - Introduce a typed capability-based provider adapter

**Implementation steps**
1. Define provider methods `capabilities, start, stream, cancel, resume, dispose` and discriminated event types under `src/provider/types.ts`.
2. Provide `official-companion` adapter that only launches documented external UX and reports limited capability flags.
3. Reserve `managed-api` adapter for independently authorized, API-key-paid invocation. UI must disable unsupported features instead of silently falling back.
4. Prevent provider switching midturn; persist provider kind per conversation. Keep a versioned schema and protocol fixtures.

**Acceptance:** provider test doubles pass the same conformance suite; a subscription companion never receives an API-key composer pretending to use subscription quota.
**Verification:** type-level exhaustive tests and mocks with timeout/partial-response/error.
**Depends on:** 03, 04.

### 09 - P1 - Implement streaming runner with explicit API-key billing

**Implementation steps**
1. Use the documented supported API/Agent SDK path with a user-provided API key. Version-pin dependencies and validate message/event protocol; do not reuse consumer-subscription OAuth.
2. Stream assistant text and typed tool events with backpressure; cap queue length, redact secrets, bound output sizes, record turn IDs and provider request IDs.
3. Handle API 401/403/429, quota exhaustion, network disconnect, partial tool output, cancellation and retry without duplicate filesystem writes.
4. Persist enough metadata for conversational resume, but never assume an interrupted model inference continues byte-for-byte.
5. Add visible provider mode badge: **API-billed**. Deny calls if no user authorization/key.

**Acceptance:** realistic mock stream with 100k chunks does not freeze the webview; abort stops all owned subprocesses; replay is idempotent.
**Verification:** integration tests with mock provider; optional real API smoke test only with opt-in key and spend cap.
**Depends on:** 05, 08.

### 10 - P1 SECURITY - Map Ask, Plan and Agent to enforceable permissions

**Implementation steps**
1. Build policy engine with `Ask/read-only`, `Plan/no writes until approval`, and `Agent/approval-gated` actions. Make allowlist distinct from true OS sandbox.
2. Every file write, shell execution and external network tool passes a typed tool gate; mode switches update the gate before next action.
3. Never use “Run Everything” as default; if implemented, require conspicuous per-session confirmation and honor managed admin restrictions.
4. Block symlink escapes, outside-workspace edits, deletion and `git clean/reset` by default; classify command risk best-effort only, not as an OS security barrier.
5. Port safe property-test ideas from OmnIDE issue 19 without copying Code OSS patch internals.

**Acceptance:** Ask cannot write even via indirect tools; Plan cannot execute a write before approval; denied actions persist and are readable in history.
**Verification:** property tests with random mode transitions + adversarial shell/file cases.
**Depends on:** 08, 09.

### 11 - P1 - Implement context attachments, @-mentions and safe file reading

**Implementation steps**
1. Use public editor API for selections, current file, files/folders, diagnostics and terminal output only after explicit attachment.
2. Index workspace filenames locally; respect `.gitignore`, configured excludes and an extension-specific privacy denylist.
3. Provide `@file`, `@folder`, `@selection`, `@terminal`, and slash commands in our composer. Cap context size and display exactly what will be sent to model.
4. Resolve symlinks and remote URI schemes safely; no read outside workspace unless explicit user approval.
5. Add deterministic context serialization with source paths, line ranges, and a per-turn hash.

**Acceptance:** all mentioned resources are previewable, a secret-denied file never enters model context, and large/binary files yield a visible limitation.
**Verification:** fixtures for CRLF, unicode paths, symlinks, multi-root workspaces and long outputs.
**Depends on:** 09, 10.

### 12 - P1 - Diff review and conflict-safe patch application

**Implementation steps**
1. Capture each file's hash and in-memory dirty state before an agent proposes a change. Generate unified patches, never blind-overwrite disk.
2. Show changed-files tree with per-file/per-hunk Keep, Reject and Review. Use VS Code diff editor and documented workspace-edit APIs.
3. When the disk changed since the read, perform a three-way merge or request a manual decision; preserve user's unsaved buffer.
4. Record applied patch ID and after-hash so event replay cannot apply it twice.
5. Count and display unreviewed edits independently of conversation stop.

**Acceptance:** no clobber of unrelated changes in dirty files; per-hunk decisions produce exact expected tree; undo only affects owned edits.
**Verification:** matrix of modifications, deletions, renames, concurrent user edits and line ending changes.
**Depends on:** 10, 11.

### 13 - P1 - Checkpoints and deliberate restore without source loss

**Implementation steps**
1. Store checkpoint manifests of changed paths and hashes before each mutating turn; consider git worktree or backup blobs, not `git reset --hard`.
2. UI shows checkpoint timestamp, changed files, what would revert, and collision risks. Require confirmation before restore.
3. Restore only files modified by the selected turn lineage and only when expected after-hash matches; otherwise offer diff/manual merge.
4. Keep chat timeline separate from file states: restoring code must **not delete chat history**.
5. Put size, retention, backup and recovery limits in `docs/checkpoints.md`.

**Acceptance:** clean restore works; unrelated changes remain untouched; a conflicting restore is safely blocked; checkpoint redo and fork behavior documented.
**Verification:** seeded fixtures plus crash between checkpoint capture and patch application.
**Depends on:** 12.

### 14 - P1 - Isolated git worktree for each parallel conversation

**Implementation steps**
1. Check repository status and determine safe default: existing working tree for single non-isolated session, separate worktree for explicit isolated/parallel session.
2. Allocate unique branch names and paths under managed extension storage, not inside source tree. Validate canonical paths before removal.
3. Provide create, list, open, compare, apply, keep and archive actions. Never auto-delete uncommitted user work.
4. Handle bare repo, no git repo, submodules, git LFS, long paths on Windows and worktree cleanup collisions with Cursor's own manager.
5. Keep worktrees after window close by default; stop **processes** but persist **files**.

**Acceptance:** two agents edit same source file in separate worktrees without conflict; closing A keeps B running and preserves both worktree results.
**Verification:** tests for branch conflicts, interrupted checkout, orphan worktree and explicit cleanup with preview.
**Depends on:** 05, 12.

### 15 - P1 SECURITY - Enforce and display actual sandbox capability

**Implementation steps**
1. Specify a threat model for shell, built-in file tools, MCP, hooks, network egress, secrets, symlinks and privileged processes in `docs/sandbox.md`.
2. Detect OS and execution mode. On macOS/Linux/WSL2, use documented Claude Code sandbox for eligible commands when using official Claude; for managed runner choose supported isolation. Native Windows Claude commands are documented unsandboxed: do not display a green sandbox badge.
3. Provide capability labels: `process-contained`, `worktree-isolated`, `command-sandboxed`, `full-runner-isolated`. Only grant the last after all tools and helper processes are contained in a VM/container.
4. Enforce allowlisted paths/network at OS boundary where claimed, fail closed on startup error, require explicit consent for unsandboxed retry.
5. Build negative tests: write `../outside`, read `~/.ssh`, symlink traversal, DNS rebind/local address, child process escape, MCP file access, and secret environment leakage.

**Acceptance:** documented matrix per OS is accurate; no test escapes the claimed sandbox; unsupported Windows modes refuse privileged auto-run instead of silently broadening.
**Verification:** manual/security test logs attached to PR, with CI negative tests where sandbox backend available.
**Depends on:** 05, 10, 14.

## Phase 3 - Productization

### 16 - P2 - Parallel agents, task queue and session control

**Implementation steps**
1. Introduce per-window concurrency limit, bounded queue, per-agent worktree and process ownership.
2. UI lists running/queued/done/failed tasks, supports Stop-one and Stop-all for owned jobs, and shows how agents share context.
3. When window closes, queue becomes `cancelled`; nothing continues in the background by default. Separate opt-in remote/cloud path only if future project scope changes.
4. Prevent two agents writing same non-worktree file without lock/merge gate.

**Acceptance:** running A+B and queued C, closing window ends A/B and C never starts; all transcripts persist; other Cursor window unaffected.
**Verification:** timing and race tests; no task silently runs after close.
**Depends on:** 06, 14, 15.

### 17 - P0 - Cross-platform lifecycle and history E2E suite

**Implementation steps**
1. Create a `tests/e2e/` harness that opens an extension host/Cursor-compatible window, starts a managed dummy agent with child processes, closes/kills host and asserts termination.
2. Test graceful close, renderer reload, extension-host crash, force kill, concurrent windows, concurrent same-workspace tabs, upgrade, and corrupted storage.
3. Windows 10/11, macOS arm64/x64 and Linux x64; WSL2 path tested separately. Record process IDs with creation times to guard PID reuse.
4. Add history tests proving exact events survive and never auto-run tools after reopen.
5. Generate CI artifacts (logs, non-sensitive screenshots, failure traces) and a release gating summary.

**Acceptance:** cross-platform matrix green and repeatable; a failed process cleanup is a release blocker.
**Verification:** manual Windows 10 Home acceptance plus CI integration coverage.
**Depends on:** 04, 05, 06, 07.

### 18 - P2 - Privacy, supply chain, packaging and public release

**Implementation steps**
1. Publish transparent README: what extension owns, what it cannot stop, subscription/API billing modes, Windows sandbox caveats, and troubleshooting.
2. Audit dependencies and sign/verify VSIX artifacts where supported. Prepare Open VSX publication and documented manual VSIX install for Cursor.
3. Default telemetry off; crash reports opt-in; transcripts never uploaded by default; export/delete history controls with clear destructive confirmations.
4. Add versioned migrations, smoke tests against stable Cursor, a changelog, SPDX license headers, and automated release checks.
5. Provide minimal first-run: detect Cursor version, Claude Code installation, API option (optional), workspace, sandbox capability, no-login credential handling.

**Acceptance:** first-time Windows user can install, understand limits, start companion, stop owned process, and reopen history without reading developer docs.
**Verification:** clean-machine test and annotated release checklist; no secrets in release bundles.
**Depends on:** 00-07, 17; additional P1 features only when shipping them.

## Priority and sequencing

| Sprint / gate | Issues | Definition of done |
| --- | --- | --- |
| Research/policy | 00, 02, 03 | Native API and authentication scope proven |
| Minimal extension | 01, 04, 05, 06, 07, 17 | Window-close lifecycle + local history works |
| API-billed full agent | 08, 09, 10, 11 | Independently owned, enforceable agent turns |
| Change safety | 12, 13, 14, 15 | Review, restore, worktree and sandbox tests |
| Expansion/release | 16, 18 | Parallel tasks and public release |

**Blocking decisions to resolve before issues 08-16:** (1) Anthropic written permission for any subscription-backed custom orchestration (otherwise API key only), (2) verified Cursor public API support, (3) native Windows sandbox promise, (4) exactly which OSes are supported at launch.

## Issue writing conventions when publishing

- Labels: `priority:P0`, `priority:P1`, `priority:P2`, `type:research`, `type:feature`, `type:security`, `type:test`, `status:blocked`.
- Include `Dependencies` as links to real issue numbers after they exist.
- Keep a linked `docs/decision-log.md` for changed assumptions; no silent widening from companion into credential-routed product.
- Do not assign dates or release promises until an implementer estimates them.
