# X (Twitter) / xAI

> **Status:** 🤖 AI-audited — pending human review · **Last updated:** 2026-12-23
> [← Back to the service list](../../README.md)

## Scope

- X Corp. consumer services governed by the X Terms of Service (posts, DMs, media, APIs and related services).
- Grok and consumer xAI services governed by xAI's consumer Terms of Service. On the documents checked, the xAI entities present themselves as **SpaceXSI** (SpaceX Super Intelligence LLC), and the terms state that SpaceXSI is a separate company from X Corp.
- xAI Privacy Policy and Acceptable Use Policy.
- X Privacy Policy was saved for context but not audited line by line.
- Region / version: global English documents. European-specific terms exist for both X and xAI and were not audited separately.

## Official documents

| Document | Official link | Version / effective date | Last checked | Status |
|---|---|---|---|---|
| X Terms of Service | [x.com/en/tos](https://x.com/en/tos) | Effective January 17, 2027 (Section 3 changes effective January 1, 2027; prior terms apply until then) | 2026-12-23 | 🤖 AI-audited |
| SpaceXSI (xAI) Consumer Terms of Service | [x.ai/legal/terms-of-service](https://x.ai/legal/terms-of-service) | Last Updated: October 27, 2026 | 2026-12-23 | 🤖 AI-audited |
| SpaceXSI (xAI) Privacy Policy | [x.ai/legal/privacy-policy](https://x.ai/legal/privacy-policy) | Last Updated: December 11, 2026 | 2026-12-23 | 🤖 AI-audited |
| SpaceXSI (xAI) Acceptable Use Policy | [x.ai/legal/acceptable-use-policy](https://x.ai/legal/acceptable-use-policy) | Effective August 14, 2026 | 2026-12-23 | 📋 Context only |

> Note: X and xAI are separate legal entities with separate terms. X's Terms of Service were read in the version that takes effect on January 17, 2027; until then the previous terms continue to apply. The xAI documents use the "SpaceXSI" name and were checked on 2026-12-23.

## Findings

### RF-001 — X takes a broad licence over your posts, including training AI models and giving content to other companies

- **Severity:** 🟠 Medium
- **Category:** Content & IP
- **Document & section:** X Terms of Service — Section 3, "Your Content"
- **Original quote:**
  > "By submitting, posting or displaying Content on or through the Services, you grant us a worldwide, non-exclusive, royalty-free license (with the right to sublicense) to use, copy, reproduce, process, adapt, modify, publish, transmit, display, upload, download, and distribute such Content, including anything referenced therein, in any and all media or distribution methods now known or later developed, for any purpose. […] You agree that this license includes the right for us to (i) analyze text and other information you provide and to otherwise provide, promote, and improve the Services, including, for example, for use with and training of our machine learning and artificial intelligence models, whether generative or another type; and (ii) to make Content submitted to or through the Services available to other companies, organizations or individuals […] Such additional uses by us, or other companies, organizations or individuals, is made with no compensation paid to you with respect to the Content […]"
- **Translation (unofficial):** Original is in English. In plain terms: when you post or display content on X, you give X a worldwide, non-exclusive, royalty-free licence with the right to sublicense, for any purpose, including training machine-learning and AI models and making your content available to other companies and organisations, with no compensation to you.
- **Why this is a red flag:** The licence is not limited to displaying your posts on X. It covers "any purpose" and explicitly includes AI training and passing content to third parties, including for syndication, promotion and publication. There is no payment and the terms do not provide a general opt-out from this licence for public posts.
- **Impact:** Posts, images, videos, long-form articles and other content can be used to train AI models, distributed to other companies and reused in media, with no compensation. The terms do not say that deleting a post revokes rights already granted or ends the licence.
- **Who is affected:** Anyone who posts or submits content on X, including creators, journalists, artists and businesses.
- **Mitigation / notes:** Do not post material you are not willing to license on these terms. Check X's separate privacy policy and settings for any controls over data used for AI; the licence in the Terms of Service does not itself provide one. The version of Section 3 checked here takes effect on January 1, 2027 according to the notice at the top of the page.
- **Accessed:** 2026-12-23
- **Archive:** No Wayback snapshot of the January 2027 version was available on the audit date; the page was checked live. The closest snapshot is of the previous terms: [Wayback (2025-02-15)](https://web.archive.org/web/20250215230631/https://x.com/tos/)

### RF-002 — Disputes must go to Texas courts (or JAMS arbitration), class actions are waived and federal claims have a one-year limit

- **Severity:** 🟠 Medium
- **Category:** Disputes & Legal
- **Document & section:** X Terms of Service — "Governing Law; Jurisdiction and Venue; Arbitration" and "Limitations Period"
- **Original quote:**
  > "[…] all disputes related to these Terms, the Services, or any patents — including without limitation disputes related to or arising from any Content (whether your or others' Content), or your or others' use of the Services or the complete or partial termination thereof — shall be brought and must proceed exclusively in the federal U.S. District Court for the Northern District of Texas or state courts located in Wichita County, Texas, United States […] If, for any reason, the forum selection clause in the above paragraph is deemed unenforceable as to your dispute, then you and we agree to binding arbitration of the dispute administered by JAMS […] You and X agree that you must initiate any proceeding or action asserting a federal claim within one (1) year of the date of the occurrence of the event or facts giving rise to a dispute […]"
- **Translation (unofficial):** Original is in English. In plain terms: disputes with X must be brought in federal court in the Northern District of Texas or state court in Wichita County, Texas. If that forum clause is unenforceable, disputes go to binding individual arbitration under JAMS. Federal claims must be filed within one year (state claims within two years and one day), and users waive class and representative actions to the extent permitted by law.
- **Why this is a red flag:** Users anywhere in the world must generally travel to Texas to sue, or accept arbitration if the forum clause fails. The class-action waiver appears both in the terms summary and in the dispute section, and the shortened one-year period for federal claims is much shorter than many statutory limitation periods. No opt-out from the forum clause, arbitration fallback or class waiver was found.
- **Impact:** Users outside Texas — especially outside the United States — face high cost and inconvenience to bring a claim. The class waiver and short limitation period make small or collective claims impractical.
- **Who is affected:** All X users, with the greatest impact on non-U.S. users and consumers bringing low-value claims.
- **Mitigation / notes:** The class waiver applies "to the extent permitted by applicable law", and mandatory consumer protections in your country may still apply. X's European-specific terms may differ and were not reviewed here. Preserve evidence early because of the limitation periods.
- **Accessed:** 2026-12-23
- **Archive:** No Wayback snapshot of the January 2027 version was available; checked live. Previous terms: [Wayback (2025-02-15)](https://web.archive.org/web/20250215230631/https://x.com/tos/)

### RF-003 — xAI claims a perpetual, irrevocable licence for any purpose, and logged-out use grants full training rights

- **Severity:** 🔴 High
- **Category:** Content & IP
- **Document & section:** SpaceXSI (xAI) Consumer Terms of Service — Section 4, "Our Use of User Content"
- **Original quote:**
  > "In choosing to submit, create, generate, record, post, or display Inputs on or through the Service, you grant an irrevocable, perpetual, transferable, sublicensable, royalty-free, and worldwide right to SpaceXSI to use, copy, store, modify, process, adapt, transmit, distribute, reproduce, publish, upload, download, display in public forums, list information regarding, make derivative works of, and distribute such Content, including anything referenced therein, in any and all media or distribution methods now known or later developed, for any purpose, and to aggregate your User Content and derivative works thereof for any purpose […]"
- **Translation (unofficial):** Original is in English. In plain terms: by submitting inputs to Grok or the xAI service, you give SpaceXSI a permanent, irrevocable, transferable, sublicensable, royalty-free, worldwide right to use, store, modify, distribute, publish and make derivative works of your content for any purpose, including improving its products and business purposes.
- **Why this is a red flag:** The licence is irrevocable and perpetual, with no purpose limit beyond "any purpose". It covers any input you choose to submit, generate, record, post or display, not just public posts. The terms separately say that when you use the service without logging in you grant "full rights to use any data you provide to or obtain from our Service for product development and model training purposes" — and logged-out users have no account setting to control that. The logged-in training toggle does not narrow the broader "any purpose" licence.
- **Impact:** Prompts, uploaded files, generated outputs and anything referenced in them can be retained and used by SpaceXSI indefinitely, including for product development and model training. Deleting a conversation is described as queuing deletion within up to 30 days, but it does not undo the perpetual licence already granted.
- **Who is affected:** Anyone who uses Grok or other xAI services, including logged-out visitors and business users who paste confidential material.
- **Mitigation / notes:** If you must use the service, log in and set your data-controls preference, and avoid submitting confidential, personal or client material. For confidential business inputs, use enterprise terms if available. Check the Privacy Policy and Consumer FAQs for regional rights that may limit some uses.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-11-30)](https://web.archive.org/web/20261130163930/https://x.ai/legal/terms-of-service)

### RF-004 — xAI trains models on public web data, acknowledging incidental personal information

- **Severity:** 🟠 Medium
- **Category:** AI & Model Training
- **Document & section:** SpaceXSI (xAI) Privacy Policy — "Publicly Available Data"
- **Original quote:**
  > "We use information that is publicly available on the internet to train our models and provide resulting Output. While we do not intentionally seek out personal information, we understand that there is personal information incidentally included in these datasets."
- **Translation (unofficial):** Original is in English. In plain terms: xAI trains its models on information publicly available on the internet and acknowledges that these datasets incidentally contain personal information.
- **Why this is a red flag:** The policy openly states that personal data is swept up incidentally in training datasets gathered from the public web. People whose information appears online — including people who never use xAI — have no direct relationship or consent, and the policy does not describe a general opt-out for web data in the section checked.
- **Impact:** Public posts, articles, profiles and other web content, including personal information, can be used to train Grok models and shape outputs about the people concerned.
- **Who is affected:** Publishers, public figures, website owners and anyone whose personal information appears on the public internet.
- **Mitigation / notes:** Use xAI's privacy contact or regional privacy rights to ask about your data; the Privacy Policy links to Consumer FAQs about data sources and controls. Site owners can use crawler controls, but the policy says data also comes from providers.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-11-30)](https://web.archive.org/web/20261130111945/https://x.ai/legal/privacy-policy)

## Notes

- xAI's Terms of Service also contain a Texas forum-selection clause, a fallback AAA arbitration clause, a class-action waiver, and a rule that arbitration is individual only. No opt-out was found in the document checked. This is recorded as context and follows the same pattern as RF-002 for X.
- When logged into the xAI service, users can select whether their User Content is used to improve products and train models; deleted chats are queued for deletion within up to 30 days, "except as required by law".
- The X Terms of Service add a separate change notice: this version takes effect January 17, 2027, except Section 3, which takes effect January 1, 2027. Re-check the effective terms on your next visit.
- X's general Privacy Policy is a separate document from SpaceXSI's and was not audited in this pass.

## Audit history

| Date | Auditor | Change |
|---|---|---|
| 2026-12-23 | AI (automated audit) | Initial AI audit; pending human review |
