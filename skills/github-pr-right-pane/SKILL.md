---
name: github-pr-right-pane
description: Create an authorized draft GitHub pull request or find the existing PR for a branch, attach it to the Codex chat, and open its live GitHub Conversation overview in the right pane. Use for requests to create a PR for review, show a PR overview, or open the live PR beside the chat.
---

# GitHub PR in the right pane

1. Resolve the repository, head branch, and intended base from the request and the repository workflow. If the user supplies a PR URL, use it. Otherwise, look for a PR for the same head and base before creating one. Prefer the GitHub connector for lookup and creation.
2. When the user authorizes creation and no matching open PR exists, use the verified pushed branch to create a draft PR unless the user requests a different publication state. Use the prepared title and body when available. For JobLots, use the tip commit's JobLots-Handoff trailer and follow the repository's Project Management approval flow. After an ambiguous creation error, check GitHub for the PR before attempting another create.
3. Attach the resulting PR URL to the current chat with `mcp__codex_app__attach_pull_request`. Then call `mcp__codex_app__open_in_codex` with `placement: "right"` and `target: { type: "browser", url: "<GitHub PR URL>" }`. Use the URL ending in `/pull/<number>` to show GitHub's **Conversation** tab. A branch comparison, local review, or Markdown summary cannot substitute for this live page.
4. Give the PR number and link. Report whether the right pane opened immediately or the app queued it. When the user intends to review and merge it themselves, hand over the PR in its current state.
