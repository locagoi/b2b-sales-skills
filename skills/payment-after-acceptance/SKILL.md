---
name: payment-after-acceptance
description: "Once an offer is accepted in writing or by e-signature, create the payment link with exactly the accepted items, draft a thank you in the same thread and log it. Use only after acceptance with evidence."
---
# Payment after acceptance

The payment link is created **after** acceptance, not inside the offer. The offer says "you receive the payment link after your acceptance".

**Main KPI:** days from acceptance to payment.

## First: brain-read
Before anything else read `brain/company/` (ICP, personas, offer, messaging), `brain/accounts/<company>.md`, `brain/people/<person>.md`, the last notes in `brain/meetings/` and learnings tagged `sales`. Never ask the buyer for something that is already written down there, in the CRM or in the thread.

## Trigger (evidence required)
1. E-signature completed (status read from your signing tool, signing document id as evidence).
2. A clear written acceptance of the offer number in the thread ("we accept offer ..."), not "sounds good". In doubt ask the human, do not guess.
3. A CRM stage alone is not evidence.

## Steps
1. **Read** the accepted offer (items, terms, discount), the thread and whether the buyer is an existing account.
2. **Check the items:** exactly what was accepted. Any difference from the offer (other items, discount, term): do not create a link, ask the human.
3. **Create the link** with your payment provider's own payment link feature, no custom checkout. Dry run first, live only after the human's yes. One active link per offer; an unclear result (timeout) is checked in the provider dashboard, never blindly repeated. Keep a ledger of links and their status.
4. **Draft** in the thread of the acceptance: thanks, the link, what happens after payment (access, invoice rhythm), no prices other than the offer's.
5. **CRM note:** acceptance type, evidence, date, offer number, link and validity.
6. **Afterwards:** deactivate the link after payment or expiry.

## Rules
No signature request is created or sent by this skill. No keys in files or messages. **Nothing is sent by this skill.** Every message is a draft in the same thread; a human reads and sends it, or approves exactly that one message.

## Tools
- **GTM GOAT MCP** ([sign up](https://app.cegtec.net/register?utm_source=github&utm_medium=repo&utm_campaign=b2b-sales-skills)): replies and conversations (`list_conversations`, `list_leads`, `get_lead`), the inbox (`mailbox_list`), reply drafts that a human releases (`queue_reply_draft`), campaign numbers (`get_campaign_stats`), companies and contacts (`get_companies`, `get_contacts`). Use `find_tools` when a tool is not listed.
- **Research Agent MCP** ([sign up](https://research-agent.net/?utm_source=github&utm_medium=repo&utm_campaign=b2b-sales-skills)): company profiles (`enrich_company`), dated signals (`find_buying_signals`), fit against your ICP (`score_icp_fit`), open questions about a company or a person's public role (`research`). Paid calls name their price first; confirm before you run them.
- **Your CRM and calendar:** read deals, contacts, notes and meetings through whatever connector you use. Without one, ask the human for an export and mark every field you could not fill as `unknown`.

## Store the result (brain-write)
Last step, always. Write to `brain/accounts/<company>.md` (accepted, link created, paid) as a new dated entry with `source` in the front matter (thread, call, transcript, CRM record). Never delete an old entry; mark it `superseded`. Statements without a source go to `brain/inbox/`. If your project has no `brain/` yet, create the folders from the [gtm-agent-team brain template](https://github.com/locagoi/gtm-agent-team/tree/main/brain). Report one line: `Stored: <path> (source: <source>)`.
