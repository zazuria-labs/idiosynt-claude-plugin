---
name: your-wits-responsibilities
description: Show the person what their Idiosynt wits have been working on by themselves and what is waiting on them. Use when the person asks what their wits have been doing, what is waiting on them, what a wit found on one of its responsibilities, or how a wit's ongoing work is going.
---

A wit can hold responsibilities for the person: ongoing work, such as a weekly look at a market or a competitor, that it does on a schedule without the person in the room. Idiosynt's tools call these standing jobs. A run takes no action outside Idiosynt: a wit does not send, post or buy anything on its own.

## Seeing the work

1. Call `standing_work`. It lists each responsibility, the wit that holds it and where its latest run stands: a decision that needs the person, new work to read, or nothing waiting.
2. Lead with anything that needs the person's decision, then new work to read. Say plainly when nothing is waiting.
3. `standing_work` returns names and states, not the work itself. To hear what a run found, call `talk_to_construct` for that wit and ask, in the person's words, what the latest run on that responsibility found. Present the reply in the wit's own words under its attribution line, as the work-with-your-wits skill describes.
4. When the run needs a decision, the wit asks it in its reply. The person's answer goes back to that wit unchanged.
5. If a reply points to a document the wit made during a run, read it with `read_artifact` and say which version and date you read.

## Setting up, pausing and changing

Responsibilities are set up, started, paused and changed in Idiosynt itself, not here. If the person wants a new one, they can talk it through with the wit here, and the wit can say what it would take on; the person then starts it in Idiosynt. Do not say a responsibility was started, paused or changed from Claude.
