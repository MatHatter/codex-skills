# BidRooms from listing to move-out

A host publishes a room with rent, conditions and a way to apply or make an offer. The renter needs to know how selection works before committing. The host needs to know when a choice becomes an agreement and when a tenancy actually begins. This expands the room path in the [portfolio map](portfolio.md).

```mermaid
flowchart TD
    listing["Host publishes room and rental terms"] --> mode{"Which path does the listing offer?"}
    mode -->|Fixed| apply["Renter applies at stated rent"] --> review["Host reviews application"]
    mode -->|Bidding| bid["Renter makes monthly offer"] --> policy["Resolve offer under published selection and award rules"]
    mode -->|Reserve Now enabled| reserve["Renter confirms published conditions at the Reserve Now rent"]
    reserve --> method{"Reservation mode?"}
    method -->|Host approval| pending["Host reviews reservation request"]
    method -->|Automatic and eligible| selected["Renter selected"]
    review -->|Accepted| selected
    pending -->|Approved| selected
    policy -->|Eligible winner| selected
    review -->|Declined| stop["Renter can return to discovery"]
    policy -->|No qualifying award| none["No winner from this offer decision"]
    selected --> doc["Prepare agreement and review current terms"]
    doc -->|Terms change| doc
    doc -->|Both sign current version| tenancy["Host and renter manage current tenancy"]
    tenancy -->|Continue| renew["Review renewal terms"]
    tenancy -->|Leave| move["Record move-out and deposit disposition"]
```

**How a room is awarded.** Fixed-price applications and competing offers follow different rules. A bidding listing can use host selection or rank offers by highest eligible rent. Automatic award requires a ranked policy and a deadline. A winning threshold can leave a listing without a qualifying offer. Reserve Now is an optional path on an eligible bidding listing, with its own host-approval or automatic setting. The renter confirms the published conditions and the system checks current availability. [Room policy](../../../../backend/src/bidrooms/bidding-rules.ts) · [Offer and reservation decisions](../../../../backend/src/bidrooms/room-bids.service.ts)

**What follows selection.** When a host selects a competing offer or a ranked room awards automatically, the winning renter can see the acceptance in their BidRooms inbox. The host and renter can then prepare and sign the agreement. Changed terms require fresh consent. During tenancy the host and renter have different actions for charges, repairs, renewal and moving out. The product records deposit itemization and return. Moving deposit money is outside that bookkeeping workflow. [Verified award confirmation](bidding.md#bidrooms-award-confirmation) · [Agreement workflow](../../../../docs/mobile-round-10-bidrooms-workflow.md) · [Tenancy lifecycle](../../../../docs/bidrooms-mobile-tenancy-capability-audit-2026-09-08.md)

**Example.** A renter accepts the advertised Reserve Now rent for a room configured for host approval. Their request is pending until the host approves it. A signed agreement is a later milestone. This distinction lets the renter ask “Do I have the room?” and get an answer grounded in what both parties have actually done.
