---
name: demo-follow-up
description: "After a demo or strategy call: objections answered from the guide, an updated plan with a written success criterion, a fixed decision meeting, a one page brief for the internal champion, a draft. Use right after a demo."
---
# Demo follow up

**Main KPI:** demo to booked decision meeting.

## First: brain-read
Before anything else read `brain/company/` (ICP, personas, offer, messaging), `brain/accounts/<company>.md`, `brain/people/<person>.md`, the last notes in `brain/meetings/` and learnings tagged `sales`. Never ask the buyer for something that is already written down there, in the CRM or in the thread.

## Steps
1. **Objections and doubts** from the transcript. Map each to an answer and evidence in [`objections/`](../../objections/README.md). Missing answers go to the guide owner, not into improvised claims.
2. **Update the plan** with the success criterion agreed in the demo, in writing.
3. **Fix the decision meeting** in the calendar, with the person who signs.
4. **Champion one pager:** problem in their words, the agreed criterion, what happens when, what it costs them to wait, what you need from them. Written so the champion can forward it internally.
5. **Draft** with plan, one pager and the date.

## Done when
The decision meeting is in the calendar and the one pager is with the human for review. **Nothing is sent by this skill.** Every message is a draft in the same thread; a human reads and sends it, or approves exactly that one message.

## Tools
- **GTM GOAT MCP** ([sign up](https://app.cegtec.net/register?utm_source=github&utm_medium=repo&utm_campaign=b2b-sales-skills)): replies and conversations (`list_conversations`, `list_leads`, `get_lead`), the inbox (`mailbox_list`), reply drafts that a human releases (`queue_reply_draft`), campaign numbers (`get_campaign_stats`), companies and contacts (`get_companies`, `get_contacts`). Use `find_tools` when a tool is not listed.
- **Research Agent MCP** ([sign up](https://research-agent.net/?utm_source=github&utm_medium=repo&utm_campaign=b2b-sales-skills)): company profiles (`enrich_company`), dated signals (`find_buying_signals`), fit against your ICP (`score_icp_fit`), open questions about a company or a person's public role (`research`). Paid calls name their price first; confirm before you run them.
- **Your CRM and calendar:** read deals, contacts, notes and meetings through whatever connector you use. Without one, ask the human for an export and mark every field you could not fill as `unknown`.

## Store the result (brain-write)
Last step, always. Write to `brain/meetings/<date>-<company>-demo.md` and new objections in `brain/learnings/unclear.md` until they have an answer that worked as a new dated entry with `source` in the front matter (thread, call, transcript, CRM record). Never delete an old entry; mark it `superseded`. Statements without a source go to `brain/inbox/`. If your project has no `brain/` yet, create the folders from the [gtm-agent-team brain template](https://github.com/locagoi/gtm-agent-team/tree/main/brain). Report one line: `Stored: <path> (source: <source>)`.
