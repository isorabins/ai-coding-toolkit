# Durable validation state

Use when the run must survive interruption or another system has to decide whether to proceed. Prefer the project's existing test results, board or CI.

Record the agreed scope, candidate, required checks, expected observations and evidence location. Required checks begin unverified. Only actual evidence for this candidate can satisfy them. Preserve failed and blocked states, outstanding decisions and retry limits across restarts.

When an executable gate is required, return failure for missing, malformed or stale evidence, unexpected exclusions, failed checks or unresolved required decisions. Exercise that rejection with a bad case. Invalidate affected results after changes. A worker's self-reported success cannot substitute for the underlying observation.
