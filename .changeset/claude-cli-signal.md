---
'@pi-plugins/claude-cli': patch
---

When a signal kills Claude Code before it responds, the error shows what Claude
Code wrote to stderr, or names the signal, instead of a generic process error.
