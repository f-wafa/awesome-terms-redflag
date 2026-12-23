# NVIDIA

> **Status:** 🤖 AI-audited — pending human review · **Last updated:** 2026-12-23
> [← Back to the service list](../../README.md)

## Scope

- GeForce NOW cloud gaming (consumer).
- NVIDIA Software License Agreement (enterprise software) and CUDA EULA for context.
- NVIDIA Privacy Policy, including the autonomous vehicle (AV) and AI research sections.
- Account-level NVIDIA Terms of Service and product-specific terms were not audited line by line in this pass.
- Region / version: global English documents.

## Official documents

| Document | Official link | Version / effective date | Last checked | Status |
|---|---|---|---|---|
| NVIDIA Software License Agreement | [nvidia.com/en-us/agreements/enterprise-software/nvidia-software-license-agreement](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-software-license-agreement/) | Last Modified: December 14, 2026 | 2026-12-23 | 🤖 AI-audited |
| GeForce NOW Terms of Use | [nvidia.com/en-us/geforce-now/terms-of-use](https://www.nvidia.com/en-us/geforce-now/terms-of-use/) | No version date shown on page | 2026-12-23 | 🤖 AI-audited |
| NVIDIA Privacy Policy | [nvidia.com/en-us/about-nvidia/privacy-policy](https://www.nvidia.com/en-us/about-nvidia/privacy-policy/) | Effective September 22, 2025 | 2026-12-23 | 🤖 AI-audited |
| CUDA EULA | [docs.nvidia.com/cuda/eula](https://docs.nvidia.com/cuda/eula/index.html) | v13.5, last updated January 26, 2026 | 2026-12-23 | 📋 Context only |

> Note: The Software License Agreement covers NVIDIA enterprise software such as CUDA, NVIDIA AI Enterprise and related tools; it is not the consumer GeForce NOW agreement. The two documents are scored separately below.

## Findings

### RF-001 — GeForce NOW users waive court, jury and class actions unless they mail an opt-out within 30 days

- **Severity:** 🟠 Medium
- **Category:** Disputes & Legal
- **Document & section:** GeForce NOW Terms of Use — Sections 14.3 and 14.4
- **Original quote:**
  > "Class Action, Representative Action, & Jury Trial Waiver. All Disputes must be brought by a party in its individual capacity, and not as a plaintiff or class member in any purported class or representative proceeding. You and NVIDIA agree to waive the right to a jury trial, participate in class action lawsuits, class-wide arbitrations, any collective, consolidated, or other proceeding or request for relief where someone acts in a representative capacity. […] You may opt-out of the foregoing jury trial, class action, arbitration, and collective or consolidated proceeding waiver provision by notifying NVIDIA in writing within 30 days of commencement of use of GFN, within 30 days of the effective date of this Agreement, or within 30 days of any future change NVIDIA may make to this Section 14.4. Such written notification must be sent by mail to NVIDIA Corporation, Attn: Legal, 2788 San Tomas Expressway, Santa Clara, California, 95051 […]"
- **Translation (unofficial):** Original is in English. In plain terms: disputes with NVIDIA go to individual arbitration or small claims court; you give up jury trials and class or representative actions, and several kinds of relief. You can opt out only by mailing a signed notice within 30 days of starting to use GeForce NOW (or within 30 days of a future change to the opt-out clause).
- **Why this is a red flag:** The waivers apply automatically on first use. The opt-out exists, but it requires a physical letter sent to California within a short 30-day window, with specific information. Missing the deadline or omitting any required item makes the opt-out invalid. The agreement also provides that late or incomplete opt-outs are not valid.
- **Impact:** Users who do nothing lose the right to a judge, jury and class proceeding. The friction of a mailed notice makes the opt-out easy to miss, especially for non-U.S. users who may not realise the clause applies to them.
- **Who is affected:** GeForce NOW subscribers and free-tier users.
- **Mitigation / notes:** If you want to preserve court rights, send the written notice with your name, address, reference to GFN and a clear statement that you do not wish to resolve disputes through arbitration, within the deadline. Opting out does not change the rest of the agreement.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-09-07)](https://web.archive.org/web/20260907134859/https://www.nvidia.com/en-us/geforce-now/terms-of-use/)

### RF-002 — NVIDIA collects public images and sensor data to train its AV and AI models

- **Severity:** 🟠 Medium
- **Category:** AI & Model Training
- **Document & section:** NVIDIA Privacy Policy — "For Autonomous Vehicle (AV) and Artificial Intelligence (AI) Research and Development"
- **Original quote:**
  > "We collect public images and other data through sensors on NVIDIA or partner-identified vehicles and in clearly disclosed public spaces–as well as datasets collected by others–to improve the safety and reliability of our AV and AI models. […] We use this data to train our AV and AI models to perform safely and reliably, including to accurately classify or generate images, audio, video, or text, or to navigate public roads or other spaces. This data is used exclusively for the purposes of AV and AI projects and is not used or connected to personal data for our other products and services."
- **Translation (unofficial):** Original is in English. In plain terms: NVIDIA gathers images, audio-video, sensor and survey data from NVIDIA or partner vehicles, publicly accessible locations and third-party datasets, and uses them to train its autonomous-vehicle and AI models, including models that generate images, audio, video or text.
- **Why this is a red flag:** The data includes images, voices and other information about people in public places, and much of it comes from third-party datasets rather than from people who agreed to NVIDIA's terms. The section contains no opt-out for the training use; it relies on the data being public, licensed or anonymized and on not cross-referencing it with other personal data.
- **Impact:** People who appear in or are described by vehicle-camera footage, public images, licensed datasets or public web data can have their data used to train NVIDIA models without any direct relationship with NVIDIA. The policy says the data is not used to uniquely identify or profile individuals, but the training use itself continues.
- **Who is affected:** Pedestrians, drivers and bystanders in public spaces; people whose images, voices or text appear in third-party datasets; non-users of NVIDIA products.
- **Mitigation / notes:** NVIDIA says it will not attempt to re-identify anonymized information unless permitted by law, and that the data is not connected to personal data from other NVIDIA products. Contact NVIDIA's privacy team or use your regional privacy rights to ask about AV/AI data; the policy does not describe a specific AV-data opt-out.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-12-20)](https://web.archive.org/web/20261220192720/https://www.nvidia.com/en-us/about-nvidia/privacy-policy/)

### RF-003 — NVIDIA software may collect installed apps, drivers, settings and performance data

- **Severity:** 🟠 Medium
- **Category:** Data & Privacy
- **Document & section:** NVIDIA Software License Agreement — "DATA COLLECTION"
- **Original quote:**
  > "Customer acknowledges that Software may collect data for the following purposes: (a) properly configure and optimize products for use with Software; (b) deliver content or service through the Software; (c) check for compliance with the license or detect fraud or other malicious activity; and (d) improve NVIDIA products and services. Information collected may include: (i) configuration data; (ii) operating system; (iii) installed applications and drivers used with Software; and (iv) application settings, performance and usage data. With Customer's consent, diagnostic data, including crash reports, may be collected."
- **Translation (unofficial):** Original is in English. In plain terms: NVIDIA software may send NVIDIA configuration data, your operating system, the list of installed applications and drivers used with the software, application settings, and performance and usage data to optimise products, deliver content, check licence compliance and improve NVIDIA products. Crash-report diagnostics require consent.
- **Why this is a red flag:** The list of automatically collected data includes what software and drivers are installed on the machine, yet consent is expressly required only for crash diagnostics. Telemetry about installed applications goes beyond what is needed to run CUDA or other enterprise software and is used for product improvement without an opt-out in this clause. Business customers often treat an inventory of installed software as confidential.
- **Impact:** Developer workstations, research clusters and enterprise machines running NVIDIA software may disclose installed applications, drivers and usage telemetry to NVIDIA. For regulated or confidential environments this can conflict with internal security or data-protection policies.
- **Who is affected:** Businesses, researchers and developers who install NVIDIA enterprise software, CUDA toolkits, drivers or containers under the SLA.
- **Mitigation / notes:** Review product-specific documentation and installation flags described in the agreement before deploying NVIDIA software. Enterprise customers can negotiate separate terms; the SLA says additional Product Specific Terms may apply. CUDA's own EULA was not reviewed line by line here.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-12-04)](https://web.archive.org/web/20261204201349/https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-software-license-agreement/)

### RF-004 — The software licence bans third-party benchmarks and helping competing products

- **Severity:** 🟡 Low
- **Category:** Other
- **Document & section:** NVIDIA Software License Agreement — "LIMITATIONS"
- **Original quote:**
  > "Customer may not distribute or disclose to third parties the results of benchmarking, competitive analysis, regression or performance data relating to the Software without the prior written permission from NVIDIA, except as described at https://docs.nvidia.com/nvidia-containers-benchmarking.pdf . […] Customer may not use the Software or NVIDIA Confidential Information for the purpose of (i) developing competing products or technologies or assisting a third party in such activities, or (ii) identifying or supporting an assertion or potential assertion of any intellectual property rights against NVIDIA (including patent, copyright, or trade secret)."
- **Translation (unofficial):** Original is in English. In plain terms: without NVIDIA's written permission (or an exception in its benchmarking document), customers may not publish benchmark or competitive-analysis results about the software, use it to build competing products, or use it or NVIDIA confidential information to support patent or other IP claims against NVIDIA.
- **Why this is a red flag:** Publishers, reviewers and researchers normally rely on the freedom to publish benchmarks and performance comparisons. Making that subject to prior permission restricts independent evaluation and press reporting. The restriction on assisting IP assertions can also limit what a customer's lawyers or experts can do with information obtained under the licence.
- **Impact:** Benchmark results and competitive comparisons cannot be shared publicly without permission, and customers may hesitate to participate in patent disputes or help others do so. Independent evidence about performance and pricing is harder to obtain.
- **Who is affected:** Enterprise customers, cloud providers, hardware reviewers, academic researchers and journalists who obtain the software under this agreement.
- **Mitigation / notes:** NVIDIA publishes a container benchmarking exception; check that document before publishing results. Publicly available drivers under consumer licences may have different terms. This restriction appears in a business licence and would carry limited weight for ordinary consumers.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-12-04)](https://web.archive.org/web/20261204201349/https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-software-license-agreement/)

## Notes

- The CUDA EULA (v13.5, January 26, 2026) is a separate document; it was saved for context but not scored in this pass. Users of CUDA should review it together with the enterprise SLA.
- NVIDIA's Privacy Policy says it does not sell personal information and lists regional privacy rights; those sections were not audited in detail.
- The GeForce NOW Terms of Use asked users to check the terms regularly because updated terms become effective when published.

## Audit history

| Date | Auditor | Change |
|---|---|---|
| 2026-12-23 | AI (automated audit) | Initial AI audit; pending human review |
