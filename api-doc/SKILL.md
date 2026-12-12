---
name: api-doc
description: Polish API naming and inline documentation across a diff when asked for an API or documentation pass.
---

Read the whole diff from a caller's perspective. Improve new or changed names and inline documentation using the language's conventions. In Go, use idiomatic Go names and doc comments.

Write to the standard of public developer documentation. Explain behavior, constraints, and surprising edge cases where useful. Skip obvious narration. Use plain language and avoid jargon, em dashes, and excessive punctuation.

Preserve compatibility. Flag any proposed breaking rename for the user. Check affected callers and run relevant checks after editing.
