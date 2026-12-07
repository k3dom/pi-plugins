---
'@pi-plugins/usage': patch
'@pi-plugins/webfetch': patch
'@pi-plugins/websearch': patch
---

When a rate-limited server asks to retry after more than 5 seconds (usage) or 10
seconds (webfetch, websearch), fail right away with its response. Before, the
plugin waited, and a long wait ended in a timeout error instead of the rate
limit.
