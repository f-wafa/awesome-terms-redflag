# Valve / Steam

> **Status:** 🤖 AI-audited — pending human review · **Last updated:** 2026-12-23
> [← Back to the service list](../../README.md)

## Scope

- Steam consumer accounts, store, library, Community features, Workshop, Steam Wallet and subscriptions, governed by the Steam Subscriber Agreement (SSA).
- Steam Privacy Policy and Steam Refund Policy.
- Steamworks/partner terms, game-specific EULAs and the SSA's separate German/EU/UK versions were **not** audited in detail.
- Region / version: global English SSA and Privacy Policy; the SSA contains region-specific sections (Germany, EU, UK, Australia, etc.).

## Official documents

| Document | Official link | Version / effective date | Last checked | Status |
|---|---|---|---|---|
| Steam Subscriber Agreement | [store.steampowered.com/subscriber_agreement](https://store.steampowered.com/subscriber_agreement/) | Last updated September 10, 2026 | 2026-12-23 | 🤖 AI-audited |
| Steam Privacy Policy | [store.steampowered.com/privacy_agreement](https://store.steampowered.com/privacy_agreement/) | Revision Date: February 14, 2025 | 2026-12-23 | 🤖 AI-audited |
| Steam Refund Policy | [store.steampowered.com/steam_refunds](https://store.steampowered.com/steam_refunds/) | Not audited | 2026-12-23 | 📋 Context only |

> Note: The SSA and Privacy Policy are separate from the terms of individual games and third-party publishers. Games sold on Steam may have their own EULAs that add restrictions.

## Findings

### RF-001 — Steam takes a licence over your uploaded content for the full duration of its intellectual-property rights

- **Severity:** 🟠 Medium
- **Category:** Content & IP
- **Document & section:** Steam Subscriber Agreement — Section 6, "User generated content"
- **Original quote:**
  > "When you upload your content to Steam to make it available to other users and/or to Valve, you grant Valve and its affiliates the worldwide, non-exclusive right to use, reproduce, modify, create derivative works from, distribute, transmit, transcode, translate, broadcast, and otherwise communicate, and publicly display and publicly perform, your User Generated Content, and derivative works of your User Generated Content, for the purpose of the operation, distribution, incorporation as part of and promotion of the Steam service, Steam games or other Steam offerings, including Subscriptions. This license is granted to Valve as the content is uploaded on Steam for the entire duration of the intellectual property rights. It may be terminated if Valve is in breach of the license and has not cured such breach within fourteen (14) days from receiving notice from you sent to the attention of the Valve Legal Department at the applicable Valve address noted on this Privacy Policy page."
- **Translation (unofficial):** Original is in English. In plain terms: when you upload content to Steam (reviews, artwork, Workshop items, screenshots, videos, guides, etc.), you give Valve and its affiliates a worldwide, non-exclusive licence to use, reproduce, modify, create derivative works from, distribute, transmit, translate, broadcast, display and perform it for operating, distributing, incorporating into and promoting Steam, games and other offerings. The licence lasts for the entire duration of the intellectual-property rights and can only be terminated if Valve breaches the licence and does not cure the breach within 14 days of written notice to its Legal Department.
- **Why this is a red flag:** The licence runs for "the entire duration of the intellectual property rights" — not while your content remains on Steam. The only termination route is a formal breach-and-cure notice to a specific legal department, which ordinary users will rarely use successfully. Valve also becomes "the sole owner of the derivative works created by Valve from your User Generated Content", so adaptations Valve makes are outside your control.
- **Impact:** Reviews, guides, artwork, mods, videos and other contributions can be used in Steam promotions, games and offerings indefinitely, even if you delete them from Steam or leave the platform. Creators cannot easily revoke the grant or object to Valve's derivative works.
- **Who is affected:** Community creators, reviewers, guide writers, artists, modders and anyone who uploads content to Steam Community or Workshop.
- **Mitigation / notes:** Do not upload creative work you want to keep under exclusive control or license elsewhere on conflicting terms. Read any game-specific or Workshop terms as well; the SSA licence does not transfer ownership of your content, but it is broad. Termination is only by the notice procedure quoted above and does not affect prior sub-licences.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-12-21)](https://web.archive.org/web/20261221031843/https://store.steampowered.com/subscriber_agreement/)

### RF-002 — Valve can change the agreement unilaterally; continuing to use Steam means acceptance and cancelling is the only remedy

- **Severity:** 🟠 Medium
- **Category:** Disputes & Legal
- **Document & section:** Steam Subscriber Agreement — Section 8.B, "Unilateral Amendment"
- **Original quote:**
  > "Furthermore, Valve may amend this Agreement (including any Subscription Terms or Rules of Use) unilaterally at any time in its sole discretion. In this case, you will be notified by e-mail of any amendment to this Agreement made by Valve at least 30 (30) days before the effective date of the amendment. You can view the Agreement at any time at http://www.steampowered.com/ . Your failure to cancel your Account prior to the effective date of the amendment will constitute your acceptance of the amended terms. If you don't agree to the amendments or to any of the terms in this Agreement, your only remedy is to cancel your Account or to cease use of the affected Subscription(s). Valve shall not have any obligation to refund any fees that may have accrued to your Account before cancellation of your Account or cessation of use of any Subscription, nor shall Valve have any obligation to prorate any fees in such circumstances."
- **Translation (unofficial):** Original is in English. In plain terms: Valve may change the SSA and related terms unilaterally at any time, with at least 30 days' email notice. If you do not cancel your account before the effective date, you are treated as accepting the changes. Your only remedy if you disagree is to cancel your account or stop using the affected subscription, and Valve does not have to refund accrued fees or prorate them.
- **Why this is a red flag:** 30 days' email notice is better than no notice, but the consequence of disagreeing is losing your entire account and any subscriptions, with no refund or proration of fees already paid. The clause treats failure to cancel as acceptance, so a missed email can bind you to changes. It also allows unilateral changes to Subscription Terms and Rules of Use, which are incorporated by reference.
- **Impact:** Users who object to new terms must abandon their game library, subscriptions and account to avoid them. Prepaid subscription time and accrued fees can be lost without refund or proration, and users who miss the email are bound by the amended terms.
- **Who is affected:** All Steam users, including subscribers to Steam-related services and holders of large libraries or prepaid balances.
- **Mitigation / notes:** Keep a current email address on your account and watch for SSA change notices. If you object to an amendment, cancel before its effective date if you want to avoid acceptance — but weigh the loss of refund/proration and access. Mandatory consumer law in your country (including the EU/UK and Germany-specific SSA versions) may give stronger rights than this section; those versions were not audited here.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-12-21)](https://web.archive.org/web/20261221031843/https://store.steampowered.com/subscriber_agreement/)

### RF-003 — Violations or improper activity can lead to lost access and forfeited Steam Wallet funds with no refund

- **Severity:** 🟠 Medium
- **Category:** Commercial & Subscriptions
- **Document & section:** Steam Subscriber Agreement — Section 9.C, "Term and termination"
- **Original quote:**
  > "In the event that your Account or a particular Subscription is restricted or terminated or cancelled by Valve for a violation of this Agreement or improper or illegal activity, no refund, including of any Subscription fees or of any unused funds in your Steam Wallet, will be granted."
- **Translation (unofficial):** Original is in English. In plain terms: if Valve restricts, terminates or cancels your account or a subscription because of a violation of the agreement or improper or illegal activity, no refund is given — not for subscription fees and not for any unused funds in your Steam Wallet.
- **Why this is a red flag:** Forfeiture extends beyond the service to prepaid money in the Steam Wallet. The clause applies to "improper or illegal activity" without defining "improper" in this sentence, and Valve has broad enforcement discretion under the SSA. Wallet balances can represent significant prepaid value, and the clause states no proportionality or refund of the unused balance.
- **Impact:** Users who face enforcement can lose purchased subscriptions and prepaid wallet funds, not just access to the restricted feature. A mistaken or disputed enforcement decision can therefore cost real money with no stated refund route.
- **Who is affected:** Steam users with unpaid or paid subscriptions, Steam Wallet balances and accounts subject to enforcement.
- **Mitigation / notes:** Avoid sharing accounts, cheating, fraud or other activity covered by the SSA and Steam's Rules of Use; review the Steam Wallet terms and the rules for your region. Keep balances low if you are unsure about a dispute. If enforcement is mistaken, contact Steam Support and refer to local consumer law.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-12-21)](https://web.archive.org/web/20261221031843/https://store.steampowered.com/subscriber_agreement/)

### RF-004 — Users outside the EU and UK must sue Valve in King County, Washington under Washington law

- **Severity:** 🟠 Medium
- **Category:** Disputes & Legal
- **Document & section:** Steam Subscriber Agreement — Section 10, "Applicable Law/Jurisdiction", "For All Subscribers Outside the European Union and United Kingdom"
- **Original quote:**
  > "For All Subscribers Outside the European Union and United Kingdom: You and Valve agree that this Agreement shall be deemed to have been made and executed in the State of Washington, U.S.A., and Washington law, excluding conflict of laws principles and the Convention on Contracts for the International Sale of Goods, governs all disputes and claims arising out of or relating to: (i) any aspect of the relationship between us; (ii) this Agreement; or (iii) your use of Steam, your Account or the Content and Services. You and Valve agree that all disputes and claims between you and Valve (including any dispute or claim that arose before the existence of this or any prior agreement) shall be commenced and maintained exclusively in any state or federal court located in King County, Washington, having subject matter jurisdiction."
- **Translation (unofficial):** Original is in English. In plain terms: for subscribers outside the EU and UK, Washington law governs the agreement and all disputes must be brought exclusively in state or federal court in King County, Washington, including claims that arose under earlier agreements.
- **Why this is a red flag:** The clause imposes Washington law and an exclusive King County venue on consumers worldwide outside the EU and UK, without any opt-out. It does not impose arbitration, which is better than many peers, but a user in Asia, Africa, Latin America or elsewhere must still travel to or arrange remote litigation in Washington state to pursue a claim. The clause notes that users may seek local alternative-dispute-resolution remedies where local law mandates them, and Russian consumers may use local state courts, but there is no general carve-out for consumers elsewhere.
- **Impact:** Non-EU/UK consumers face high cost and practical barriers to bringing claims against Valve. Local mandatory consumer protections may still apply, but the clause discourages users from relying on them.
- **Who is affected:** All Steam subscribers outside the EU and UK, especially consumers outside the United States.
- **Mitigation / notes:** EU/UK subscribers have separate jurisdiction and consumer-law sections in Section 10. If your local law gives mandatory rights, check them before assuming the King County clause is enforceable. Keep account evidence and receipts. No arbitration clause or class-action waiver was found in the English SSA text.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-12-21)](https://web.archive.org/web/20261221031843/https://store.steampowered.com/subscriber_agreement/)

## Notes

- The SSA states that "Content and Services are licensed, not sold. Your license confers no title or ownership in the Content and Services." This is standard for digital storefronts but means games and services can be affected when the licence ends.
- No arbitration clause or class-action waiver was found in the English SSA; instead, non-EU/UK users face the King County venue and Washington law clause in RF-004.
- Valve's Privacy Policy (Revision Date February 14, 2025) was checked for version context; no AI model-training disclosures were identified in the sections searched. The policy was not audited line by line.
- Individual games sold on Steam may be subject to separate EULAs and publisher terms, which can add restrictions and arbitration clauses.

## Audit history

| Date | Auditor | Change |
|---|---|---|
| 2026-12-23 | AI (automated audit) | Initial AI audit; pending human review |
