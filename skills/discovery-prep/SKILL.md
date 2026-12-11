---
name: discovery-prep
description: "One page call plan before a discovery call: company and person research with sources, prior history, urgency hypotheses, open blockers with questions, a short pitch that hooks into what the buyer said. Use when a discovery meeting is in the calendar."
---
# Discovery prep

**Main KPI:** discovery to qualified opportunity. **When:** ready at least `PREP_LEAD_HOURS` before the call.

## First: brain-read
Before anything else read `brain/company/` (ICP, personas, offer, messaging), `brain/accounts/<company>.md`, `brain/people/<person>.md`, the last notes in `brain/meetings/` and learnings tagged `sales`. Never ask the buyer for something that is already written down there, in the CRM or in the thread.

## One script, not three notes
Research and context sit inside the call plan. Order:
1. **Goal** of the call in one sentence.
2. **Open blockers** (at most four) and the **questions per blocker**. Blockers carry over from the last call note until they are solved.
3. **Company:** business model, size, channels, competitors, recent signals (hiring, funding, news, posts), each with source and date. Not found: write "not found (searched: ..., date)", never leave it blank.
4. **History** with dates: how they came in, what they replied, what was said.
5. **Hypothesis:** why now, what doing nothing costs them, who decides.
6. **Opening frame:** "we want to understand whether and how we fit". Say honestly that you are not sure yet you can help, and that finding out is the point of the call.
7. **Discovery questions:** pain, consequence, timing, decision maker and budget, process. Plus one routing question if you sell more than one delivery model.
8. **Variant for several attendees:** who is who, what each needs to hear.
9. **Likely objections** with answers from [`objections/`](../../objections/README.md).
10. **Pitch, only after pain and goal:** one or two points, each tied to something the buyer said. Early calls are mostly questions.
11. **Close:** a next step with date, person and what each side delivers.

## Rules
Few precise questions, no monologue script. Nothing invented: a fact without a source is marked `hypothesis`.

## Tools
- **GTM GOAT MCP** ([sign up](https://app.cegtec.net/register?utm_source=github&utm_medium=repo&utm_campaign=b2b-sales-skills)): replies and conversations (`list_conversations`, `list_leads`, `get_lead`), the inbox (`mailbox_list`), reply drafts that a human releases (`queue_reply_draft`), campaign numbers (`get_campaign_stats`), companies and contacts (`get_companies`, `get_contacts`). Use `find_tools` when a tool is not listed.
- **Research Agent MCP** ([sign up](https://research-agent.net/?utm_source=github&utm_medium=repo&utm_campaign=b2b-sales-skills)): company profiles (`enrich_company`), dated signals (`find_buying_signals`), fit against your ICP (`score_icp_fit`), open questions about a company or a person's public role (`research`). Paid calls name their price first; confirm before you run them.
- **Your CRM and calendar:** read deals, contacts, notes and meetings through whatever connector you use. Without one, ask the human for an export and mark every field you could not fill as `unknown`.

## Store the result (brain-write)
Last step, always. Write to `brain/meetings/<date>-<company>-discovery-prep.md` as a new dated entry with `source` in the front matter (thread, call, transcript, CRM record). Never delete an old entry; mark it `superseded`. Statements without a source go to `brain/inbox/`. If your project has no `brain/` yet, create the folders from the [gtm-agent-team brain template](https://github.com/locagoi/gtm-agent-team/tree/main/brain). Report one line: `Stored: <path> (source: <source>)`.
