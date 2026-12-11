# Marketplace · from listing to handover

A seller lists a desk for pickup or shipping. Who acts next depends on how the buyer acquires it. A purchase request needs the seller's consent and buyer funding. An eligible Buy Now purchase or auction win uses a card payment. This expands the item path in the [portfolio map](portfolio.md).

## Request a fixed-price item

```mermaid
flowchart TD
    list["Seller publishes price, quantity and available handover methods"] --> request["Buyer requests quantity and chooses pickup or shipping"]
    request --> pending["Seller reviews pending request"]
    pending -->|Declines| decline["Buyer sees the decision"]
    pending -->|Buyer cancels or response time expires| stop["Request ends"]
    pending -->|Accepts and stock is available| reserve["JobLots reserves units and opens a private workspace"]
    reserve -->|Funding never starts within grace period| lapse["Unfunded request lapses"]
    reserve -->|Buyer funds escrow| held["Money held for this purchase"]
    held -->|Shipping| ship["Seller ships to the agreed address and marks it shipped"]
    held -->|Pickup| pickup["Seller and buyer meet at the agreed pickup location"]
    ship --> finish["Buyer and seller follow delivery and payment in their workspace"]
    pickup --> finish
```

The buyer chooses from the seller's offered methods and supplies a complete address when requesting shipping. Available quantity matters again at acceptance. The seller can mark a shipping request shipped only after escrow is funded. If the response window expires before acceptance, the buyer needs a new request. If an accepted purchase lapses before funding starts, the buyer has made no payment. [Purchase request and fulfillment rules](../../../../backend/src/marketplace-items/marketplace-item-purchase.service.ts)

## Buy Now or win an auction

```mermaid
flowchart TD
    method{"Which purchase option is available?"}
    method -->|Buy Now| checkout["Buyer confirms the displayed price at checkout"]
    method -->|Auction| bid["Bidders compete until the auction closes"]
    bid -->|No active bids| unsold["Auction closes without a buyer"]
    bid -->|Winning bid| charge["JobLots attempts to charge the winner's saved card"]
    charge -->|Payment needs attention| retry["Winner checks payment and retries when eligible"] --> charge
    charge -->|Paid| stock{"Is stock allocated and fulfillment clear?"}
    checkout -->|Payment confirmed| stock
    stock -->|Paid but oversold| refund["Buyer can request an inventory refund if eligible"]
    stock -->|Payment disputed| hold["Seller holds fulfillment"]
    hold -->|All disputes cleared favorably| stock
    hold -->|Chargeback lost| blocked["Order stays blocked"]
    stock -->|Shipping| address{"Complete address on the order?"}
    address -->|Missing| supply["Buyer provides the shipping address"]
    supply --> ship["Seller ships and marks the order shipped"]
    address -->|Yes| ship
    ship --> received["Buyer confirms delivery after receipt"]
    stock -->|Ready for pickup| pickup["Buyer and seller meet"]
    pickup --> collected["Buyer confirms pickup"]
```

**Which price wins?** For an auction that runs to its deadline, the highest active bid wins. Earlier bidding seniority breaks a price tie. A private auto-bid ceiling limits how far JobLots can bid for that buyer. The winner owes the winning amount. If the charge fails, the winner retains the payment follow-up. A seller with an eligible listing can also offer Buy Now, including a published instant price on an open auction. That purchase uses checkout at the stated price. [Bid ranking](../../../../backend/src/marketplace-items/auction-bid.ts) · [Auction close and winner payment](../../../../backend/src/marketplace-items/marketplace-auction-close.service.ts) · [Buy Now eligibility](../../../../backend/src/marketplace-items/marketplace-instant-checkout.service.ts)

**Who can confirm receipt or request a refund?** A winning bidder whose paid order needs shipping supplies a missing address before the seller can mark it shipped. The buyer confirms delivery after receipt, or collection after a pickup. A paid order that could not be allocated stock gives that buyer a specific refund path. An open payment dispute pauses fulfillment and blocks this refund. A lost chargeback keeps fulfillment blocked. [Paid-order controls](../../../../backend/src/marketplace-items/marketplace-instant-checkout.service.ts) · [Buyer and seller workflows](../../../../docs/mobile-round-9-marketplace-workflow.md)

**Example.** A desk auction closes with Lee in the lead, but Lee's saved card fails. The seller keeps the desk. Lee can correct the payment issue and retry when eligible. Once payment succeeds and stock is allocated, the seller can arrange handover. Lee confirms pickup after collecting the desk.
