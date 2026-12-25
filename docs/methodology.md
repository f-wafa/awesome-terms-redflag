# Methodology

> **Archived:** this project is no longer maintained. The human review described below was never carried out; the pages remain AI-assisted drafts that were never reviewed by a human and are not legal advice. This document is kept for historical reference only.

This document explains what counts as a red flag, how severity is assessed, and how an audit is done. The goal is for two different contributors to reach roughly the same assessment for the same clause.

> **Early-stage status:** this project is at an early stage. The first 15 pages were produced in an AI-assisted pass and are marked 🤖 **AI-audited — pending human review**. They may contain errors. Periodic manual audits by humans are planned to verify quotes, versions, links, and severity; only after that does a page become ✅ **Complete**.

## 1. Defining a red flag

A clause is recorded as a **red flag** if it meets all of the following:

1. **Explicit** — it appears in the official document in force (not in rumours, media summaries, or old versions without verification).
2. **Impactful** — it can realistically harm users: loss of control over data/content, loss of legal options, unexpected costs, or security risks.
3. **Disproportionate or unexpected** — it goes beyond what is reasonably needed to provide the service, or is buried where users will not notice it.

What is **not** a red flag:

- Practices that are necessary for the service to function (e.g. a limited licence to display a post to other users).
- Clauses that sound scary but are limited by applicable law or by a more specific document — record as ⚪ if useful.
- "Big companies are evil" without a supporting clause.
- Complaints about the product, pricing, or quality that do not come from the agreement.

## 2. Categories

| Category | Examples |
|---|---|
| Data & Privacy | collection, retention, sharing, transfers, tracking |
| AI & Model Training | use of data for training, ownership of output, AI opt-outs |
| Content & IP | licences over user content, intellectual property, content moderation |
| Account & Service Control | suspension, account closure, feature changes, appeals |
| Commercial & Subscriptions | pricing, auto-renewal, cancellation, refunds, in-app currency |
| Disputes & Legal | arbitration, class action waivers, governing law, indemnity, limitation of liability |
| Security & Access | encryption, third-party/government access, data location, account security |
| Other | clauses that do not fit the categories above |

## 3. Severity rubric

Score by **impact** and **how hard it is to avoid**:

| Level | Criteria | Typical forms |
|---|---|---|
| 🔴 **High** | Gives up important rights broadly (data, content, legal access), applies by default to most users, and is hard or impossible to avoid | very broad content licence; data used for AI training by default with no opt-out; mandatory arbitration plus class action waiver; mass scanning of private content |
| 🟠 **Medium** | Limits or shifts rights significantly, but an alternative exists, it applies only to some users, or the impact is limited | opt-out exists but is hidden; very long data retention; unilateral price changes with short notice |
| 🟡 **Low** | Worth knowing, but the impact is small, easy to avoid, or already common in the industry | analytics collection with a clear opt-out; an inconvenient governing law for small disputes |
| ⚪ **Note** | Context, comparison, or a reasonable clause — not a red flag | limited licence to display content within the service |

If you are torn between two levels, choose the lower one and explain why in the finding. The level can be raised after review.

## 4. Audit procedure per service

1. **Set the scope** — products, region, and account type (consumer vs business). Write it on the service page.
2. **Collect the documents** — take official links from the vendor's site or legal hub. Do not use third-party links.
3. **Archive** — save a Wayback Machine link (or a copy under `archive/<service>/<date>-<document>`) and record the access date. Documents can change without notice.
4. **Record the version** — the effective date/version if the document states one.
5. **Mark clauses** — read the documents against the page's Scope and the questions in "Initial audit focus" (if present), then look for issues beyond that list.
6. **Compare** — compare consumer and business versions, or other regional versions, where relevant. Differences between documents are where red flags often hide.
7. **Write the finding** — one finding per issue. Do not bundle several unrelated clauses into one large finding.
8. **Review** — an AI-assisted pass produces draft findings under 🤖 AI-audited (pending human review). Another contributor, or a scheduled manual review, then checks the quote, links, archive, and severity.
9. **Update status** — 📋 Not audited → 🔍 In progress → 🤖 AI-audited, pending human review → ✅ Complete (human-reviewed). Record the reviewer and date in the page's audit history.

## 5. Finding format

Use the format in [service-template.md](service-template.md). The principles:

- Each finding gets a unique ID on that page: `RF-001`, `RF-002`, etc.
- The original quote must be verbatim. If it is long, cut to the relevant part with an ellipsis `[…]` without changing the meaning.
- Links must point to official documents, not summaries or press releases.
- "Why this is a red flag" explains the mechanism, not just a verdict.
- Include fair context: is there an opt-out, is the clause limited by law, does it only apply in certain jurisdictions?

## 6. Limitations

- Terms change. Every finding is tied to its access date; update it when the document changes.
- This repository is English-only. Quotes stay in the document's original language; "Translation (unofficial)" is a plain-English paraphrase, not an official translation.
- This audit does not provide legal advice. For legal or business decisions, consult a lawyer.
- Severity is an editorial judgement, not a legal measure.
- AI-assisted findings can contain mistakes, miss context, or overstate a clause. Every page marked 🤖 AI-audited is pending human review; do not cite an AI-audited finding as a definitive statement without checking the quoted source.
- Some official documents block automated access or are served through scripts. Where a page could not be retrieved or archived, the service page records that limitation instead of guessing.
