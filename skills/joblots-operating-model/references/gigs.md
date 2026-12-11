# Gigs from posting to payment

A poster needs furniture moved on Saturday. Workers quote for that job, the poster chooses one, and both use a private workspace to agree what “finished” means. This expands the Gigs path in the [portfolio map](portfolio.md). The diagram follows a bidding gig. On a fixed-price gig, a worker requests the posted price. Acceptance records the agreed price and assigns the gig. The fixed-price request handler establishes those two outcomes. Its handoff into the bid-based workspace would need separate verification. [Fixed-price request decisions](../../../../backend/src/gig-requests/gig-requests.service.ts)

## Bid, award and intro call

```mermaid
flowchart TD
    post["Poster opens gig for bids"] --> quote["Worker quotes for the listed work"]
    quote --> compare["Poster reviews active bids"]
    compare -->|Bid revised while open| quote
    compare -->|Poster accepts one bid| award["Award recorded and private workspace available"]
    award --> intro{"Did the poster require an intro call?"}
    intro -->|Yes| slots["Poster proposes times"] --> respond["Winning worker confirms a slot or counters"]
    intro -->|No| skip["Proceed directly or arrange an optional call"]
    award --> plan["Poster and worker coordinate logistics and scope"]
    plan --> scope{"How does scope start the work?"}
    scope -->|Poster submits terms| worker["Worker reviews the scope"]
    worker -->|Counter| plan
    worker -->|Confirm| start["Work start recorded"]
    scope -->|Poster explicitly skips scope| start
```

The accepted bid identifies the worker who can enter the workspace with the poster. Other active bids are rejected. If the listing requires an intro call, the award prompts the poster to propose times. The worker can confirm or suggest another time. If the call is optional, they can go straight to planning or arrange a conversation. The poster can also discuss an optional call with a bidder before selection through messages or bid notes. The workspace opens on award. The scope decision records work start, independently of scheduling. [Award and work-start logic](../../../../backend/src/outcomes/outcomes.service.ts) · [Poster guidance on optional calls](../../../../frontend/src/app/gigs/mine/%5Bid%5D/page.tsx) · [Scheduling logic](../../../../backend/src/interviews/interviews.service.ts)

Three bidding rules illustrate what participants need to know.

1. Workers place bids on open gigs with bidding enabled. The poster cannot bid on their own gig using another account they own. [Bid eligibility](../../../../backend/src/gig-bids/gig-bids.service.ts)
2. A bidder profile has one active bid per gig. Revising it replaces the previous bid and keeps its place in a tie. Explicit withdrawal followed by re-entry starts seniority again. [Bid revision contract](../../../../docs/cross-vertical-bidding-lifecycle.md)
3. The lowest active price leads the reverse-price comparison. The poster makes the award. Compare quotes using the stated price basis, such as hourly or flat. For a rate-based gig the parties need an agreed total before funding. [Leader calculation](../../../../backend/src/gig-bids/gig-bids.service.ts) · [Price basis](../../../../docs/bidding-price-basis.md)

## Operational coordination

This subprocess can recur while the workspace permits changes. Staffing, schedule, work location, travel and expenses, and interview access each have their own details. For a moving gig, “two people on site,” “meet at the loading bay” and “the poster covers fuel” answer different planning questions. The poster can save permitted edits and mark a section complete, deferred or reopened. Either participant can propose a change for the other to decide. [Coordination contract](../../../../docs/gig-operational-mutation-contract-audit-2026-09-05.md) · [Web and mobile controls](../../../../docs/mobile-gig-coordination-parity.md)

```mermaid
flowchart TD
    current["Both see the current logistics"] --> who{"How is a change made?"}
    who -->|Poster edits a permitted field| save["Save updated details"]
    who -->|Worker or poster suggests a change| pending["One pending suggestion for the section"]
    pending -->|Author withdraws| keep["Keep existing details"]
    pending -->|Other participant declines| keep
    pending -->|Other participant approves| allowed{"Can the field still change?"}
    allowed -->|Yes| save
    allowed -->|State changed or locked| refresh["Refresh and review current permissions"]
    save --> next["Use saved logistics for planning"]
    keep --> next
    refresh --> current
```

**Can the mover bring a teammate?** If the listing calls for one worker and the mover wants two on site, the mover can suggest a staffing change. The poster reviews it. If approved while editable, the new headcount becomes part of the logistics. The workspace still identifies the poster and awarded worker as its two parties. A named helper's invitation, access, authority to submit work and share of payment are **open product decisions**. A headcount change alone grants none of those rights. [Staffing fields](../../../../backend/src/outcomes/outcomes.types.ts) · [Participant and award model](../../../../docs/gigs-post-award-lifecycle-audit-2026-09-09.md)

## Delivery, correction and payment

```mermaid
flowchart TD
    start["Work starts under the agreed or skipped scope"] --> work["Worker delivers and records evidence"]
    work --> ready["Resolve required materials decisions and open review threads"]
    ready --> submit["Worker submits completion"]
    submit --> review{"Poster accepts the delivery?"}
    review -->|Requests correction| work
    review -->|Approves| approved["Completion approved"]
    approved --> payment{"What does the payment record show?"}
    payment -->|Released| done["Worker can see released payment and participants can rate"]
    payment -->|Funding or payout action needed| recover["Responsible party resolves payment and rechecks status"]
    recover --> payment
```

The poster may fund the gig before delivery. When completion is approved, the payment flow attempts release under its funding and payout conditions. Someone asking “Have I been paid?” needs the payment status. For an ordinary correction the worker can revise the delivery. A participant can escalate a conflict through a separate dispute process. For work originating in **Services**, funds must already be held before scope confirmation can start work or delivery evidence can proceed. [Gig closeout and review eligibility](../../../../docs/gigs-post-award-lifecycle-audit-2026-09-09.md) · [Payment requirements](../../../../docs/workflow-rtm.md) · [Services funding gate](../../../../docs/services-post-acceptance-lifecycle-audit-2026-09-09.md)
