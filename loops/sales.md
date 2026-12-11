---
type: loop
name: sales
owner: <agent or person>
cadence: weekly
status: draft
---
# Loop: sales

Weekly review of the pipeline from positive reply to won deal: stage conversion, objections and loss reasons. Follows the loop standard in [gtm-agent-team loops](https://github.com/locagoi/gtm-agent-team/tree/main/loops). Copy this file into your private repo and fill the head.

## Head
| Field | Value |
|---|---|
| Metric (main KPI) | meetings to won deals |
| Efficiency KPI | calls per meeting, cost per unit of new revenue (MRR or contract value) |
| Cost KPI | time, money and tokens per run |
| Baseline | <value, period, source> |
| Target | <value, by YYYY-MM-DD> |
| Check date | <YYYY-MM-DD> |
| Minimum n | `MIN_MEETINGS` per change, `MIN_POSITIVES` and `MIN_MESSAGES` per variant, `MIN_CALLS_PER_VARIANT` for call tests (set in `brain/company/kpis.md`) |
| Cadence | weekly, first working day |

## What this loop may change
- **On its own:** measure, write drafts, set next dates in the CRM, mark changes `unclear`, add objections to the guide as open.
- **Only after a yes:** sending anything, changing offers, prices or terms, changing live copy, sequences or targeting, starting a call test.

## Data sources
| Number | Source |
|---|---|
| Positives, replies, messages | GTM GOAT `get_campaign_stats` and `list_conversations` for the week |
| Meetings, stages, won and lost, loss reasons | your CRM and calendar |
| Calls and outcomes | your call log or dialer export |
| Cost | tool credits, time log, token log |

## Each run
1. `brain-read`: `kpis.md`, `offer.md`, `objections.md`, learnings tagged `sales`, open decisions.
2. Run [`pipeline-review`](../skills/pipeline-review/SKILL.md): stage conversion, cycle time, deals without a next date, loss reasons, objections.
3. Verdict per running change: works, does not work, unclear (below minimum n or thresholds not set: unclear, extend).
4. At most three proposals to `brain/decisions/` (`status: proposed`), each with evidence, the change on yes and the learning on no. Typical: a new answer to a frequent objection, a shorter follow up rhythm, a new call opener to test.
5. Report: result and input used (time, money, tokens).
6. `brain-write`: one row per verdict in `brain/learnings/`.

## After approval
- Implement only the approved change, one variable at a time, and note it in the decision file.
- `works` at the next check: the change becomes the rule in the skill or in `brain/company/`.
- `does not work`: revert it and add a row to `does-not-work.md`.

## Skills this loop uses
[`pipeline-review`](../skills/pipeline-review/SKILL.md) · [`deal-follow-up`](../skills/deal-follow-up/SKILL.md) · [`closing-follow-up`](../skills/closing-follow-up/SKILL.md) · [`call-script-test`](../skills/call-script-test/SKILL.md) · [`objections/`](../objections/README.md)

## Schedule
- **Claude Code:** `/loop` or a scheduled task: "run loops/sales.md" weekly.
- **Codex and Cursor:** a cron job that starts the agent headless with the same instruction.
Nothing in this loop sends, publishes or changes live copy without approval.

## Run log
| Run | Verdict | Proposals | Approved | Report |
|---|---|---|---|---|
