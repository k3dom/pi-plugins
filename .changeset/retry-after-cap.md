---
'@pi-plugins/usage': patch
'@pi-plugins/webfetch': patch
'@pi-plugins/websearch': patch
---

When a rate-limited server asks to retry only after the request would have timed
out, fail right away with its response instead of waiting for the timeout.
