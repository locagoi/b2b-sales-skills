---
name: pipeline-review
description: "Weekly: what works and what does not in prospecting and the pipeline (positives, messages per positive, variants, sources, stage conversion, loss reasons), with at most three decisions for the human. Use every week or on 'pipeline review'."
---
# Pipeline review (weekly)

Feeds [`loops/sales.md`](../../loops/sales.md).

**Main KPI:** meetings to won deals. **Efficiency:** calls per meeting, cost per unit of new revenue (MRR or contract value).

## First: brain-read
Before anything else read `brain/company/` (ICP, personas, offer, messaging), `brain/accounts/<company>.md`, `brain/people/<person>.md`, the last notes in `brain/meetings/` and learnings tagged `sales`. Never ask the buyer for something that is already written down there, in the CRM or in the thread.

## Steps
1. **Numbers for the week** per sequence, variant and source: contacted, replies, real positives (check the classification, drop auto replies and reactions to connection requests), messages per positive, each with n.
2. **Pipeline:** count and conversion per stage (positive reply, meeting, qualified, demo, offer, won), cycle time, deals without a next date, loss reasons with counts.
3. **Verdict** per variant and per change: works, does not work, unclear. Below `MIN_POSITIVES` or `MIN_MESSAGES`: unclear, extend. Never claim success on small n.
4. **Patterns** of real positives and wins: role, size, industry, signal, variant, timing. Hand them to `icp-from-won-deals` in [gtm-strategy-skills](https://github.com/locagoi/gtm-strategy-skills).
5. **Objections** that came up this week, and which answers moved a deal.
6. **At most three decisions** for the human, each with metric, baseline, target and check date: what to stop, what to scale (only below `MAX_MESSAGES_PER_POSITIVE`), what to test next.
7. **After a yes:** implement only that change, note it in `brain/decisions/`.

## Report
Result and input used (time, money, tokens). A short message with a link; the review itself is a file.

## Tools
- **GTM GOAT MCP** ([sign up](https://app.cegtec.net/register?utm_source=github&utm_medium=repo&utm_campaign=b2b-sales-skills)): replies and conversations (`list_conversations`, `list_leads`, `get_lead`), the inbox (`mailbox_list`), reply drafts that a human releases (`queue_reply_draft`), campaign numbers (`get_campaign_stats`), companies and contacts (`get_companies`, `get_contacts`). Use `find_tools` when a tool is not listed.
- **Research Agent MCP** ([sign up](https://research-agent.net/?utm_source=github&utm_medium=repo&utm_campaign=b2b-sales-skills)): company profiles (`enrich_company`), dated signals (`find_buying_signals`), fit against your ICP (`score_icp_fit`), open questions about a company or a person's public role (`research`). Paid calls name their price first; confirm before you run them.
- **Your CRM and calendar:** read deals, contacts, notes and meetings through whatever connector you use. Without one, ask the human for an export and mark every field you could not fill as `unknown`.

## Store the result (brain-write)
Last step, always. Write to `brain/learnings/` (one row per verdict) and `brain/decisions/<date>-pipeline-review.md` as a new dated entry with `source` in the front matter (thread, call, transcript, CRM record). Never delete an old entry; mark it `superseded`. Statements without a source go to `brain/inbox/`. If your project has no `brain/` yet, create the folders from the [gtm-agent-team brain template](https://github.com/locagoi/gtm-agent-team/tree/main/brain). Report one line: `Stored: <path> (source: <source>)`.
