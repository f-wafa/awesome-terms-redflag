# Contributing

> **Archived:** this project is no longer maintained and is not accepting contributions. The findings are AI-assisted drafts that were never human-reviewed, and they are not legal advice. This guide is kept for historical reference only.

Thanks for your interest in helping. This repo curates claims about clauses in service agreements, so the evidence bar is high: **every finding must be traceable to the original clause**.

## Principles

1. **Clause-based, not opinion-based.** Every finding must point to a specific section of an official document.
2. **Complete evidence.** Verbatim original quote, official link, access date, and archive link.
3. **Name the region and version.** Terms can differ by country and by account type (consumer vs business). Do not generalise from one region to another.
4. **Quote as-is.** Keep quotes in their original language. This repository is English-only, so add a plain-English paraphrase in the "Translation (unofficial)" field as a helper, not a replacement.
5. **Describe impact, not intent.** "This clause makes X difficult" is better than "this company is evil".
6. **Not legal advice.** Do not conclude whether a clause is enforceable in a given jurisdiction unless there is a clear source.

## Adding or editing a finding

1. Open the service page at `docs/companies/<service>.md`.
2. Copy the finding format from [docs/service-template.md](docs/service-template.md).
3. Fill in each field:
   - **Severity** — follow the rubric in [docs/methodology.md](docs/methodology.md).
   - **Category** — Data & Privacy, AI & Model Training, Content & IP, Account & Service Control, Commercial & Subscriptions, Disputes & Legal, Security & Access, or Other.
   - **Document & section** — document name and section number/heading.
   - **Original quote** — copy exactly from the document, unedited.
   - **Translation** — plain-English paraphrase; mark it as unofficial. The original quote stays in its original language.
   - **Why this is a red flag** — explain the mechanism in 2–4 sentences.
   - **Impact** — what can happen to users.
   - **Who is affected** — consumers, businesses, developers, specific regions, etc.
   - **Mitigation / notes** — opt-outs, available settings, or comparison context.
   - **Accessed** — date checked (YYYY-MM-DD).
   - **Archive** — Wayback Machine link or a copy under `archive/`.
4. Update the status and date at the top of the page.
5. Check whether a similar finding already exists; merge if that is more appropriate.
6. Open a pull request explaining the source and the reasoning behind the severity.

## Definition of done

- [ ] The quote matches the official document when re-checked.
- [ ] Official links work and point to the correct document.
- [ ] An archive link is available.
- [ ] For AI-audited pages, a human reviewer has re-checked the quotes and version dates before the page is marked ✅ Complete.
- [ ] The region/version of the document is stated.
- [ ] The severity is consistent with the rubric.
- [ ] The service page and `README.md` are updated where needed (status, summary).
- [ ] No claim is left without a source.

## Adding a new service

Services outside the initial 15 go into the **Next candidates** list in `README.md` first. Open an issue with:

- the service name and the products in scope;
- the main official documents and their links;
- why this service matters for an audit.

Once agreed, copy [docs/service-template.md](docs/service-template.md) to `docs/companies/<service>.md` and add its entry to the README.

## Writing style

- English; keep foreign legal terms where needed.
- Short, direct sentences. Avoid loaded words like "shocking" or "scandal".
- Use Markdown links for official sources; in tables, showing the domain without `https://` is fine.
- Dates in `YYYY-MM-DD` format.

## Commit style (suggested)

- `audit(google): add finding RF-001 data retention`
- `audit(openai): update ToS quote as of 2026-12-22`
- `docs: add GitHub candidate page`
- `chore: fix broken links`

## AI-assisted audits and human review

This project is at an early stage. Initial pages may be drafted with AI assistance and are marked **🤖 AI-audited — pending human review**. An AI-audited page is a starting point, not a verified source.

- AI-assisted findings can miss context, misread a clause, or overstate severity.
- Manual human review is carried out periodically to re-check quotes against the official documents, verify effective dates and archive links, and reconsider severity.
- A page may be marked **✅ Complete** only after a human reviewer has done that check. Record the reviewer and date in the page's audit history.
- If you find an error in an AI-audited page, open an issue or pull request with the official quote and a source link.

## Review

Pull requests that add or change findings should be reviewed by at least one other person before merging. The reviewer checks the quote, links, archive, and consistency of the severity level. Pages created with AI assistance stay at 🤖 AI-audited until a human reviewer completes that check.
