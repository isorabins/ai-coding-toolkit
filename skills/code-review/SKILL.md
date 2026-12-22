---
name: code-review
description: "Review a branch, PR, staged or local changes against the user's intended behavior and repository standards. Verify named fixes when asked. Stay read-only."
metadata:
  upstream: https://github.com/mattpocock/skills.git
  upstream_path: skills/engineering/code-review/SKILL.md
  locally_customized: true
---

# Code review

Read the request and its corrections before evaluating the patch. Identify the agreed outcomes, counterexamples, constraints and proof from user decisions, issues, approved specs or tests predating the change. Preserve any approved Behavior Spine, including owners and evidence. A new test or generated summary cannot define the requirement it is supposed to verify. Flag missing or conflicting sources and review what is supportable.

## Review the actual candidate

Check repository instructions, branch and status including untracked files. Resolve the requested baseline to a commit and identify the candidate. Use the request to choose scope. Ask only if a materially different comparison is plausible. Leave the working tree and index intact.

- Committed branch or PR only — compare the merge base to the pinned tip with `git diff <base>...<tip>`. For an exact pair of snapshots use a two-endpoint diff. Exclude local edits from a committed-only verdict.
- Staged only — use `git diff --cached` and read staged contents from the index. Unstaged only — use `git diff`.
- Local work before commit — inspect `git diff HEAD`, the staged and unstaged diffs separately, and relevant new files from `git ls-files --others --exclude-standard`. Inspect their actual contents safely. On an unborn branch inspect the index and working files directly.
- Whole local change since a branch — include committed changes, then review the final working tree against `git merge-base <base> HEAD` using `git diff <merge-base>` plus the local checks above. Separate unrelated work. An empty committed diff says nothing about local changes.

Identify missing, moved or ignored evidence. If the candidate changes during review, refresh the affected checks or narrow the verdict. Never stage files to make them visible.

## Try to disprove the change

Compare each promise to the actual path, including affected callers and durable effects. Choose an independent input that would expose a shortcut. Inspect changes to tests, fixtures, snapshots and filters for lowered expectations or circular calculations. Reproduce material findings with safe read-only probes when possible. A passing suite cannot compensate for an omitted case.

Look for tests that silently decide an open product question, particularly when handling new input could discard historical records. Separate such a decision from an implementation bug.

Check documented project rules, correctness, regressions, data loss and security. For a supplied visual reference, compare the rendered states at relevant sizes or state what's unverified. Keep style preferences advisory. Use separate reviewers only when available, authorized and useful for independent scrutiny.

In `verify-findings` mode, compare the specified previous and repaired candidates. For each named finding rerun its distinguishing check and mark resolved, unresolved or unclear with evidence. Report material regressions introduced by the repair. Reopen broader review only when the affected contract or scope changed.

Lead with actionable findings by severity. Include location, triggering input, expected and actual result, and impact. End with scope, checks and gaps. If none are found, state what was covered. Do not silently fix code or infer release approval.
