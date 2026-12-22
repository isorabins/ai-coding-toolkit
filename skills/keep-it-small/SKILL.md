---
name: keep-it-small
description: Make a small, focused change with a check that proves the result. Use when asked to keep the scope narrow.
---

# Keep it small

Find the requested outcome and shortest path in the existing code. If two plausible outcomes would produce different results, ask which one matters before editing. Otherwise proceed.

Prefer an existing setting, extension point or function. Preserve unrelated edits and behavior. Skip opportunistic cleanup, new dependencies and abstractions unless the change truly needs them.

Run the smallest check capable of exposing a real regression. A text change may need only a rendered check. A calculation needs a known result. Report what changed, how you verified it and any gap, then stop.
