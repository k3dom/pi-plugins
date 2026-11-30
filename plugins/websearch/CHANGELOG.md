# @pi-plugins/websearch

## 0.2.5

### Patch Changes

- 9ab3f59: Bundle Effect 4.1.7 instead of 4.1.5 and build against pi 1.7.0.

## 0.2.4

### Patch Changes

- 16e8941: Bundle Effect 4.1.5 instead of 4.1.4 and build against pi 1.6.0.

## 0.2.3

### Patch Changes

- b481122: Bundle Effect 4.1.4 instead of 4.1.2 and build against pi 1.5.2.

## 0.2.2

### Patch Changes

- bf3a5c3: Bundle Effect 4.1.2 instead of 4.0.0-rc.115 and build against pi 1.5.0.

## 0.2.1

### Patch Changes

- a72464e: Restructure the internals around Effect services, schema-decoded data and Effect's
  data modules. Behaviour is unchanged.

## 0.2.0

### Minor Changes

- a5bf0ca: Declare an output schema for `web_search` and return the results as structured
  content. Codemode scripts now receive `{ results: [{ title, url, content, publishedAt? }] }`
  instead of the Markdown text.

## 0.1.1

### Patch Changes

- 8a8e5c8: Bundle Effect into the extension instead of depending on it at runtime. npm could
  resolve two incompatible Effect versions into the install tree, which either failed
  to load the extension or warned `Ignoring invalid <name> config: TypeError` on every
  startup.

## 0.1.0

### Minor Changes

- 68c6816: Add the `web_search` tool. Searches run through Tavily's keyless mode with no setup;
  set `TAVILY_API_KEY` to use an API key instead. Results are returned as a Markdown
  list of title, URL, publish date and a short content excerpt.
