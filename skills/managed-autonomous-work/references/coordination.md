# Coordination and release checks

## With multiple workers

Use only authorized tools. Assign one writer per integration unit. Reuse its branch and workspace for sequential work. Separate writable worktrees need disjoint edits and an integration owner and order. Keep reviewers and acceptance testers read-only against product code. Preserve user edits and never discard unfamiliar work.

Share the original decisions and proof examples, current revision, allowed changes, dependencies and stopping conditions. Keep ownership and progress in the existing task or project record across restarts.

Establish visibility before launch. Use completion events with a bounded fallback check appropriate to the run and governing policy. Check actual changes, trajectory and evidence. If visibility fails, hold unattended work. Correct drift before assigning more work. Never reset budget or retry counts on handoff.

## Managed release

Pin the starting revision, integrated candidate, required automated checks, review obligations and named user journeys before assessing release readiness. When crossing sessions, keep candidate IDs, findings, outcomes, remaining bounds and evidence in the existing project record.

1. Review against the original baseline and acceptance source with code-review. Classify material contract failures, security or data risks, failing required checks and hard standards violations as blockers. Defer preferences and unrelated ideas.
2. Batch blockers for their writer. Recheck the repair diff with verify-findings, focused tests and the required final suite. Reopen broad review only when the contract, security, schema or architecture changed materially. Respect stricter limits. Default ceiling is two full reviews and two code repair batches.
3. Use human-app-testing for required visible acceptance on the actual candidate. Preflight build, access, privacy, side effects and cleanup. Use a disposable browser when it can reproduce the journey. Preserve the actual logged-in surface when needed. Collect independent failures in one pass. After one authorized repair batch repeat failed steps and smoke-test the complete journey. Material changes invalidate affected prior checks.

Keep unresolved blockers, failed gates or exhausted budgets visible as `NOT_RELEASE_READY`. Report exact evidence and any deferred live step. Verification never authorizes a release.
