# Services · from inquiry to paid delivery

A cleaner lists a move-out cleaning package with an oven-cleaning add-on. A customer can ask whether a Saturday visit is possible or request the priced package. The provider's answer to a question starts a conversation. Accepting the booking gives both parties a private place to fund, deliver and review the work. This expands Services in the [portfolio map](portfolio.md).

## Ask a question or book a package

```mermaid
flowchart TD
    list["Provider publishes service"] --> intent{"What does the customer want?"}
    intent -->|Discuss details| ask["Customer sends an inquiry"]
    ask --> reply["Provider replies in Messages"]
    reply -->|Customer chooses a priced option| request["Customer submits booking request"]
    intent -->|Book a priced option| request
    request --> pending["Provider reviews package, add-ons and total"]
    pending -->|Provider declines| declined["Request declined"]
    pending -->|Customer cancels while pending| cancelled["Request cancelled"]
    pending -->|Response deadline passes| expired["Request expires"]
    pending -->|Provider accepts| workspace["JobLots opens a private gig workspace"]
```

**What commits the terms?** A customer can inquire about an unpriced service. To book, they submit a purchasable option. JobLots records the price, currency and chosen add-ons with the request. Repeating the same pending request reuses it. To change the selection, the customer can cancel the pending request and submit the desired package. The provider decides whether to accept before its response deadline. [Inquiry and booking paths](../../../../docs/service-conversation-commerce-audit-2026-09-14.md) · [Package and decision rules](../../../../backend/src/profiles/service-offers/service-offer-purchase.service.ts)

## Fund, deliver and review

```mermaid
flowchart TD
    workspace["Accepted booking opens private workspace"] --> funds{"Are customer funds held for this booking?"}
    funds -->|Awaiting funding| fund["Customer funds the agreed amount"]
    fund -->|Check recorded result| funds
    funds -->|Payment in progress or uncertain| check["Customer checks current payment status"] --> funds
    funds -->|Funding never started and grace period elapsed| lapse["JobLots lets the unfunded booking lapse"]
    funds -->|Yes| scope{"How does the customer handle scope?"}
    scope -->|Submits terms| terms["Provider reviews the terms"]
    terms -->|Counters| scope
    terms -->|Confirms| start["Work starts"]
    scope -->|Explicitly skips scope| start
    start --> deliver["Provider records delivery evidence and submits completion"]
    deliver --> review{"Customer's decision?"}
    review -->|Changes needed| revise["Provider corrects and resubmits"] --> review
    review -->|Approve| release["JobLots attempts payment release"]
    release -->|Released| paid["Provider sees released payment and both can rate"]
    release -->|Payout action needed| resolve["Responsible party resolves the payment issue"]
    resolve -->|Check release outcome| release
```

**Who can start the work?** The customer is the payer and the provider is the worker. Acceptance opens the workspace once. A confirmed hold on this booking allows the scope decision to start work. If funding has started and its result is uncertain, the parties check payment status. The automatic lapse path applies to an untouched, unfunded booking after its grace period. [Funding and lapse rules](../../../../backend/src/profiles/service-offers/service-offer-funding-lifecycle.ts) · [Workspace funding and delivery](../../../../docs/services-post-acceptance-lifecycle-audit-2026-09-09.md)

**Example.** The cleaner accepts Friday night. On Saturday morning the customer still sees “awaiting funding.” The customer's next action is to fund the booking. Later, if the customer requests another oven photo, the provider can correct the delivery and resubmit. Approval triggers a release attempt. The recorded release establishes payout and rating eligibility. Disputes over active work use the same participant process as a gig. [Gig delivery and correction map](gigs.md#delivery-correction-and-payment) · [Service review eligibility](../../../../docs/services-reputation-consolidation-audit-2026-09-09.md)
