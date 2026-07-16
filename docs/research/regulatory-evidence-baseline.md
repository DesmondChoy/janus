# Janus regulatory evidence baseline

**Evidence freeze:** 16 July 2026 (Asia/Singapore)

**Jurisdictions:** Singapore and Malaysia

**Purpose:** establish a defensible source baseline for the LionScore demonstration and the Janus corpus.

**Limit:** this is product research, not legal advice. Applicability and conclusions must be validated by the accountable compliance or legal owner.

## Decision summary

The proposed source set is usable only after its legal character and several headline claims are corrected.

- Malaysia's December 2025 “RMiT AI provisions” are not verified. The revised RMiT policy document was issued on **28 November 2025**, and the public release does not substantiate the claimed AI-fairness, retraining, or lending-specific clauses.
- MAS's proposed AI risk-management guidelines remain a **consultation draft** at this freeze. Its proposed 12-month transition has not started because no final guidelines or MAS response were located.
- Malaysia's 2024 PDPA amendments are binding on their phased commencement dates, but several implementation details come from Commissioner guidance rather than the statute.
- A transfer of Malaysian personal data to a Singapore backend is not automatically prohibited. Section 129 supplies several possible transfer routes; local Malaysian inference is one risk-reduction design, not a legal mandate.
- Malaysia's 72-hour breach deadline is in final Commissioner guidance. Section 12B itself says “as soon as practicable”. Singapore instead uses **three calendar days after determining that a breach is notifiable**.
- A Malaysian fairness assessment should be deployment-specific, but no verified source supports saying that RMiT automatically invalidates a Singapore Veritas result or mandates retraining. Validation may lead to recalibration or retraining; it should not presuppose the outcome.
- Malaysia's April 2026 Automated Decision-Making and Profiling (ADMP) Guideline is a more direct source for automated credit scoring than the brainstorm's RMiT claim and should be added to the corpus.

Janus should therefore describe its deliverables as **evidence-backed draft compliance, risk, and legal views**, not verified legal conclusions. External legal validation can be optional, but each report needs a named accountable reviewer, a visible “not legally validated” state, and source-level uncertainty.

## Status vocabulary

Use these labels in the corpus and UI. “Regulation” is too broad to communicate authority safely.

| Label | Meaning | Examples |
|---|---|---|
| Binding law | Legislation or subsidiary legislation in force | Singapore PDPA; Malaysia Act 709 as amended by Act A1727 |
| Binding regulatory standard | Mandatory standard in an applicable regulator policy document; entity scope and exact “S” paragraph must be established | Applicable BNM policy standards after clause-level verification |
| Regulator guidance | Supervisory expectation, implementation guidance, or published good practice; not legislation | MAS TRM Guidelines; Malaysian Commissioner guidelines |
| Voluntary principle/tool | Non-mandatory framework or implementation aid | MOSTI AIGE; Veritas Toolkit |
| Consultation/discussion | Proposed or exploratory material; not a current obligation | MAS P017-2025; BNM AI Discussion Paper |
| Project inference | Janus's analysis, severity, remediation, or crosswalk | “blocker”, “retrain”, “frontend-only”, 7-gap count |

## Primary-source register

### Singapore

| Instrument | Verified status and date | Relevant anchors | Janus use |
|---|---|---|---|
| [Personal Data Protection Act 2012](https://sso.agc.gov.sg/Act/PDPA2012) | Binding law. Singapore Statutes Online showed the current version as at 15 July 2026 and a latest amendment/version date of 5 December 2025 at the freeze. | [s 11(3)](https://sso.agc.gov.sg/Act/PDPA2012?ProvIds=pr11-) DPO; [s 26](https://sso.agc.gov.sg/Act/PDPA2012?ProvIds=pr26-) overseas transfer; [Part 6A](https://sso.agc.gov.sg/Act/PDPA2012?ProvIds=P16-) breach notification. | Cite the current consolidation and a section anchor, not “PDPA 2012” alone. |
| [Personal Data Protection (Notification of Data Breaches) Regulations 2021](https://sso.agc.gov.sg/SL/PDPA2012-S64-2021) and [PDPC breach guidance](https://www.pdpc.gov.sg/report-data-breach/before-you-report-a-data-breach-3/info) | Binding subsidiary legislation plus regulator guidance. | Notification to PDPC no later than three calendar days after the organisation determines the breach is notifiable; notification to affected people is as soon as practicable where required. | Do not merge this clock into a generic “dual-regulator 72 hours”. |
| [FEAT Principles](https://www.mas.gov.sg/-/media/MAS/News-and-Publications/Monographs-and-Information-Papers/FEAT-Principles-Updated-7-Feb-19.pdf) | Industry principles first released in November 2018 and updated 7 February 2019; non-binding. | Fairness, ethics, accountability, and transparency for AI/data analytics in financial services. | Use as a principles/control source, not a regulation “in force”. |
| [Veritas Toolkit 2.0.2](https://pypi.org/project/veritastool/2.0.2/) and [source repository](https://github.com/mas-veritas2/veritastool) | Open-source assessment toolkit; release 2.0.2 dated 26 April 2023. The repository carries the [Apache License 2.0](https://github.com/mas-veritas2/veritastool/blob/master/license.txt). | Includes credit-scoring fairness and transparency examples. | Evidence-producing tool, not law and not proof that a result transfers unchanged to another deployment population. |
| [MAS Technology Risk Management Guidelines](https://www.mas.gov.sg/-/media/MAS/Regulations-and-Financial-Stability/Regulatory-and-Supervisory-Framework/Risk-Management/TRM-Guidelines-18-January-2021.pdf) | Regulator guidance dated 18 January 2021; distinct from binding MAS notices. | Technology, cyber, resilience, and third-party risk-management practices. | Do not use as the primary source for AI fairness. |
| [Artificial Intelligence Model Risk Management — Observations from a Thematic Review](https://www.mas.gov.sg/publications/monographs-or-information-paper/2024/artificial-intelligence-model-risk-management) | MAS information paper published 5 December 2024; observations and good practices, not legislation. | AI model governance, validation, monitoring, and controls observed at selected banks. | Better Singapore source than TRM for model-risk practices. Add to corpus. |
| [Consultation Paper P017-2025: Proposed Guidelines on AI Risk Management](https://www.mas.gov.sg/-/media/mas-media-library/publications/consultations/bd/2025/final_consultation_paper_on_guidelines_on_ai_risk_management_forrelease.pdf) | Consultation issued 13 November 2025 and closed 31 January 2026. No official final guidelines or response was located by the freeze. | Proposed guidelines and a proposed 12-month transition after final issuance. | Mark **anticipated / non-binding**. Do not start the transition clock. Prefer the document's exact title over an invented or inconsistent “AIRG” label. |

### Malaysia

| Instrument | Verified status and date | Relevant anchors | Janus use |
|---|---|---|---|
| [Personal Data Protection Act 2010 (Act 709)](https://www.pdp.gov.my/ppdpv1/wp-content/uploads/2024/07/UNDANG-UNDANG-MALAYSIA_AKTA_PERLINDUNGAN_DATA_PERIBADI_2010_709_MALAY_AND-ENG_V2022.pdf), read with [Act A1727](https://www.pdp.gov.my/ppdpv1/wp-content/uploads/2024/11/Act-A1727.pdf) and the [commencement order](https://www.pdp.gov.my/ppdpv1/wp-content/uploads/2024/12/PENETAPAN-TARIKH-PERMULAAN-KUAT-KUASA-2.pdf) | Binding law. Act A1727 received royal assent 9 October 2024 and was gazetted 17 October 2024. Sections 7, 11, 13, and 14 commenced 1 January 2025; ss 2–5, 8, 10, and 12 on 1 April; and ss 6 and 9 on 1 June. | Act 709 s 7(3) bilingual notice; amended ss 12A–12B DPO and breach; s 43A portability; s 129 cross-border transfer; amended processor security obligations. | Store the principal Act, amending Act, and commencement order as a linked legislative package; the older consolidation alone is incomplete. |
| [Cross-Border Personal Data Transfer Guideline](https://www.pdp.gov.my/ppdpv1/wp-content/uploads/2025/08/GP_CBPDT_EN.pdf) | Commissioner Guideline No. 3/2025, version 1.0, issued 29 April 2025 under s 48(g); guidance, not an Act amendment. | Multiple s 129 transfer bases; transfer impact assessment can support s 129(2); consent, contracts/BCRs, due diligence, security, processor and record-keeping controls. | Require Janus to identify the selected transfer basis and evidence. Do not equate s 129 with mandatory local hosting. |
| [Data Breach Notification Guideline](https://www.pdp.gov.my/ppdpv1/wp-content/uploads/2025/08/GP_DBN_ENG.pdf) | Final Commissioner guidance, version 1.0, issued 25 February 2025. | Para 6.1: notify as soon as practicable and no later than 72 hours from occurrence; Act s 12B itself says as soon as practicable. | Preserve the authority level and start event with every deadline. |
| [DPO Guideline](https://www.pdp.gov.my/ppdpv1/wp-content/uploads/2025/08/GP_DPO_ENG.pdf) and [registration manual](https://www.pdp.gov.my/ppdpv1/wp-content/uploads/2025/07/Manual_Pengguna_Pendaftaran_DPO_EN.pdf) | Final Commissioner guidance effective with ss 12A–12B on 1 June 2025. | Appointment threshold: more than 20,000 data subjects; more than 10,000 subjects' sensitive/financial data; or regular and systematic monitoring. Notify appointment within 21 days. | DPO appointment is conditional on facts absent from the LionScore descriptor. Record the relevant counts and monitoring activity before concluding. |
| [Automated Decision-Making and Profiling Guideline](https://www.pdp.gov.my/ppdpv1/wp-content/uploads/2026/04/Automated-Decision-Making-And-Profiling-Guideline-ADMP.pdf) | Final Commissioner guidance published 30 April 2026 under s 48(g). It expressly notes that the Act has no ADMP-specific provision and applies existing PDPA principles. | Automated credit scoring examples (paras 4.2 and 7.4); DPIA trigger (6.1); significant effects/credit eligibility (7.1–7.4); notice and explanation (9); AI practices (10.2); AI not the sole decision factor (10.2.6). | Add to the normative-guidance corpus. This is the most direct current Malaysian source for LionScore's automated credit-scoring scenario. |
| [Data Protection Impact Assessment Guideline](https://www.pdp.gov.my/ppdpv1/en/akta/data-protection-impact-assessment-guideline-dpia/) | Final Commissioner guideline listed on the official site by the freeze. | Risk assessment for processing that may significantly affect individuals; linked by the ADMP Guideline. | Add alongside ADMP and preserve its guidance status. |
| [Revised Policy Document on Risk Management in Technology](https://www.bnm.gov.my/-/pd-rmit-nov25) | BNM policy document issued 28 November 2025, generally effective on issue except stated exceptions. Public release dated 29 November 2025. | Public release verifies technology/cyber risk, service availability and resilience, fraud monitoring, and secure adoption of advanced technologies. | Establish regulated-entity and outsourcing scope and inspect exact standard (“S”) paragraphs before asserting a binding obligation. The claimed AI-fairness/retraining provisions remain unverified. |
| [Fair Treatment of Financial Consumers](https://www.bnm.gov.my/-/pd-ftfc) | BNM policy document issued and effective 27 March 2024, revising the November 2019 document. It contains requirements and guidance for applicable financial service providers. | Fair-treatment outcomes, including vulnerable-consumer provisions. | Supports consumer-treatment analysis where the entity/product is in scope; it does not by itself prove an AI retraining requirement. |
| [Discussion Paper on Artificial Intelligence in the Malaysian Financial Sector](https://www.bnm.gov.my/-/dp-aifs25) | Discussion paper issued 5 August 2025; feedback closed 17 October 2025. Exploratory and non-binding. | Proposed regulatory approach and questions for industry feedback. | Use as regulatory-direction evidence only. No official final BNM AI policy was located by the freeze. |
| [National Guidelines on AI Governance and Ethics (AIGE)](https://www.mosti.gov.my/wp-content/uploads/2024/09/NATIONAL-GUIDELINES-OF-AIGE-20241118.pdf) | Voluntary national guidance launched 20 September 2024; the [official governance page](https://ai.gov.my/governance/) describes it as voluntary. | Seven responsible-AI principles. | Label voluntary; do not say “in force”. |

## LionScore claim audit

| Existing claim | Finding | Replacement |
|---|---|---|
| “Cross-border transfer is a blocker; s 129 means deploy Malaysian-region inference.” | **Qualify.** Section 129 allows several transfer routes. Applicability depends on the parties' roles, data, transfer, safeguards, and selected basis. | “Cross-border transfer decision: evidence a lawful s 129 route and safeguards, or avoid the transfer through Malaysian-region processing. Block only if no acceptable route is established.” |
| “The Singapore fairness assessment is invalid for Malaysia; RMiT requires deployment-context validation and retraining.” | **Reject as stated.** No verified RMiT clause supports this. A Singapore result is not automatically invalid, but it is insufficient evidence of Malaysian deployment fitness where population, language, product, or decision context changes. | “Run Malaysian deployment validation under an expert-approved fairness protocol. Recalibrate or retrain only if the results require it. Ground the review in ADMP/DPIA, applicable FTFC standards, and AIGE as voluntary guidance.” |
| “Dual-regulator 72-hour breach flow.” | **Misleading.** Malaysia: 72 hours from occurrence under guidance, while s 12B says as soon as practicable. Singapore: three calendar days after determining that the breach is notifiable. Each also has its own scope and affected-person trigger. | Model two clocks with authority, trigger, start event, timezone, calculation rule, and applicability. |
| “Malaysian DPO required, including processors.” | **Conditional.** Section 12A covers controllers and processors, but final guidance uses data-volume/systematic-monitoring thresholds. | Ask for data-subject counts, sensitive/financial-data counts, and monitoring facts; then determine the appointment and 21-day notification duties. |
| “Data-portability API required from 1 June 2025.” | **Partly verified.** Section 43A commenced 1 June 2025 and provides for direct electronic controller-to-controller transmission where technically feasible and format-compatible. The Act does not mandate an API, and no final prescribed response period or final portability guideline was located. | “Implement a technology-neutral electronic export/transfer capability; track the missing prescribed procedure/deadline. API is a product choice.” |
| “Privacy notice must be in Bahasa Malaysia and English; frontend-only change.” | **Legal requirement verified; implementation claim unverified.** Act 709 s 7(3) requires the notice in the national and English languages. | Keep the legal finding. Reclassify “frontend-only” as an architecture inference pending a complete inventory of notices, channels, templates, logs, and downstream copies. |
| “Map MAS AIRG to current RMiT AI provisions.” | **Reject as a legal control mapping.** The MAS document is a consultation, the BNM AI document is a discussion paper, and the claimed RMiT AI clauses are unverified. | Present an experimental crosswalk between proposed principles and verified current controls; route it to compliance/legal review and never label it current-law coverage. |
| “RMiT December 2025 AI provisions.” | **Incorrect date and unsupported description.** | “Revised RMiT, issued 28 November 2025; exact applicable clauses require document-level verification.” |
| “FEAT, TRM and AIGE are regulations in force.” | **Incorrect legal character.** | FEAT = industry principles; TRM = MAS guidance; AIGE = voluntary national guidance. |
| “Both regulators moved on AI within the last year: MAS AIRG and BNM RMiT.” | **Wrong Malaysian comparator.** | Compare the MAS November 2025 consultation with BNM's August 2025 AI Discussion Paper, while making both non-binding statuses explicit. |
| “10 regulations, 2 consultations, 23 obligations, 7 gaps, 4 data flows, 11 requeries, 1 human review.” | **Project metrics, not external facts.** The current source package actually includes legislation, guidance, tools, a consultation, and a discussion paper. | Label as demo-run outputs and retain only when backed by a reproducible manifest, extraction trace, descriptor version, and run artifact. Call the “2” one consultation plus one discussion paper. |
| “All regulations and citations are real.” | **Overstated.** The named documents are mostly real, but several statuses, dates, and claimed effects were wrong or unverified. | “All named source documents are real; Janus displays each source's authority, version, applicability, and evidentiary limits.” |

## Recommended corpus structure

Do not force the source set into a marketable “10 regulations” count. Package it by function and preserve every underlying document:

1. **Binding law:** current Singapore PDPA and breach regulations; Malaysia Act 709, Act A1727, and commencement order.
2. **Regulator implementation guidance:** PDPC breach guide; Malaysian CBPDT, DBN, DPO, DPIA, and ADMP guidelines.
3. **Financial-sector supervisory material:** MAS TRM and AI Model Risk Management papers; verified applicable clauses from BNM RMiT and FTFC.
4. **Principles and tools:** FEAT, Veritas, and voluntary AIGE.
5. **Anticipated policy:** MAS P017-2025 consultation and BNM August 2025 AI Discussion Paper.
6. **Janus analysis:** obligation extraction, applicability decisions, gap/severity assessment, mappings, and remediation. Keep this tier visibly separate from source text.

Every extracted proposition should retain: publisher, exact title, canonical URL, document/status type, issue and effective dates, access timestamp, jurisdiction, entity scope, clause/page anchor, verb/actor/object, exceptions, confidence, source hash, and reviewer state.

## Applicability facts Janus still needs

The LionScore descriptor cannot support final conclusions until it records:

- each legal entity and whether it is a data controller, processor, financial service provider, regulated vendor, or outsourced service provider in each flow;
- the actual Malaysian-to-Singapore data fields, purpose, storage/inference locations, onward transfers, recipients, retention, contracts, and proposed s 129 route;
- total Malaysian data-subject count, sensitive/financial-data count, and whether monitoring is regular and systematic;
- whether a breach has occurred, when it occurred, when each entity knew enough to determine notifiability, affected counts, harm, and notification ownership;
- whether decisions are fully automated, what human intervention is meaningful, the model's role in eligibility/price/adverse action, and how explanations and challenges work;
- Malaysian deployment population, protected or risk-relevant groups, language, label quality, drift, feature provenance, and expert-approved fairness criteria;
- the exact BNM-regulated entity/product and the authoritative RMiT/FTFC clauses said to apply;
- all privacy notices, collection and decision channels, and downstream templates before calling the bilingual notice a frontend-only change.

## Provenance and rights

The educational RAG corpus still needs a rights review. Public availability is not a redistribution or embedding licence.

- Singapore Statutes Online permits reproduction subject to its [terms](https://sso.agc.gov.sg/Terms-of-Use), including attribution, currency, accuracy, and no-endorsement conditions; it also states that its text is not authoritative.
- The Malaysian Act A1727 PDF, ADMP material, and AIGE PDF contain restrictive “all rights reserved” language. The cross-border guideline PDF is marked “Private & Confidential”. Treat these as link-and-metadata sources unless permission or a documented legal basis for the intended use is confirmed.
- BNM and MOSTI pages/materials carry copyright reservations. MAS main-site terms for bulk ingestion were not verified at the freeze. Do not assume that full-text storage, redistribution, or model training is authorised.
- The Veritas Toolkit is the clear reusable exception in this set: its repository is Apache-2.0 licensed.

Until rights are cleared, store canonical links, bibliographic metadata, access date, SHA-256, short clause-level extracts within an approved quotation policy, and Janus's own structured propositions. Do not commit upstream PDFs to the repository.

## Ticket-ready follow-ups

These are concrete product questions, not legal fog:

1. **Add authority-aware source schema.** Can every source and extracted obligation carry binding status, dates, scope, clause anchor, exception, confidence, and reviewer state?
2. **Complete the LionScore descriptor.** Which exact roles, entity scopes, transfer facts, DPO thresholds, breach events, automation facts, and Malaysian validation population apply?
3. **Model jurisdiction-specific breach clocks.** Can Janus represent different triggers and start events rather than one “72h” field?
4. **Add evidence gates.** Which findings must remain `unverified`, `anticipated`, or `not legally validated` until an accountable reviewer signs off?
5. **Build a reproducible claim ledger.** Can the 23 obligations, 7 gaps, severity counts, data flows, requeries, and human reviews link to a frozen source manifest, descriptor, and run artifact?
6. **Define transfer decision evidence.** Which s 129 route is proposed, what transfer impact assessment/contract/security records support it, and what makes local inference preferable?
7. **Define Malaysian fairness validation.** Who approves the ground truth, groups, metrics, thresholds, human-oversight design, and retrain/recalibrate decision?
8. **Clear corpus rights.** Which sources may be stored, embedded, quoted, or redistributed, under what terms?

## Residual legal/source fog

These require primary-document access or qualified legal confirmation rather than a product assumption:

- the exact mandatory RMiT and FTFC paragraphs applicable to LionScore, including any AI-specific content in the revised RMiT PDF;
- whether MAS issued final AI risk-management guidelines or a consultation response after the freeze;
- the prescribed procedure and response period for Malaysia's s 43A portability right, for which no final instrument was located;
- an inconsistency on the Malaysian regulator website: final DPO/DBN materials appear to reference Circulars 1/2025 and 2/2025 respectively, while some official index pages label them the other way around. Cite the titled/versioned guidelines and statutory sections until resolved;
- permission and copyright terms for full-text educational RAG ingestion of MAS, BNM, Malaysian Commissioner, and MOSTI materials;
- legal applicability to the actual developer/vendor arrangement and the correctness of the generated stakeholder reports.

External legal review may remain optional as a service feature, but it cannot be implied to have happened. The product should disclose that the developer does not validate legal correctness, identify the accountable report owner, and preserve an auditable path from every conclusion to its source and assumptions.
