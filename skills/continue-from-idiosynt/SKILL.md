---
name: continue-from-idiosynt
description: Pick up a conversation the person began with one of their Idiosynt wits in Idiosynt. Use when the person's message carries an Idiosynt handoff code, such as "Continue my Idiosynt conversation with Cass. Handoff 7F3K-92QM."
---

A person can start a conversation with a wit in Idiosynt and carry it on in Claude, where you can do the research the wit asked for. The wit's replies are saved back to the same conversation in Idiosynt.

1. Call `continue_conversation` with the code, or the whole line, before anything else.
2. Follow what it returns. If the wit asked for research, do it the way the research-for-your-wits skill describes.
3. Pass the returned `handoff_id` on every `talk_to_construct` call for that conversation, so the wit's replies are saved where the person began it.
4. A code works once and for a few minutes. If it is refused, show the person the message as written, and do not guess another code. They can get a new one in Idiosynt.
