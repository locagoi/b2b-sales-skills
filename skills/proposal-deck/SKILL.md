---
name: proposal-deck
description: "Build a proposal or pilot deck for one prospect from the meeting transcript, the thread and their own numbers: one data file, one template, HTML and PDF, a checklist before it goes to the human. Use after a first meeting when a deck is asked for."
---
# Proposal deck

One data file per prospect, one template, two outputs (HTML and PDF). The deck sits between the first meeting and the offer.

**Main KPI:** deck sent to decision meeting booked.

## First: brain-read
Before anything else read `brain/company/` (ICP, personas, offer, messaging), `brain/accounts/<company>.md`, `brain/people/<person>.md`, the last notes in `brain/meetings/` and learnings tagged `sales`. Never ask the buyer for something that is already written down there, in the CRM or in the thread.

## Inputs
Meeting transcript and notes, the email thread, the prospect's own numbers, your approved offer from `brain/company/offer.md`, and if you ran one, the prospect's demo or test results.

## Steps
1. **Data file:** goal in their words, current situation with their numbers, your approach, a plan backwards from their goal, what they get, proof (only cases you may name), next step with a date. Use the closest earlier data file as a starting point.
2. **Every number has a source:** their own statement, their data, or a documented case. No invented results, no outcome promises.
3. **Render** with your template (HTML and PDF).
4. **Check before handing over:** names spelled right, their tone (formal or informal) kept, no internal notes, no numbers without a source, file size small enough for email.
5. **Draft** in the thread with the deck linked or attached, depending on your channel rules.

## Example (invented)
Acme Logistics pilot: goal "cut late deliveries to a target the buyer set", plan of three months backwards from that goal, next step a decision meeting on a fixed date.

**Nothing is sent by this skill.** Every message is a draft in the same thread; a human reads and sends it, or approves exactly that one message.

## Tools
- **GTM GOAT MCP** ([sign up](https://app.cegtec.net/register?utm_source=github&utm_medium=repo&utm_campaign=b2b-sales-skills)): replies and conversations (`list_conversations`, `list_leads`, `get_lead`), the inbox (`mailbox_list`), reply drafts that a human releases (`queue_reply_draft`), campaign numbers (`get_campaign_stats`), companies and contacts (`get_companies`, `get_contacts`). Use `find_tools` when a tool is not listed.
- **Research Agent MCP** ([sign up](https://research-agent.net/?utm_source=github&utm_medium=repo&utm_campaign=b2b-sales-skills)): company profiles (`enrich_company`), dated signals (`find_buying_signals`), fit against your ICP (`score_icp_fit`), open questions about a company or a person's public role (`research`). Paid calls name their price first; confirm before you run them.
- **Your CRM and calendar:** read deals, contacts, notes and meetings through whatever connector you use. Without one, ask the human for an export and mark every field you could not fill as `unknown`.

## Store the result (brain-write)
Last step, always. Write to `brain/accounts/<company>.md` (deck version, link, date sent) as a new dated entry with `source` in the front matter (thread, call, transcript, CRM record). Never delete an old entry; mark it `superseded`. Statements without a source go to `brain/inbox/`. If your project has no `brain/` yet, create the folders from the [gtm-agent-team brain template](https://github.com/locagoi/gtm-agent-team/tree/main/brain). Report one line: `Stored: <path> (source: <source>)`.
