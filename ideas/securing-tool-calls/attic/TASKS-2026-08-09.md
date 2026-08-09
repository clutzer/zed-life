# Agent Tool Hooks — Implementation Task List

> **Context**: We added a `pre_tool_use`/`post_tool_use` external-hook seam
> to Zed's native agent, per the frozen contract in `./HOOK-FORMAT.md`
> (same directory as this file). All seven tasks below are complete on the
> `agent-tool-hooks` branch; `cargo test -p agent` is green (780 passed).
>
> **Goal**: Wire the runner into `Thread::run_tool` so every native-agent and
> MCP tool call is gated by user-configured hooks (verdicts `allow`/`deny`/`ask`,
> `updatedInput`, `additionalContext`, `block`, `updatedToolOutput`), compose
> hook verdicts with the existing `tool_permissions` lattice per HOOK-FORMAT §5,
> and ship the transcript export that gives hooks full conversation context.
>
> **Current state to migrate from**: today, tool-call policy lives entirely in
> the process — `ToolPermissionDecision::from_input` (settings rules) plus
> hardcoded security rules. Hooks add an external, ecosystem-compatible policy
> plane without weakening that lattice.

---

## Execution Order

Run these in order. Each task should be executed in a fresh Zed thread with the
indicated files attached.

When the agent makes a git commit for changes done in a task thread, the commit
message **must** reference the task that started the thread. Each prompt below
begins with a `**Task**` header (e.g. `Task 3 — Wire PreToolUse into `Thread::run_tool``)
so the agent can include it in the commit summary.

- [x] [Task 1 — Settings schema for agent hooks](#task-1--settings-schema-for-agent-hooks)
- [x] [Task 2 — Subprocess hook runner](#task-2--subprocess-hook-runner)
- [x] [Task 3 — Wire PreToolUse into `Thread::run_tool`](#task-3--wire-pretooluse-into-threadrun_tool)
- [x] [Task 4 — Wire PostToolUse result path](#task-4--wire-posttooluse-result-path)
- [x] [Task 5 — Transcript export for hooks](#task-5--transcript-export-for-hooks)
- [x] [Task 6 — Settings docs, error visibility, provenance](#task-6--settings-docs-error-visibility-provenance)
- [x] [Task 7 — End-to-end thread tests with fixture hooks](#task-7--end-to-end-thread-tests-with-fixture-hooks)

---

### Task 1 — Settings schema for agent hooks

- [x] Completed in commit `d4399a96ce`

**Files to attach**:
- `crates/settings_content/src/agent.rs`
- `crates/agent_settings/src/agent_settings.rs`

**Prompt**:
````markdown
**Task**: Task 1 — Settings schema for agent hooks

**Current deployed reality**:
- (Complete — recorded for traceability.)

**Changes to make**:
1. Added `agent.hooks`, `agent.hooks_on_error`, `agent.disable_all_hooks` to
   `AgentSettingsContent` plus `HookFailureMode`, `AgentHooksContent`,
   `HookMatcherContent`, `HookHandlerContent` content types.
2. Added compiled `AgentHooks`/`HookMatcher`/`CompiledHookMatcher`/`HookHandler`
   to `agent_settings`, with `compile_agent_hooks`, matcher semantics
   (`*`-or-empty ⇒ all; `[A-Za-z0-9_\- ,|]` ⇒ exact list; else regex), exec vs
   shell form detection, invalid-handler filtering with log lines.

**Constraints**:
- Zed snake_case settings keys; PascalCase only on the wire.

**Verification performed**:
- `cargo check -p settings_content -p agent_settings` green; full Zed app built.
````

**Rationale**: Everything depends on a compiled settings representation; landed
first and committed alone.

---

### Task 2 — Subprocess hook runner

- [x] Completed in commit `01bb484df4`

**Files to attach**:
- `crates/agent/src/hooks.rs`
- `crates/agent/src/agent.rs`

**Prompt**:
````markdown
**Task**: Task 2 — Subprocess hook runner

**Current deployed reality**:
- (Complete — recorded for traceability.)

**Changes to make**:
1. New module `crates/agent/src/hooks.rs`: `HookPayload` (Claude-compatible
   stdin JSON incl. canonical tool names, model/transcript provenance, `zed`
   extension object), `HookOutput` (stdout verdicts), `run_hook`/`run_hooks`
   (exec + shell form spawn, env scrub per HOOK-FORMAT §6, JSON stdin write,
   timeout race with kill, stdout/stderr capture, 10k stdout cap),
   `merge_pre_tool_use` (`deny > ask > allow > silence`, single-mutation loop
   guard), `merge_post_tool_use`, `matching_handlers` (matcher + dedup),
   `HookAuditRecord` (NDJSON append), `canonical_tool_name` mapping.
2. Registered `mod hooks; pub use hooks::*;` in `crates/agent/src/agent.rs`.
3. Fixed `AgentSettings` test fixture in `tool_permissions.rs` for new fields.

**Constraints**:
- Runner is runtime-agnostic (no gpui executor): timeout via sleeper-thread +
  oneshot so tests can use `futures::executor::block_on`; gpui's test
  scheduler rejects real subprocess async-io as non-deterministic.

**Verification performed**:
- 22 hooks tests pass (12 pure + 10 process-spawning); full agent suite:
  742 passed, 0 failed.
````

**Rationale**: The runner is pure mechanics, testable in isolation before any
integration risk is taken.

---

### Task 3 — Wire PreToolUse into `Thread::run_tool`

- [x] Completed (includes streaming-tool compatibility fix: skip pre-hooks for streaming tools so they receive ToolInput partials directly)

**Files to attach**:
- `crates/agent/src/thread.rs`
- `crates/agent/src/hooks.rs`
- `crates/agent/src/tool_permissions.rs`
- `crates/agent_settings/src/agent_settings.rs`
- `./HOOK-FORMAT.md`

**Prompt**:
````markdown
**Task**: Task 3 — Wire PreToolUse into `Thread::run_tool`

Hook every native-agent tool call before dispatch, per HOOK-FORMAT §4/§5.

**Current deployed reality**:
- `crates/agent/src/hooks.rs` provides a tested runner
  (`matching_handlers`/`run_hooks`/`merge_pre_tool_use`/`HookPayload`) that no
  production code calls yet.
- Tool dispatch funnels through `Thread::run_tool`
  (`crates/agent/src/thread.rs`, ~L3565); the actual `tool.run(...)` call is
  ~L3614; three call sites (L3526, L3553, L3730). Result packaging ~L3661.
- Per-tool permission checks happen *inside each tool's `run()`* via
  `ToolCallEventStream::authorize` (~L5731) → `run_authorization_loop` (~L6390),
  matching on `ToolPermissionDecision::{Allow, Deny(reason), Confirm}` returned
  by a per-tool check closure (e.g. `decide_permission_for_path`,
  `tool_permissions.rs` L253/L467/L514). The lattice is evaluated lazily inside
  the tool, not centrally in `run_tool`.
- Compiled hook settings are available at runtime as
  `AgentSettings::get_global(cx).hooks` / `.hooks_on_error` / `.disable_all_hooks`.

**Changes to make**:
1. In `Thread::run_tool`, after the restricted-worktree early-return and before
   `ToolCallEventStream` creation: if `!settings.disable_all_hooks`, build
   `HookPayload::pre_tool_use(...)` (wire fields: session/thread id, tool_use_id,
   cwd from active worktree, native tool name, tool args as JSON with absolute
   paths, model provider/id from the thread's model selection, system prompt,
   `transcript_path: None` until Task 5, `zed` provenance incl. profile id and
   remote flag), select handlers via `matching_handlers(event.matchers(&hooks),
   &canonical_tool_name(...))`, execute via `run_hooks`, merge via
   `merge_pre_tool_use`.
2. Map the merged decision onto dispatch, per HOOK-FORMAT §5 (precedence:
   hardcoded deny → hook deny → user always_deny → hook ask → user
   always_confirm → hook-allow downgrades *default-derived* Confirm only):
   - `Deny(reason)` → abort the call before `tool.run`, returning the reason as
     a structured tool-result error to the model (mirror the existing
     JSON-parse-error path, ~L3480) and surface hook provenance to the user.
   - `Ask(reason)` → force the tool's permission decision to `Confirm` (hook
     reason surfaced in the confirm card via the existing
     `ToolCallContext`/`inputs` mechanism).
   - `Allow` → downgrade a *default-derived* `Confirm` to `Allow` (never an
     explicit `always_confirm`).
   - Hook errors (already policy-resolved in `MergedPreToolUse.errors`) → map
     their policies the same way (deny ⇒ `Deny`, ask ⇒ `Confirm`); always emit
     a thread-visible notice naming the hook (`ThreadEvent`/`append` facility
     already used for other notices).
3. Implement the Allow-dowgrade/Ask-injection by carrying the pre-hook verdict
   on the `ToolCallEventStream` (or an equivalent turn-scoped slot set in
   `run_tool`) and consulting it in the authorization path; do **not** change
   the `decide_permission_*` signatures, since hook verdicts are runtime state,
   not settings. Hardcoded-security and `always_deny` semantics stay untouched
   upstream of hooks.
4. `updatedInput`: apply the single merged mutation by replacing the call's raw
   input and re-resolving the typed tool input (schema validation) before
   dispatch; if re-validation fails, return the error as a tool result. Record
   original + mutated input for audit.
5. Write one `HookAuditRecord` (NDJSON, `dirs::data_dir()/agent_hooks/audit.ndjson`
   or `paths::data_dir().join("agent_hooks/audit.ndjson")`) per invocation with
   per-hook `HookAuditEntry`s and the merged decision.
6. Gate on `hooks.is_empty()`/`disable_all_hooks` so the zero-config hot path
   adds no work.

**Constraints**:
- Do not weaken `ToolPermissionDecision::from_input` precedence or hardcoded
  deny rules; hooks layer under hardcoded rules and beside user rules, per
  HOOK-FORMAT §5 numbering (hook deny precedes user `always_deny`; hook allow
  never suppresses explicit `always_confirm`).
- Keep `run_tool` latency-neutral when no hooks are configured.
- No model-visibility of hook configuration (HOOK-FORMAT §9.5).
- All new code must compile with `cargo check -p agent` and pass
  `cargo test -p agent`(742 existing tests must stay green; new unit tests for
  the decision mapping go in `thread.rs`'s `internal_tests` or a small new test
  module).
````

**Rationale**: This is the seam's actual enforcement point; the design wrinkle
(permission checks live inside tools, not centrally) must be solved here before
PostToolUse or anything else builds on it.

---

### Task 4 — Wire PostToolUse result path

- [x] Completed

**Files to attach**:
- `crates/agent/src/thread.rs`
- `crates/agent/src/hooks.rs`
- `./HOOK-FORMAT.md`

**Prompt**:
````markdown
**Task**: Task 4 — Wire PostToolUse result path

Run hooks on successful tool results before they enter the model's context.

**Current deployed reality**:
- Task 3 wired PreToolUse into `Thread::run_tool`
  (`crates/agent/src/thread.rs`); `tool.run(...)` result packaging happens in
  the same fn (~L3661).
- `hooks.rs` provides `HookPayload::post_tool_use` (adds `tool_response`,
  `tool_response_truncated`, `duration_ms`) and `merge_post_tool_use`
  (`block_reason`, `additional_context`, `updated_tool_output`).

**Changes to make**:
1. After a successful `tool.run(...)` completes (before the result is packaged
   into the language-model tool result), if hooks are configured for
   `PostToolUse` and `!disable_all_hooks`: build
   `HookPayload::post_tool_use(...)` with the serialized result the model
   would see (truncate at 256k chars, set `tool_response_truncated`), the
   tool's wall-clock `duration_ms`, run/de-upe/spawn in parallel via
   `run_hooks`, merge via `merge_post_tool_use`.
2. Apply merged effects per HOOK-FORMAT §4.3:
   - `block_reason` → append rendered reason text to the tool-result content
     (model-visible; the original output stays visible too).
   - `additional_context` entries → appended as additional content.
   - `updated_tool_output` → replace the model-visible result shape-matched to
     the original; preserve the original in the `HookAuditRecord`.
3. Post-hook errors are non-fatal (the tool already ran): surface each as a
   thread notice via the same mechanism Task 3 used; never convert them into a
   call denial.
4. Extend the same audit record (or a second record) with post-hook entries,
   decisions, and original-vs-updated output bookkeeping.
5. Tool *errors* skip hooks (HOOK-FORMAT: PostToolUse is success-only in v0).

**Constraints**:
- No hooks when disabled; zero-config hot path unchanged.
- Original output must be recoverable from audit.
- `cargo check -p agent` and `cargo test -p agent` green; add unit tests for
  block/replace/append semantics.
````

**Rationale**: PostToolUse depends on the PreToolUse wiring (payload
construction, notice/audit plumbing) landing first; it is the secret-scrubbing
(`updatedToolOutput`) day-0 requirement.

---

### Task 5 — Transcript export for hooks

- [x] Completed

**Files to attach**:
- `crates/agent/src/thread.rs`
- `crates/agent/src/db.rs`
- `crates/agent/src/thread_store.rs`
- `crates/agent/src/hooks.rs`
- `./HOOK-FORMAT.md`

**Prompt**:
````markdown
**Task**: Task 5 — Transcript export for hooks

Provide `transcript_path` per HOOK-FORMAT §3.4.

**Current deployed reality**:
- `HookPayload.transcript_path` is currently always `None` (Task 3).
- Threads persist as `DbThread` blobs in SQLite
  (`<data_dir>/threads/threads.db`, `crates/agent/src/db.rs`), near-real-time
  via `NativeAgent::save_thread` observing thread entities
  (`crates/agent/src/agent.rs`); `Thread::to_db()` (`thread.rs` ~L1881)
  snapshots thread state. No per-thread plain-file export exists.

**Changes to make**:
1. Define the stable public export shape per HOOK-FORMAT §3.4
   (`schema_version: 1`, session/model/profile/system_prompt/messages /
   subagent_threads/sandbox_grants) as serde types in
   `crates/agent/src/hooks.rs` (or a small `transcript_export` module),
   mapping from the thread's serializable state (`to_db`-adjacent, not tied to
   `DbThread`'s internal serde).
2. Before hook spawn (Pre and Post), if any hooks are configured for the
   event: serialize the current thread through the pending call and write it
   to `<data_dir>/threads/exports/<session_id>.json`, set
   `transcript_path` accordingly; create parent dir `0700` on unix.
3. Only when hooks are configured — zero-cost otherwise.
4. Delete the export when its thread is deleted (extend
   `ThreadsDatabase::delete_thread`/`delete_threads` or the
   `ThreadStore` caller).
5. Tests: export content reflects current thread incl. latest tool call;
   no write when hooks absent; file removed on thread deletion.

**Constraints**:
- Never expose hook config in the export.
- `transcript_path` stays `null` when persistence is unavailable/embedded;
  hooks must tolerate that (contract already states this).
- `cargo check -p agent` + `cargo test -p agent` green.
````

**Rationale**: Hooks doing attribution/forensics need full history (HOOK-FORMAT
§3.1 "attribution surface"); only viable once Task 3 pins the flush-before-spawn
call site.

---

### Task 6 — Settings docs, error visibility, provenance

- [x] Completed

**Files to attach**:
- `assets/settings/default.json`
- `crates/agent_settings/src/agent_settings.rs`
- `crates/agent/src/thread.rs`
- `crates/agent_ui/`
- `./HOOK-FORMAT.md`

**Prompt**:
````markdown
**Task**: Task 6 — Settings docs, error visibility, provenance

Document `agent.hooks` and finish the user-facing surface of the seam.

**Current deployed reality**:
- `agent.hooks.*` parses and runs (Tasks 1–5) but is undocumented in
  `assets/settings/default.json` (agent section around L1132 documents
  `tool_permissions` with commented examples — mirror that).
- Hook errors are collected in merged results and logged as thread notices
  (Task 3/4) but not distinguished as hook-provenance in the confirmation UI.

**Changes to make**:
1. Add a commented `agent.hooks` example block to
   `assets/settings/default.json` (one pre hook with matcher + exec-form
   command/args + timeout/on_error; brief field docs mirroring the
   `tool_permissions` style), including `hooks_on_error` and
   `disable_all_hooks`.
2. Confirmation cards triggered by hook ask should show hook provenance
   (`[hook: <name>]`) per HOOK-FORMAT §5 step 4 — smallest UI change that
   achieves attribution (existing `ToolCallContext`/options path suggested in
   Task 3, or a label in `crates/agent_ui` near the confirm card).
3. Ensure hook `status_message` (settings field) is shown while a hook runs
   (smallest viable surface: thread inline notice/status; not a new panel).
4. Verify `disable_all_hooks` hot-reload takes effect without restart and that
   project-scope `agent.hooks` is ignored (user-scope only), per HOOK-FORMAT
   §2/§6 — add a regression test for both.

**Constraints**:
- Docs must use snake_case keys only; wire-level PascalCase names appear only
  in the hook JSON.
- UI copy follows Zed's tone (concise, actionable, no jargon).
- `cargo test -p agent` green; new UI surfaces verified by a manual build run.
````

**Rationale**: The seam is only adoptable if discoverable and if denials/asks
are attributable; kept after core wiring so docs describe working behavior.

---

### Task 7 — End-to-end thread tests with fixture hooks

- [x] Complete —13 e2e tests in `crates/agent/src/tests/hook_e2e_tests.rs`; full `cargo test -p agent` suite green (780 passed)

**Files to attach**:
- `crates/agent/src/thread.rs`
- `crates/agent/src/hooks.rs`
- `crates/agent/src/tests/mod.rs`
- `crates/agent/src/agent.rs`
- `./HOOK-FORMAT.md`

**Prompt**:
````markdown
**Task**: Task 7 — End-to-end thread tests with fixture hooks

Prove the whole seam end-to-end at the thread layer.

**Current deployed reality**:
- Tasks 3–5 wired `Thread::run_tool` for Pre/Post hooks; runner-level tests
  already cover the subprocess mechanics (`hooks.rs` 22 tests green).
- The crate's existing integration-test pattern is in `crates/agent/src/tests/`
  and `internal_tests` (fake language models driving real `Thread`s); fixture
  approaches: `AgentSettings::override_global` and `FakeLanguageModel`,
  exercised e.g. in `tool_permissions.rs` tests.

**Changes to make**:
1. Fixture hook scripts (shell form) injected via
   `AgentSettings::override_global` — cover: silent monitor; `deny`; `ask`
   downgraded to Allow only when default-derived Confirm (not when
   `always_confirm` matches); `updatedInput` mutation (including a
   second-mutation → deny case); PostToolUse `block`; PostToolUse
   `updatedToolOutput` redaction; exit-2 deny with stderr reason;
   timeout → `on_error: "deny"`; unparseable stdout → `on_error` policy.
2. Thread-level assertions per case: tool executed/skipped; model-visible
   tool-result content (deny reason, block append, redacted output);
   confirm-path reached exactly for ask/default-confirm compositions;
   audit NDJSON written with per-hook entries + merged decision.
3. Zero-config regression: with no hooks configured, identical
   thread behavior and no hook subprocesses spawned.

**Constraints**:
- Use plain `#[test]` + block_on where process-spawning is involved (gpui's
  test scheduler rejects async-io), or isolate spawn-driving in a runtime-agnostic
  harness the way `hooks.rs` process tests do.
- All pre-existing agent tests (742 at last run) must remain green.
- `cargo test -p agent` is the acceptance gate.
````

**Rationale**: Unit-tested pieces don't prove the dispatch seam itself; these
tests are the final acceptance evidence for the whole work stream.

---

## Summary of Expected Final State

After all tasks are complete, the system should behave as follows:

1. Every native-agent and MCP tool call in Zed passes through user-scope
   `agent.hooks.pre_tool_use` hooks (exec/shell subprocess, JSON stdin/stdout,
   scrubbed env, per-hook timeout, parallel cap 4, dedup); verdicts merge as
   `deny > ask > allow > silence` and compose with the `tool_permissions`
   lattice per HOOK-FORMAT §5 (hardcoded deny → hook deny → user always_deny →
   hook ask → user always_confirm → hook-allow downgrades default-Confirm only).
2. `updatedInput` mutations (single per call) re-enter validation and the
   lattice before execution; the confirmation card shows final args with hook
   provenance.
3. Successful tool results pass through `agent.hooks.post_tool_use` hooks;
   `block` reasons append to the result, `updatedToolOutput` redacts what the
   model sees (originals preserved in audit), `additionalContext` injects.
4. Hook errors are always user-visible; `on_error`/`hooks_on_error` policies map
   to allow/deny/ask deterministically; `disable_all_hooks` takes effect
   immediately.
5. Hooks receive full provenance: model provider/id, system prompt, and a
   `transcript_path` export containing the complete conversation through the
   current call; audit NDJSON records every invocation.
6. Zero-config users see zero behavior change; full agent test suite green
   (742+ existing tests plus the new seam coverage).
