# Microsoft

> **Status:** 🤖 AI-audited — pending human review · **Last updated:** 2026-12-23
> [← Back to the service list](../../README.md)

## Scope

- Consumer Microsoft services covered by the Microsoft Services Agreement: Windows, Microsoft 365 consumer, Copilot, Bing, Xbox and related consumer products.
- Microsoft Copilot app and Copilot Chat in Microsoft 365 apps.
- Business and enterprise agreements (Microsoft Product Terms, Customer Copyright Commitment, DPA, Azure) are separate and were **not** audited in depth in this pass.
- Region / version: global English documents; the arbitration clause applies to U.S. residents and businesses.

## Official documents

| Document | Official link | Version / effective date | Last checked | Status |
|---|---|---|---|---|
| Microsoft Services Agreement | [microsoft.com/en-us/servicesagreement](https://www.microsoft.com/en-us/servicesagreement) | Published July 30, 2026; Effective September 30, 2026 | 2026-12-23 | 🤖 AI-audited |
| Microsoft Privacy Statement | [microsoft.com/en-us/privacy/privacystatement](https://www.microsoft.com/en-us/privacy/privacystatement) | Last Updated: November 2026 | 2026-12-23 | 🤖 AI-audited |
| Microsoft Copilot Supplemental Terms of Use | [microsoft.com/en-us/copilot/termsofuse](https://www.microsoft.com/en-us/copilot/termsofuse) | Effective August 18, 2026 | 2026-12-23 | 🤖 AI-audited |

> Note: The Microsoft Services Agreement covers consumer products only. Business customers are covered by the Microsoft Product Terms and their volume licensing agreements. Microsoft also publishes the MSA in many languages with regional differences; the English U.S. version was checked here.

## Findings

### RF-001 — The Services Agreement grants Microsoft a licence to use Your Content to improve Microsoft products

- **Severity:** 🟠 Medium
- **Category:** Content & IP
- **Document & section:** Microsoft Services Agreement — "Your Content", Section 2(b)
- **Original quote:**
  > "To the extent necessary to provide the Services to you and others, to protect you and the Services, and to improve Microsoft products and services, you grant to Microsoft a worldwide and royalty-free intellectual property license to use Your Content, for example, to make copies of, retain, transmit, reformat, display, and distribute via communication tools Your Content on the Services."
- **Translation (unofficial):** Original is in English. In plain terms: by using the Services you give Microsoft a worldwide, royalty-free IP licence to use Your Content to run and protect the Services and to improve Microsoft products and services.
- **Why this is a red flag:** "Your Content" includes files, photos, documents, audio and video, livestreams, and inputs submitted to generate content (Section 1). The licence is not limited to operating the Services; it extends to "improve Microsoft products and services", which is open-ended and can cover product development beyond what is needed to deliver the service to you.
- **Impact:** Content you upload or generate can be used to improve Microsoft's products. The agreement does not cap how long that improvement use lasts or offer an opt-out within the licence itself.
- **Who is affected:** Consumers using Microsoft consumer services (Microsoft 365, OneDrive, Xbox, Copilot, etc.).
- **Mitigation / notes:**
  - The agreement does exclude some uses for advertising: "We do not use what you say in email, chat, video calls or voice mail, or your documents, photos or other personal files, to target advertising to you." This is an exclusion only for ad targeting, not for product improvement or AI development.
  - Business data is governed by the Microsoft Product Terms / DPA; this finding concerns the consumer Services Agreement.
  - The Privacy Statement provides controls in the Microsoft privacy dashboard, but the licence itself remains in the contract.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-12-21)](https://web.archive.org/web/20261221212445/https://www.microsoft.com/en-us/servicesagreement)

### RF-002 — Microsoft may use personal data to develop and train its AI models

- **Severity:** 🟠 Medium
- **Category:** AI & Model Training
- **Document & section:** Microsoft Privacy Statement — "How we use personal data" → "Improve and develop our products"
- **Original quote:**
  > "Improve and develop our products. As part of our efforts to improve and develop our products, we may use your data to develop and train our AI models. Learn more here."
- **Translation (unofficial):** Original is in English. In plain terms: Microsoft may use the data it collects from you to develop and train its AI models as part of improving its products.
- **Why this is a red flag:** The statement covers "your data" broadly, not only content you deliberately publish, and names AI model training as part of general product improvement. The only elaboration is a "Learn more here" link to a Copilot privacy FAQ, so the scope of data and the available controls are not clear from the policy itself.
- **Impact:** Account, usage, content and device data can be used to train Microsoft AI models. Users who object to AI training cannot tell from this paragraph what data is included or how to opt out.
- **Who is affected:** Consumers and other users whose data is processed under the Microsoft Privacy Statement.
- **Mitigation / notes:**
  - The link in the policy points to the [Microsoft Copilot privacy FAQ](https://support.microsoft.com/topic/privacy-faq-for-microsoft-copilot-27b3a435-8dc9-4b55-9a4b-58eeb9647a7f); check that page and your Microsoft account privacy settings.
  - Business and enterprise data is governed by the Microsoft Product Terms and the Data Processing Addendum, not this consumer statement.
  - The policy's "How to access and control your personal data" section explains tools such as the privacy dashboard; those controls may limit some uses.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-12-22)](https://web.archive.org/web/20261222030141/https://www.microsoft.com/en-us/privacy/privacystatement)

### RF-003 — U.S. users waive court, jury and class actions through mandatory arbitration

- **Severity:** 🔴 High
- **Category:** Disputes & Legal
- **Document & section:** Microsoft Services Agreement — Section 15, "Binding Arbitration and Class Action Waiver"
- **Original quote:**
  > "We hope we never have a dispute, but if we do, you and we agree to try for 60 days, upon receipt of a Notice of Dispute, to resolve it informally. If we can't, you and we agree to binding individual arbitration before JAMS under the Federal Arbitration Act ("FAA"), and not to sue in court in front of a judge or jury. […] Class action lawsuits, class-wide arbitrations, private attorney-general actions, requests for public injunctions, and any other proceeding or request for relief where someone acts in a representative capacity aren't allowed."
- **Translation (unofficial):** Original is in English. In plain terms: if a dispute is not resolved informally within 60 days, it must go to individual arbitration before JAMS; you cannot sue in court, have a jury trial, or join a class or representative action.
- **Why this is a red flag:** The clause removes the ordinary court route and class-action mechanism for a very broad set of claims ("any claim or controversy … concerning the Services, the software related to the Services, the … price, your Microsoft account, marketing, communications, your purchase transaction, billing, or these Terms"). It applies by default to U.S. residents when they accept the agreement, and no ordinary opt-out was found in Section 15.
- **Impact:** U.S. consumers and small businesses give up the right to a judge, jury and class proceeding. Most disputes must be arbitrated individually, which makes small-value claims impractical.
- **Who is affected:** Anyone who lives in, or whose principal place of business is in, the United States.
- **Mitigation / notes:**
  - Small claims court remains available: Section 15(c) allows either party to sue in small claims court for individualized relief.
  - Section 15(f) allows rejecting **future changes** to Section 15 by personally signed notice sent by U.S. Mail within 30 days of the change; it is not a general opt-out from the arbitration agreement.
  - Disputes about intellectual property enforcement/validity and some injunctive relief are carved out.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-12-21)](https://web.archive.org/web/20261221212445/https://www.microsoft.com/en-us/servicesagreement)

### RF-004 — Copilot access can be limited, suspended or revoked at any time without notice

- **Severity:** 🟠 Medium
- **Category:** Account & Service Control
- **Document & section:** Microsoft Copilot Supplemental Terms of Use — "Our decisions about Copilot"
- **Original quote:**
  > "We may choose to limit or stop offering or supporting Copilot or any feature within Copilot at any time and for any reason. Unless prohibited by law, we may limit, suspend, or permanently revoke your access to or use of Copilot (and potentially all other Services) in our sole discretion, at any time and without notice."
- **Translation (unofficial):** Original is in English. In plain terms: Microsoft can stop or change Copilot features, and can limit, suspend or permanently revoke your access to Copilot — and possibly all other Microsoft services — at its sole discretion, without notice.
- **Why this is a red flag:** Revocation is not limited to breach; it is "in our sole discretion, at any time and without notice" and can extend to "all other Services". The examples given (breach, fraud, suspended account) are illustrative, not limits. Users receive no advance warning or meaningful opportunity to react before losing access.
- **Impact:** A Copilot user can lose access not only to Copilot but potentially to other Microsoft services tied to the account, without prior notice.
- **Who is affected:** Users of the Microsoft Copilot app, Copilot Chat and Copilot features covered by the Supplemental Terms.
- **Mitigation / notes:**
  - The terms say an affected user "may ask us to reevaluate our decision" by submitting a form — a reconsideration request, not an independent appeal.
  - Local consumer law may restrict terminations that are arbitrary or without notice; the clause itself states "Unless prohibited by law".
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-12-07)](https://web.archive.org/web/20261207214941/https://www.microsoft.com/en-us/copilot/termsofuse)

## Notes

- Section 1 of the MSA states that by agreeing you consent to Microsoft's collection, use and disclosure of Your Content and Data as described in the Privacy Statement, subject to consent requirements where processing is based on consent.
- Microsoft's consumer arbitration terms are accompanied by an MSA summary warning users to read Section 15; that improves notice but does not add an opt-out for new users.
- Microsoft's Developer, Azure and enterprise terms were not audited in this pass.
- AI model training is described in the Privacy Statement as part of "Improve and develop our products"; the linked Copilot FAQ should be checked for scope and controls.

## Audit history

| Date | Auditor | Change |
|---|---|---|
| 2026-12-23 | AI (automated audit) | Initial AI audit; pending human review |
