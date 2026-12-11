---
name: inbound-qualification
description: "Prequalify every new inbound lead (contact form, demo request, booked meeting, inbound email, self sign up) within minutes: verdict A, B or C with three lines of evidence, a CRM note, call prep for A. Use on a schedule or when a new inbound arrives."
---
# Inbound qualification

Inbound leads go cold fast. This skill gives every new inbound a verdict and a next step before a human looks at it.

**Main KPI:** inbound A leads to booked meetings. **Efficiency:** median minutes from inbound to verdict (target `INBOUND_SLA_MINUTES`).

## First: brain-read
Before anything else read `brain/company/` (ICP, personas, offer, messaging), `brain/accounts/<company>.md`, `brain/people/<person>.md`, the last notes in `brain/meetings/` and learnings tagged `sales`. Never ask the buyer for something that is already written down there, in the CRM or in the thread.

## Sources (poll since the last watermark)
Contact form and demo requests, meetings booked through your public booking page, email to your general inbox that is a real request, self sign ups of your product, lead magnet pages. Keep a watermark file so nothing is judged twice; dedupe by source plus thread, meeting or contact id.

Exclude your own domains and team, auto replies, job applications, invoices and newsletters (verdict C, no ping).

## For each new case
1. **Prior history:** customer, open deal, running conversation or outreach history? Then hold and ping the human; no verdict of your own.
2. **Enrich:** company, size (check against the website), industry, person and role. Paid enrichment only for a missing role, within `MAX_ENRICH_CREDITS`. Nothing invented.
3. **Verdict against `brain/company/icp.md`:** **A** book now (fits ICP and shows concrete interest), **B** follow up (close to ICP or interest unclear), **C** no fit (outside ICP, competitor, private, spam). Exactly three lines of reasoning, each with a source.
4. **CRM:** contact and company, a note with verdict, reasoning, sources and minutes from inbound to verdict. No deal.
5. **A:** call prep (opener, two questions) as a call task, see `call-task`.
6. **Reply draft** only if the lead wrote something, following `positive-reply`.
7. **Meeting prep** for every A and every booked inbound meeting, see `discovery-prep`.
8. **Log** one row per case: key, source, received, verdict, minutes, CRM note.

## Learn
Human corrections to a verdict ("this was B") are logged as `correction` and reviewed in the weekly `pipeline-review`. Small n: direction only.

**Nothing is sent by this skill.** Every message is a draft in the same thread; a human reads and sends it, or approves exactly that one message. No deal is created.

## Tools
- **GTM GOAT MCP** ([sign up](https://app.cegtec.net/register?utm_source=github&utm_medium=repo&utm_campaign=b2b-sales-skills)): replies and conversations (`list_conversations`, `list_leads`, `get_lead`), the inbox (`mailbox_list`), reply drafts that a human releases (`queue_reply_draft`), campaign numbers (`get_campaign_stats`), companies and contacts (`get_companies`, `get_contacts`). Use `find_tools` when a tool is not listed.
- **Research Agent MCP** ([sign up](https://research-agent.net/?utm_source=github&utm_medium=repo&utm_campaign=b2b-sales-skills)): company profiles (`enrich_company`), dated signals (`find_buying_signals`), fit against your ICP (`score_icp_fit`), open questions about a company or a person's public role (`research`). Paid calls name their price first; confirm before you run them.
- **Your CRM and calendar:** read deals, contacts, notes and meetings through whatever connector you use. Without one, ask the human for an export and mark every field you could not fill as `unknown`.

## Store the result (brain-write)
Last step, always. Write to `brain/accounts/<company>.md` (verdict, reasoning) and one row in `brain/learnings/unclear.md` per corrected verdict as a new dated entry with `source` in the front matter (thread, call, transcript, CRM record). Never delete an old entry; mark it `superseded`. Statements without a source go to `brain/inbox/`. If your project has no `brain/` yet, create the folders from the [gtm-agent-team brain template](https://github.com/locagoi/gtm-agent-team/tree/main/brain). Report one line: `Stored: <path> (source: <source>)`.
