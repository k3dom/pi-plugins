# @pi-plugins/subagent

## 0.5.2

### Patch Changes

- 5fd84b6: Bundle Effect 4.2.2 instead of 4.2.1 and build against pi 1.12.0.

## 0.5.1

### Patch Changes

- 505c2a5: Bundle Effect 4.2.1 instead of 4.2.0 and build against pi 1.10.0.

## 0.5.0

### Minor Changes

- b670388: Record the subagent's usage under the model it ran on, turn by turn. `/session`
  now lists its cost under that model instead of "Tools/summaries", the footer
  counts it while the subagent runs, and an aborted run's usage is no longer lost.
  This needs pi 1.8.0 or later.

### Patch Changes

- 83cab34: Bundle Effect 4.2.0 instead of 4.1.7 and build against pi 1.8.0.
- a348075: Include `CHANGELOG.md` in the npm package, so pi shows what changed after an
  update.
- 822ba53: When a signal kills the subagent's pi process, the result names the signal and
  keeps the output, usage and session ID collected up to then.

## 0.4.5

### Patch Changes

- 9ab3f59: Bundle Effect 4.1.7 instead of 4.1.5 and build against pi 1.7.0.

## 0.4.4

### Patch Changes

- 16e8941: Bundle Effect 4.1.5 instead of 4.1.4 and build against pi 1.6.0.

## 0.4.3

### Patch Changes

- b481122: Bundle Effect 4.1.4 instead of 4.1.2 and build against pi 1.5.2.

## 0.4.2

### Patch Changes

- bf3a5c3: Bundle Effect 4.1.2 instead of 4.0.0-rc.115 and build against pi 1.5.0.

## 0.4.1

### Patch Changes

- a72464e: Restructure the internals around Effect services, schema-decoded data and Effect's
  data modules. Behaviour is unchanged.

## 0.4.0

### Minor Changes

- a5bf0ca: Declare an output schema for `subagent` and return the run as structured content.
  Codemode scripts now receive `{ output, sessionId?, model?, toolCalls, durationMs, usage }`
  with the full, untruncated final response. Failed runs still reject with the error
  text.
- c557b04: Report subagent token usage and cost on the tool result, so pi counts both toward the
  session totals. This replaces the `message_end` hook that added only the cost to the
  next assistant message. Tool results in sessions recorded with earlier versions no
  longer show the subagent cost.

## 0.3.1

### Patch Changes

- 8a8e5c8: Bundle Effect into the extension instead of depending on it at runtime. npm could
  resolve two incompatible Effect versions into the install tree, which either failed
  to load the extension or warned `Ignoring invalid <name> config: TypeError` on every
  startup.

## 0.3.0

### Minor Changes

- 22b4612: Honour `PI_SUBAGENT_SESSION_DIR` as the directory subagent sessions are written
  to. Unset, they land in `sessions/subagents/` under pi's agent directory as
  before.

## 0.2.3

### Patch Changes

- e547137: Clarify when to delegate subtasks and that calls block until the subagent finishes.

## 0.2.2

### Patch Changes

- fc580c6: Unify how plugins run Effects at pi's promise boundary through shared
  `runTool`/`runHandler` helpers. Cancelled tools now report `Operation aborted`
  like pi's builtins, and failures surface their own message instead of a
  pretty-printed `Cause`.

## 0.2.1

### Patch Changes

- 6999b4c: Tell the agent to leave the `subagent` tool's `model` parameter alone. Its description
  advertised itself as an override defaulting to the current model, which invited callers
  to pass the model they were already running on; it now asks to be left unset unless the
  user explicitly named a different model. Behaviour is unchanged: an unset `model` still
  pins the child to the parent session's model and thinking level.

## 0.2.0

### Minor Changes

- 78917d2: Stop redrawing subagent rows while the child runs: a row now paints when the child
  reports its session id and when the run ends, instead of streaming stats and thinking
  traces that dragged pi's viewport around. Children persist a named session in
  `~/.pi/agent/sessions/subagents/`, so `pi --session <id>` opens what a subagent did.

### Patch Changes

- cb59f15: Publish the upgraded runtime and build dependencies, including Effect 4.0.0-beta.103 and Pi 0.83.0 compatibility updates.

## 0.1.7

### Patch Changes

- 87649aa: Apply Anthropic's one-hour cache TTL to the existing cache breakpoints in Claude
  subscription requests handled by `claude-oauth`, without changing API-key requests
  or requiring the process-wide `PI_CACHE_RETENTION` setting. Subagents now override
  `PI_CACHE_RETENTION` to `short` in their inherited environment so spawned pi
  instances retain the standard cache duration, including when the OAuth plugin is
  loaded in the child.

## 0.1.6

### Patch Changes

- 6234a89: Publish the upgraded runtime and build dependencies, including Effect 4.0.0-beta.100 and Pi 0.81.1 compatibility updates.

## 0.1.5

### Patch Changes

- a00078c: Surface the latest thinking summary as live status while a subagent is running.
  OpenAI/codex models emit no interim assistant text between tool calls (their
  first text block arrives only with the final message), so the UI previously
  stayed stuck on the `(running...)` fallback for the entire run.

## 0.1.4

### Patch Changes

- 7554143: Prevent long-running subagent tool rows from destabilizing terminal scrolling by
  using a static pending indicator instead of an animated spinner. Bound collapsed
  result rendering to pi's standard tool-output limits while preserving the full output
  when tool results are expanded with Ctrl+O.

## 0.1.3

### Patch Changes

- fb4d4ce: Fix spurious auto-compaction in parent sessions caused by folding subagent token
  usage into the next assistant message. pi's silent-overflow heuristic
  (`isContextOverflow`) compares `usage.input + usage.cacheRead` of the last assistant
  message against the model's context window; subagents accumulate large cumulative
  cacheRead across their turns, so sessions that spawned several subagents were
  compacted at a fraction of the real context usage. Only `cost.total` is folded back
  into the parent session now — token counts remain per-request accurate, and per-run
  subagent token stats stay visible on each tool call.

## 0.1.2

### Patch Changes

- 27b05a4: Fix subagent token/cost usage being lost from the parent session's
  cumulative stats. Usage from finished runs (including partial progress on failures)
  is now folded back into the next finalized assistant message via `message_end`, so
  the footer totals include delegated work. `totalTokens` is left untouched so
  context-window estimation stays accurate.

## 0.1.1

### Patch Changes

- b1486c1: Model subagent run failures as typed errors in the Effect error channel
  instead of folding them into the success value. `runSubagent` now succeeds only
  with the final run snapshot and fails with self-describing tagged errors
  (`SubagentStopError`, `SubagentExitError`, `SubagentNoOutputError`, or the
  underlying `PlatformError`), which the tool maps onto failed tool calls in a single
  generic handler at the usage site.
