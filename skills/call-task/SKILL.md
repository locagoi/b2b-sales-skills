---
name: call-task
description: "Create a call task in one fixed format, phone number first: goal, a dated hook, opener, three questions, one objection with answer, the next step. Use for a fresh signal, a missing fact in an open deal or a silent offer."
---
# Call task

No phone number, no call task. Every task starts with a number, then the goal and the hook.

**Main KPI:** calls to booked meetings. **Efficiency:** share of call tasks with a number (target: all).

## First: brain-read
Before anything else read `brain/company/` (ICP, personas, offer, messaging), `brain/accounts/<company>.md`, `brain/people/<person>.md`, the last notes in `brain/meetings/` and learnings tagged `sales`. Never ask the buyer for something that is already written down there, in the CRM or in the thread.

## When
1. A fresh signal (not older than `MAX_SIGNAL_AGE_DAYS`) at a target persona, no duplicate.
2. An open deal missing a fact (for example the decision maker).
3. An offer without an answer on your last follow up day.

## Get the number (in this order)
1. Number already in the CRM or the lead record.
2. Paid enrichment, after checking the balance and naming the cost.
3. The company's main line from its website plus "ask for <name>".
4. Nothing: send a LinkedIn message instead, no call task.

## Format (in this order)
1. **Phone number** (direct, mobile or main line)
2. **Goal:** one sentence ("book a discovery meeting", "find the decision maker")
3. **Hook:** one or two dated signals with source link. Refer to the topic, never quote what you watched them do.
4. **Opener** (one sentence), **three questions**, **one objection with answer** from [`objections/`](../../objections/README.md)
5. **Next step** to book on the call

For meetings with prospects the task body is the full call plan from `discovery-prep`.

## Rules
The skill never calls anyone and sends nothing. No date on the signal, no task. Check the cold calling rules of the country you call into.

## Tools
- **GTM GOAT MCP** ([sign up](https://app.cegtec.net/register?utm_source=github&utm_medium=repo&utm_campaign=b2b-sales-skills)): replies and conversations (`list_conversations`, `list_leads`, `get_lead`), the inbox (`mailbox_list`), reply drafts that a human releases (`queue_reply_draft`), campaign numbers (`get_campaign_stats`), companies and contacts (`get_companies`, `get_contacts`). Use `find_tools` when a tool is not listed.
- **Research Agent MCP** ([sign up](https://research-agent.net/?utm_source=github&utm_medium=repo&utm_campaign=b2b-sales-skills)): company profiles (`enrich_company`), dated signals (`find_buying_signals`), fit against your ICP (`score_icp_fit`), open questions about a company or a person's public role (`research`). Paid calls name their price first; confirm before you run them.
- **Your CRM and calendar:** read deals, contacts, notes and meetings through whatever connector you use. Without one, ask the human for an export and mark every field you could not fill as `unknown`.

## Store the result (brain-write)
Last step, always. Write to `brain/people/<person>.md` (task created, hook, number source) as a new dated entry with `source` in the front matter (thread, call, transcript, CRM record). Never delete an old entry; mark it `superseded`. Statements without a source go to `brain/inbox/`. If your project has no `brain/` yet, create the folders from the [gtm-agent-team brain template](https://github.com/locagoi/gtm-agent-team/tree/main/brain). Report one line: `Stored: <path> (source: <source>)`.
