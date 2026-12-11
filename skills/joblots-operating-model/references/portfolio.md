# What JobLots brings to market

JobLots is a local marketplace where people and businesses can find a room, hire someone for a task, book a service, apply for a job, or buy an item. Its promise is to carry the relationship past discovery. A renter can see what terms they offered and what they are signing. A gig worker can see what the poster accepted, what work is due, who needs to respond and whether payment was released. Each side has a record of the decisions that matter to them. [Platform workflow evidence](../../../../docs/joblots-final-platform-certification-2026-09-10.md)

## The first reason to come back

The August launch decision starts with **BidRooms**. A host with one real room and a few interested renters can already get a useful outcome. Once someone has found a room, moving, cleaning and assembly are natural reasons to post a **Gig** using the same account. **Jobs** follows when there are enough employers and candidates locally for a hiring marketplace to be useful. The proposed signals are active listings and weekly accepted offers in the launch area, then employer and candidate density. The strategy leaves the numeric thresholds open. Services and Marketplace have workflows in the repository. Their place in this launch sequence is unspecified. [Launch strategy](../../../../docs/bidrooms-release-strategy-2026-08-08.md)

The earlier July proposal centered on Gigs, Jobs and feeds. Use that document for the origin of gig price competition and the August decision for launch order. Use the current requirements and release evidence for availability. The five-vertical model describes the product's breadth. Launch geography, current adoption and live transaction volume need separate evidence. [July proposal](../../../../docs/v1-launch-plan-and-bidding-wedge-2026-07-09.md) · [Workflow requirements and release checks](../../../../docs/workflow-rtm.md)

**How the business can earn money.** The documented model includes a poster fee when a gig is funded and a worker fee when payment is released. Subscription plans are another potential source of revenue. Effective prices and enabled benefits depend on the environment. For an investor asking what customers actually pay today, use a current pricing record and distinguish a fee schedule from realized revenue. [Gig fee model](../../../../docs/marketing-pricing-plans.md) · [Subscription entitlements](../../../../docs/subscription-entitlements-current.md)

## Portfolio process map

```mermaid
flowchart LR
    need{"What does the customer need?"}
    need -->|A room| room["BidRooms · apply or offer"] --> terms["Host and renter sign terms"] --> tenancy["Manage the tenancy"]
    need -->|A task done| gig["Gigs · post work and review bids"] --> award["Poster selects a worker"] --> work["Agree scope and deliver work"]
    need -->|A provider's service| svc["Services · request a priced booking"] --> booking["Provider accepts request"] --> held["Customer funds the work"] --> work
    work --> closeout["Review delivery and check payment"]
    need -->|Employment| job["Jobs · apply for a role"] --> offer["Employer selects and makes an offer"] --> hire["Candidate responds and both confirm work"]
    need -->|An item| item["Marketplace · request, buy or bid"] --> order["Confirm the order and payment"] --> receipt["Ship or pick up and record receipt"]
```

Read each row as a successful path. Follow a vertical below for who acts next, how a participant can decline, and what counts as completion.

## What each vertical must deliver

| Vertical and participants | Main functions | What success looks like to them |
| --- | --- | --- |
| **BidRooms** · host and renter | Publish a room and terms, discover it, apply at the stated rent or make a monthly offer, resolve selection under the listing's rules, prepare and sign the agreement. | The renter knows what they agreed to. Both parties can return to the tenancy for charges, renewal, maintenance or move-out. [Room journey](bidrooms.md) |
| **Gigs** · poster and worker | Describe a task, compare bids, choose a worker, agree scope and logistics, review work and handle payment. Fixed-price postings have a separate request path. | Both sides can see the accepted terms, what was delivered, any requested corrections and the payment outcome. [Gig journey](gigs.md) |
| **Jobs** · employer and candidate | Publish a role, apply, review candidates, communicate or interview, select, make an offer and receive the candidate's response. A posting can have multiple selections. | A candidate can distinguish an employer's interest from an offer they accepted. The parties can confirm the working relationship and later review it when eligible. [Jobs journey](jobs.md) |
| **Services** · customer and provider | A provider advertises work they already offer. A customer can ask a question or request a priced booking. The provider accepts or declines. Acceptance opens a private gig workspace with the customer as payer and provider as worker. | The customer can fund the agreed work, review delivery and see the release outcome. An inquiry alone creates no paid commitment. [Services journey](services.md) |
| **Marketplace** · seller and buyer | List goods with price and fulfillment terms. A buyer can request a purchase, bid on an auction or use instant checkout where enabled. The participants arrange shipping or pickup and handle receipt or an eligible refund. | A seller knows which order to fulfill. A buyer can tell whether it was paid, received or refunded. [Marketplace journey](marketplace.md) |

## Functions that connect the verticals

- **Identity and discovery.** Personal and business profiles, search, feeds and saved listings help the two sides find each other and know which profile is acting. A saved listing expresses interest. The application, offer, request or order records the next commitment. [Cross-vertical identity and discovery](../../../../docs/cross-vertical-certification-prompt-1-2026-09-09.md)
- **Communication and coordination.** Messages and alerts bring participants back to the specific request, job application or workspace. The decision stays with the person authorized to make it. A message proposing a new price and an accepted price change have different consequences. [Workflow requirements](../../../../docs/workflow-rtm.md)
- **Money, trust and recovery.** Each vertical defines what can be paid, reviewed or disputed. A gig worker checks payment release, an item buyer confirms receipt, and a tenant can review charges or deposit bookkeeping. Use the record for that relationship before describing who has been paid or may leave a review. [Platform workflow evidence](../../../../docs/joblots-final-platform-certification-2026-09-10.md) · [Tenancy capabilities](../../../../docs/bidrooms-mobile-tenancy-capability-audit-2026-09-08.md)

For an investor conversation, follow one person's need across these functions. For example, a renter signs for a room, then posts a separate moving gig. Acceptance of the rental terms establishes the housing relationship. Choosing a mover establishes a second relationship with its own price, responsibilities and payment record. This is an illustrative customer journey.
