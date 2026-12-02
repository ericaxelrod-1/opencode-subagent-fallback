# Architecture Decision Records — `opencode_v2`

## ADR-001: Persistent `unavailableModels` Blacklist & `provider.no-route` Terminal Failover
- **Context:** Delisted or unroutable models in `fallback.json` (e.g., `openrouter/inclusionai/ling-3.2-flash:free`) can pass startup catalog checks when `fallback.json` targets are indexed. When OpenCode V2 selects such a model, it throws `SessionRunnerModel.ModelUnavailableError` (`type: "provider.no-route"`) before `SessionStep.attempt` / `onRetry` runs, terminating the turn on `idle` without failing over.
- **Decision:**
  1. Keep `initCatalog` intact, and persist runtime-discovered dead models in `unavailableModels` (24h TTL) inside `~/.config/opencode/fallback-state.json` alongside `blockedUntil`.
  2. Check `unavailableModels` at the top of `isModelAvailable()` so dead models are skipped across sessions and restarts.
  3. Map `provider.no-route` → `model_not_found` in `classifyError()`, and handle `model_not_found` errors in `onIdle` / `handleEvent` via `failoverOnTerminalError()` to blacklist the dead model, call `switchModel()`, and resume the turn via `recoveringSessions`.

## ADR-002: Circuit Breaker & Budget Accounting Across Same-Attempt Retries and Cooldown Waits
- **Context:** Two issues allowed multi-hour retry loops: (1) `onRetry` treated `attempt <= st.lastAttempt` as a new turn even when OpenCode repeated `attempt=2` on consecutive retries, wiping `st.hops` and `st.deadline` every 60s; (2) the `coolingCandidates` `next === failedKey` wait branch returned before incrementing `st.hops`; (3) `onIdle` returned on `restoreOnSuccess !== true` before calling `b.recordSuccess()`.
- **Decision:**
  1. Only trigger `new turn detected` reset in `onRetry` when `attempt < st.lastAttempt` or `(attempt === 0 && st.lastAttempt === 0)`—never on `attempt >= 2 && attempt === st.lastAttempt`.
  2. Increment `st.hops += 1` inside the `coolingCandidates` `next === failedKey` wait branch so `maxIterations` and `fallbackBudgetMs` bound cooldown waits while preserving `5986073` wait-on-cooldown behavior.
  3. Call `b.recordSuccess()` on verified completion in `onIdle` before the `restoreOnSuccess` early return.

## ADR-003: Child Subagent Watchdog Protection (`ctx.session.interrupt` Split-Brain)
- **Context:** When `runSweep` called `ctx.session.interrupt()` on a background child session after a 120s first-token timeout, OpenCode V2 transitioned the child to `idle (outcome: "interrupted")` and immediately emitted `<background-result state="cancelled">` to the parent, while `recover()` re-prompted the child 85ms later—causing duplicate re-dispatches while the original child kept running.
- **Decision:**
  1. In `runSweep`, check `ctx.session.get({ path: { id: sid } })` for `parentID`; skip `ctx.session.interrupt()` on child/subagent sessions.
  2. Treat `outcome === "interrupted"` as terminal in `isTerminalIdleMessage()` so `recover()` never resurrects an interrupted child.

## ADR-004: SSE `status_code` Extraction, `ERR_CONVERSATION_LIMIT`, and `503` Precedence
- **Context:** Providers behind UnoRouter returned `status_code=400, ***.ai input too long (ERR_CONVERSATION_LIMIT)` wrapped inside HTTP `200` SSE error chunks (falling through to `fatal`), and `503` *"Every provider for this model is busy right now"* matched `msg.includes("busy")` in `is429` before `status >= 500`.
- **Decision:**
  1. Extract embedded `status_code=NNN` from `fullText` when HTTP `status` is `undefined` or `200`.
  2. Match `"input too long"`, `"err_conversation_limit"`, `"prompt is too long"`, and `"token limit"` over `fullText` as `context_too_large`.
  3. Evaluate `status >= 500` ahead of `is429` so `503` classifies as `provider_level` rather than `transient`.

## ADR-005: Terminal `provider.no-route` Recovery, Event Stream Unwrap & Pinned-Model Rollover
- **Context:** When `onRetry` switched to a model that failed in `SessionRunner.drain` with `ModelUnavailableError` (`provider.no-route`), OpenCode skipped `experimental.idle` and emitted trailing `compaction` / `idle (outcome: "succeeded")` messages or dropped events. Additionally, `ctx.event.subscribe()` in OpenCode V2 returns `Promise<{ stream }>` rather than a synchronous `AsyncIterable`, `runSweep` blocked for `firstTokenMs` (120s) before checking `isTerminalIdleMessage()`, `initCatalog` masked unlisted `fallback.json` models as available, and the `lastSwitchedFrom` abort guard stopped retries without prompting the newly switched seat.
- **Decision:**
  1. `onIdle` scans backward within the current turn (stopping at `user` or a completed non-error `assistant` message) for `model_not_found`, deduplicated by `handledTerminalMsgIds` and `st.permFailed` / `st.seat`.
  2. `consumeEvents` awaits `ctx.event.subscribe()` and unwraps `.stream`; `handleEvent` handles `session.error` and `session.status` (`idle`) and invokes `onIdle`.
  3. `runSweep` inspects `isTerminalIdleMessage(msgs)` before checking `silence < limit` (while still honoring `pausedUntil`).
  4. `initCatalog` only indexes `fallback.json` models when `knownModelsCache` from `ctx.model.list()` / `opencode.json` is empty.
  5. The `lastSwitchedFrom` abort guard schedules a 50ms `ctx.session.prompt()` rollover onto `st.seat` after breaking the pinned old model's retry loop.
