---
name: wayfinder
description: "Map decisions and dependencies for a large uncertain project. Resume the map to settle open questions and identify when the project is ready to specify."
disable-model-invocation: true
metadata:
  upstream: https://github.com/mattpocock/skills.git
  upstream_path: skills/engineering/wayfinder/SKILL.md
  locally_customized: true
---

# Wayfinder

Use this when the project is too uncertain to specify yet. Name the destination in terms of what the user will be able to do and how they will know it works. If the route is already clear, summarize the decisions and stop planning.

## Chart or resume

Use the existing decision map, local notes or authorized tracker. Keep one shared source across sessions. Record the destination, agreed examples and exclusions, decisions with their sources, outstanding questions with real blockers, and uncertainties too vague to investigate yet. Preserve previously agreed answers until new evidence or a user correction changes them.

For an issue tracker, follow project conventions. Link by descriptive title, use child issues and real blocking relationships where available, check for existing work and coordinate claims. Without tracker authorization, return a local draft. Do not assign people, publish, close or modify remote issues without permission.

## Resolve what matters

Start with the decision that unlocks the most useful work. Investigate facts directly. A reversible prototype can clarify a disputed experience when authorized. For product judgments, show an example where the alternatives produce different results and ask one question with a recommendation. Keep human decisions with the user.

For example, should two users with the same display name share an inbox? Settle identity before planning message routing. The database schema can wait.

Record the answer, its evidence and any effect on earlier decisions. Update dependencies as questions become clearer. Continue through independent questions while the user wants progress and evidence is available. Pause at a consequential choice, a requested checkpoint or a real blocker.

When the outcome and acceptance examples are clear enough for someone else to implement, end with those decisions and any unresolved risks. Planning alone doesn't authorize construction.
