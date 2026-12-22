---
name: to-tickets
description: "Split a spec, plan or conversation into actionable tickets with dependencies and concrete checks traceable to the user's original decisions."
disable-model-invocation: true
metadata:
  upstream: https://github.com/mattpocock/skills.git
  upstream_path: skills/engineering/to-tickets/SKILL.md
  locally_customized: true
---

# To tickets

Read the source and latest corrections, including linked decisions, acceptance examples and any existing Behavior Spine. Preserve exact approved IDs, promises, owners and proof. A plain request with clear examples is sufficient. Where a required source is missing, identify the gap instead of recreating it from current code.

Choose the smallest set of independently verifiable outcomes. A single coherent ticket is fine. For a reusable feature prefer a working user path over separate layers. For a one-time operation split at real checkpoints such as reversible preparation, authorized execution and reconciliation. Keep the original limits on persistent components and external actions.

For each ticket include a descriptive title, source pointer, result, actual blockers, and focused evidence. Carry the relevant starting inputs, expected outputs and preserved cases forward unchanged. Leave tools, test mechanics and implementation structure to the engineer unless constrained. Mark human decisions or release gates where they genuinely block progress.

Before delivering, trace every original promise to a ticket and to evidence on the integrated result. Check for omissions, invented requirements, dependency cycles and weaker checks. Could every ticket pass while the actual user journey fails? Assign that missing check to the ticket completing the journey. If the source is ambiguous, draft the settled work and flag only the affected decisions.

Respect the project's tracker conventions. For local tickets use its existing location or `.scratch/<feature>/issues/<NN>-<slug>.md` when files were requested. For authorized publication, check for duplicates, create blockers first, wire actual dependencies and verify the resulting issues. Do not close the parent or trigger downstream automation without authorization.
