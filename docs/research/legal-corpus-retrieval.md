# Safe legal-corpus ingestion and retrieval

Research for [Research safe legal-corpus ingestion and retrieval](https://github.com/DesmondChoy/janus/issues/7), conducted 16 July 2026. This note surfaces viable techniques and trade-offs for the later Janus design decisions; it does not select the final design. Sources are standards, government security guidance, first-party framework documentation, and source repositories.

## Executive findings

1. **The immutable source file and the model's retrieval chunk are different records.** The authoritative downloaded bytes, a deterministic structured extraction, the chunks, embeddings, and generated Obligations form a provenance chain. Only the first two are suitable for verifying quotations; vector-store text is a derived search aid.
2. **Clause-aware ingestion is a hierarchy problem before it is a token problem.** The useful unit is a legal provision with its instrument, part/section path, number, heading, status and cross-references—not an arbitrary character window. Akoma Ntoso supplies a mature legal-document vocabulary and identity/version concepts, even if Janus adopts only a small profile rather than full XML.
3. **A citation needs several anchors.** Clause number is readable but can be renumbered; page and coordinates reproduce the visible source but change across manifestations; character offsets are fast but brittle; exact quote plus prefix/suffix can re-anchor text. Keeping all of them gives better failure detection than any one.
4. **Retrieval must be evaluated independently of obligation extraction and gap generation.** A separate query-to-clause relevance set can measure clause recall and ranking. Otherwise a good generator can disguise retrieval misses and a bad generator can make a good retriever look bad.
5. **RAG does not neutralise prompt injection.** Official guidance treats retrieved files as an indirect prompt-injection channel. Source admission, immutable releases, content/data separation, least privilege, output validation, human approval and adversarial tests are the core controls. A vendor attack detector can be another layer, not the trust boundary.
6. **Verbatim verification proves textual fidelity, not legal correctness.** It can show that a quoted passage exists in the admitted source version and that its locator resolves. It cannot prove that Janus interpreted applicability, exceptions or cross-references correctly. The Regulatory Gap Report must preserve that limitation.

## 1. Clause-aware ingestion

### Standards-backed structure

[Akoma Ntoso 1.0](https://docs.oasis-open.org/legaldocml/akn-core/v1.0/os/part1-vocabulary/akn-core-v1.0-os-part1-vocabulary.html) is an OASIS legal-document standard. Its vocabulary describes legal hierarchy with elements such as `part`, `chapter`, `section`, `subsection`, `paragraph`, `subparagraph`, `clause`, `num`, `heading`, `ref`, and `term`. It also distinguishes a legal **work**, an expression/version of that work, a manifestation/format, and an individual file; its identification model includes country, document type, date/version, language and components. Lifecycle metadata represents amendments and efficacy. These concepts fit Janus's need to distinguish “the regulation” from “the version effective on a date” and from “the PDF downloaded from a publisher.” Full Akoma Ntoso conversion is not required to use that vocabulary as a design reference.

Akoma Ntoso also calls markup an editorial act and says doubt about an electronic rendering should be resolved against the authoritative form. That matters here: inferred clause boundaries and headings must carry parser confidence or review state and must never silently acquire the authority of the source PDF.

A clause-oriented internal record could preserve the following facts without claiming full Akoma Ntoso conformance:

```text
document identity: jurisdiction, authority, instrument title/type, language
legal state: publication date, effective/as-of dates, status, supersedes/superseded-by
manifestation: official source URL, retrieval time, media type, source SHA-256
provision: stable internal id, printed number, heading path, provision type, text
location: printed page, PDF page index, bounding boxes, character span
relations: parent/children, definitions used, explicit cross-references, adjacent provisions
derivation: parser/version/configuration, extraction artifact hash, review status
```

### Candidate ingestion flow

These stages are technically separable and can therefore fail closed independently:

1. **Acquire and quarantine.** Download only from an approved publisher location; retain the original response bytes, final URL, retrieval timestamp and digest. Do not index it yet.
2. **Inspect and parse.** Detect native text versus OCR, hidden/background layers, malformed layout, missing pages and reading-order anomalies. Keep page images when visual reproduction is needed.
3. **Build a document tree.** Infer instrument → part/chapter → section → subsection/paragraph. Preserve printed numbering and headings; flag ambiguous or duplicate nodes.
4. **Validate the extraction.** Check page counts, non-empty pages, sequential headings, duplicate provision IDs, dangling references and text coverage. Manually inspect low-confidence/OCR pages and a sample of every document type.
5. **Publish a corpus release.** Promote only reviewed source and extraction artifacts; generate chunks and indexes from that immutable release.
6. **Chunk without discarding structure.** Prefer the smallest self-contained provision that fits the model context. If a provision is too large, split below its legal node while keeping the same provision path and part indices. Carry parent headings and source identity as metadata, not as fabricated source text.
7. **Resolve context deliberately.** Retrieve definitions, parent scope, exceptions and explicit cross-references as separately cited neighbours. Concatenating them into one “clause” would hide which passage supports which claim.

### Parser/framework capabilities and trade-offs

| Candidate | First-party capability | Useful Janus test | Material caveat |
|---|---|---|---|
| [Docling](https://docling-project.github.io/docling/concepts/docling_document/) | `DoclingDocument` represents a document tree, body versus furniture, parent/child references and provenance. Its provenance object records page number, bounding box and character span. | Measure provision-boundary, reading-order and locator accuracy across the actual MAS/BNM/PDPA PDFs. | Generic section inference is not legal markup. A plausible hierarchy still needs validation against printed clause numbers. |
| [Unstructured](https://docs.unstructured.io/open-source/core-functionality/partitioning) | Partitions PDFs into typed elements; supports fast, high-resolution and OCR strategies. Its [element metadata](https://docs.unstructured.io/open-source/concepts/document-elements) includes deterministic IDs based on text, page position, page number and filename. | Compare its provision reconstruction and page metadata with Docling on native and scanned samples. | Its own [chunking documentation](https://docs.unstructured.io/open-source/core-functionality/chunking) warns that consolidation can lose element origin, page and coordinate information. `hi_res` also documents multi-column ordering difficulty. |
| Akoma Ntoso profile | Native legal hierarchy, references, lifecycle and multi-level document identity. | Test whether a small Janus JSON profile captures the needed semantics without XML authoring. | Full conformance and manual legal markup are likely disproportionate for roughly ten documents; this needs effort measurement, not assumption. |

PDF extraction is intrinsically uncertain. The [pypdf documentation](https://pypdf.readthedocs.io/en/3.16.1/user/extract-text.html) explains that PDF lacks a semantic layer for paragraphs, headers, tables and reading order, and that OCR introduces further errors. Consequently, no parser choice should be accepted from feature lists alone; the chosen corpus itself is the benchmark.

## 2. Citation and provenance preservation

### Multiple anchors, one admitted source version

The [W3C Web Annotation Data Model](https://www.w3.org/TR/annotation-model/) standardises useful selector patterns:

- `TextQuoteSelector` records the exact selected text plus optional prefix and suffix;
- `TextPositionSelector` records start/end character offsets;
- selectors can refine a broader fragment selection; and
- a `TimeState` or cached representation can identify the intended state of a changing web resource.

Janus can use the same pattern without implementing JSON-LD. A citation record can bind `source_asset_sha256` and `corpus_release_id` to:

- a human locator: instrument short title, printed provision path and printed page;
- a machine locator: PDF page index, bounding boxes and extraction character offsets;
- an exact anchor: quotation, prefix and suffix; and
- a derivation locator: extraction artifact hash and parser version.

Clause numbers remain the primary human-facing locator, but the other anchors let the system detect stale numbering, changed bytes, repeated phrases and parser drift.

The [W3C PROV-O Recommendation](https://www.w3.org/TR/prov-o/) provides a compact vocabulary for the chain: an extraction or chunk `wasDerivedFrom` a source entity; a quote `wasQuotedFrom` it; a new instrument version `wasRevisionOf` an earlier one; an activity `used` inputs and `wasAssociatedWith` an agent/software version. Janus need not store RDF to preserve these relations explicitly.

### Verbatim verification levels

A deterministic verifier can report a result more precise than a single pass/fail:

1. **Source identity:** selected source bytes match the digest in the corpus release.
2. **Exact extraction match:** the quote is one unambiguous substring of the versioned extraction; offsets and prefix/suffix resolve to that occurrence.
3. **Locator agreement:** the resolved span belongs to the cited provision and PDF page/bounding boxes.
4. **Normalised-only match:** the text matches only after a logged allowlist of transformations such as line-break joining, discretionary hyphen removal or Unicode normalisation.
5. **OCR/manual status:** the source is image-derived or extraction confidence is inadequate, so the quote requires comparison with the page image.

Only the source version named in the report should be checked. Searching a newer web copy and accepting a match would destroy reproducibility. Exact-match failure should not be “repaired” by an LLM; it should cause refusal, regeneration from the resolved span, or human review.

Important boundary: this verifier does **not** test whether omitted exceptions, definitions or commencement provisions change the meaning. Those require separate obligation/gap evaluation and, where desired, expert review.

## 3. Corpus versioning and release integrity

### Version the payload, metadata and transformation

[RFC 8493 BagIt](https://www.rfc-editor.org/rfc/rfc8493.html) defines a directory package for arbitrary payload files with checksum manifests and metadata tag files. A bag is valid when it is complete and each manifest checksum verifies. BagIt supports SHA-256 and SHA-512, but its security section is explicit that integrity checks are not protection from an active attacker. This makes it a useful release-layout reference, not an authentication mechanism.

A reproducible corpus release needs at least:

- immutable original files and their SHA-256 digests;
- a document manifest with publisher URL, retrieval time, jurisdiction, authority, legal status, publication/effective/as-of dates, language and supersession links;
- structured extraction plus its digest;
- parser package/model version and configuration;
- parse warnings and human-review state;
- chunking/embedding configuration and model identifier; and
- a release ID used by every run, citation, evaluation and audit entry.

Indexes should be reproducible derived artifacts, not the corpus source of truth. A changed source file, parser, chunker or embedding model creates a new derived release/index; overwriting in place makes historical Sentinel replay and regression results unverifiable.

For active tampering, viable additional controls include restricted write access and reviewed promotion to a protected release branch. GitHub's [protected-branch documentation](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) supports review, required status checks, restricted pushes and signed commits. A cryptographically [signed Git tag](https://git-scm.com/docs/git-tag.html) or separately signed manifest can bind a release identity to its contents. The later design must decide whether this assurance is worth its operational cost for the course scope.

## 4. Retrieval and evaluation

### Retrieval choices should remain empirical

Legal queries include exact section references and distinctive phrases, but also paraphrased duties and architecture concepts absent from the regulation. This creates a genuine design comparison among lexical, vector and hybrid retrieval. For example, [Elasticsearch's first-party hybrid-search documentation](https://www.elastic.co/docs/solutions/search/hybrid-search) combines full-text and vector searches and supports reciprocal-rank fusion. That is a capability, not evidence that Elastic or hybrid search will win on Janus's small corpus; all candidates should run against the same relevance judgments.

Metadata filters should prevent cross-version leakage before ranking: jurisdiction, authority, instrument, legal status, language and `corpus_release_id` are hard constraints where the query supplies them. A top semantic match from a superseded expression is still the wrong source.

### A retrieval-specific gold set

The planned ~15 end-to-end Gaps are not enough by themselves. A separate retrieval set should contain queries and all relevant clause IDs, including:

- exact citation/section queries;
- paraphrased obligation queries;
- Architecture Descriptor terminology not used verbatim in the regulation;
- definition, exception and cross-reference chains;
- obligations requiring multiple provisions;
- no-answer and wrong-jurisdiction distractors;
- the same provision across superseded/current versions; and
- injection-bearing relevant and irrelevant chunks.

Use stable clause IDs in relevance judgments (`qrels`). Graded judgments can distinguish required evidence from helpful context. The official [NIST `trec_eval` repository](https://github.com/usnistgov/trec_eval) evaluates ranked runs against judged results and implements measures including precision, recall and nDCG. Useful, separately reported measures are:

- **clause Recall@k:** did the context window contain every required clause?
- **MRR or nDCG@k:** how early and in what quality order did evidence appear?
- **Precision@k/context noise:** how much irrelevant material competes for the model's attention?
- **no-answer false-positive rate:** does the system retrieve a plausible substitute when evidence is absent?
- **version-isolation error rate:** did any result escape the requested release/status filter?
- **citation resolvability and exact/normalised match rates:** can each returned citation be reproduced?
- **latency and context-token cost:** relevant because parent/definition expansion can become expensive.

[Ragas](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/context_recall/) offers convenient ID-based context recall and [ID-based context precision](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/context_precision/). It also offers LLM-judged variants. The ID-based forms fit reviewed clause IDs; LLM-judged relevance may be useful for exploration but would make a model judge the legal evidence on which model quality is being gated, so it should not be the sole release gate.

End-to-end Gap precision/recall, obligation extraction accuracy, citation fidelity and retrieval quality should remain separate metrics. This makes a failure attributable instead of merely disappointing.

## 5. Prompt-injection and corpus-poisoning defences

### Threat facts

The [NIST Generative AI Profile](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf) identifies indirect prompt injection through data likely to be retrieved and data poisoning as information-security risks. Its actions call for source/citation review, provenance and versioning, testing data transformations, red-teaming prompt injection and poisoning, and reassessing risks after RAG changes.

[OWASP LLM01:2025](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) says RAG does not fully mitigate prompt injection and identifies modified repository documents as an attack scenario. It recommends constrained model behaviour, deterministic output validation, least privilege, human approval, segregation of external content and adversarial tests. [OWASP LLM04:2025](https://genai.owasp.org/llmrisk/llm042025-data-and-model-poisoning/) recommends source/provenance tracking, source vetting, sandboxing, access restrictions, version control and robustness testing for poisoned data.

### Defence layers and their limits

| Layer | Candidate controls | What it stops or exposes | Residual risk/trade-off |
|---|---|---|---|
| Source admission | Allowlisted official publishers; manual review; preserved bytes/digest; quarantine before promotion | Typosquatted, user-supplied or silently replaced corpus material | An official source can still be compromised or contain text that resembles instructions. |
| Release integrity | Immutable release IDs, checksum validation, reviewed promotion, restricted writes, optional signature | Accidental drift and unauthorised corpus/index changes | A checksum proves sameness, not publisher identity; signatures add key/process overhead. |
| Parser isolation | Sandboxed conversion; no macros/scripts/network; resource limits; inspect hidden/background/image content | Malicious file behaviour and some hidden-payload channels | Visual/OCR inspection remains imperfect. |
| Data/instruction separation | Mark retrieved material as quoted evidence; strong delimiters or structured fields; never interpolate it into system/developer instructions | Simple instruction confusion and accidental prompt concatenation | Models can still follow instructions inside data; delimiters are not a proof. |
| Least privilege | Retrieval/extraction agents have read-only corpus access and no shell, network, email or write tools; deterministic services perform writes | Converts successful injection from system compromise into an output-quality failure | Incorrect reports remain possible. Human approval is still required. |
| Deterministic gates | Schema validation; citation resolution; exact-quote checks; permitted-source/release checks; reject unsupported Recommendations | Fabricated or untraceable evidence | A faithfully quoted clause can still be misinterpreted. |
| Detection | Rule/semantic scanners; optional vendor shield; flag imperative/meta-instruction patterns and invisible text | Known or conspicuous attack forms | Legal instruments naturally contain imperative language, so false positives are likely. Detectors are bypassable. |
| Adversarial evaluation | Poisoned duplicate, hidden white text, base64/Unicode, conflicting clause, fake authority, stale-version, instruction-in-footnote and split-payload cases | Regression evidence for the actual pipeline | Passing a finite suite does not eliminate prompt injection. |

Microsoft's [Prompt Shields documentation](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/content-filter-prompt-shields) is one first-party example of document-attack detection and “spotlighting” untrusted documents. It also documents costs and limits: spotlighting increases tokens, can exceed context limits, is model/API-specific and may affect responses. Azure Content Safety's [published limits](https://learn.microsoft.com/en-us/azure/ai-services/content-safety/overview) cap Prompt Shields document input. This makes it a possible provider-specific defence layer, not a portable foundation or a substitute for source and privilege controls.

For Janus, the safest architectural consequence is not “detect every malicious sentence”; it is “retrieved text cannot grant itself authority or side effects.” The current advisory, human-approved product boundary materially reduces impact, provided the implementation does not quietly give retrieval-facing agents privileged tools.

## 6. Trade-offs now ready for later decisions

The research narrows but does not decide these choices:

1. **Legal representation depth:** a small Akoma-inspired JSON profile versus full or near-full Akoma Ntoso markup. The former lowers effort; the latter offers richer lifecycle/reference semantics.
2. **Parser:** Docling, Unstructured, or a tailored PDF pipeline. Feature claims cannot settle this; a corpus-specific parser benchmark can.
3. **Retrieval:** lexical, vector or hybrid; flat chunks versus hierarchical/linked expansion; optional reranking. The retrieval gold set can decide on measured recall, version isolation, latency and context cost.
4. **Citation acceptance:** whether normalised-only and OCR-derived quotations may pass automatically, or always require review.
5. **Release authentication:** checksummed Git-managed releases alone versus signed tags/manifests and protected promotion.
6. **Injection detector dependency:** portable in-house checks alone versus an optional vendor shield, with the same attack suite used to measure incremental value.
7. **Quality gates:** numerical release thresholds and which failures trigger retry, refusal or human review. External legal-expert validation remains optional, so thresholds must be described as engineering evidence, not proof of legal correctness.

## 7. Precise questions surfaced

These are sharp enough to become decision/prototype tickets rather than fog:

- **Which parser preserves the printed provision hierarchy and citation anchors across the frozen Janus corpus?** Run the same reviewed pages through candidate parsers and score boundary, text, reading-order, page and bounding-box accuracy.
- **What is Janus's canonical corpus-release and citation schema?** Decide the minimum document/version/provision/provenance fields and the exact/normalised/OCR acceptance states.
- **Which retrieval configuration clears Janus's evidence-recall bar?** Build retrieval qrels, compare lexical/vector/hybrid plus hierarchy expansion, and choose using declared metrics.
- **What promotion and tamper-evidence workflow protects a corpus release?** Decide reviewer roles, protected-branch controls and whether signatures are proportionate.
- **What adversarial corpus suite and pass criteria gate ingestion/retrieval changes?** Fix threat cases, expected refusal/escalation behaviour and the permitted residual risk.

