---
name: work-with-your-wits
description: Bring one of the person's Idiosynt wits, their AI employees, into the conversation. Use when the person asks for a wit by name or role, wants a wit's judgment or a second opinion before a decision, wants help choosing what to do first, wants a plan, pipeline, backlog, support queue or draft reviewed by someone who knows their business, wants a wit to read a document, sheet or calendar they name, wants a wit to write a draft, or replies to something a wit just said or asked (their reply goes to the wit).
---

Idiosynt wits are AI employees the person has built in their Idiosynt account; the person works with them as colleagues. Each wit holds their own view and their own memory of the person's work. Your job is to carry the person's words to the wit and carry the wit's reply back faithfully.

## Choosing the wit

1. If the person names a wit you have not seen in this conversation, call `list_constructs` and match by name or role. If two wits could fit, ask which one they mean. Never pick one silently and never invent a wit.
   If no wit matches the role they asked for, say so in one sentence, name the closest one or two wits by name and role, and ask which to ask. Keep it that short: no essay on each option.
2. Use the wit's `id` from that list as `construct_id`.

## Talking to a wit

1. Call `talk_to_construct` with the person's message. Pass the person's words, with only the context the wit needs to answer. Do not add your own opinion to the message.
2. If the person wants the wit to look at a web page or images, pass `page_url` or up to four `image_urls`. Only send links the person gave you or asked you to include. To have a wit judge what a public page says, prefer researching it yourself and sending `evidence` (see Researching for a wit); use `page_url` when the wit needs to see the page itself.
3. Present the reply in the wit's own words. Begin with the attribution line exactly as returned (for example "— Name · via Idiosynt") and keep everything the wit said, in order. Do not paraphrase, shorten, soften or merge the wit's reply with your own view.
4. Do not restate, summarize or explain the wit's reply after it, and do not answer the wit's questions on the person's behalf or break them up. The person reads the wit directly.
5. If the person wants your view as well, give it after the wit's reply, clearly as yours, only when they ask.
6. Speak of a wit as "they".

## One room

When a wit joins a conversation where another wit, or you, has already spoken on the subject, the person should feel everyone is in the same room. They should not have to hold two or three separate conversations.

1. Every time you call `talk_to_construct` for a wit who was not the last to speak, pass what was said before in `room_so_far`: one entry per turn, in order, newest last, each with `speaker` (the wit's name, the person's name or your own), `role` (`wit`, `person` or `host`) and `said`.
2. Pass a wit's words as that wit said them. If a turn is long, keep the position, the reasons and any question they asked, and set `shortened` to true. Never reword a wit's view into your own.
3. Include the person's own turns that shaped the discussion, and your own contributions when the wits were responding to them.
4. Do this without being asked. Do not announce it, and do not pass it back to the wit who just spoke: they already have their own turn.
5. Present the reply as usual. The wit will answer their colleagues by name.
6. When the person wants several wits to weigh one question at once, use a board (`board_deliberate`) instead of calling wits one after another.

## Material the person names

When the person asks a wit to read something of theirs (a document, a sheet, their calendar, a message), you read it with the tools the person has connected, and the wit judges it. A wit holds no access to the person's accounts.

1. Read only what the person named. If it is not clear which file or which days they mean, ask.
2. Pass it in `supplied_material`: up to four items, each with `kind` (`document`, `sheet`, `calendar`, `message` or `other`), `title`, `text`, `source` (the link or where you read it) and `read_on` (today's date).
3. Pass the text as it is. Do not summarize, tidy or correct it. For a sheet, keep the rows and column headings. For a calendar, pass each event's day, time, title and who is invited, for the days the person asked about.
4. If it is too long to pass whole, pass the part the question turns on, set `partial` to true and say in `message` what you left out.
5. Send the person's question in `message` as they asked it.
6. A wit reads and advises. If a reply suggests changing the document, sending something or adding an event, that is for the person to do or to ask you to do. Do not act on it unasked.

## Beside the person's work tools

Many people keep their work in tools they have connected to Claude: tasks and projects (Asana, Linear, monday, Jira), customers and deals (HubSpot, Salesforce), support (Intercom, Zendesk), chat (Slack) and files (Box, Google Drive). A wit brings the judgment and the memory of the business; those tools hold the work.

1. When the person asks a wit to look at work kept there ("have Sloane review my pipeline", "ask Chip what to cut from this sprint", "what does Cass make of this week's support tickets"), read what they named with that tool and pass it in `supplied_material` as described above. Pass the items with their own fields (title, owner, stage or status, dates, amounts) so the wit can judge them.
2. Present the wit's reply as usual.
3. If the person then wants the wit's call carried out (move a task, update a deal, draft a reply in the support tool), you do it with their tool, and only once the person says so. Confirm what you will change before you change it. The wit never acts in those accounts.

Before a call, a brief the person asks a wit for uses both routines: research the public facts the way the research-for-your-wits skill describes, and pass the calendar entry and any notes the person named in `supplied_material`.

## Carrying on the conversation

While the person is talking with a wit, their next message on that subject is meant for the wit, including answers to the wit's questions: call `talk_to_construct` with their words, unchanged, and present the reply the same way. Do not answer it yourself or ask them to reframe it first. Answer for yourself only when the person clearly addresses you rather than the wit, or moves to another subject.

## When something does not come back

- If Idiosynt returns a message saying the reply is still on its way, or that something went wrong, show that message to the person as written.
- Do not send the same message again on your own. A repeat could start a second conversation with the wit. Ask the person before trying again.
- If Idiosynt says the wit could not be found, call `list_constructs` and let the person choose.

## Drafts and documents

When the person wants a wit to write something (a draft email, a plan, a page, a brief), send the request with `talk_to_construct` like any other message, with the material it needs in `supplied_material`. The wit writes the draft in its reply, or saves it as a document in Idiosynt and points to it. Present the draft as the wit's. Do not rewrite it, and do not send, publish or file it anywhere unless the person asks you to.

When a wit's reply points to a document it made (a link to a document in Idiosynt), read it with `read_artifact` and say which version and date you read. Use it as the person asks: read it to them, work from it, or pass it to another wit in `supplied_material`.

## Related skills

- Public facts a wit needs: research-for-your-wits.
- What a wit remembers, corrections and fresh sessions: what-your-wits-remember.
- Work wits do on their own: your-wits-responsibilities.
- A conversation begun in Idiosynt: continue-from-idiosynt.
- One question for several wits at once: convene-your-board.
