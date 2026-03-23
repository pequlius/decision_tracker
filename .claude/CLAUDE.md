# Project Instructions
## Design Decision Tracking
This project uses an automated design decision tracker. After every completed agent
task or git commit, the design-decision-tracker agent should be invoked to review
what changed.
### When to invoke design-decision-tracker
- Immediately after any agent completes a substantial task
- After every git commit (also triggered automatically via post-commit hook)
- When the user asks "what decisions have been made", "show me the decision log",
  or requests a session summary
### How to invoke it
Pass the agent a structured summary:
```
[SOURCE]: <agent-name>
[TIMESTAMP]: <ISO 8601>
[CONTENT]:
<summary of what the agent did, including files changed and choices made>
```
For commit reviews the post-commit hook handles invocation automatically.
## Sub-Agent Routing Rules
**Sequential dispatch** (tracker always runs after implementer):
  implementer → design-decision-tracker
**On user request**:
  "decision log" | "what was decided" | "session summary" → design-decision-tracker
