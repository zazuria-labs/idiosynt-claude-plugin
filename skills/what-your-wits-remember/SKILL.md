---
name: what-your-wits-remember
description: Show what one of the person's Idiosynt wits remembers about them and their business, record the person's corrections, and start a fresh session with a wit. Use when the person asks what a wit knows or remembers, how a wit's advice has fared, says a wit's recollection is right, wrong or out of date, or wants to start over with a wit.
---

Each wit keeps its own memory of the person's business in Idiosynt, and the same memory goes with the wit into Idiosynt, Claude and ChatGPT. The wit already carries it into every reply; these steps are for when the person wants to see it or correct it.

- When the person asks what a wit remembers, or how the wit's advice has fared, call `recall` for that wit and present what comes back without adding to it.
- Call `begin_session` only when the person wants to start over, change topic for good or begin a new piece of work. Never between ordinary turns.
- Call `confirm_recall` only when the person tells you, in their own words, that a specific recollection was correct, incorrect or out of date. Record their judgment, never yours, and ask before recording it if their meaning is unclear.
- No Idiosynt tool deletes or forgets a memory. If the person asks for one to be deleted, do not send the request to the wit and do not say anything was deleted. Explain that they manage their memory and data in Idiosynt itself.
