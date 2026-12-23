# TikTok

> **Status:** 🤖 AI-audited — pending human review · **Last updated:** 2026-12-23
> [← Back to the service list](../../README.md)

## Scope

- TikTok consumer platform (app, website, and related services) for users outside the United States, EEA, United Kingdom, Switzerland and India, as covered by TikTok's "rest of world" (ROW) documents.
- TikTok Terms of Service (ROW) and Privacy Policy (ROW).
- US, EEA/UK/Swiss and Indian versions of the terms, the USDS joint-venture structure, and the TikTok Shop or Developer terms were **not** audited in detail.
- Region / version: ROW English documents, versions taking effect January 14, 2027.

## Official documents

| Document | Official link | Version / effective date | Last checked | Status |
|---|---|---|---|---|
| TikTok Terms of Service (ROW) | [tiktok.com/legal/page/row/terms-of-service/en](https://www.tiktok.com/legal/page/row/terms-of-service/en) | Published December 15, 2026; Effective January 14, 2027 | 2026-12-23 | 🤖 AI-audited |
| TikTok Privacy Policy (ROW) | [tiktok.com/legal/page/row/privacy-policy/en](https://www.tiktok.com/legal/page/row/privacy-policy/en) | Last updated: January 14, 2027 | 2026-12-23 | 🤖 AI-audited |

> Note: The Terms of Service page reviewed carries the notice "(If you do not live or have your principal place of business in the US, EEA, the United Kingdom, Switzerland or India)". Users in those regions are governed by separate versions. The documents reviewed are the versions that take effect on January 14, 2027; the previous versions apply until then.

## Findings

### RF-001 — The content licence is irrevocable and includes AI training

- **Severity:** 🔴 High
- **Category:** Content & IP
- **Document & section:** TikTok Terms of Service (ROW) — Section 4.8, "Ownership of content and grant of licenses"
- **Original quote:**
  > "By creating, posting, inputting, generating, or otherwise making content available on the Platform, you grant TikTok, our Affiliates, TikTok USDS, service providers and business partners a license to use your content, which is: non-exclusive, irrevocable, and royalty-free […] assignable, sub-licensable, and transferable […] and worldwide […] This license to use your content allows TikTok, our Affiliates, TikTok USDS, service providers and business partners to access, reproduce, distribute, share, download, adapt or make derivative works, perform and communicate your content to the public, for the purposes of operating, improving and providing the Platform and developing new technologies (including training, testing, and improving our AI products, machine learning models and algorithms) and services, subject to your Platform settings."
- **Translation (unofficial):** Original is in English. In plain terms: when you create, post, upload, generate or otherwise make content available on TikTok, you give TikTok, its affiliates, TikTok USDS, service providers and business partners an irrevocable, royalty-free, assignable, sub-licensable, transferable and worldwide licence to use, copy, distribute, share, download, adapt and make derivative works of it, for operating and improving the Platform and developing and training AI products and models, subject to your Platform settings.
- **Why this is a red flag:** The licence is irrevocable and covers not only TikTok but also affiliates, the USDS joint venture, service providers and business partners. It expressly reaches AI training, machine-learning models and algorithms, and the qualifier "subject to your Platform settings" only limits that part of the use. Deleting a video or making an account private after posting does not undo the irrevocable rights already granted, and no payment is owed.
- **Impact:** Videos, photos, sounds, captions, live content and inputs can be retained, adapted, redistributed and used to develop and train models. Content can remain with TikTok and its partners even after the user deletes it or leaves the platform. The irrevocable grant may persist for as long as the licence terms allow, including content copied or shared by others.
- **Who is affected:** Creators, casual users, businesses and anyone whose image, voice or work appears in content posted to TikTok.
- **Mitigation / notes:** Check and use the Platform's data and privacy settings; the terms only make AI training "subject to" those settings. Avoid posting work or personal material you are not prepared to license on these terms. For business or confidential material, review the separate commercial terms. Regional rights under local law may supplement or override parts of the licence, but the terms are governed by Singapore law (see RF-002).
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-12-21)](https://web.archive.org/web/20261221173231/https://www.tiktok.com/legal/page/row/terms-of-service/en)

### RF-002 — Disputes with TikTok are resolved in Singapore under Singapore law

- **Severity:** 🔴 High
- **Category:** Disputes & Legal
- **Document & section:** TikTok Terms of Service (ROW) — Section 9, "Dispute resolution"
- **Original quote:**
  > "These Terms are governed by the laws of Singapore. If any dispute arises between you and us in connection with these Terms — including any question about whether these Terms are effective, valid or have come to an end — that dispute will be submitted to and finally resolved through arbitration. The arbitration will be managed and run by the Singapore International Arbitration Centre ("SIAC") under the Arbitration Rules of the SIAC which are in force at the time the arbitration is commenced. […] The arbitration will be seated in Singapore and will be conducted in English."
- **Translation (unofficial):** Original is in English. In plain terms: the terms are governed by Singapore law and any dispute with TikTok must be resolved by SIAC arbitration seated in Singapore, conducted in English.
- **Why this is a red flag:** The clause imposes mandatory arbitration in Singapore for users around the world. There is no small-claims exception, class-action carve-out, or opt-out in the section reviewed. For an ordinary user outside Singapore, bringing an individual claim in Singapore under SIAC rules and Singapore law is expensive, slow and impractical. The clause does not mention local consumer protections or an alternative forum.
- **Impact:** Users from Asia, Africa, the Americas, Oceania and other regions must travel to or pay for arbitration in Singapore to pursue claims. Small-value disputes become practically unenforceable. Class or collective actions are not addressed, but mandatory arbitration in a distant seat and language still deters collective action.
- **Who is affected:** All users outside the U.S., EEA, UK, Switzerland and India who agree to the ROW Terms of Service.
- **Mitigation / notes:** Mandatory consumer-protection rules in your country may limit the enforceability of a Singapore arbitration clause, especially for consumers; the clause does not carve them out. Raise concerns with TikTok support first and seek local legal advice if a dispute is significant. Users in the EU/EEA/UK, US and India should check their regional terms, which were not audited here.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-12-21)](https://web.archive.org/web/20261221173231/https://www.tiktok.com/legal/page/row/terms-of-service/en)

### RF-003 — Personal information is used to train models, including by scanning messages and AI interactions

- **Severity:** 🟠 Medium
- **Category:** AI & Model Training
- **Document & section:** TikTok Privacy Policy (ROW) — "How We Use Your Information" and "Our Corporate Group and TikTok USDS"
- **Original quote:**
  > "Review, improve, and develop the Platform, and train, test, and improve technology, such as machine learning models and algorithms, including by monitoring interactions and usage across devices you access the Platform from, and analysing how people are using the Platform, and where legally permissible, scanning, analyzing, and reviewing User Content, Messages, AI Engagement Information and associated metadata."
- **Translation (unofficial):** Original is in English. In plain terms: TikTok uses personal information to train, test and improve machine-learning models and algorithms, including by monitoring usage across devices, analysing how people use the Platform and — where legally permissible — scanning, analysing and reviewing user content, messages, AI-interaction information and related metadata.
- **Why this is a red flag:** The stated purpose goes beyond operating the service and reaches model training using User Content, Messages and AI-related interactions. The policy also says information is shared with the Corporate Group and TikTok USDS for purposes that include "product improvement (including machine learning models and algorithms)" and that group entities outside the user's country get limited remote access. The policy offers no general opt-out from model training in this section and refers users to settings or rights by region.
- **Impact:** Posts, private messages, content sent to or generated with AI features, device and usage data can be processed across devices to develop TikTok's algorithms and models. Users who use direct messages or AI features for private or sensitive conversations may find those interactions analysed as well. Remote access by group entities outside the user's country means data may be processed under foreign laws.
- **Who is affected:** ROW TikTok users, people who message them, and people whose content or likeness appears in User Content; people who never register are still affected when others post about them.
- **Mitigation / notes:** Review TikTok's privacy settings (for example, direct-message and personalisation controls, AI-related settings) and avoid sending sensitive material in messages or AI features. Use privacy-rights requests available in your country, including access, objection and deletion where local law provides them. The policy also lists sharing for advertising, research and joint-controller arrangements that were not audited in detail.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-12-20)](https://web.archive.org/web/20261220090447/https://www.tiktok.com/legal/page/row/privacy-policy/en)

## Notes

- The Terms of Service require notices and legal process to be sent to a US address in some cases; the governing law and arbitration for ROW users is Singapore (see RF-002).
- The Terms use an "In short" summary alongside key sections. For Section 4.8 it says: "When you post content to the Platform, it remains yours. But we can use your content to provide the Platform, and if you choose to make it available to others, we can show it to other users. Those other users may be able to reuse it too. […] If you later take it down, copies of it made by others may stay on the Platform." The summary does not mention the irrevocable licence, AI training or business partners, which appear in the full text quoted in RF-001.
- Section 4.9 of the Terms of Service contains separate terms for generative AI-enabled features (inputs, outputs and use restrictions); those were not audited line by line.
- TikTok's Privacy Policy lists sharing with advertisers, measurement partners, independent researchers, sellers and creators, some as joint controllers depending on region. Those arrangements were not scored separately here.
- The documents were audited in the versions effective January 14, 2027. The prior version applied through January 13, 2027; verify the effective text before relying on a specific clause.

## Audit history

| Date | Auditor | Change |
|---|---|---|
| 2026-12-23 | AI (automated audit) | Initial AI audit; pending human review |
