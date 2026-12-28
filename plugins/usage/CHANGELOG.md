# @pi-plugins/usage

## 0.8.7

### Patch Changes

- 5fd84b6: Bundle Effect 4.2.2 instead of 4.2.1 and build against pi 1.12.0.

## 0.8.6

### Patch Changes

- 505c2a5: Bundle Effect 4.2.1 instead of 4.2.0 and build against pi 1.10.0.

## 0.8.5

### Patch Changes

- 83cab34: Bundle Effect 4.2.0 instead of 4.1.7 and build against pi 1.8.0.
- d1b16d6: When a rate-limited server asks to retry after more than 5 seconds (usage) or 10
  seconds (webfetch, websearch), fail right away with its response. Before, the
  plugin waited, and a long wait ended in a timeout error instead of the rate
  limit.
- a348075: Include `CHANGELOG.md` in the npm package, so pi shows what changed after an
  update.

## 0.8.4

### Patch Changes

- 9ab3f59: Bundle Effect 4.1.7 instead of 4.1.5 and build against pi 1.7.0.

## 0.8.3

### Patch Changes

- 16e8941: Bundle Effect 4.1.5 instead of 4.1.4 and build against pi 1.6.0.

## 0.8.2

### Patch Changes

- b481122: Bundle Effect 4.1.4 instead of 4.1.2 and build against pi 1.5.2.

## 0.8.1

### Patch Changes

- bf3a5c3: Bundle Effect 4.1.2 instead of 4.0.0-rc.115 and build against pi 1.5.0.

## 0.8.0

### Minor Changes

- dffa2c8: Read the limits of `claude-cli` models from Claude Code's login, the account those
  requests are billed to, instead of pi's Anthropic login. The widget now shows the right
  account after switching accounts in Claude Code, and pi needs no Claude sign-in of its
  own. With the `claude-cli` provider loaded, `/usage` adds a Claude Code section and
  leaves out the Claude section unless pi has its own Claude sign-in. Claude Code's login
  is only read, never renewed, and on macOS, where it lives in the Keychain, it is not
  read yet.

## 0.7.3

### Patch Changes

- d51dc22: Show the Claude usage widget for models of the `claude-cli` provider too. The limits
  still come from pi's Anthropic login, so it should use the same account as the
  `claude` CLI.

## 0.7.2

### Patch Changes

- a72464e: Restructure the internals around Effect services, schema-decoded data and Effect's
  data modules. Behaviour is unchanged.
- a72464e: Accept epoch-second reset times in every Claude usage window, not only in the
  unified limits, instead of failing the Claude section. A malformed `usage-report`
  entry in a session now renders nothing instead of breaking the renderer.

## 0.7.1

### Patch Changes

- 8a8e5c8: Bundle Effect into the extension instead of depending on it at runtime. npm could
  resolve two incompatible Effect versions into the install tree, which either failed
  to load the extension or warned `Ignoring invalid <name> config: TypeError` on every
  startup.

## 0.7.0

### Minor Changes

- 733c133: Show the account email in the Claude and OpenAI Codex section headings of the
  `/usage` report, and the Claude plan tier (e.g. Max 5x, Max 20x, Pro).

## 0.6.0

### Minor Changes

- 3bfd320: Render the `/usage` report in the chat like pi's built-in `/session` output: a bold
  heading, dim labels, and one section per provider instead of a dim notification.
  The report is stored as a session entry, so it stays in the transcript and is
  never sent to the model.

## 0.5.1

### Patch Changes

- e319f6c: Show minutes in the widget's reset countdown so `2h1m` and `2h55m` are no longer both displayed as `2h`.

## 0.5.0

### Minor Changes

- 11e0893: Report Z.ai / Zhipu GLM Coding Plan usage in `/usage` and the status-line widget.

## 0.4.2

### Patch Changes

- 9096d75: Drop the widget's background refresh; it hit the usage endpoints' rate limits and
  often left the widget empty. It refreshes at most every 30 seconds on session
  start, model select and `agent_settled` again.

## 0.4.1

### Patch Changes

- a03d03b: Fix crash when a usage API request times out: errors without a string `message` (e.g. `Cause.TimeoutError`) failed `UsageServiceError`'s schema validation.

## 0.4.0

### Minor Changes

- 6ce597c: Keep the usage widget current while a session sits idle: it now repaints every
  minute and refetches every 5 minutes, backing off when a provider keeps failing.
  Refreshes also moved from `agent_end` to `agent_settled` and skip the 30s floor
  there, so the numbers shown right after a turn are the post-turn ones.

## 0.3.2

### Patch Changes

- fc580c6: Unify how plugins run Effects at pi's promise boundary through shared
  `runTool`/`runHandler` helpers. Cancelled tools now report `Operation aborted`
  like pi's builtins, and failures surface their own message instead of a
  pretty-printed `Cause`.

## 0.3.1

### Patch Changes

- cb59f15: Publish the upgraded runtime and build dependencies, including Effect 4.0.0-beta.103 and Pi 0.83.0 compatibility updates.

## 0.3.0

### Minor Changes

- db02f56: Show when each rate-limit window resets in the status-line widget, as a compact
  single-unit countdown after the percentage
  (`5h ██░░░ 42% (2h) · wk █░░░░ 17% (4d)`).

## 0.2.0

### Minor Changes

- f12639f: Add a status-line widget showing the active provider's session and weekly rate
  limits as compact progress bars (e.g. `5h ██░░░ 42% · wk █░░░░ 17%`). The widget
  refreshes in the background on session start, model select, and agent end
  (throttled to 30s), reuses data fetched by `/usage`, and can be disabled with
  `"showWidget": false` in `<agent-dir>/extensions/usage.json`.

## 0.1.3

### Patch Changes

- 17b573d: Group provider sections by severity into a single info and a single warning message, since the UI only shows one message per severity and all-success runs previously displayed only the last provider

## 0.1.2

### Patch Changes

- 9f4e439: Emit one notification per provider so successful providers report as info and failed providers as warnings, instead of a single combined message

## 0.1.1

### Patch Changes

- 1687714: Restore Pi 0.80.10 compatibility by using the current model-registry credential APIs
  and removing the retired bare GPT-5.6 alias from fast-mode defaults.
