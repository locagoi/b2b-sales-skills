---
name: deal-follow-up
description: "Daily: follow up on open offers and positive replies on the days you set, as drafts with new value each time, and flag only deals at risk. Use every morning."
---
# Deal follow up (daily)

**Main KPI:** open deals with a next date (target: all). **Efficiency:** cycle time from first meeting to decision.

## First: brain-read
Before anything else read `brain/company/` (ICP, personas, offer, messaging), `brain/accounts/<company>.md`, `brain/people/<person>.md`, the last notes in `brain/meetings/` and learnings tagged `sales`. Never ask the buyer for something that is already written down there, in the CRM or in the thread.

## Steps
1. **Read** open deals with an offer and open positive replies: close date, next step, last contact.
2. **Prior history first.** If they replied or there is new activity in any channel, no draft; tell the human.
3. **Follow up** on the days in `FOLLOW_UP_DAYS` (you set them). Each touch brings something new: an answer to their open question, a relevant example, a short next step. The last one asks openly whether to close the topic.
4. **Next step and date** in the CRM for every deal. No reaction after the last touch: loss reason "no reaction", reactivation after `REACTIVATE_AFTER_DAYS`.
5. **Risk ping** only for deals that tip: close date passed, no reply for `RISK_SILENCE_DAYS` after the offer, a negative reply, no decision maker.

## Done when
Every open deal has a next date, drafts are ready, risk deals are flagged. **Nothing is sent by this skill.** Every message is a draft in the same thread; a human reads and sends it, or approves exactly that one message.

## Tools
- **GTM GOAT MCP** ([sign up](https://app.cegtec.net/register?utm_source=github&utm_medium=repo&utm_campaign=b2b-sales-skills)): replies and conversations (`list_conversations`, `list_leads`, `get_lead`), the inbox (`mailbox_list`), reply drafts that a human releases (`queue_reply_draft`), campaign numbers (`get_campaign_stats`), companies and contacts (`get_companies`, `get_contacts`). Use `find_tools` when a tool is not listed.
- **Research Agent MCP** ([sign up](https://research-agent.net/?utm_source=github&utm_medium=repo&utm_campaign=b2b-sales-skills)): company profiles (`enrich_company`), dated signals (`find_buying_signals`), fit against your ICP (`score_icp_fit`), open questions about a company or a person's public role (`research`). Paid calls name their price first; confirm before you run them.
- **Your CRM and calendar:** read deals, contacts, notes and meetings through whatever connector you use. Without one, ask the human for an export and mark every field you could not fill as `unknown`.

## Store the result (brain-write)
Last step, always. Write to `brain/accounts/<company>.md` (touch and next date); risk deals also in `brain/inbox/` for the human as a new dated entry with `source` in the front matter (thread, call, transcript, CRM record). Never delete an old entry; mark it `superseded`. Statements without a source go to `brain/inbox/`. If your project has no `brain/` yet, create the folders from the [gtm-agent-team brain template](https://github.com/locagoi/gtm-agent-team/tree/main/brain). Report one line: `Stored: <path> (source: <source>)`.
