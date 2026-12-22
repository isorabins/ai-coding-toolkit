---
name: human-app-testing
description: "Verify an application through the actual user interface when asked to test like a human, check a visible workflow or perform release acceptance. Capture evidence appropriate to the agreed journey."
---

# Human app testing

Before operating the app, identify the exact build, user role, starting state, action and expected visible result from the request or acceptance source. Reuse agreed examples, including a control that should stay unchanged. Decide how to tell a genuine result from stale data, a success message with no effect, or the wrong record. Preserve explicit screenshot, video and evidence requirements.

## Exercise the real path

Use the surface a person would use. Start with safe fixtures that do not already contain the expected result. Drive visible controls with realistic input. Never substitute a hidden API, storage edit or internal script for a tested action. If the surface is unavailable, identify the blocked step. Read-only logs can explain a failure.

For example, after changing a display name, navigate away and reopen the profile. Check the right account and verify the saved value. If the requirement is that a second person sees it, check their authorized view. A toast proves only that the toast appeared.

Verify access, privacy, side effects and cleanup before acting. Require explicit authorization for real sends, publication, destructive changes, production mutations, purchases and other consequential actions. Use an existing approval within its exact bounds. Never manufacture approval or exercise another person's authority.

## Match proof to the claim

For a simple visible check, record the decisive observation and its context. For persistence, delivery, absence or asynchronous effects, obtain an independent readback such as a reload, receiving view or subsequent search with a known positive control. Bound waits and disclose partial progress.

Use [evidence and recording](references/evidence.md) for screenshots, video, cross-app or agent interactions, or formal acceptance. Missing required evidence stays unverified. Choose a lighter format only where the user and project left it open.

## Report and repair

A test request authorizes testing. Edit product code only when repair is in scope. Distinguish observed failure from missing access or inadequate evidence. Continue independent safe checks. After an authorized repair, retry failed steps and check the full journey on the repaired build. Respect the agreed retry budget. For standalone repairs stop after three cycles or the same blocker twice, whichever comes first.

During managed acceptance stay read-only against product code. Return the failures together to the owner. Allow one initial run and one post-repair rerun within the shared release budget.

Report the target, actual observations, evidence, failures, blocked steps and cleanup state. Pass only the claims demonstrated on the target build.
