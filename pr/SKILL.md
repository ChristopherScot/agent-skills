---
name: pr
description: Create a pull request using the repo's PR template
user_invocable: true
---

# Create Pull Request

Create a GitHub pull request for the current branch using the repo's PR template.

## Steps

1. **Read the PR template** if the repo provides one. If it has none, use Summary and Verification sections.

2. **Determine the base branch** — check if there's an existing PR for this branch (`gh pr view --json baseRefName`), otherwise default to `main`.

3. **Gather context** by running these commands in parallel:
   - `git status` to see all untracked and modified files
   - `git diff` to see staged and unstaged changes
   - `git log <base>..HEAD --oneline` to see all commits on this branch
   - `git diff <base>...HEAD` to see the full diff against base
   - Check if the branch has been pushed to the remote

4. **Analyze all commits** on the branch (not just the latest) to understand the full scope of changes.

5. **Prove the change.** Identify each material claim in the full diff and apply every matching row. One end-to-end check can satisfy several rows. Collect the evidence yourself and verify it against the current PR head.

   | If the PR claims… | Require the agent to… |
   |---|---|
   | A bug is fixed | Run the same reproduction on base and head. Report the input and both outcomes. A temporary repro is fine. Keep a regression test when the failure is likely to recur or costly to miss. |
   | The UI looks or behaves differently | Exercise the real flow. Attach labeled before/after screenshots for a visual change, or a short clip for timing, gestures, or multi-step interactions. The agent captures these itself. |
   | A write, job, or integration works | Trigger it through the normal entry point and inspect the downstream result. For a save, reload or read the record back. For a job, check what the worker actually produced. |
   | Something is faster, smaller, or cheaper | Measure base and head with the same workload and settings. Put the numbers and units in the PR. Repeat noisy measurements before claiming an improvement. |
   | A refactor preserves behavior, or only docs/config changed | For a refactor, run the same representative behavior checks against both versions. For docs or configuration, exercise the changed instruction, build, or validation where possible. A prose-only edit can simply say what was checked. |

   Record the exact command or user action, the relevant input or starting state, and what you observed. Include the base result wherever the table calls for a comparison. Put the evidence in the section the repo uses for testing, or alongside the claim it supports. If the main claim remains unverified, keep the PR in draft and name the exact check still needed.

6. **Draft the PR body** by filling in every section from the template. Replace HTML comment placeholders with actual content. For any checklist items, use `[x]` for things that were done.

7. **Push and create the PR**. Push the branch with `-u` if needed. Save the completed template to a temporary Markdown file and pass it to `gh pr create --body-file`. Add `--draft` when the main claim remains unverified. Keep the title under 70 characters.

   Attach the screenshots or clips you captured and any relevant media the user supplied. Add one `--attach` flag per file (requires `gh` 2.99.0 or later). GitHub CLI appends attachments to the end of the PR body by default. To place a screenshot beside a specific note, reference the same path in the body, e.g. `![Search results after filtering](./results.png)`. The CLI rewrites that reference to the uploaded image.

   ```bash
   gh pr create --base "$base" --title "$title" --body-file "$body_file" \
     --attach './results.png#Search results after filtering' \
     --attach './filter-demo.mp4'
   ```

   For an existing PR, use `gh pr edit "$pr_url" --attach './filter-demo.mp4'` to keep the current body. If creation reports a partial upload and prints a PR URL, use that URL to retry only the failed files with `gh pr edit`.

8. **Return the PR URL** to the user and mention any attachments that still failed.

## Rules

- Always analyze ALL commits on the branch, not just the latest
- Fill in every section of the template
- Report only checks actually run and results actually observed
- If the user provides arguments (e.g., `/pr Fixes #123`), incorporate them into the Context section
- If no commits exist on the branch relative to base, ask the user to commit changes first
- If the branch has merge conflicts with the base branch, inform the user to resolve them before creating the PR
- If `gh` CLI is not authenticated, tell the user to run `gh auth login`
