---
name: joblots-operating-model
description: Trace JobLots business requirements across BidRooms, Gigs, Jobs, Services and Marketplace. Use to explain the customer promise, the launch plan, vertical functions and handoffs, or to maintain the operating model when product decisions change.
---

# JobLots operating model

Choose the reference at the level of the question.

- [Portfolio and investor brief](references/portfolio.md) covers the market entry decision, the five verticals and the shared functions.
- [BidRooms from listing to move-out](references/bidrooms.md) follows the launch vertical through selection, agreement and tenancy.
- [Gigs from posting to payment](references/gigs.md) follows a bidding gig through award, the optional intro-call branch, work and closeout. The coordination subprocess covers staffing and changes between poster and worker.
- [Jobs from application to confirmed work](references/jobs.md) covers interview and selection decisions, the candidate's offer response, and both parties' work confirmations.
- [Services from inquiry to paid delivery](references/services.md) follows a priced booking into a funded gig workspace, then through delivery, corrections and payment release.
- [Marketplace from listing to handover](references/marketplace.md) covers seller-approved purchases, Buy Now and auction settlement, shipping, pickup and inventory refunds.
- [Bidding decisions](references/bidding.md) compares revisions, explicit withdrawals, tie priority and award authority across Gigs, BidRooms and Marketplace. See the open questions before treating a proposed policy as current.

Employees can browse this material in Enterprise → Process library. After editing a reference or the Drools candidate table, run `node scripts/build-process-library.mjs` from the repository root and commit the refreshed catalog with its sources.

Read a strategy decision for intended scope, the current business service or contract for actual behavior, and a dated environment-specific result for a release claim. The [workflow requirements register](../../../docs/workflow-rtm.md) tracks selected requirements and outstanding validation. A historic launch cut or audit can be superseded. When sources disagree, explain which question each answers and cite the current authority.

When updating the model, change the narrowest affected reference and check its parent map and linked rules. Keep the portfolio readable in one sitting. Place detailed candidate decisions in the [Drools backlog](../joblots-drools-review/references/candidates.md). Use [process mapping](../process-mapping/SKILL.md) to expand a stage when the order, owner or exception matters.
