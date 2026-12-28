# @pi-plugins/claude-oauth

## 0.3.17

### Patch Changes

- 5fd84b6: Bundle Effect 4.2.2 instead of 4.2.1 and build against pi 1.12.0.

## 0.3.16

### Patch Changes

- 505c2a5: Bundle Effect 4.2.1 instead of 4.2.0 and build against pi 1.10.0.

## 0.3.15

### Patch Changes

- 83cab34: Bundle Effect 4.2.0 instead of 4.1.7 and build against pi 1.8.0.
- a348075: Include `CHANGELOG.md` in the npm package, so pi shows what changed after an
  update.

## 0.3.14

### Patch Changes

- 9ab3f59: Bundle Effect 4.1.7 instead of 4.1.5 and build against pi 1.7.0.

## 0.3.13

### Patch Changes

- 16e8941: Bundle Effect 4.1.5 instead of 4.1.4 and build against pi 1.6.0.

## 0.3.12

### Patch Changes

- b481122: Bundle Effect 4.1.4 instead of 4.1.2 and build against pi 1.5.2.

## 0.3.11

### Patch Changes

- bf3a5c3: Bundle Effect 4.1.2 instead of 4.0.0-rc.115 and build against pi 1.5.0.

## 0.3.10

### Patch Changes

- eb56b04: Deprecate the package in favour of `@pi-plugins/claude-cli`, which sends requests
  through the official Claude Code CLI. The README explains how to switch.

## 0.3.9

### Patch Changes

- a72464e: Restructure the internals around Effect services, schema-decoded data and Effect's
  data modules. Behaviour is unchanged.

## 0.3.8

### Patch Changes

- d51b022: Update Claude Code compatibility to 2.1.280 for Opus 5.5.

## 0.3.7

### Patch Changes

- a152365: Stop promoting cache markers to a one-hour TTL. Pi 0.86 schedules cache warming from the retention it resolved itself, so the override caused redundant warm requests; retention now follows `PI_CACHE_RETENTION`.
- a152365: Remove pi identity from the `<docs>`-wrapped documentation section and from the mid-conversation `role: "system"` messages Pi 0.86 sends to newer Claude models.

## 0.3.6

### Patch Changes

- 8a8e5c8: Bundle Effect into the extension instead of depending on it at runtime. npm could
  resolve two incompatible Effect versions into the install tree, which either failed
  to load the extension or warned `Ignoring invalid <name> config: TypeError` on every
  startup.

## 0.3.5

### Patch Changes

- 0b22ae0: Preserve Pi's request-specific Anthropic beta features when applying Claude Code OAuth headers, including the per-turn effort and thinking-binding betas added in Pi 0.85.0.

## 0.3.4

### Patch Changes

- 9f4b62b: Preserve Pi's model-specific output limits on OAuth requests instead of replacing them with a fixed Claude Code ceiling.

## 0.3.3

### Patch Changes

- 65398ce: Update Anthropic OAuth requests to match Claude Code 2.1.251's local-agent headers, identity, metadata, payload fields, attribution, and canonical request attestation while leaving API-key requests untouched.

## 0.3.2

### Patch Changes

- 4729199: Allow Pi 0.84.3's server-side Anthropic fallback requests by including their required beta header.

## 0.3.1

### Patch Changes

- cb59f15: Publish the upgraded runtime and build dependencies, including Effect 4.0.0-beta.103 and Pi 0.83.0 compatibility updates.

## 0.3.0

### Minor Changes

- 87649aa: Apply Anthropic's one-hour cache TTL to the existing cache breakpoints in Claude
  subscription requests handled by `claude-oauth`, without changing API-key requests
  or requiring the process-wide `PI_CACHE_RETENTION` setting. Subagents now override
  `PI_CACHE_RETENTION` to `short` in their inherited environment so spawned pi
  instances retain the standard cache duration, including when the OAuth plugin is
  loaded in the child.

## 0.2.2

### Patch Changes

- 6234a89: Publish the upgraded runtime and build dependencies, including Effect 4.0.0-beta.100 and Pi 0.81.1 compatibility updates.

## 0.2.1

### Patch Changes

- 4a50495: Remove Pi's generated documentation section from sanitized Anthropic OAuth system prompts instead of relabeling it as Claude Code documentation.

## 0.2.0

### Minor Changes

- 0a30b41: Add `claude-oauth` plugin: makes pi's Anthropic OAuth requests match the
  current Claude Code client so OAuth login works correctly.
