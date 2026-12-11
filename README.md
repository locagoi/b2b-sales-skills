# B2B Sales Skills: from positive reply to paid deal, for Claude Code, Codex and Cursor

**Your coding agent runs the admin of B2B sales so you can spend the time in conversations.** Thirteen skills take a deal from the first positive reply through discovery, demo, offer and closing to payment, with call tasks, a twelve objection guide and a weekly pipeline review. Every skill reads the shared company brain first and writes what it learned back. Every message is a draft: a human sends.

## Start here

1. **Sign up for GTM GOAT** to read replies, conversations and deal signals through MCP and queue reply drafts: [app.cegtec.net/register](https://app.cegtec.net/register?utm_source=github&utm_medium=repo&utm_campaign=b2b-sales-skills)
2. **Connect your agent.** Sign in runs through OAuth in the browser on first use. Clients without OAuth use the workspace key from **Extensions** in the web app ([docs](https://www.cegtec.net/en/gtm-goat/docs/interfaces/connecting-agents/?utm_source=github&utm_medium=repo&utm_campaign=b2b-sales-skills)).

   **Claude Code**
   ```bash
   claude mcp add --transport http gtm-goat https://app.cegtec.net/api/mcp
   ```
   **Codex** (`~/.codex/config.toml`)
   ```toml
   [mcp_servers.gtm-goat]
   url = "https://app.cegtec.net/api/mcp"
   ```
   **Cursor** (`~/.cursor/mcp.json` or `.cursor/mcp.json`)
   ```json
   { "mcpServers": { "gtm-goat": { "url": "https://app.cegtec.net/api/mcp" } } }
   ```
3. **Optional: Research Agent** for company and meeting research and dated signals: sign up at [research-agent.net](https://research-agent.net/?utm_source=github&utm_medium=repo&utm_campaign=b2b-sales-skills) and connect it as described in [lead-research-skills](https://github.com/cegtec/lead-research-skills).
4. **Install the skills.**
   - **Claude Code:** `/plugin marketplace add locagoi/b2b-sales-skills`, then `/plugin install b2b-sales@b2b-sales-skills`. Or copy `skills/*` into `.claude/skills/` of your project.
   - **Codex and Cursor:** clone the repo next to your project and add one line to `AGENTS.md` (Codex) or a rule in `.cursor/rules/` (Cursor): "For sales work, read and follow `b2b-sales-skills/skills/<name>/SKILL.md`."
5. **Set your numbers.** The skills use placeholders (`FOLLOW_UP_DAYS`, `REPLY_SLA_HOURS`, `MIN_MEETINGS`, ...). Set them in `brain/company/kpis.md`; until then the skills ask.
6. **First command:** `positive-reply` on your latest positive reply.

Your CRM and calendar connect through whatever connector you already use. Without one the skills ask for an export and mark every gap.

> This describes a way of working, not a promise of results.

## The skills

| Stage | Skill | Output |
|---|---|---|
| Reply | [`positive-reply`](skills/positive-reply/SKILL.md) | draft with slots and one or two questions, CRM note |
| Inbound | [`inbound-qualification`](skills/inbound-qualification/SKILL.md) | verdict A, B or C with evidence, call prep for A |
| Discovery | [`discovery-prep`](skills/discovery-prep/SKILL.md) | one page call plan with research and blockers |
| Discovery | [`discovery-follow-up`](skills/discovery-follow-up/SKILL.md) | qualification, go or no go, plan, thank you draft |
| Demo | [`demo-follow-up`](skills/demo-follow-up/SKILL.md) | objection answers, champion one pager, decision date |
| Offer | [`proposal-deck`](skills/proposal-deck/SKILL.md) | deck from one data file (HTML and PDF) |
| Closing | [`closing-prep`](skills/closing-prep/SKILL.md) | offer with decision date, agenda, pre mortem |
| Closing | [`closing-follow-up`](skills/closing-follow-up/SKILL.md) | yes, no or postponed with reason and next date |
| Payment | [`payment-after-acceptance`](skills/payment-after-acceptance/SKILL.md) | payment link after evidence of acceptance |
| Follow up | [`deal-follow-up`](skills/deal-follow-up/SKILL.md) | daily drafts, risk flags, next date for every deal |
| Calls | [`call-task`](skills/call-task/SKILL.md) | call task, phone number first |
| Calls | [`call-script-test`](skills/call-script-test/SKILL.md) | two variant test of one script block |
| Review | [`pipeline-review`](skills/pipeline-review/SKILL.md) | weekly verdicts and at most three decisions |

Plus [`objections/`](objections/README.md), twelve objections with a question back for each, and [`loops/sales.md`](loops/sales.md), the weekly loop.

Positioning, offer, ICP and lead magnets live in [gtm-strategy-skills](https://github.com/locagoi/gtm-strategy-skills); these sales skills read their results from `brain/company/`.

## How it works

- **Context before every output.** Thread, CRM notes, meeting transcripts and the brain are read first; the buyer is never asked for something already written down.
- **Questions before pitch.** Early calls are mostly questions; the pitch hooks into something the buyer said.
- **Drafts only.** Every message is a draft in the same thread; a human sends it or approves exactly that one message.
- **Every conversation ends with a date.** No deal without a next step and a date; no offer without a decision date.
- **Learn with evidence.** Won and lost reasons, objections and answers go to `brain/learnings/`; below your minimum n the verdict is "unclear, extend".

```
positive reply -> discovery -> demo -> offer -> closing -> payment
       \__________ deal-follow-up and call-task every day __________/
                 pipeline-review every week -> brain/learnings
```

## Runs in GTM GOAT

These plays run natively in GTM GOAT; with any agent via the GTM GOAT MCP. They live in the canonical repo [gtm-outbound-skills](https://github.com/locagoi/gtm-outbound-skills):

- [reply-to-meeting-approval](https://github.com/locagoi/gtm-outbound-skills/tree/main/gtm/plays/reply-to-meeting-approval): positive reply to deal and meeting draft for approval
- [positive-reply-plan-deck](https://github.com/locagoi/gtm-outbound-skills/tree/main/gtm/plays/positive-reply-plan-deck): one plan deck as a draft in the same thread
- [call-script-experiment](https://github.com/locagoi/gtm-outbound-skills/tree/main/gtm/plays/call-script-experiment): measure which call script books meetings
- [09-reply-handling](https://github.com/locagoi/gtm-outbound-skills/tree/main/gtm/modules/09-reply-handling.md) (module)

## Related repos

[gtm-agent-team](https://github.com/locagoi/gtm-agent-team) (hub, brain and loops) · [gtm-strategy-skills](https://github.com/locagoi/gtm-strategy-skills) (positioning, offer, ICP) · [gtm-outbound-skills](https://github.com/locagoi/gtm-outbound-skills) (build and run campaigns) · [lead-research-skills](https://github.com/cegtec/lead-research-skills) (lists and contacts) · [ai-search-skills](https://github.com/locagoi/ai-search-skills) · [agent-friendly-website](https://github.com/locagoi/agent-friendly-website)

**Powered by GTM GOAT:** replies, conversations, deal signals and a hosted brain with a knowledge graph in one place. [Sign up](https://app.cegtec.net/register?utm_source=github&utm_medium=repo&utm_campaign=b2b-sales-skills).

## Contributing and license

See [CONTRIBUTING.md](CONTRIBUTING.md). MIT, see [LICENSE](LICENSE).
