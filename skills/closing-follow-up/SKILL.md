---
name: closing-follow-up
description: "After the closing call: classify yes, no or postponed; on yes confirmation, payment link and kickoff; on no a loss reason and reactivation date; feed the objection back into the guide. Use right after a closing call."
---
# Closing follow up

**Main KPI:** offer to won. **Efficiency:** days from yes to payment; share of lost deals with a reason (target: all).

## First: brain-read
Before anything else read `brain/company/` (ICP, personas, offer, messaging), `brain/accounts/<company>.md`, `brain/people/<person>.md`, the last notes in `brain/meetings/` and learnings tagged `sales`. Never ask the buyer for something that is already written down there, in the CRM or in the thread.

## Steps
1. **Classify:** yes, no or postponed.
2. **Yes:** order confirmation draft, payment link after acceptance (`payment-after-acceptance`), kickoff slot within `KICKOFF_WITHIN_DAYS`. Check payment the same day; delivery or access only after payment, per your terms.
3. **No:** loss reason from the fixed list (mandatory), reactivation date `REACTIVATE_AFTER_DAYS`.
4. **Postponed:** new decision date and reason, adjust the plan; no date after `POSTPONE_MAX_DAYS`: close.
5. **Learn:** the deciding objection or reason goes to the objection guide owner.

## Done when
The result is recorded within `NOTE_SLA_HOURS`; on yes payment is checked and kickoff booked; otherwise reason and date are set. **Nothing is sent by this skill.** Every message is a draft in the same thread; a human reads and sends it, or approves exactly that one message.

## Tools
- **GTM GOAT MCP** ([sign up](https://app.cegtec.net/register?utm_source=github&utm_medium=repo&utm_campaign=b2b-sales-skills)): replies and conversations (`list_conversations`, `list_leads`, `get_lead`), the inbox (`mailbox_list`), reply drafts that a human releases (`queue_reply_draft`), campaign numbers (`get_campaign_stats`), companies and contacts (`get_companies`, `get_contacts`). Use `find_tools` when a tool is not listed.
- **Research Agent MCP** ([sign up](https://research-agent.net/?utm_source=github&utm_medium=repo&utm_campaign=b2b-sales-skills)): company profiles (`enrich_company`), dated signals (`find_buying_signals`), fit against your ICP (`score_icp_fit`), open questions about a company or a person's public role (`research`). Paid calls name their price first; confirm before you run them.
- **Your CRM and calendar:** read deals, contacts, notes and meetings through whatever connector you use. Without one, ask the human for an export and mark every field you could not fill as `unknown`.

## Store the result (brain-write)
Last step, always. Write to `brain/accounts/<company>.md` (won, lost or postponed with reason) and one row in `brain/learnings/works.md` or `does-not-work.md` with the deciding factor as a new dated entry with `source` in the front matter (thread, call, transcript, CRM record). Never delete an old entry; mark it `superseded`. Statements without a source go to `brain/inbox/`. If your project has no `brain/` yet, create the folders from the [gtm-agent-team brain template](https://github.com/locagoi/gtm-agent-team/tree/main/brain). Report one line: `Stored: <path> (source: <source>)`.
