---
name: codex-goal-designer
description: "Draft or critique a Codex /goal with observable success criteria, preservation checks and stopping conditions. Use for goal design or setup, including choosing when a persistent board helps."
---

# Codex goal designer

Start with the outcome and required evidence. Use a direct request for a bounded task. A native `/goal` fits work that needs repeated investigation, correction or verification toward a known finish line. Ongoing scheduled monitoring needs a separate scheduling decision.

Read the user's decisions and relevant project constraints. Resolve only material uncertainties. Pin what should happen on representative inputs and what must remain true before choosing methods. Include a case that rules out a superficially successful shortcut. For broad goals identify the population and exclusions before measuring improvement.

Offer a short, usable goal in the user's terms. For example, when transaction IDs are authoritative:

> /goal Fix replay of bank imports locally. Importing a file twice must leave each bank ID present exactly once. Keep distinct IDs with matching amounts and dates, and preserve edits on existing records. Compare saved records after a fresh read with the agreed fixture. Show the regression fails before the fix and passes afterward. Stop before live data access or deployment.

Choose checks that can disprove the claim. Test the checker itself when the agent creates it. Use [goal examples](references/goal-patterns.md) for coverage, missing outputs or prior work. For repeatable machine checks see [programmatic gates](references/programmatic-gates.md). Add [durable validation state](references/fail-default-state-contract.md) only when recovery or enforced completion requires it.

## When coordination adds value

Use a board only when the user requests it or dependencies and resumption justify one. Follow the available tool’s preparation and execution boundaries. If unavailable, offer a native goal.

In ordinary goal drafting, surface only consequential access gaps, cost limits and decisions. Recommend model settings only when asked or needed, using supported settings. Never activate, deploy or expand authority from a request to draft or critique.
