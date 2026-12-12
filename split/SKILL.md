---
name: split
description: Organize work into incremental, reviewable commits when asked to split changes.
---

Break the current work into a short sequence of coherent commits. Each should deliver a reviewable step and include the tests that establish its behavior. Avoid both tiny mechanical splits and one oversized commit. Keep each step buildable where practical.

If asked for a plan, show the proposed commits and stop. When asked to commit, create the local commits in order, leaving unrelated changes alone. If the scope is unclear, propose the split first. Rewriting existing history and pushing require separate explicit requests.
