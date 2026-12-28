# @pi-plugins/webfetch

## 0.3.9

### Patch Changes

- 5fd84b6: Bundle Effect 4.2.2 instead of 4.2.1 and build against pi 1.12.0.

## 0.3.8

### Patch Changes

- 505c2a5: Bundle Effect 4.2.1 instead of 4.2.0 and build against pi 1.10.0.

## 0.3.7

### Patch Changes

- 83cab34: Bundle Effect 4.2.0 instead of 4.1.7 and build against pi 1.8.0.
- d1b16d6: When a rate-limited server asks to retry after more than 5 seconds (usage) or 10
  seconds (webfetch, websearch), fail right away with its response. Before, the
  plugin waited, and a long wait ended in a timeout error instead of the rate
  limit.
- a348075: Include `CHANGELOG.md` in the npm package, so pi shows what changed after an
  update.

## 0.3.6

### Patch Changes

- 9ab3f59: Bundle Effect 4.1.7 instead of 4.1.5 and build against pi 1.7.0.

## 0.3.5

### Patch Changes

- 16e8941: Bundle Effect 4.1.5 instead of 4.1.4 and build against pi 1.6.0.
- 16e8941: Depend on defuddle 0.19.13, which fixes an XSS through an unescaped `<title>` inside
  `<math>` (GHSA-w8hh-2cpq-9whp).

## 0.3.4

### Patch Changes

- a4ffacb: Stop defuddle's console output from writing over pi's TUI while a page converts to
  Markdown, and return an empty or plain text body served as HTML as is instead of
  failing with "Failed to convert HTML to Markdown".

## 0.3.3

### Patch Changes

- b481122: Bundle Effect 4.1.4 instead of 4.1.2 and build against pi 1.5.2.

## 0.3.2

### Patch Changes

- bf3a5c3: Bundle Effect 4.1.2 instead of 4.0.0-rc.115 and build against pi 1.5.0.
- 37c7b98: Depend on defuddle 0.19.6, linkedom 0.18.15 and turndown 7.2.5.

## 0.3.1

### Patch Changes

- a72464e: Restructure the internals around Effect services, schema-decoded data and Effect's
  data modules. Behaviour is unchanged.

## 0.3.0

### Minor Changes

- a5bf0ca: Declare an output schema for `web_fetch` and return the page as structured content.
  Codemode scripts now receive `{ content }` with the full, untruncated response body
  instead of the truncated text the model reads.

## 0.2.6

### Patch Changes

- 8a8e5c8: Bundle Effect into the extension instead of depending on it at runtime. npm could
  resolve two incompatible Effect versions into the install tree, which either failed
  to load the extension or warned `Ignoring invalid <name> config: TypeError` on every
  startup.

## 0.2.5

### Patch Changes

- 68c6816: Fail timeouts with Effect's own `Cause.TimeoutError` instead of a bespoke
  `WebFetchTimeoutError`. The message the model reads back is unchanged.

## 0.2.4

### Patch Changes

- fc580c6: Unify how plugins run Effects at pi's promise boundary through shared
  `runTool`/`runHandler` helpers. Cancelled tools now report `Operation aborted`
  like pi's builtins, and failures surface their own message instead of a
  pretty-printed `Cause`.
- 902b667: Fix a `web_fetch` timeout killing the agent's next turn (earendil-works/pi#7660):
  timeouts now fail with a real error message instead of an `undefined` one.

## 0.2.3

### Patch Changes

- cdbb644: Stop pages that carry more than one schema.org `url`, such as dblp search
  results, from printing a stack trace to stderr while converting to Markdown.

## 0.2.2

### Patch Changes

- cb59f15: Publish the upgraded runtime and build dependencies, including Effect 4.0.0-beta.103 and Pi 0.83.0 compatibility updates.
- 78917d2: Cap the collapsed result preview at five wrapped terminal rows. It previously showed
  ten source lines, which for a fetched page is ten paragraphs and wrapped to a wall of
  text.

## 0.2.1

### Patch Changes

- 6234a89: Publish the upgraded runtime and build dependencies, including Effect 4.0.0-beta.100 and Pi 0.81.1 compatibility updates.

## 0.2.0

### Minor Changes

- 6773b0a: Expose WebFetch parameter defaults through the tool schema while
  simplifying parameter descriptions.

## 0.1.1

### Patch Changes

- 6eaf295: Validate automated npm publishing via Changesets and OIDC trusted
  publishing.
