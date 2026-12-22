---
name: behavior-governed-change
description: "Before a feature, fix or redesign, check that the intended outcome and proof are clear, even for vague requests without an explicit interview. Verify the observable behavior independently of the solution."
---

# Behavior-governed change

The user decides what success means and which observations would convince them. Own the engineering decisions, including how to produce those observations. Respect a request for planning, diagnosis or review without starting implementation.

## Set the target before designing the solution

Read the user's request, corrections and authoritative project decisions. Inspect the existing path to distinguish current behavior from intended behavior. Carry forward any agreed examples, proof requirements, owners and exclusions. A generated plan, current code or passing test cannot overrule those sources.

For substantial changes (a new workflow, several interacting behaviors or a consequential effect), show a short checkpoint before implementation even when you feel confident. In plain language, state the result, what must keep working and a concrete example that would expose a plausible wrong solution. Reuse any equivalent checkpoint already given. Proceed when the user or project has settled the behavior and proof. Skip the ceremony for clear small changes.

For any size request, if the outcome or the standard for success is uncertain, ask one question with a recommended answer and explain the consequence. Wait for the answer before changing affected code or setting test expectations. Continue independent investigation. No named skill or full interview is required. Use these prompts only as needed.

- What happens for a real input, who decides, and where the result must appear or persist?
- What valid behavior or data must survive? What is explicitly outside scope?
- What plausible wrong answer would still look successful? Which example distinguishes it from the requested result?

Use a concrete example to resolve a real choice. If two transactions have the same amount and date, do different bank IDs make both valid? Recommend an answer from the evidence. Ask only for unresolved decisions that change the result, required proof, authority or risk. Reuse decisions already made. Never present a proposal as a user-approved constraint.

Check for collisions between promises. If an operation on new inputs could also alter historical records, distinguish the two populations. A rule for new input does not authorize discarding, merging or choosing between conflicting existing records. Surface a concrete conflict before encoding a winner in code or tests. Continue with unambiguous cases.

## Keep expectations independent

Set expected results from agreed examples, a trusted reference, or a calculation independent of the solution. For complex work, keep them in the existing issue, tests or plan with a source pointer. A short task can keep them in conversation. Preserve existing Behavior Spine IDs, wording, owners and proof where supplied.

For example, if the bank ID defines identity, start with transaction A, then import A and B with equal amounts. Expect the original A unchanged and B present exactly once. Replay the import and expect the same contents. A count alone can hide replacement or loss.

For higher-risk work keep a separate challenge case based on the agreed rule, outside the examples used to tune the implementation. Where useful, have an authorized reviewer derive that case from the source without seeing the proposed answer.

Choose the simplest implementation and test tools that fit. You can change a harness or adapter while keeping the same inputs, expected outcomes and level of evidence. If the agreed test appears wrong, show the discrepancy against the source. Resolve a material change with the user before changing the expectation. Preserve the old case and reason for any agreed revision.

## Prove the result

- Start at the boundary of the claim with realistic input. Avoid faking the behavior being judged. Identify simulated dependencies. Visible behavior needs a visible check. Persistence needs a fresh read.
- For a regression or high-risk claim, demonstrate that the check rejects a known bad case where practical, using the old behavior, a counterexample or an isolated faulty variant. Setup errors don't count.
- For interacting rules or side effects, follow relevant callers through failures, retries, authorization and recovery. Check who decides and who acts. Verify the integrated result even when component tests pass.
- Compare the final result and test changes directly to the original examples. Check for narrowed fixtures, discarded inputs, disabled paths, skipped checks and refreshed snapshots that conceal failure.

Report what was observed, what survived and any remaining gap. Distinguish an unmet promise from missing evidence. Leave an unverified requirement open.
