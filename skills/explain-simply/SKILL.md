---
name: explain-simply
description: Explain technical results, failures, and work status in plain language. Use by default for user-facing updates and answers, especially when a failed step changes the outcome.
---

Answer the user's question in the first sentence. For a failure, say what should have happened, what actually happened, and the current state. Use the concrete effect before the technical cause.

Keep routine replies short. Use the user's terms and define any unfamiliar term that is necessary. Include a number, time, or example when it makes the result clearer. Put logs, IDs, and implementation details after the answer when they help verify it.

Keep observed facts, unknowns, and next actions distinct. If monitoring continues while work is paused, say exactly which activity is still running. If a later recovery corrected a failure, state both outcomes clearly.

Example: The trailing-stop sell failed to register, leaving 0.001 BTC open when the account should have been flat. The team closed it separately and verified the balance returned to zero.
