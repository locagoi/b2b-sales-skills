---
name: closing-prep
description: "Prepare a closing call: check qualification, build the offer with a decision date, an agenda and a pre mortem of objections, all as drafts. Use one to two days before the closing call."
---
# Closing prep

**Main KPI:** offer to won.

## First: brain-read
Before anything else read `brain/company/` (ICP, personas, offer, messaging), `brain/accounts/<company>.md`, `brain/people/<person>.md`, the last notes in `brain/meetings/` and learnings tagged `sales`. Never ask the buyer for something that is already written down there, in the CRM or in the thread.

## Steps
1. **Check qualification** in the deal note. Decision maker or decision date missing: tell the human, no offer.
2. **Offer** from your own price list and terms, never from memory. Decision date equals the closing call. One price, one version: do not switch between numbers without saying what is inside. The payment link follows after acceptance (`payment-after-acceptance`). Check the offer against the price list before it goes out.
3. **Agenda** for the call: recap of the goal and criterion, the offer, questions, decision.
4. **Pre mortem:** which objections will come, with answers from [`objections/`](../../objections/README.md). Concessions only as a trade (see the guide).
5. **Draft** with offer and short cover note in the thread.

## Done when
The offer draft is ready before the call, checked against the price list, with the decision date in it. **Nothing is sent by this skill.** Every message is a draft in the same thread; a human reads and sends it, or approves exactly that one message. Nothing is bought, no signature request is sent.

## Tools
- **GTM GOAT MCP** ([sign up](https://app.cegtec.net/register?utm_source=github&utm_medium=repo&utm_campaign=b2b-sales-skills)): replies and conversations (`list_conversations`, `list_leads`, `get_lead`), the inbox (`mailbox_list`), reply drafts that a human releases (`queue_reply_draft`), campaign numbers (`get_campaign_stats`), companies and contacts (`get_companies`, `get_contacts`). Use `find_tools` when a tool is not listed.
- **Research Agent MCP** ([sign up](https://research-agent.net/?utm_source=github&utm_medium=repo&utm_campaign=b2b-sales-skills)): company profiles (`enrich_company`), dated signals (`find_buying_signals`), fit against your ICP (`score_icp_fit`), open questions about a company or a person's public role (`research`). Paid calls name their price first; confirm before you run them.
- **Your CRM and calendar:** read deals, contacts, notes and meetings through whatever connector you use. Without one, ask the human for an export and mark every field you could not fill as `unknown`.

## Store the result (brain-write)
Last step, always. Write to `brain/accounts/<company>.md` (offer version, decision date) and `brain/meetings/<date>-<company>-closing-prep.md` as a new dated entry with `source` in the front matter (thread, call, transcript, CRM record). Never delete an old entry; mark it `superseded`. Statements without a source go to `brain/inbox/`. If your project has no `brain/` yet, create the folders from the [gtm-agent-team brain template](https://github.com/locagoi/gtm-agent-team/tree/main/brain). Report one line: `Stored: <path> (source: <source>)`.
