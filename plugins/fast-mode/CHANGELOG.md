# @pi-plugins/fast-mode

## 0.2.4

### Patch Changes

- 5fd84b6: Bundle Effect 4.2.2 instead of 4.2.1 and build against pi 1.12.0.

## 0.2.3

### Patch Changes

- 505c2a5: Bundle Effect 4.2.1 instead of 4.2.0 and build against pi 1.10.0.

## 0.2.2

### Patch Changes

- 83cab34: Bundle Effect 4.2.0 instead of 4.1.7 and build against pi 1.8.0.
- a348075: Include `CHANGELOG.md` in the npm package, so pi shows what changed after an
  update.

## 0.2.1

### Patch Changes

- 9ab3f59: Bundle Effect 4.1.7 instead of 4.1.5 and build against pi 1.7.0.

## 0.2.0

### Minor Changes

- 13dd3af: Add GPT-6.1 Terra, GPT-6.2 Sol and GPT-6.2 Astra to the default fast-mode models for OpenAI
  and OpenAI Codex, and drop the GPT-5.4, GPT-5.5 and GPT-5.6 models from the defaults. List
  them in `models` in `fast-mode.json` to keep fast mode on for them.

### Patch Changes

- 16e8941: Bundle Effect 4.1.5 instead of 4.1.4 and build against pi 1.6.0.

## 0.1.16

### Patch Changes

- b481122: Bundle Effect 4.1.4 instead of 4.1.2 and build against pi 1.5.2.

## 0.1.15

### Patch Changes

- bf3a5c3: Bundle Effect 4.1.2 instead of 4.0.0-rc.115 and build against pi 1.5.0.

## 0.1.14

### Patch Changes

- a72464e: Restructure the internals around Effect services, schema-decoded data and Effect's
  data modules. Behaviour is unchanged.

## 0.1.13

### Patch Changes

- c69fddc: Add GPT-6 Sol, GPT-6 Luna, and GPT-6.1 Sol to the default fast-mode models for OpenAI
  and OpenAI Codex.

## 0.1.12

### Patch Changes

- 8a8e5c8: Bundle Effect into the extension instead of depending on it at runtime. npm could
  resolve two incompatible Effect versions into the install tree, which either failed
  to load the extension or warned `Ignoring invalid <name> config: TypeError` on every
  startup.

## 0.1.11

### Patch Changes

- ec27e7e: Add GPT-6 Astra to the default fast-mode models for OpenAI and OpenAI Codex.

## 0.1.10

### Patch Changes

- fc580c6: Unify how plugins run Effects at pi's promise boundary through shared
  `runTool`/`runHandler` helpers. Cancelled tools now report `Operation aborted`
  like pi's builtins, and failures surface their own message instead of a
  pretty-printed `Cause`.

## 0.1.9

### Patch Changes

- cb59f15: Publish the upgraded runtime and build dependencies, including Effect 4.0.0-beta.103 and Pi 0.83.0 compatibility updates.

## 0.1.8

### Patch Changes

- 6234a89: Publish the upgraded runtime and build dependencies, including Effect 4.0.0-beta.100 and Pi 0.81.1 compatibility updates.

## 0.1.7

### Patch Changes

- 4a50495: Render the fast-mode indicator and the speed measurements on one shared status
  line above the editor — tokens/sec and TTFT flush left, fast mode flush right —
  instead of each plugin stacking its own widget row. Both segments are dimmed
  uniformly by the shared status line so they read as a single themed row.

## 0.1.6

### Patch Changes

- 4278f53: Show the active fast-mode indicator as a dim `[fast mode]` widget right above the
  editor via `ctx.ui.setWidget`, replacing the previous footer-override hack that
  re-rendered pi's built-in footer to append a `• fast` suffix. Pi still only supports
  fully replacing the footer, so the widget API is the sanctioned, much simpler way to
  surface the state.

## 0.1.5

### Patch Changes

- 321b296: Prevent the active fast-mode footer from crashing on pi 0.80.10 by adapting the
  footer's model runtime access to the extension model registry.

## 0.1.4

### Patch Changes

- 1687714: Restore Pi 0.80.10 compatibility by using the current model-registry credential APIs
  and removing the retired bare GPT-5.6 alias from fast-mode defaults.

## 0.1.3

### Patch Changes

- bbfcedf: Enable fast mode by default for the GPT-5.6 Sol, Terra, and Luna models on OpenAI and
  OpenAI Codex, including OpenAI's `gpt-5.6` alias.

## 0.1.2

### Patch Changes

- e82b1c2: Render the active `fast` indicator inline on the footer's model line — as
  a dim `• fast` after the effort level — instead of on a separate, undimmed status
  row. Reuses pi's built-in footer via a live view over the extension context and
  appends the suffix flush against the right edge, so it matches the surrounding gray
  and stays right-aligned across resizes and effort changes.

## 0.1.1

### Patch Changes

- 4ff4dc1: Import `NodeServices` from its deep subpath instead of the
  `@effect/platform-node` barrel, so loading the extension no longer eagerly
  evaluates `NodeRedis` and crashes with `Cannot find module 'ioredis'` when the
  optional `ioredis` peer dependency is absent.
