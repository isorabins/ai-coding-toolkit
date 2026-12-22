# Reusable verification

Use existing project checks when they cover the user's criteria. For each important claim, identify the input, an independent expected result, the command or observation, and the condition that makes it fail.

For a new checker, try a known good and known bad case. Test empty input, omitted records or a stale build when they could create a false pass. Confirm that it fails for the intended reason and that the final run covered the agreed population. Expected values computed by the function under test cannot serve as the reference.

Tie evidence to the relevant version and environment. Recheck affected claims after repairs. Keep judgment calls with their assigned human or reviewer. A machine can confirm that an artifact exists without proving its quality.
