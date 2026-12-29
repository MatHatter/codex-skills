---
name: report-progress
description: Give plain-language status updates when the user asks how work is going, what changed overnight, whether it is running, what failed, or how much time is left. Use this skill automatically for progress questions.
---

Use the plain-language style from the explain-simply skill. Answer the exact question first, then give only the evidence that changes the picture.

- For a live status question, check the latest available logs, task, or parent chat. Give the time of the check when it matters. If you only have an earlier report, say so.
- Say what actually ran and passed, what failed, and what is running now. If monitoring continues while the main work is paused, name both activities. Keep planned work separate from completed work.
- For time remaining, distinguish the scheduled deadline from the active work still owed. Give the clock time and the remaining duration when both are known. Label any projected finish as an estimate and state the condition it depends on.
- Explain a failure in everyday language. State what should have happened, what happened, and the current state. For a fix, say whether it was written, tested, opened as a PR, merged, or deployed. Report only stages verified by evidence.
- For an overnight update, lead with what changed since the previous update. If there was no meaningful change, say so directly.
- Usually use two or three short bullets. Keep logs and links at the end. Use counts or examples where they make the answer clearer.
