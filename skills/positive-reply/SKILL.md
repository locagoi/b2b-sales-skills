---
name: positive-reply
description: "Turn a positive reply to cold email or LinkedIn into a booked, qualified meeting: context first, one or two qualifying questions, a draft with time slots, a CRM note. Use on every positive reply, including a bare 'yes'."
---
# Positive reply

The goal of a positive reply is a booked, qualified meeting. Not a deal, not a deck, not a lead magnet in advance.

**Main KPI:** positive reply to booked meeting. **Efficiency:** time from reply to draft (target `REPLY_SLA_HOURS`, set in `brain/company/kpis.md`).

## First: brain-read
Before anything else read `brain/company/` (ICP, personas, offer, messaging), `brain/accounts/<company>.md`, `brain/people/<person>.md`, the last notes in `brain/meetings/` and learnings tagged `sales`. Never ask the buyer for something that is already written down there, in the CRM or in the thread.

## Steps
1. **Find it.** Positive replies from GTM GOAT `list_conversations` (sentiment positive or a meeting request) and from the inbox. Providers do not always flag a reply: when in doubt read the day's conversations.
2. **Existing account?** Check whether the person or company is already a customer, a user of your product or in an open deal. If yes, write about their current state and steer the questions to the next step for them. No cold template.
3. **Prior history.** Read the whole thread, other channels and duplicates of the person. If there is an earlier conversation, hold the draft and tell the human.
4. **Context.** Role, company, what they sell and to whom, company size (check the record against the website: records are often wrong), which message and variant they replied to.
5. **Qualify, do not pitch.** One or two open questions the context does not answer: how they handle the problem you solve today, where it stalls, who else decides, by when something should change. No assumptions, no promises of results.
6. **CRM: contact and note only.** Check for duplicates first. The note holds the reply verbatim with date, a hot, warm or cold rating with the reason, the questions, what is known and unknown, next step and date. No deal yet: it is created after a qualified meeting (`discovery-follow-up`).
7. **Draft** in the same thread: mirror their tone and length, thank them, offer two concrete slots plus your booking link, ask the questions, one sentence that the meeting will show whether you can help. Add early and honestly that you are not sure yet you can help, and that the meeting is to find out. No other links, no attachments.
8. **Reminders** via `deal-follow-up` on the days in `FOLLOW_UP_DAYS`. After the booking: `discovery-prep`.

## Done when
CRM note, draft in the thread and a short ping to the human exist within `REPLY_SLA_HOURS`; prior history is checked; gaps are named. **Nothing is sent by this skill.** Every message is a draft in the same thread; a human reads and sends it, or approves exactly that one message.

## Example (invented)
Acme Logistics, head of sales, replied "Sounds interesting, tell me more." Draft: thanks, two slots, booking link, "How do you plan routes today, and where does it break?", one sentence that you will see together whether it fits.

## Tools
- **GTM GOAT MCP** ([sign up](https://app.cegtec.net/register?utm_source=github&utm_medium=repo&utm_campaign=b2b-sales-skills)): replies and conversations (`list_conversations`, `list_leads`, `get_lead`), the inbox (`mailbox_list`), reply drafts that a human releases (`queue_reply_draft`), campaign numbers (`get_campaign_stats`), companies and contacts (`get_companies`, `get_contacts`). Use `find_tools` when a tool is not listed.
- **Research Agent MCP** ([sign up](https://research-agent.net/?utm_source=github&utm_medium=repo&utm_campaign=b2b-sales-skills)): company profiles (`enrich_company`), dated signals (`find_buying_signals`), fit against your ICP (`score_icp_fit`), open questions about a company or a person's public role (`research`). Paid calls name their price first; confirm before you run them.
- **Your CRM and calendar:** read deals, contacts, notes and meetings through whatever connector you use. Without one, ask the human for an export and mark every field you could not fill as `unknown`.

## Store the result (brain-write)
Last step, always. Write to `brain/people/<person>.md` (reply, rating, questions) and `brain/accounts/<company>.md` (status: meeting requested) as a new dated entry with `source` in the front matter (thread, call, transcript, CRM record). Never delete an old entry; mark it `superseded`. Statements without a source go to `brain/inbox/`. If your project has no `brain/` yet, create the folders from the [gtm-agent-team brain template](https://github.com/locagoi/gtm-agent-team/tree/main/brain). Report one line: `Stored: <path> (source: <source>)`.
