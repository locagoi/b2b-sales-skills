---
name: discovery-follow-up
description: "After a discovery call: check qualification from the notes or transcript, go or no go, a plan backwards from the buyer's goal, a booked follow up and a thank you draft. Use right after a discovery call."
---
# Discovery follow up

**Main KPI:** discovery to qualified opportunity. **Efficiency:** share of discovery calls that end with a booked next meeting.

## First: brain-read
Before anything else read `brain/company/` (ICP, personas, offer, messaging), `brain/accounts/<company>.md`, `brain/people/<person>.md`, the last notes in `brain/meetings/` and learnings tagged `sales`. Never ask the buyer for something that is already written down there, in the CRM or in the thread.

## Steps
1. **Qualification** from notes or transcript: decision maker, budget, timing, problem in their words with a number, current process, delivery model (if relevant to your offer). Mark gaps, never guess.
2. **Go or no go.**
   - **Go:** create the deal with a close date and the next step with a date.
   - **No go:** loss reason from a fixed list, a reactivation date (`REACTIVATE_AFTER_DAYS`), close it. Phrase the honest exit: it does not fit, both sides learned something.
3. **Concept** within `CONCEPT_SLA_HOURS`: how you would reach their goal. For a strategy deliverable use [gtm-strategy-skills](https://github.com/locagoi/gtm-strategy-skills).
4. **Plan backwards** from the buyer's goal: what has to be true by which date, with the next meeting booked.
5. **Thank you draft** in the same thread: summary in their words, the plan, the next date.
6. Blockers still open go into the call note so the next prep starts from them.

## Done when
The result is in the CRM within `NOTE_SLA_HOURS`, a follow up is booked or the deal is closed with a reason. **Nothing is sent by this skill.** Every message is a draft in the same thread; a human reads and sends it, or approves exactly that one message.

## Tools
- **GTM GOAT MCP** ([sign up](https://app.cegtec.net/register?utm_source=github&utm_medium=repo&utm_campaign=b2b-sales-skills)): replies and conversations (`list_conversations`, `list_leads`, `get_lead`), the inbox (`mailbox_list`), reply drafts that a human releases (`queue_reply_draft`), campaign numbers (`get_campaign_stats`), companies and contacts (`get_companies`, `get_contacts`). Use `find_tools` when a tool is not listed.
- **Research Agent MCP** ([sign up](https://research-agent.net/?utm_source=github&utm_medium=repo&utm_campaign=b2b-sales-skills)): company profiles (`enrich_company`), dated signals (`find_buying_signals`), fit against your ICP (`score_icp_fit`), open questions about a company or a person's public role (`research`). Paid calls name their price first; confirm before you run them.
- **Your CRM and calendar:** read deals, contacts, notes and meetings through whatever connector you use. Without one, ask the human for an export and mark every field you could not fill as `unknown`.

## Store the result (brain-write)
Last step, always. Write to `brain/meetings/<date>-<company>-discovery.md` (qualification, verdict, next step) and, on no go, one row in `brain/learnings/` with the loss reason as a new dated entry with `source` in the front matter (thread, call, transcript, CRM record). Never delete an old entry; mark it `superseded`. Statements without a source go to `brain/inbox/`. If your project has no `brain/` yet, create the folders from the [gtm-agent-team brain template](https://github.com/locagoi/gtm-agent-team/tree/main/brain). Report one line: `Stored: <path> (source: <source>)`.
