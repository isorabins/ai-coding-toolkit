---
name: understand-the-work
description: Explain how a change or live code path works through the actual code. Use when asked for a walkthrough.
---

# Understand the work

Trace a concrete input through the actual code to an observable result. Show the whole path first. Then point to the few lines that explain a decision, data transformation or side effect. Use file and line references. Label simplified examples.

Explain the important tradeoff and an alternative worth considering. For a bug, connect the earlier behavior to the fix and show the example that would catch a regression. Distinguish source inspection from observed runtime results.

Keep a walkthrough read-only unless implementation is also requested. Assume the reader can program. Focus on the unfamiliar parts of this system.
