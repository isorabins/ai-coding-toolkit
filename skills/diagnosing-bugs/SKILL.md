---
name: diagnosing-bugs
description: "Investigate bugs and performance regressions through the reported symptom, discriminating checks and the original scenario. Fix only when requested."
metadata:
  upstream: https://github.com/mattpocock/skills.git
  upstream_path: skills/engineering/diagnosing-bugs/SKILL.md
  locally_customized: true
---

# Diagnosing bugs

Start from the user's symptom and the expected behavior established independently of the broken code. Identify an adjacent valid case that must survive. Protect secrets and personal data in traces, fixtures and reports.

## Find the cause

Choose the quickest trustworthy observation. Inspect relevant code, reproduce through the real entry point, replay sanitized input, compare a known-good version or isolate the failing path. Prefer a repeatable failing check that distinguishes this symptom from a setup error. Minimize only as far as it helps without losing the trigger. If reproduction is unavailable, pursue safe evidence, label inferences and identify the missing check.

Test competing explanations with observations that distinguish them. For intermittent failures, record frequency and conditions across comparable runs. For performance, establish a representative workload and baseline. Bound probes to safe environments and existing budgets. If a human step is needed, ask for the smallest safe observation without private data.

## Verify the repair

For diagnosis alone, report the demonstrated cause or remaining uncertainty. When authorized to fix, add a regression check at the boundary that actually failed where practical. Observe failure for the right reason before repairing. Keep the expected result fixed. If you can't run the old version, use an independent counterexample and say what remains uncertain.

Re-run the original scenario after the fix, plus the preserved case. Expose suppression, dropped data or disabled functionality that could mask the symptom. Remove your own temporary instrumentation. Report evidence, limits and material residual risk. Avoid unrelated redesign.
