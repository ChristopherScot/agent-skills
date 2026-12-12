---
name: grug
description: Look for ways to simplify the current diff when asked for a code reduction pass.
---

Look for changes that would leave the diff smaller and easier to understand without changing behavior.

Check for validation already guaranteed upstream or adequately handled downstream, unnecessary generalization, and one-off helpers that obscure simple logic. Flag tests that duplicate coverage or would never catch a meaningful regression.

Point to each concrete opportunity and explain what could be removed. If there are none, say so. Apply changes only if requested.
