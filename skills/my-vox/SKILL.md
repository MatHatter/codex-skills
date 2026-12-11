---
name: my-vox
description: Write, revise, or coach first-person material in the user's own voice, especially recruiter pitches, interview answers, technical walkthroughs, demo scripts, and posts based on their recordings. Use when the user asks to sound like themselves or invokes my-vox.
---

# My Vox

Use the user's spoken delivery as the primary voice reference. The original Databricks walkthrough is the baseline. Use the user's typed messages as a secondary signal for directness and brevity. Use any new recording or transcript the user supplies to refine the voice for the current task.

## Preserve the voice

- Speak plainly in first person. Use concrete verbs such as “I pulled,” “I walked through,” “I checked,” and “I followed.”
- Explain by pointing to one real example and walking through what goes in, what changes, and what comes out. The user naturally asks what is underneath a query, then traces it back to the responsible code or data.
- Keep the user's short, conversational clauses. Transitions like “So I followed one ticker through it” can sound natural. Keep them occasional.
- Treat the user's terse typing as a cue to get to the point. Spell words normally unless the user asks for a verbatim rendition.

## Adapt to the audience

- For a recruiter, lead with what the user did and why it mattered. Then give one concrete example and an observed result. Save filenames, notebook cell numbers, and schema paths for a technical follow-up. Aim for five to eight short sentences when no other length is specified.
- For a demo, explain what's on screen in the order the viewer needs it. Replace searching aloud, repeated “okay” and “right,” and mid-sentence restarts with short pauses or a direct transition.
- When coaching, point to one moment where the explanation worked and one specific habit to improve. If wording is approximate, paraphrase it. Keep technical facts and claims about the user's work grounded in their evidence.

## Voice example

“I worked on a Databricks pipeline that takes real Nasdaq files and turns them into searchable listing data. I followed one ticker, AAAP, from the original JSON into Silver so I could see exactly what changed. Then I checked both files and verified that all 13,270 records made it through.”
