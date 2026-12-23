# Discord

> **Status:** 🤖 AI-audited — pending human review · **Last updated:** 2026-12-23
> [← Back to the service list](../../README.md)

## Scope

- Discord consumer services and accounts governed by the Discord Terms of Service and Privacy Policy (servers, messages, voice, video, Nitro and related features).
- Discord developer, bot and API terms were not audited.
- Region / version: global English documents. The arbitration agreement applies to U.S. and Canadian residents; EU/UK-specific court provisions appear in a separate European section.

## Official documents

| Document | Official link | Version / effective date | Last checked | Status |
|---|---|---|---|---|
| Discord Terms of Service | [discord.com/terms](https://discord.com/terms) | Effective December 15, 2026; Last Updated November 23, 2026 | 2026-12-23 | 🤖 AI-audited |
| Discord Privacy Policy | [discord.com/privacy](https://discord.com/privacy) | Effective December 15, 2026; Last Updated November 23, 2026 | 2026-12-23 | 🤖 AI-audited |
| Discord Developer Terms of Service | [discord.com/developers/docs/policies-and-agreements/terms-of-service](https://discord.com/developers/docs/policies-and-agreements/terms-of-service) | Not audited | 2026-12-23 | 📋 Context only |

> Note: The Terms include a separate section for users in the European Union or United Kingdom, and the arbitration agreement is directed at U.S. and Canadian residents. The English global/US version was checked.

## Findings

### RF-001 — Mandatory arbitration, class-action waiver and a one-year time limit, with a narrow 30-day opt-out

- **Severity:** 🟠 Medium
- **Category:** Disputes & Legal
- **Document & section:** Discord Terms of Service — "Settling Disputes Between You and Discord", "Agreement to Arbitrate"
- **Original quote:**
  > "IF YOU'RE A U.S. OR CANADIAN RESIDENT YOU AGREE TO THE FOLLOWING "AGREEMENT TO ARBITRATE" WHICH, CONTAINS MANDATORY ARBITRATION PROVISIONS. […] You and Discord (collectively, the "Parties") agree that this Agreement to Arbitrate is made pursuant to a transaction involving interstate commerce, and shall be governed by the Federal Arbitration Act ("FAA"), 9 U.S.C. §§ 1-16. […] Opt-out. You can decline this Agreement to Arbitrate –and no other provision of these terms–by emailing an opt-out notice to arbitration-opt-out@discord.com within 30 days of December 22, 2026 or when you first register your Discord account, whichever is later; otherwise, you shall be bound to arbitrate Disputes in accordance with the terms of these paragraphs."
- **Translation (unofficial):** Original is in English. In plain terms: if you live in the U.S. or Canada, disputes with Discord go to mandatory individual arbitration under the Federal Arbitration Act, with class and representative actions waived. You can opt out by emailing an opt-out notice within 30 days of December 22, 2026 or within 30 days of registering, whichever is later.
- **Why this is a red flag:** Users are bound automatically unless they find and use a narrow email opt-out within a short deadline. The agreement also imposes a one-year limit on bringing any claim or action: "No action, regardless of form, arising out of or relating to a Dispute may be brought by either Party more than one (1) year after the cause of action has accrued." Changes to the arbitration agreement become effective on the 30th day and can cover unfiled claims unless the user opts out. The "Mass Arbitration Opt Out" mentioned in the rules is a different mechanism for batches of claims, not an individual opt-out.
- **Impact:** U.S. and Canadian users lose access to court, jury trials and class actions unless they send a timely opt-out email. Most consumer disputes must be arbitrated individually, and claims older than one year are barred.
- **Who is affected:** U.S. and Canadian residents using Discord; users in other regions may still be bound by the arbitration rules if they initiate arbitration.
- **Mitigation / notes:** Send a clear opt-out email to arbitration-opt-out@discord.com within the deadline, keep a copy, and note that opting out of arbitration does not opt out of any other term. Changes to the arbitration clause take effect 30 days after notice, and continued use may bind you to them unless you reject them under the procedure described in the agreement.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-12-21)](https://web.archive.org/web/20261221211750/https://discord.com/terms)

### RF-002 — Discord can block, remove or permanently delete content for any reason, without guarantees of notice

- **Severity:** 🟠 Medium
- **Category:** Account & Service Control
- **Document & section:** Discord Terms of Service — "Your content" / content moderation section
- **Original quote:**
  > "We reserve the right to block, remove, and/or permanently delete your content for any reason, including if we determine it is in breach of these terms, our Community Guidelines, our other policies, or any applicable law or regulation, or if it creates risk for Discord or negatively impacts the experience or interests of other Discord users. We may do so in our discretion, and we make no promises or guarantees to you or others that we will or will not block, remove and/or permanently delete content from the services, or suspend or terminate any accounts."
- **Translation (unofficial):** Original is in English. In plain terms: Discord may block, remove or permanently delete your content for any reason, including breach, risk or negative impact on other users, at its discretion. It makes no promises that it will or won't remove content or suspend or terminate accounts.
- **Why this is a red flag:** The stated trigger is "for any reason", which is broader than breaches of the rules, and the permanent deletion can happen without a hearing. The "no promises or guarantees" sentence means users get no assurance of prior notice, backup or a chance to save content, even where Discord's action is discretionary. Content on Discord includes server assets, artwork, community resources, bot data and message histories.
- **Impact:** Server owners, artists, creators and users can lose content or access to communities without notice or recourse. Content stored only on Discord can be permanently erased, affecting communities that rely on it as their archive.
- **Who is affected:** Discord users, server owners and moderators, bot developers and creators whose communities or content depend on the platform.
- **Mitigation / notes:** Keep independent backups of important content and community assets. Review the Community Guidelines to reduce the chance of enforcement. Appeals may be available through Discord support, but the terms do not guarantee a particular process or outcome.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-12-21)](https://web.archive.org/web/20261221211750/https://discord.com/terms)

### RF-003 — Machine-learning systems process user information, with settings-based controls

- **Severity:** 🟡 Low
- **Category:** AI & Model Training
- **Document & section:** Discord Privacy Policy — "How we use your information" and "How we process your information"
- **Original quote:**
  > "For each reason, we describe how we process your information to achieve each purpose. This processing can include use of automated technologies such as machine learning systems that help us power and improve our services. […] We use information about how you interact with our services […] to develop features and machine learning models that make Discord safer and better to use, or to otherwise understand and improve our services."
- **Translation (unofficial):** Original is in English. In plain terms: Discord uses automated technologies, including machine-learning systems, and information about how you interact with its services, to power, improve and develop Discord features and machine-learning models, including for safety.
- **Why this is a red flag:** The privacy policy does not identify in that paragraph what user content is used to train or run models beyond usage information, and the phrase "machine learning systems" is generic. Some purposes appear to rely on settings that users may never visit. The policy later states that users can turn off certain settings, after which Discord will stop collecting and using new information about how they navigate Discord for improvement purposes. The policy does not claim that models are retrained without such data or that prior analytics are removed.
- **Impact:** Message and interaction patterns and usage data can be used to develop and operate Discord features and safety models. Users who disable the relevant settings limit future collection under those settings, but do not control model development directly.
- **Who is affected:** Discord users whose interactions and usage data are processed; users who speak in servers also generate data about others.
- **Mitigation / notes:** Review Discord's privacy settings, including settings for improving Discord and for how it uses your information, and disable the controls you are not comfortable with. The policy also describes legal bases, retention and your rights; those were not audited line by line.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-12-21)](https://web.archive.org/web/20261221111945/https://discord.com/privacy)

## Notes

- Discord's grant over your content is purpose-limited: it covers use "for the limited purpose of providing, developing, and improving our services as permitted by applicable laws", and is worldwide, non-exclusive, royalty-free, sublicensable and transferable.
- Feedback you send Discord is licensed on different terms: "you grant us a non-exclusive, perpetual, irrevocable, transferable license to use the feedback and ideas generated from the feedback without any restrictions, attribution, or compensation to you." Do not send unsolicited ideas you want to be paid for.
- Discord's arbitration agreement includes a delegation clause giving the arbitrator authority over arbitrability and scope, and applies to claims that arose before the agreement as well as after termination.
- The Terms and Privacy Policy took effect on December 15, 2026 and were last updated on November 23, 2026; check for later versions.

## Audit history

| Date | Auditor | Change |
|---|---|---|
| 2026-12-23 | AI (automated audit) | Initial AI audit; pending human review |
