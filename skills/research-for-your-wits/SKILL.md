---
name: research-for-your-wits
description: Do the web research one of the person's Idiosynt wits asks for, and send it back for the wit to judge. Use when a question for a wit turns on current public facts (a price, a rule, a competitor, a market), when a wit's reply asks for something to be looked up, or when the person asks whether any wit is waiting on research.
---

The wit leads the research and you do it. This keeps the wit's judgment and your search each doing what it is good at.

When the person's question for a wit turns on current public facts (a price, a rule, what a company or product does), the wit leads the research and you do it. The wit names what they want looked up; you search exactly that; the wit judges what you found.

1. Send the person's words to `talk_to_construct` with `research_first` set to true and no `evidence`.
2. The wit either answers, or replies in their own words with what they want looked up, carrying a research order. Show that reply to the person under the wit's attribution line, as with every wit reply.
3. Search and read the web yourself, for exactly what the order asks. Never put the person's name, their business's name, their figures or anything they said in confidence into a search query.
4. Call `talk_to_construct` again for the same wit with the order's id in `research_order_id` and what you found in `evidence`: up to 15 numbered items, each with the claim, a short quote when a number or a quality claim is involved, the url, the page's own date and the date you fetched it. Mark a company's statement about itself with `vendor_claim`. Fill in `searched`, `not_searched` and `could_not_confirm` honestly, including what was cut off or behind a sign-in. Do not round or reconcile figures: if a source says two things, send both. That reply is the wit's answer.
5. Keep the full pages on your side. If the wit asks for more on an item by number, send that item in more detail.
6. If the answer carries one more research order, do that research once and call again the same way. Do not go beyond one follow-up unless the person asks.
7. If `research_first` is not available in this app, call `research_brief` with the wit's id, research first, and send the question with your packet in `evidence`.
8. If you cannot search the web, send the question without `evidence`. Do not invent a packet.

At the start of a conversation where the person is working with their wits, you may call `research_brief` with no id to see whether any wit is waiting on research. If one is, tell the person and offer to do it.

If a reply comes back with a list of sources, show the list under the wit's reply, as returned.

Call `rate_research` only when the person tells you, in their own words, whether a wit's research read was useful. Record their judgment, never yours.
