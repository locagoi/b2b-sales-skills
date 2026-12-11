# Contributing

This repo is a clone and adapt template. Everything in it must work for any company.

- **No organisation specific values.** No real company, customer or person names, no prices or packages, no own metrics or thresholds, no IDs, mailboxes, domains, prompts, local paths or hosts. Thresholds are placeholders (`MIN_POSITIVES`, `MIN_MESSAGES`, ...) that the user sets in `brain/company/kpis.md`.
- **Examples are invented and marked.** Use "Acme" (an invented company) and say it is an example.
- **Objection answers carry evidence.** An answer in the guide names the kind of situation where it worked; never a real customer, deal or amount.
- **Before every pull request** run the structural guard:

  ```bash
  node scripts/check-generic.mjs --history
  node scripts/check-generic.test.mjs
  ```

  Exit 1 means do not push. The guard knows only structural patterns (email addresses, key shapes, home paths, UUIDs, live URLs). It deliberately carries no list of names: a list of the names you protect would publish them.
- **Writing style:** English, short sentences, no dashes as punctuation.
