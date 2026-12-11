# Jobs · from application to confirmed work

A shop is hiring two shift leads. Each applicant needs to know whether the employer is still reviewing them, has offered them a job, or is waiting for their reply. The employer can move one candidate forward while continuing to interview others. This is the employment path in the [portfolio map](portfolio.md).

## Apply, interview and select

```mermaid
flowchart TD
    post["Employer opens a job"] --> apply["Candidate applies"]
    apply --> review["Employer reviews the active application"]
    review -->|More information needed| invite["Employer invites the candidate to interview"]
    invite --> meet["Employer and candidate arrange a time"] --> review
    review -->|Candidate withdraws first| withdrawn["Application withdrawn"]
    review -->|Employer rejects| rejected["Candidate can view the decision"]
    review -->|Employer selects| selected["Candidate is selected"]
    selected --> offer["Employer can now send this candidate an offer"]
```

**Who owns the next move?** Only an open posting takes new applications. On an external-apply posting, JobLots tracks the handoff to the employer's site. The candidate completes the external form and can report whether they submitted it. Opening the link alone leaves submission unconfirmed. On-platform, the employer can review screening answers, request more information, invite the candidate to interview, or decide directly. The interview invitation and the agreed meeting time are separate steps. [Application and interview workflow](../../../../docs/audits/jobs-prompt-2.md) · [Application service](../../../../backend/src/job-applications/job-applications.service.ts)

**When intake changes.** Selecting a candidate leaves the posting open for other applicants. Closing the posting stops new applications while allowing decisions on ones already received. Cancelling it stops new selections. A candidate can withdraw their own active application. If the employer later records interest in a rejected candidate, that note preserves the rejection and creates no offer or appointment. [Posting and selection rules](../../../../docs/jobs-post-selection-lifecycle-audit-2026-09-09.md) · [Reconsideration](../../../../docs/jobs-correspondence-reconsideration-proposal.md)

## Respond to the offer and confirm work

```mermaid
flowchart TD
    offer["Employer sends offer to selected candidate"] --> decision{"Candidate's response?"}
    decision -->|No reply yet| pending["Offer remains pending"]
    pending -->|Candidate replies| decision
    decision -->|Declines| closed["Offer ends"]
    decision -->|Accepts| accepted["Offer accepted"]
    accepted --> employer["After working together, employer confirms"]
    accepted --> candidate["After working together, candidate confirms"]
    employer --> both["Both confirmations recorded"]
    candidate --> both
    both --> wait["JobLots applies the review waiting period"]
    wait --> eligible["Each party can review the other when eligible"]
```

**Example.** The manager selects Sam and sends an offer. Sam can accept or decline. If Sam accepts, then the manager confirms they worked together, Sam's confirmation is still due. The review clock starts when both have confirmed. The waiting period is configurable. [Offer, response and confirmation rules](../../../../backend/src/gig-reputation/role-reputation.service.ts)
