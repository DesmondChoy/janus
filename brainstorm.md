# Janus — Project Spec

**Purpose of this document:** handoff context for an LLM to continue brainstorming and refining this project, with the goal of shipping it as the group project for the NUS-ISS **Graduate Certificate in Architecting AI Systems (AAS) Practice Module** (SWE5008, FT 2026 intake). Decisions below are settled unless marked open.

---

## 1. Module constraints (fixed, from briefing v4.2)

- Group project, **4–5 members, ~15 person-days each** (60–75 pd total), 100% of grade, no exam.
- Timeline 2026: proposal **5–10 Mar** → build + fortnightly progress reports **14 Mar–23 Apr** → presentation **24 Apr–early May** → group + individual reports +1 week. Peer assessment mandatory.
- Must demonstrate skills from all four course modules: Explainable & Responsible AI, AI & Cybersecurity, Architecting Agentic AI Solutions, Integrating & Deploying AI (MLSecOps/LLMSecOps).
- Required deliverables: architecture doc, per-agent design docs (one agent per member; individual report covers design + implementation + testing of that agent), RAI report (IMDA Model AI Governance Framework named in template), AI security risk register, MLSecOps/LLMSecOps pipeline design, source code, testing artifacts, simple UI prototype.
- Not expected to be production-ready; simulated data fine. Emphasis: demonstrable agentic behaviour, responsible AI, AI security, sound architecture.

## 2. The product

**Janus** — a multi-agent AI system that analyses an AI product's *architecture* against a target market's financial regulations and outputs a cited, per-component change plan. Named for the Roman god of gates and transitions (two faces: your architecture / the regulations ahead; also today's rules / tomorrow's).

### Three pain points, tiered (decision)
| # | Pain point | Commitment |
|---|---|---|
| P1 | Existing regulations get updated after launch | **Thin slice** — "Sentinel" agent, demoed via replay |
| P2 | Entering a new market requires a compliance rebuild | **Core — to be built in full** (the module's main deliverable) |
| P3 | Future rules are visible early (consultations; foreign knock-on effects) | **Built-in** via "anticipated" obligation labels; global trend prediction explicitly **future work** (unevaluable, and commercial horizon-scanning tools already do it) |

### Market gap (validated Jul 2026)
Adjacent categories exist but none connect regulation to system architecture: AI-governance platforms (Credo AI, Holistic AI, OneTrust, FairNow — questionnaire/registry level), RegTech horizon scanning (Regology, Corlytics, Kodex AI — feed level, for compliance teams), testing toolkits (IMDA AI Verify, MAS Veritas — per-model). Cross-framework obligation mapping described in 2026 literature as "largely unsolved." Janus's novelty: reads architecture, diffs across borders, recommends per-component changes with clause-level citations.

## 3. Demo scenario (decision)

**LionScore v2.1** — fictional SG digital bank's ML credit-scoring system expanding SG → MY. Fictional system, **real regulations** (chosen over mock excerpts for credibility). Components: web-frontend, scoring-api (SG-hosted), xgboost-model (SG bureau data, Veritas-assessed), feature-store, consent-service, monitoring, incident-runbook.

### Regulatory corpus (~10 real documents, frozen + version-stamped)
- **SG:** MAS FEAT Principles (2018); Veritas methodology + open-source toolkit (credit-scoring focus); MAS AI Risk Management Guidelines "AIRG" (**consultation** 13 Nov 2025–31 Jan 2026, ~12-mo transition proposed — verify status before presenting); PDPA 2012; MAS TRM Guidelines.
- **MY:** BNM RMiT incl. Dec 2025 AI provisions (model validation/monitoring, consumer protection in AI lending, third-party AI risk, AI incident response); BNM Discussion Paper on AI (Aug 2025); PDPA 2010 + Amendment Act A1727 (phased 1 Jan / 1 Apr / 1 Jun 2025 — DPO mandatory incl. processors s.12A, 72-h breach notification s.12B, risk-based cross-border transfers replacing whitelist s.129, data portability, biometric = sensitive); MOSTI AIGE national AI ethics guidelines (Sept 2024); BNM Fair Treatment of Financial Consumers.

### Headline gap findings (scripted demo content, all real requirements)
2 blockers: cross-border PII flow (MY s.129 → deploy MY-region inference rather than transfer assessment); fairness assessment invalid for MY population (retrain/revalidate per RMiT). 3 major: dual-regulator 72-h breach flow; MY DPO; data-portability export API. 2 minor: bilingual BM+EN notices (s.7(3)) — the **only front-end change**, anchoring the "front door green, engine room forks" verdict; AIRG↔RMiT governance mapping — deliberately escalated to human review to demo the low-confidence path.

## 4. Architecture (decisions)

- **LangGraph supervisor pattern.** Rule: deterministic work = *service*; judgment/planning/escalation = *agent*. Answers the "is this really agentic?" critique.
- **5 agents** (one per member): 1 Obligation Extractor (reg text → structured obligations, cite-or-refuse + verbatim-quote verification), 2 Gap Analyst (plans per-component investigations, re-queries corpus, severity rubric: blocker/major/minor), 3 Recommender (pattern library; tiers: config → process → architecture), 4 Reporter & Escalation (confidence thresholding → human-review queue), 5 **Sentinel** (P1 slice: scheduled watch on MAS/BNM feeds, relevance triage, wakes pipeline unprompted — strongest autonomy claim; owned by member E, **detachable** if team is 4).
- **2 shared services:** corpus ingestion + RAG (prompt-injection defence lives here — headline security demo), descriptor parser. Plus audit log + LLM gateway with guardrails.
- **Input = structured YAML architecture descriptor** (components, hosting regions, data flows, PII, model lineage, posture), NOT source-code analysis. Schema mandates fields; refuses underspecified input.
- **Three design principles:** cite-or-refuse (no recommendation without clause citation); architecture-aware not code-aware; advisory never autonomous (human approves every gap).

## 5. Evaluation (decision — this is the differentiator)

- **Golden test set** ~15 hand-verified gaps built week 1 → precision/recall + citation-accuracy metrics in CI.
- **P1 backtesting:** replay real historical changes (e.g., BNM RMiT Dec 2025 drop against pre-Dec corpus) — impacts are known, so runs score like unit tests. Ground truth for free. Replay chosen over live cron (flaky, adds nothing on stage).
- Output positioned as decision support, never legal advice.

## 6. Plan

WBS ≈ **60 pd core + 8 pd Sentinel slice** (fits 5×15 with buffer): Gap Analyst 10, Extractor 9, Sentinel+replay 8, Recommender+Reporter 8, corpus+RAG 7, MLSecOps+security suite 7, UI 6, descriptor schema 5, golden-set eval 4, reports 4+. Sprints: S1 corpus/extractor/parser → S2 gap engine/recommender → S3 UI/security/Sentinel replay/eval.

**Pre-answered risks:** no ground truth → golden set + backtesting; hallucinated citations → cite-or-refuse + verbatim verification in CI; regulatory drift mid-project → frozen corpus, "anticipated" labels, drift becomes a feature; scope creep → guardrails contractual, extras to future-work slide.

## 7. Existing artifact

`janus_pitch.html` — interactive 6-tab pitch app (Problem & Gap / Idea / two live demos / Agents / Module Fit / Plan). Demo A: SG→MY pipeline animation + architecture diff overlay (colour-coded added/modified/removed, animated). Demo B: Sentinel replay — steady-state deployed map, 3-step pipeline, impacted components pulse red + change tickets. Use as the team pitch and as UI wireframe.

## 8. Decision log (chronological)

1. Domain: cross-jurisdiction AI regulatory compliance; validated as market whitespace.
2. Scope: **SG financial services → MY financial services only.** No EU, no other sectors.
3. Use case: **credit-scoring AI** (best regulatory hooks: FEAT fairness, PDPA, BNM lending rules).
4. **Real regulatory documents**, curated ~10, not mocks.
5. Deliverable style: interactive HTML app with tabs/buttons, not linear slides.
6. Trimmed investor-style framing; audience = teammates + lecturers.
7. Services-vs-agents split to defend agentic-ness; agents map 1:1 to members.
8. Name: **Janus** (rejected: RegBridge as "AI slop"; wanted Greek/Latin; runners-up Pontifex, Praetor, Limen).
9. Three-pain-point narrative adopted **with tiering** (P2 core, P1 thin slice, P3 demoted from "global knock-on prediction" to anticipated-obligation tracking).
10. Sentinel demoed by **replaying history**, not live scanning.
11. Two independent demos (A: market entry; B: rule change), switchable.

## 9. Open areas — flesh these out next

- **YAML descriptor schema**: exact fields, validation rules, how "compliance posture" is expressed. Draft the actual schema.
- **Golden test set**: who verifies the ~15 gaps (lecturer? lawyer contact? cross-checked by team)? Selection criteria, storage format, scoring script.
- **Severity rubric**: objective criteria distinguishing blocker/major/minor.
- **Obligation data model**: {actor, trigger, requirement, citation, status} — refine; how to handle obligations spanning multiple clauses or conflicting between instruments.
- **Recommender pattern library**: enumerate initial patterns (data residency, consent flow, notification pipeline, portability API…) and their metadata.
- **Tech stack specifics**: LLM choice(s) + fallback, vector store, LangGraph vs alternatives justification (module asks for framework justification), containerisation/deploy target, UI framework.
- **Inter-agent protocol**: message schemas, shared-state design, checkpointing, how Recommender↔Gap Analyst "negotiation" actually works.
- **Prompt-injection test suite**: concrete attack corpus for ingested PDFs/announcements; success criteria.
- **Corpus acquisition**: sourcing/licensing of official PDFs; chunking strategy for legal text (clause-aware chunking).
- **MY fairness specifics**: which protected attributes for the MY fairness re-assessment story (sensitive — handle carefully in report).
- **Team assignments**: map real members A–E to agents; confirm team size (Sentinel is the cut line if 4).
- **Proposal document**: convert pitch into the required template (title, sponsor, members, overview, scope of work, WBS effort estimates).
- **Demo script for presentation**: timing, who drives, failure fallbacks (pre-recorded run?).
- **Verify before presenting**: MAS AIRG finalisation status; exact RMiT Dec 2025 clause numbers (currently cited at document level).
- **UI beyond wireframe**: upload flow, review-queue UX, report export format.

---
*Status as of 15 Jul 2026. LionScore is fictional; all cited regulations are real. Educational project — not legal advice.*