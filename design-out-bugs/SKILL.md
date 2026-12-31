---
name: design-out-bugs
description: Look for a small refactor that makes a whole class of bugs impossible before writing a local fix. Use whenever you are about to fix a bug, including one you find during other work, a failing test, a review finding, or a request to fix, debug, or patch something.
---

Do not start with the simplest fix. Before you edit code, ask:

> Is there a small refactor that defines this entire class of bugs out of existence?

If there is, and the code is simpler afterward, make that change. Otherwise, make the local fix.

## Before you edit

1. Find the root cause. Reproduce the bug, or trace the exact path that causes it. Find the first wrong decision in the code, which is often far from the line that failed.
2. Name the class in one sentence: "Any code that ___ can ___." For example, "Any caller that reads `status` without checking `expiresAt` can use an expired session." If the sentence describes only this one line, look for the assumption behind it.
3. Search for other places where the same mistake exists or could be made. Use them to test whether the class is real.
4. Sketch two fixes: the local fix, and the refactor that makes the class impossible. Write both down before you choose, even when the local fix looks obvious.

## Ways to remove a class

- Delete the code, option, or state that allows the bug.
- Derive a value instead of storing a second copy that can become stale.
- Replace flags and optional fields that can contradict each other with one type that has only valid states.
- Parse input once at the boundary, so later code cannot receive an invalid value.
- Give one function or module ownership of a rule that every caller must remember today.
- Change an operation's definition so the special case is normal. "Ensure the file is absent" has no error for a missing file.
- Combine steps that must happen together or in order into one operation.
- Let the database enforce the rule with a constraint or a transaction.

A new guard, retry, or null check at the failure site is a local fix. So is a test or a comment that tells people to be careful.

## Choose

Make the refactor only if all of these are true:

- The class becomes impossible, or the compiler or database rejects it. You can explain why the original bug cannot be written again in the same way.
- The result is simpler. Count the branches, the possible states, and the rules a caller must remember. The total goes down. A smaller diff is not evidence of simpler code, and neither is a new abstraction.
- The change is small enough to review as one bug fix, and it stays close to the root cause.

If any of these is false, make the local fix at the root cause. That is a good result for a one-off mistake such as a typo or a wrong constant. Do not invent a class to justify a refactor.

If the right refactor is too large, or it changes a public API, stored data, or behavior that users rely on, make the local fix and describe the refactor to the user. Ask before you start it. In an urgent incident, stop the damage first and return to this question afterward.

Do not hide a real failure to make an error disappear. A swallowed exception or a silent default leaves the bug in place and removes the evidence.

## Finish

- Prove the fix with the original reproduction. Add a regression test for the behavior when the bug can still be expressed. If the type system now rejects it, no runtime test is needed.
- Delete the guards, workarounds, and special cases that the refactor made unnecessary. If there is nothing to delete, check again that the result is simpler.
- Fix other instances only when the same refactor covers them. List the rest for the user.

Tell the user the root cause, the class, and which fix you chose. If you chose the local fix, say in one sentence why no refactor qualified.
