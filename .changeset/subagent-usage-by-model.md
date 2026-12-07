---
'@pi-plugins/subagent': minor
---

Record the subagent's usage under the model it ran on, turn by turn. `/session`
now lists its cost under that model instead of "Tools/summaries", the footer
counts it while the subagent runs, and an aborted run's usage is no longer lost.
This needs pi 1.8.0 or later.
