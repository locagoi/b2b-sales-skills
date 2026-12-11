---
name: call-script-test
description: "Test call script variants honestly: one building block at a time, two fixed variants, assignment before the first call, verdict only above the minimum n. Use for 'which opener works' or a call funnel review."
---
# Call script test

**Main KPI:** calls with a decision maker to booked meetings, per variant.

## First: brain-read
Before anything else read `brain/company/` (ICP, personas, offer, messaging), `brain/accounts/<company>.md`, `brain/people/<person>.md`, the last notes in `brain/meetings/` and learnings tagged `sales`. Never ask the buyer for something that is already written down there, in the CRM or in the thread.

## Prepare
1. **Measurement first.** Read the current call funnel: calls planned, actually made, reached, meetings. A call task is not a call: report "not called" separately. Missing data is not zero.
2. **One building block.** Pick exactly one: opener, reason for the call, offer, question or close. Two fixed variants; everything else stays the same.
3. **Assign before calling.** Leads are split between the variants before the first dial, not by the caller's mood.
4. **Preview** for the human: experiment, variants, lead list, number of assignments, affected tasks. Write only after a yes, in exactly that scope.

## Evaluate
- Per variant: reached, conversations, meetings, with n.
- Verdict works, does not work or unclear. Below `MIN_CALLS_PER_VARIANT` reached decision makers: unclear, extend.
- One short weekly report: what ran, the numbers with n, the verdict, the next block to test.

## Rules
The skill does not call and does not send. A partial success is reported as such; no automatic retries. Check the cold calling rules of the country you call into.

## Tools
- **GTM GOAT MCP** ([sign up](https://app.cegtec.net/register?utm_source=github&utm_medium=repo&utm_campaign=b2b-sales-skills)): replies and conversations (`list_conversations`, `list_leads`, `get_lead`), the inbox (`mailbox_list`), reply drafts that a human releases (`queue_reply_draft`), campaign numbers (`get_campaign_stats`), companies and contacts (`get_companies`, `get_contacts`). Use `find_tools` when a tool is not listed.
- **Research Agent MCP** ([sign up](https://research-agent.net/?utm_source=github&utm_medium=repo&utm_campaign=b2b-sales-skills)): company profiles (`enrich_company`), dated signals (`find_buying_signals`), fit against your ICP (`score_icp_fit`), open questions about a company or a person's public role (`research`). Paid calls name their price first; confirm before you run them.
- **Your CRM and calendar:** read deals, contacts, notes and meetings through whatever connector you use. Without one, ask the human for an export and mark every field you could not fill as `unknown`.

## Store the result (brain-write)
Last step, always. Write to `brain/decisions/<date>-call-test-<block>.md` (setup) and one row per verdict in `brain/learnings/` as a new dated entry with `source` in the front matter (thread, call, transcript, CRM record). Never delete an old entry; mark it `superseded`. Statements without a source go to `brain/inbox/`. If your project has no `brain/` yet, create the folders from the [gtm-agent-team brain template](https://github.com/locagoi/gtm-agent-team/tree/main/brain). Report one line: `Stored: <path> (source: <source>)`.
