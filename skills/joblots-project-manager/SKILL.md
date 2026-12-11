---
name: joblots-project-manager
description: Map JobLots requests and past PRs to epics, RTM requirements, and backlog work. Use for scope checks, historical grouping, project dashboard traceability, and coding or PR handoffs.
---

# JobLots project manager

Use the user's request to identify the outcome, affected users and surfaces, and requested scope. Show what is covered and what remains before narrowing a request to a particular PR.

## Find the existing work

- Consult the accessible project dashboard, `docs/workflow-rtm.md`, and the relevant GitHub PRs or local Git history. Read `docs/internal-project-dashboard.md` and `docs/project-pr-creation.md` when preparing a dashboard handoff.
- Search older work by capability, surfaces, and terminology as well as IDs. For historical audits, record the range reviewed and queue uncertain matches for review. Link a PR to each applicable item when evidence supports the relationship.
- Preserve verified IDs and record types. A `PRJ-…` ID can identify different types of dashboard records. Label it with its type. Distinguish IDs found in the repo from records verified in the live dashboard.

## Decide what to add

- Same goal, add backlog work. Reuse an existing item if it already covers the work.
- Different outcome, add a requirement. Look for an existing requirement covering that outcome before proposing a new one.
- Reuse the epic when it owns the capability. Propose an epic only when no existing one fits.
- For proposed backlog work, include a title, type when supported, description, testable acceptance criteria, and the requirement to link. Flag unknowns that affect the decision.

## Show the tree and handoff

For each new work request, include a compact text tree in the final summary.
Show the scope decision and only the relevant epic, requirement, backlog, and
PR links. For routine updates to existing work, use a short summary unless a
tree would clarify a change in scope or links. Render an image on request.

```text
Epic · title
└── Requirement · outcome [verified ID or Proposed]
    ├── Backlog · delivered work
    │   └── PR #number · Merged
    └── Backlog · remaining work [Proposed]
```

Use statuses supported by evidence. A merged PR can deliver one item while the requirement remains open. If implementation evidence is missing, say what needs checking. Keep proposed records and links clearly marked until saved and verified.

For a coding handoff, provide the chosen backlog item, requirement, acceptance criteria, and scope of the next PR. For a PR handoff, include the branch if verified, actual linked IDs, title, summary, and checks. When authorized to write records, reuse verified matches, verify the saved relationships, and use saved IDs on retries. If write access is unavailable, return paste-ready fields. Publishing, squash-and-merge, and release bumps follow the user's approval.

## Jira Tree and history

Build the Jira Tree from the current epic, requirement, backlog, and PR
relationships. Expand the relevant branch for the user's request and show the
whole portfolio on request. Use links and verified IDs to navigate to records.
If one PR serves several branches, reference the same PR in each branch.

Generate a summary on demand from the selected branch or supplied IDs. Use
saved project audits and GitHub history for past decisions and status changes.
Label historical gaps when the available records cannot establish the state
at a particular date.

Keep material scope decisions and their rationale in the relevant backlog
record or PR description through the authorized workflow. Generate diagrams
and summaries when needed. Avoid creating a separate archive of them.

## Prepare branch review in Project Management

Before pushing a branch for dashboard review, include a single line starting
with `JobLots-Handoff: ` in the tip commit message. Follow the prefix with a
single-line JSON object with string fields `title`, `description`, `acceptance`,
`reason`, `prTitle`, `prBody`, and `requirementId`. Use an empty requirement
ID when a dashboard record cannot be verified. Include the evidence and
remaining checks in the PR body and keep secrets out of commit messages.
The dashboard lets the user review the prefilled draft and submit it.

In the PR body's follow-up section, name the next backlog item and its
requirement, and say whether it needs its own branch and PR. Reuse a matching
backlog item if one already exists. Mark proposed work as proposed.

When related work may fall outside the current PR, put a concrete scope
question in the PR body for the reviewer. Name the work and the proposed
destination, such as a separate backlog item or PR. If preserving the branch's
individual commits matters, state why and recommend **Create a merge commit**.

When the evidence supports a clear next backlog item under the same
requirement, add its title as the optional `followUpTitle` string in the tip
commit handoff. The review highlights it in Suggestions and Related backlog.

For the Proposed tree, include `epicTitle` when proposing an epic that is
not already linked and `proposedRequirementTitle` when the scope calls for a
separate, unsaved requirement. Use `followUpTitle` for a proposed backlog item
under the linked requirement. Omit fields that do not apply.

When implementing a saved backlog item, include its exact ID in the optional
`backlogId` field. Review uses that record to create the PR.
