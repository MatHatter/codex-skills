# Bidding decisions across JobLots

A leading bid answers “who ranks first right now?” An award answers “who gets the work, room or item?” Each vertical makes the second decision differently. Examples below assume eligible participants, valid prices and open bidding unless a close is specified.

## Compare bidding rules

| Vertical | Can I change the amount? | Where do withdrawals count? | Who wins? |
| --- | --- | --- | --- |
| Gigs | Raise or lower within the gig budget. | Per worker profile on this gig. | Lowest price leads. The poster chooses an eligible active worker. |
| BidRooms | Raise or lower an ordinary monthly rent offer within the listing terms. | Per renter account across all rooms. | The host chooses freely in manual selection. Ranked rooms use the highest qualifying offer. |
| Marketplace | An auction bid must meet the current minimum and cannot decrease. | Per buyer account on this item. | Highest settled active bid wins at close. The winner’s payment can still need attention. |

An ordinary revision preserves the first-bid time used for a price tie. Explicit withdrawal gives up that priority. Re-entry starts a new time. A tie on both amount and time goes to the smaller bid ID. Ordinary withdrawals require a 60-second hold from the current bid and allow five explicit exits per rolling 24 hours within the scope shown above.

## Gigs · revise a quote, leave or win the work

```mermaid
flowchart TD
    open["Poster opens a gig for quotes"] --> bid["Worker submits a price within budget"]
    bid --> change{"What happens next?"}
    change -->|Revise| edit["Worker replaces quote and keeps tie priority"]
    change -->|Withdraw| exit["After hold and within quota, worker exits"]
    exit -->|Return while open| fresh["New quote gets a new place in line"]
    edit --> rank["Lowest active price leads"]
    fresh --> rank
    change -->|Compare quotes| rank
    rank --> award["Poster selects an eligible active worker"]
    award --> work["JobLots assigns gig, rejects other active bids and opens workspace"]
```

**Revision and exit.** A worker profile has one active quote per gig. The worker can raise or lower it within the gig’s allowed budget. A replacement keeps the original tie time and starts a new 60-second withdrawal hold. At most five explicit withdrawals are allowed per worker profile on that gig in a rolling 24 hours. Revisions do not consume that allowance. [Bid submission and withdrawal](../../../../backend/src/gig-bids/gig-bids.service.ts)

**Tie and award.** Lowest active price leads. Equal prices go to the earliest carried first-bid time, then the smaller bid ID when times also match. An automatic bid can improve the worker’s price down to their private floor. The poster still chooses an eligible active bid. [Price ranking](../../../../backend/src/gig-bids/auto-bid.ts) · [Award and workspace](../../../../backend/src/outcomes/outcomes.service.ts)

**Example.** Ana quotes $100 first, Ben quotes $95, then Ana revises to $95. Ana leads the tie. If she explicitly withdraws and returns at $95, Ben leads. In either case the poster can choose either active worker.

## BidRooms · change a rent offer and select a renter

```mermaid
flowchart TD
    bid["Renter offers monthly rent on a bidding room"] --> decision{"Keep, revise or withdraw?"}
    decision -->|Revise| edit["Replace offer and retain tie time"]
    decision -->|Withdraw and return| fresh["Check exit limits, then start with fresh priority"]
    decision -->|Keep| policy{"Which selection policy did the host set?"}
    edit --> policy
    fresh --> policy
    policy -->|Manual| manual["Host chooses an active renter"]
    policy -->|Highest| rank["Rank active rents highest first"]
    rank --> close{"At decision time, does the leader qualify?"}
    close -->|Yes| winner["Host selects leader or JobLots awards at automatic close"]
    manual --> notify["Selected renter gets the acceptance in their BidRooms inbox"]
    winner --> notify
    close -->|No, automatic award| none["JobLots closes the room without a winner"]
    close -->|No, host selection| blocked["Host cannot award this offer under the room terms"]
```

**Revision and exit.** A renter may raise or lower an ordinary offer subject to the room’s starting floor if set. Its replacement retains the first active offer’s time. Explicit withdrawal restarts priority on return. The hold is 60 seconds from the current offer, and five explicit withdrawals are allowed per renter account across all rooms in a rolling 24 hours. A pending Reserve Now request has a separate cancellation path outside this ordinary-offer allowance. [Room bidding service](../../../../backend/src/bidrooms/room-bids.service.ts)

**Tie and award.** In ranked rooms the highest eligible monthly rent leads. Equal amounts use the earliest carried time, then the smaller bid ID. With a configured deadline the host waits until it passes to award a ranked room. The winning rent must meet any minimum winning rent. Automatic award requires ranking and a deadline. Without a qualifying active offer it closes without a winner. On eligible rooms a late improvement can extend the deadline. A manual-selection host chooses among active offers. [Ranking, thresholds and deadline extensions](../../../../backend/src/bidrooms/bidding-rules.ts) · [Selection and close](../../../../backend/src/bidrooms/room-bids.service.ts)

**Example.** Ana offers $900 first, Ben offers $950, and Ana revises to $950. In highest-rent mode Ana leads. Withdrawing and returning at $950 puts Ben first. If the host set a $1,000 minimum winning rent and automatic close, neither wins at $950.

After an award, the selected renter can open their BidRooms inbox to see the acceptance. Other renters with competing active offers or pending reservation requests receive the outcome for their own participation. [BidRooms award confirmation](#bidrooms-award-confirmation)

## Marketplace · raise an auction bid and settle the sale

```mermaid
flowchart TD
    open["Seller opens an auction"] --> bid["Buyer places eligible bid with saved payment card"]
    bid --> next{"What does the buyer do?"}
    next -->|Raise| raise["Meet current minimum and retain tie time"]
    next -->|Withdraw while open| leave["Check hold and item quota, then remove active bid"]
    leave -->|Re-enter| fresh["Meet current minimum with fresh tie time"]
    next -->|Hold| close{"Any active bids at auction close?"}
    fresh --> close
    raise --> close
    close -->|No| unsold["Auction ends without a sale"]
    close -->|Yes| win["Highest settled bid wins, then earliest tie time"]
    win --> charge{"Can the winner's card be charged?"}
    charge -->|Yes| fulfill["Order goes to fulfillment"]
    charge -->|No| retry["Winning bid awaits payment recovery"]
```

**Revision and exit.** An eligible buyer with a saved payment card has one active bid per item. A revision cannot lower it and must satisfy the opening minimum or the competing high bid plus the increment. The increment is 1% bounded between $1 and $50. A private maximum lets JobLots raise the price only as needed. An explicit withdrawal requires an open auction without an instant-purchase claim, 60 seconds since the current bid, and fewer than five explicit exits by this account on this item in the rolling 24 hours. A replacement retains priority. Returning after explicit withdrawal must meet the new minimum and starts a new tie time. [Auction eligibility and edits](../../../../backend/src/marketplace-items/marketplace-auction-bids.service.ts)

**Tie and award.** At close, JobLots ranks settled active bids by highest price, earliest carried time, then smaller bid ID. It attempts to charge the winner the settled price. A failed charge leaves the winning bid in payment recovery. No active bids means no sale. Buy Now follows a separate checkout path. [Auction ranking](../../../../backend/src/marketplace-items/auction-bid.ts) · [Auction settlement](../../../../backend/src/marketplace-items/marketplace-auction-close.service.ts)

**Example.** If two active bids settle at $105 and Ana has the earlier tie time, Ana wins at $105. Ben cannot force a tie by entering the displayed high price when a higher minimum applies. If Ana’s charge fails, Ben does not automatically become the buyer.

## BidRooms award confirmation

**Host selection.** The host chose the renter who offered $900 while a $1,000 offer was active. The confirmation named the selected renter and offer. That renter’s BidRooms inbox showed one acceptance, even after the host retried. The renter who offered $1,000 saw one “not selected” alert. [Host and automatic award checks](../../../../backend/test/room-bid-award-notifications.postgres.cjs)

**Automatic award.** At the deadline, a highest-offer room awarded the $1,000 offer. Each winner saw one acceptance and the other renter saw one “not selected” alert. Running the deadline check again produced no duplicate. In both host and automatic awards, the winner also had a pending reservation request and received only the acceptance. With a $1,200 minimum winning rent, the highest-offer room closed without a winner or a winner alert. [Host and automatic award checks](../../../../backend/test/room-bid-award-notifications.postgres.cjs)

**QA award rerun on Android, December 5, 2026.** The host picked the $900 renter over the $1,000 offer in room 2066584d. Automatic highest awarded $1,000 in room cd2f5e9d. The former lowest-rent result in room 62ee3562 documented a defect and is excluded from BidRooms passes. Each winner had one acceptance in their JobLots inbox. Android retrieved three emails from the private QA mailbox. Each envelope named the winning renter, and each message linked to the corresponding room. The host and other renter received no winner email. Retries produced no duplicate, and the $1,200 minimum produced no winner or winner email. These cases ran against disposable PostgreSQL and the application’s SMTP sender. [Award and notification service](../../../../backend/src/bidrooms/room-bids.service.ts)

**Push delivery on Android, December 6, 2026.** The Expo cloud QA APK installed on an Android 11 emulator and registered a real token. Each test case bound that emulator to its winning QA renter. Android received exactly one JobLots notification with the matching room ID for the host-selected 900-dollar offer (4dec0a67), the automatic highest 1,000-dollar offer (6eaed75d) and the historical lowest-rent defect (e6a9b9d1, excluded from passes). Other test renters received no winner alert in their JobLots inbox, and the below-reserve room generated no winner push. The run used disposable PostgreSQL, the JobLots award and push worker code, and an Android notification listener. [Mobile push registration](../../../../mobile/src/features/notifications/pushRegistration.ts) · [Android QA build](../../../../mobile/README.md)

**Neon dev delivery verified, December 6, 2026.** The host selected the $900 renter over the $1,000 offer in room fe6b46b6-3da5-45ed-84dc-6387e0e8015c. The deadline worker awarded the $1,000 offer over $900 in room 2aac50a0-11d8-4af3-9729-a384ba689796. For each award, opening the Android tray notification produced room_bid_accepted with the matching room ID on the emulator registered to the winner. MailHog captured exactly one acceptance email for each room, addressed only to its winning renter. Both checks used the same QA winner account. The Expo QA registration helper supplied the device token to the authenticated dev API.

**Hosted staging.** On December 6, 2026, staging.alphalion.com failed DNS resolution from the host network. GitHub listed no deployment under the staging environment. Authenticated inspection of the JobLots Vercel project confirmed its frontend Preview is ready. BACKEND_URL, NEXT_PUBLIC_BACKEND_URL and NEXT_PUBLIC_API_URL each use one shared Preview and Production setting, with no branch override. Preview has no separately configured test backend for this run. Host selection and automatic highest rent were blocked before room creation. Push and email receipt are unverified for both. The staging SMTP configuration in the repository routes mail to a test inbox. The Android push receipts were verified against a disposable QA backend. Delivery through hosted staging and to external renter mailboxes remains unverified. [Staging service configuration](../../../../docker-compose.stag.yml)

## Open product questions

- **Withdrawal allowance.** Should a renter who leaves five different rooms lose the ability to withdraw from a sixth, while a worker or buyer gets a fresh allowance on each listing? Product should confirm the scope before we standardize the wording or rule. [Withdrawal scopes](bidding.md#compare-bidding-rules)
- **BidRooms after close.** In a ranked room awaiting host selection, an active renter can currently withdraw after the offer deadline. Should offers become binding at the deadline or only at award? This changes which renter the host can select. [Renter withdrawal and host selection](../../../../backend/src/bidrooms/room-bids.service.ts)
- **Auction payment recovery.** If the winner never pays, what retry window and seller options should end recovery? An automatic runner-up offer would require a new policy and buyer consent. [Winner retry and review](../../../../backend/src/marketplace-items/marketplace-auction-close.service.ts)
- **Drools rollout.** Who owns differences between the application and a parallel rule evaluation, and what comparison results would justify relying on a rule? The existing integrity prototype supplies review signals. A production decision needs an owner and agreed test cases. [Current prototype](../../../../rules-engine/README.md)
