---
name: alphalion-progress-recap
description: Draft Substack-ready Before / Now updates about AlphaLion Markets trading workflows, with accurate trading labels, public-safe visuals, and an internal verification log.
---

# AlphaLion Markets progress recap

Use the shared progress recap skill adapted from JobLots as the base workflow
when available. Read its SKILL.md first, then apply the AlphaLion requirements
below. The shared source path is currently unverified. If the source is
unavailable, use this workflow and report that the shared instructions could
not be loaded.

## Find the new work

Resolve the AlphaLion Markets checkout before reading or saving project files.
The project paths below are relative to that checkout.

- Review the relevant entries in `OperationsBuildProgress/` and look for earlier
  posts in `blog/` and any available Substack archive or links. Distinguish
  published posts from local drafts. For a follow-up, give just enough context
  to orient the reader, then cover the change or evidence that is new. If prior
  posts are unavailable, record what you checked in the QA log.
- Gather the change and its supporting evidence. Identify the environment,
  data source, and order mode separately. Use plain labels such as
  **Staging · simulated market data · paper orders**. Use **live trading**
  only when real order routing was verified. A production screen or live feed
  alone establishes neither order routing nor a fill. Name the checkpoint
  that was actually observed.

## Write each entry

- **Before** — Say what the reader was trying to do and what got in the way.
- **Now** — Say what changed for that reader. Walk through one specific example
  in everyday language.
- **Verified** — Say what was exercised, in which environment, with what data
  and order mode, and what happened. Separate measured results from expected
  behavior. Call out any limitation that changes what the result means.

For example, using fictional results:

> **Before** — You wanted to find a stock by ticker. Typing a full symbol left
> you waiting for unrelated matches to load.
>
> **Now** — Type AAPL and the exact match appears at the top of the list.
>
> **Verified** — In staging with simulated market data, we typed AAPL and saw
> it appear first. No orders were placed.

Use short headings and paragraphs suitable for Substack. For a session-wide
recap, cover the meaningful user-facing changes across the session with
specific Before and Now descriptions, rather than a generic testing summary.
When a user supplies a visual reference, follow its layout and hierarchy.
Explain examples completely, including what each number represents.
For risk controls, distinguish the condition that triggers an action from
the quantity the action submits. Describe order sizing relative to the
remaining position and pending orders only when the evidence supports it.
Do not imply an illustrated recap is an actual application screenshot.

Use short headings and paragraphs suitable for Substack. Give each image a
plain-language caption and alt text, including the data or trading label when
relevant.

## Save the draft and its evidence

Reuse the existing `OperationsBuildProgress/YYYYMMDD/` date convention. Put
each new recap in its own topic folder with these files side by side:

- `recap.md` — Public-facing draft, including the image caption and alt text.
- `before-now.png` — Public-safe export.
- `before-now.<source-extension>` — Editable source in its native format.
- `qa.md` — Internal Markdown log.

Use clean fixtures or a sanitized recreation for public visuals. Label any
recreation accurately. Review the rendered image and editable source for
private account details, positions, balances, order IDs, and proprietary
strategy or execution details. Check source layers, metadata, and surrounding UI
as well as the visible comparison. Exclude credentials and secrets from every
output, including the internal log. Keep only the QA details necessary to
support the claim and reference restricted evidence by safe locator where needed.

In `qa.md`, record the date, build or revision, environment, data and order
mode, reproduction steps, expected and observed outcomes, evidence references,
limits of verification, prior-post coverage, and the visual privacy check.
Keep this log internal. Deliver the draft and assets for review without publishing.
