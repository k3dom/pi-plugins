---
'@pi-plugins/claude-cli': patch
---

Fix the second request of a session failing on pi 1.6 and later with "the request does not
match the stored Thread". Pi's Anthropic message threads are now off for `claude-cli`
models, so each request sends Claude Code the whole conversation, system prompt and tools.
