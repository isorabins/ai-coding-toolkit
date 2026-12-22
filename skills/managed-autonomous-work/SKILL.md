---
name: managed-autonomous-work
description: "Run a bounded task independently when the user wants autonomous, unattended or multi-ticket delivery. Check readiness, preserve the agreed outcome and verify the integrated result."
---

# Managed autonomous work

Keep responsibility for the result. Use the simplest execution plan that can reach and prove it. A single working session is often enough. Reserve separate workers, worktrees and release tracking for a real coordination or isolation need.

## Before starting

Derive the target from the latest user decisions and governing project rules. Distinguish a one-time result from an enduring feature. Preserve exclusions and existing behavior commitments. Identify the exact stopping point, whether local verification, human review or authorized delivery.

Before substantial implementation, show the outcome and how the user can tell it worked. Include this in the launch summary when one is needed. If the behavior or proof is unclear, resolve it with the user before launching affected work. Pin a representative successful case, what must survive, and a realistic wrong result that must fail. Include the relevant inputs, expected outputs, side effects and decision owner. Reuse prior agreement. Ask one focused question with a recommendation if the answer changes product behavior, acceptable evidence or authority. Let the user choose the consequence while you choose the mechanics.

Check that the required environment, permissions, inputs, verification path, budget and recovery are available. Use safe probes for uncertain dependencies. Never test authorization by performing the consequential action. Fix in-scope prerequisites yourself. A planned later gate is allowed only when the user actually accepts stopping there.

For a genuinely unattended launch, run one representative safe probe of the critical path before declaring readiness. Verify that the runtime supports continued execution, supervision and recovery. Give the caller a compact target, proof, limits, stopping conditions and review window. Return `NOT_READY` with the specific gap if anything required before that target is unavailable. Return `UNATTENDED_READY` only for a feasible target. Readiness alone grants no permission. For unattended launch, obtain explicit approval once for the complete scope. Reuse an existing approval covering the same target, evidence, boundaries and effects. Respect the calling workflow's explicit launch, monitoring and concurrency rules.

## During work

- Recheck the original examples and non-goals when changing direction, after a handoff or setback and before accepting results. Drop unrelated work. Avoid adding infrastructure to solve a one-time problem.
- Work through ordinary failures within the agreed bounds. For repeated failures, change the diagnosis or method. Stop fruitless retries, preserve progress and state the evidence needed to continue.
- Keep test expectations, inputs, population and required evidence fixed. Never improve the score by weakening a check, suppressing valid output or quietly changing the target. If new evidence contradicts the agreement, surface the precise conflict and continue independent work.
- Hold only the affected action at a material decision, new cost or permission boundary. Preserve all approval requirements for real data, external effects, irreversible changes, deployments and releases.

For delegated work or a managed release, use [coordination and release checks](references/coordination.md). Don't promise background progress without a supported running task.

## Finish

Verify the final integrated candidate against the original request, including the counterexample and preserved cases. Inspect actual outputs independently of worker summaries. For code changes review the full candidate against the agreed source. Use the real user path for visible claims. Run required checks and respect stricter release gates. Report observed results, missing evidence, known failures, remaining approval gates and actual delivery state. Stop monitoring when the run ends.
