---
name: to-spec
description: "Turn agreed decisions into a concise local specification for a one-time operation or reusable feature. Preserve observable examples, authority and evidence across implementation."
disable-model-invocation: true
metadata:
  upstream: https://github.com/mattpocock/skills.git
  upstream_path: skills/engineering/to-spec/SKILL.md
  locally_customized: true
---

# To spec

Synthesize the conversation and relevant project sources. Read the latest user corrections, existing commitments and any decision map. Preserve the distinction between an outcome the user chose, a technical suggestion, and an open question. Don't restart an interview.

Write a spec proportionate to the risk. A short task may only need one paragraph and an example. For consequential changes, show the proposed acceptance cases before implementation and settle any material decisions with the user. Capture what matters:

- The intended result, for whom and where it must work. Identify the decisions that establish it.
- What must stay true, who decides or acts, what is excluded and any delivery boundary.
- Concrete starting conditions, action, expected result and observation for each defining promise. Include a plausible wrong result and the check that rejects it. Derive expectations independently of the planned code.

Reuse approved Behavior Spine IDs, wording, proof and source references if present. For multiple tickets give important promises stable IDs so later work can refer to them. Keep unresolved product choices visible. Reuse clear agreement without asking for approval of a restatement. Ask if different answers would change the user experience, evidence standard or authority. Never label an assumption approved.

For a **one-time operation**, define the terminal state, affected population, authorization, reconciliation, recovery and stopping point. Keep new persistent components out unless explicitly agreed. For a **reusable feature**, define the repeated interaction, important failure or retry cases and what must persist. Keep implementation choices flexible unless the user or project requires a specific mechanism.

Read the proposed proof against the original request again. Could a partial result pass? Strengthen the example before handing off. Return the draft in the requested format or established local location. Publish to a tracker or change workflow labels only within explicit authorization.
