# Janus

Janus describes regulatory obligations against an AI system’s declared architecture and turns supported mismatches into draft change plans for external review.

## Language

**Obligation**:
A cited requirement from a regulatory instrument that applies to the subject system.
_Avoid_: Rule, control

**Architecture Descriptor**:
The declared components, data flows, deployment context, and compliance posture of the subject system.
_Avoid_: Codebase, system manifest

**Gap**:
A cited mismatch between an Obligation and the Architecture Descriptor.
_Avoid_: Finding, issue, violation

**Recommendation**:
A proposed remediation for a Gap that remains advisory; any approval occurs outside Janus.
_Avoid_: Fix, mandate

**Regulatory Gap Report**:
A cited set of Gaps, confidence signals, and unresolved questions prepared for compliance and legal review. It is decision support, not legal advice.
_Avoid_: Legal report, compliance verdict

**Draft Architecture Change Plan**:
A set of Recommendations Janus prepares for external engineering and compliance review.
_Avoid_: Approved plan, remediation mandate

**Handoff Package**:
The single export containing the Regulatory Gap Report and Draft Architecture Change Plan at Janus's boundary with the subject organisation.
_Avoid_: Approval package, final plan

**Compliance Reviewer**:
A subject-organisation recipient of the Regulatory Gap Report.
_Avoid_: Janus developer, compliance agent

**Architecture Owner**:
A subject-organisation recipient of the Draft Architecture Change Plan.
_Avoid_: Janus developer, Recommender
