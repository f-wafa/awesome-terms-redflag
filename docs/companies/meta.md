# Meta

> **Status:** 🤖 AI-audited — pending human review · **Last updated:** 2026-12-23
> [← Back to the service list](../../README.md)

## Scope

- Meta consumer products governed by the Meta Terms of Service and Privacy Policy: Facebook, Messenger, Threads and other "Meta Products".
- WhatsApp consumer Terms of Service and Privacy Policy.
- Instagram Terms of Use were **not** audited: the page served a JavaScript/login shell with no usable archived copy on the audit date. Instagram is mentioned only where the shared Meta documents apply.
- Region / version: global English documents, with U.S. Meta pages checked.

## Official documents

| Document | Official link | Version / effective date | Last checked | Status |
|---|---|---|---|---|
| Meta Terms of Service | [facebook.com/terms](https://www.facebook.com/terms/) | Effective January 1, 2025 | 2026-12-23 | 🤖 AI-audited |
| Meta Privacy Policy | [facebook.com/privacy/policy](https://www.facebook.com/privacy/policy/) | Effective July 23, 2026 | 2026-12-23 | 🤖 AI-audited |
| WhatsApp Terms of Service | [whatsapp.com/legal/terms-of-service](https://www.whatsapp.com/legal/terms-of-service) | Effective January 4, 2021 | 2026-12-23 | 🤖 AI-audited |
| WhatsApp Privacy Policy | [whatsapp.com/legal/privacy-policy](https://www.whatsapp.com/legal/privacy-policy) | Effective January 4, 2021 | 2026-12-23 | 🤖 AI-audited |
| Instagram Terms of Use | [instagram.com/legal/terms](https://www.instagram.com/legal/terms/) | Not audited (page unavailable) | 2026-12-23 | 📋 Not audited |

> Note: Meta publishes regional versions (for example the U.S. Regional Privacy Notice and EU versions). The English-language global/U.S. versions were checked. Instagram's separate terms and data policy could add or change rules for Instagram users and should be reviewed separately.

## Findings

### RF-001 — The Meta content licence is broad, but ends when content is deleted

- **Severity:** 🟠 Medium
- **Category:** Content & IP
- **Document & section:** Meta Terms of Service — Section 2, "Permission to use content that you create and share"
- **Original quote:**
  > "Specifically, when you share, post or upload content that is covered by intellectual property rights on or in connection with our Products, you grant us a non-exclusive, transferable, sub-licensable, royalty-free and worldwide licence to host, use, distribute, modify, run, copy, publicly perform or display, translate and create derivative works of your content (consistent with your privacy and application settings). […] This licence will end when your content is deleted from our systems."
- **Translation (unofficial):** Original is in English. In plain terms: when you post content on Meta Products, you give Meta a non-exclusive, transferable, sub-licensable, royalty-free, worldwide licence to host, use, distribute, modify, run, copy, display, translate and create derivative works from it, consistent with your privacy settings. The licence ends when the content is deleted from Meta's systems.
- **Why this is a red flag:** The licence covers all intellectual-property content you post and is transferable and sub-licensable, so Meta can authorise others to use it. The only purpose statement is in the preceding sentence, which ties the licence to "providing and improving our Products and services". The clause says the licence ends on deletion, which is better than many services, but deletion may be delayed (for example, backups, logs and content others copied), and content you shared with others or that was shared by others can remain.
- **Impact:** Photos, videos, posts and creative works can be modified, displayed and sublicensed across Meta Products and by service providers while they remain on Meta's systems. Users who want to revoke use must delete the content and understand that deletion may not be immediate or complete, and that the licence does not cover independent copies others made.
- **Who is affected:** Anyone who posts or uploads content on Facebook, Messenger, Threads and other Meta Products covered by the Terms of Service.
- **Mitigation / notes:** Delete content you no longer want licensed and review your privacy settings. Data-access and deletion rights in your region may give additional tools. Some content can remain where others have shared or copied it, or where retention is required by law.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-12-20)](https://web.archive.org/web/20261220173150/https://www.facebook.com/terms/)

### RF-002 — Public content and AI interactions are used to develop and improve AI for Meta and for third parties

- **Severity:** 🟠 Medium
- **Category:** AI & Model Training
- **Document & section:** Meta Privacy Policy — "Developing and improving AI at Meta"
- **Original quote:**
  > "Develop and improve AI at Meta for Meta Products and for third parties. […] The actual information we use depends on your factual circumstances, but could include any of the following: Your activity and information you provide: Public content you or others create or share, like posts, comments or audio on Meta Products; Interactions with our features that are part of AI at Meta and related metadata. For example, information like content and messages you or others exchange with these features. […] Information from partners, vendors and third parties."
- **Translation (unofficial):** Original is in English. In plain terms: Meta uses public posts and comments, your interactions with Meta AI features, and information from partners, vendors and third parties to develop and improve its AI — both for its own products and for third parties.
- **Why this is a red flag:** The purpose includes improving AI "for third parties", not just for Meta's own products. The data categories include public content about you created by other people, as well as the content of your conversations with AI features. The policy does not describe a general opt-out from AI development in the section checked; any controls are in separate settings or linked pages. Public content is collected at scale about users and non-users alike.
- **Impact:** Posts, comments, audio, images and AI chats can be used to develop AI models that Meta also deploys for third-party offerings. People who never signed up for Meta can be affected through public content others share about them.
- **Who is affected:** Users of Meta Products and AI at Meta features, and people who appear in public content on Meta Products.
- **Mitigation / notes:** Check your Meta privacy settings and the "AI at Meta" controls linked from the Privacy Policy; the available controls vary by region. Avoid sharing personal information in public posts and in chats with AI features. Limit visibility of posts to friends or custom audiences where possible.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-12-22)](https://web.archive.org/web/20261222012831/https://www.facebook.com/privacy/policy/)

### RF-003 — WhatsApp shares information with other Meta companies for marketing, offers and ads

- **Severity:** 🟠 Medium
- **Category:** Data & Privacy
- **Document & section:** WhatsApp Privacy Policy — "How We Work With Other Meta Companies"
- **Original quote:**
  > "As part of the Meta Companies, WhatsApp receives information from, and shares information (see here) with, the other Meta Companies. We may use the information we receive from them, and they may use the information we share with them, to help operate, provide, improve, understand, customize, support, and market our Services and their offerings, including the Meta Company Products. This includes: […] improving their services and your experiences using them, such as making suggestions for you […] personalizing features and content, helping you complete purchases and transactions, and showing relevant offers and ads across the Meta Company Products."
- **Translation (unofficial):** Original is in English. In plain terms: WhatsApp shares information with other Meta companies and they may use it, together with what they already have, for purposes that include improving their services, personalising content and features, helping with purchases, and showing relevant offers and ads across Meta products.
- **Why this is a red flag:** WhatsApp's own promise of privacy is qualified by a data-sharing arrangement across the Meta group that reaches advertising and marketing across Meta Company Products. The policy states the sharing in broad terms and cross-references a separate page ("see here") rather than listing the data categories and controls directly in the paragraph. The policy is dated January 4, 2021 and applies alongside the separate WhatsApp Terms of Service.
- **Impact:** Account and usage information, device and connection data, and contact-related information can be shared with other Meta companies and used to personalise offers and ads across Facebook, Instagram and other Meta Products. Users who think of WhatsApp as separate from Meta's advertising business may not expect this.
- **Who is affected:** WhatsApp users, and people whose phone numbers are in WhatsApp users' address books or contact lists.
- **Mitigation / notes:** Read the linked "see here" page and the Meta Privacy Policy for details. Regional law (for example EU/UK versions, where different terms apply) may restrict this sharing; the European Region version of the WhatsApp terms is separate. Review WhatsApp's account and privacy settings, and check whether your region offers an objection route.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-12-19)](https://web.archive.org/web/20261219221215/https://www.whatsapp.com/legal/privacy-policy)

## Notes

- Meta's Terms of Service do not impose mandatory arbitration. Consumers may generally bring claims in the courts of their country of residence, while other claims (and claims Meta files against you) are directed to the U.S. District Court for the Northern District of California or state court in San Mateo County.
- The WhatsApp Privacy Policy is dated January 4, 2021 and applies alongside the separate WhatsApp Terms of Service.
- The WhatsApp Terms of Service (effective January 4, 2021) are a separate contract from Meta's Terms of Service; both are relevant depending on the product.
- Instagram's Terms of Use and data policy could not be verified. Do not treat this page as a complete audit of Instagram.
- Meta publishes a separate U.S. Regional Privacy Notice and state-law privacy supplements with additional rights and disclosures; they were not audited in detail.

## Audit history

| Date | Auditor | Change |
|---|---|---|
| 2026-12-23 | AI (automated audit) | Initial AI audit; pending human review |
