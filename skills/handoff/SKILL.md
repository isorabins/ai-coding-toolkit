---
name: handoff
description: "Prepare a compact, redacted handoff so a fresh session can resume against the original user decisions and acceptance examples."
argument-hint: "What will the next session be used for?"
disable-model-invocation: true
metadata:
  upstream: https://github.com/mattpocock/skills.git
  upstream_path: skills/productivity/handoff/SKILL.md
  locally_customized: true
---

# Handoff

Use the requested destination or a private, unique temporary file outside the repository. Point to the authoritative sources and existing artifacts. Exclude credentials, private identifiers and unrelated context.

Carry forward the user's outcome, boundaries, corrections, agreed inputs and expected results, and what would disprove success. Preserve existing decision IDs and evidence requirements. Mark unapproved assumptions as such. A later agent must be able to tell what the user asked for independently of the current implementation.

State the actual candidate, relevant local edits, completed checks, failures, remaining uncertainty, any retry or approval limits, and the next useful step. Name a relevant skill when it helps. Tell the next session to verify current state before relying on the handoff. Report where the handoff was saved.
