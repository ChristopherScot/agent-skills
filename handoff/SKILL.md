---
name: handoff
description: Turn the current plan or conversation into a copyable handoff prompt for another agent when requested.
---

Write a self-contained Markdown prompt for a capable, trusted agent continuing this work. Assume the agent cannot see this chat.

Include the goal, agreed approach, relevant files or branch, what's already done, what remains, and how to verify success. Include open questions only where they affect the next step. Use concrete details from the conversation and omit irrelevant sections.

Trust the agent's judgment on implementation details. Return just the prompt in one copyable Markdown block. I'll pass it along myself.
