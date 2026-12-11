---
name: joblots-drools-review
description: Inventory JobLots business decisions for possible Drools evaluation. Use during a workflow review to record rule candidates, example cases, existing enforcement and open policy questions for a later migration.
---

# JobLots Drools review

Read the [candidate backlog](references/candidates.md) and the [existing BidRooms prototype](../../../rules-engine/README.md) first. A rule evaluates supplied facts and returns a decision or finding. The application that owns the transaction still checks current state and records what happened.

For each distinct decision, capture the vertical and trigger, facts, expected result, current authority, a contrasting case, and the outstanding question. Reuse an entry by decision and vertical when its wording changes. Use a stable local reference for a new entry. Keep open policy questions separate from candidates with known expected outcomes.

When asked to maintain the backlog, update the linked file and its source links. When asked only to explain a rule, answer from it and check the implementation if needed. For a migration proposal, identify who must decide the policy, how old and proposed decisions could be compared on the same facts, and where application-side authorization, payment or writes still belong. The existing [FitNesse scenarios](../../../rules-engine/src/test/resources/FitNesseRoot/BidRoomRisk/content.txt) are examples of input and expected output for a reviewer.
