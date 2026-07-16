# Model and deployment options for Janus

**Research date:** 2026-07-16  
**Status:** Evidence for a later stack decision; this note does not choose the stack.

## Question

Which current models, orchestration frameworks, data stores, and deployment options satisfy provider portability, structured output and tool calling, auditability, quality gating, and a five-student team constraint?

## Constraints carried into the research

Janus has five independently testable agents, a frozen and versioned regulatory corpus, a structured Architecture Descriptor, a cite-or-refuse posture, human approval before a Recommendation enters the Architecture Change Plan, and an end-September 2026 delivery planning date. The intended model posture is **provider-portable but quality-gated**: there is no supported free-model baseline, and only model versions that pass Janus's compliance-task evaluations may perform judgment. These constraints come from the current [project brainstorm](../../brainstorm.md) and [domain language](../../CONTEXT.md).

The course brief requires framework and technology justification, logical and physical architecture, infrastructure and deployment strategy, per-agent prompt/fallback/tool design, logging, CI/CD, and unit/integration/security testing. It also grades each participant on one agent's design, implementation, and testing ([course brief, pp. 10–15](<../../AAS Practice Module Briefing v4.2_Full Time.pdf>)). This makes operational simplicity and agent-level test seams part of feasibility, not polish.

## Findings at a glance

1. **Portability is a tested capability contract, not a shared API shape.** OpenAI, Anthropic, and Google all support JSON-schema output and tool calling, but supported schema subsets, citation formats, usage reporting, and feature combinations differ. Pydantic AI exposes model capability profiles for this reason, and the OpenAI Agents SDK explicitly warns that non-OpenAI adapter paths must be validated for structured output, tool calling, and usage reporting ([Pydantic AI model profiles](https://pydantic.dev/docs/ai/models/overview/), [Agents SDK model providers](https://openai.github.io/openai-agents-python/models/)).
2. **Janus should own citation identity and verification at the application boundary.** Provider-native citations are not interchangeable: OpenAI File Search annotations identify files, Anthropic can cite PDF pages, character spans, or supplied content blocks but cannot combine citations with strict structured output, and Gemini File Search can return file/page/source metadata. The portable core therefore needs its own source-id, document-version, clause/page, quoted-span, and exact-match verification fields ([OpenAI File Search](https://developers.openai.com/api/docs/guides/tools-file-search), [Claude citations](https://platform.claude.com/docs/en/build-with-claude/citations), [Gemini File Search](https://ai.google.dev/gemini-api/docs/file-search)).
3. **A million-token window does not remove the retrieval problem.** The current flagship candidates expose about 1M tokens, but Google's own long-context guide says multi-needle accuracy varies, unnecessary tokens increase cost, and longer prompts increase latency. A frozen clause-aware corpus plus retrieval remains easier to cite, test, and replay than repeatedly sending all source documents ([Gemini long-context guidance](https://ai.google.dev/gemini-api/docs/long-context)).
4. **Model fallbacks must be allow-listed by evaluation result.** A gateway can retry or route across providers, but automatic fallback to an unqualified model would bypass the quality gate. The deployable configuration therefore needs an approved-model registry keyed by provider, exact model/version, task, prompt version, corpus/eval version, and pass result.
5. **The main five-student constraint is the number of independently operated stateful services.** LangGraph can use PostgreSQL for checkpoints; PostgreSQL plus pgvector can also hold corpus metadata, vectors, runs, and approvals. A dedicated vector store, LLM gateway proxy, durable-workflow engine, and self-hosted observability platform each add a useful boundary but also another service, migration path, secret, backup, and failure mode.

## Minimum model capability contract

The common contract should use only features demonstrated on every approved provider path; richer native features can remain optional adapters.

| Capability | Portable minimum | Gate or deterministic check |
|---|---|---|
| Structured result | Strict JSON against a deliberately small common JSON Schema subset; no prose parsing | Schema validity and required-field tests must pass on every agent output |
| Tool calling | Named tools with schema-valid arguments; application executes tools and returns results | Tool-selection, argument, error-recovery, and forbidden-tool tests |
| Citations | `source_id`, immutable document version/hash, jurisdiction/instrument, page or clause locator, quoted span | Every cited quote must exactly match the stored source span; no citation means abstain |
| Retrieval | Application returns versioned chunks and stable chunk IDs; provider-hosted file search is optional | Context precision/recall, clause coverage, and poisoned-chunk tests |
| Abstention | Explicit insufficient-evidence and human-review outcomes | False-confidence and underspecified-descriptor cases |
| Model identity | Provider, requested model, returned model/version if available, parameters, prompt version | Any model or prompt change reruns the qualification suite |
| Usage and limits | Input/output/reasoning/cache token counts where exposed; timeout, retry, and concurrency limits | Per-run cost/latency capture and budget tests |
| Data handling | Paid commercial API path, documented retention setting, server-side storage disabled unless needed | Deployment checklist records provider feature retention and region |

OpenAI's strict structured outputs use JSON Schema with `strict: true`; Claude provides both strict JSON outputs and grammar-constrained strict tool inputs; Gemini structured output supports a subset of JSON Schema and distinguishes final structured output from function calling ([OpenAI structured outputs](https://developers.openai.com/api/docs/guides/structured-outputs), [Claude structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs), [Gemini structured outputs](https://ai.google.dev/gemini-api/docs/structured-output), [Gemini function calling](https://ai.google.dev/gemini-api/docs/function-calling)). The contract must be tested rather than inferred from the word “supported.”

## Current paid/frontier model candidates

These are candidates for the qualification suite, not a quality ranking. Prices are first-party list prices per million tokens in USD on 2026-07-16. Context and feature support still need to be tested through the exact API or cloud endpoint Janus would deploy.

| Provider and candidate | Status and documented capability | Standard input / output | Material trade-offs for Janus |
|---|---|---:|---|
| OpenAI GPT-5.6 Sol (`gpt-5.6-sol`, alias `gpt-5.6`) | Current OpenAI flagship; 1.05M context, 128K maximum output, function calling, structured outputs, and hosted File Search | $5 / $30 | Broad native tool surface and strict output. Prompts above 272K are charged at 2x input and 1.5x output, strengthening the case for retrieval. Hosted File Search is convenient but its documented file citations do not replace Janus's clause-level contract. ([model page](https://developers.openai.com/api/docs/models/gpt-5.6-sol)) |
| OpenAI GPT-5.6 Terra | Same 1.05M context and listed tools; positioned by OpenAI as the cost/intelligence balance | $2.50 / $15 | Lower price is relevant only if task-level gates match the required bar; it cannot be assumed interchangeable with Sol. ([model catalog](https://developers.openai.com/api/docs/models)) |
| Anthropic Claude Fable 5 | Generally available; Anthropic describes it as its highest available capability; 1M context and 128K maximum output | $10 / $50 | Highest listed Anthropic tier and the highest cost here. It is a “Covered Model” requiring 30-day retention and is not eligible for Anthropic ZDR, a potentially decisive data-handling constraint. ([models](https://platform.claude.com/docs/en/about-claude/models/overview), [retention](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention)) |
| Anthropic Claude Opus 4.8 | Current complex enterprise/agentic tier; 1M context and 128K maximum output | $5 / $25 | Strict outputs and strict tools are GA. Native citations are precise but incompatible with strict JSON output in the same request, so citation extraction and structured domain output may need separate calls or the application-owned citation scheme. ([models](https://platform.claude.com/docs/en/about-claude/models/overview), [citation incompatibility](https://platform.claude.com/docs/en/build-with-claude/citations)) |
| Anthropic Claude Sonnet 5 | Current speed/intelligence tier; 1M context and 128K maximum output | $2 / $10 through 2026-08-31; $3 / $15 from 2026-09-01 | The price rises before the planned end-September delivery. It remains a candidate only if it clears the same gates; lower latency/cost claims are not evidence of compliance-task accuracy. ([models and dated pricing](https://platform.claude.com/docs/en/about-claude/models/overview)) |
| Google Gemini 3.5 Flash (`gemini-3.5-flash`) | Stable; 1,048,576 input, 65,536 output; structured outputs, function calling, File Search, caching, batch, flex, and priority inference | $1.50 / $9 | Stable and inexpensive relative to the other current candidates, with paid-tier data not used to improve Google's products. “Flash” branding is not a quality verdict; it needs the same Janus gate. ([model page](https://ai.google.dev/gemini-api/docs/models/gemini-3.5-flash), [pricing](https://ai.google.dev/gemini-api/docs/pricing), [paid-service terms](https://ai.google.dev/gemini-api/terms)) |
| Google Gemini 3.1 Pro Preview | Preview; 1,048,576 input, 65,536 output; structured outputs and function calling; File Search documented as AI Studio-only | $2 / $12 up to 200K input; $4 / $18 above 200K | Preview lifecycle and endpoint-specific File Search make it a weaker operational baseline even if it scores well. A preview candidate needs an explicit replacement and requalification plan. ([model page](https://ai.google.dev/gemini-api/docs/models/gemini-3.1-pro-preview), [pricing](https://ai.google.dev/gemini-api/docs/pricing)) |

### Cost scale, not a forecast

For a deliberately simple comparison, assume one complete Janus run totals **100K input tokens and 20K output/reasoning tokens** across all agents, with no cache hits, retries, embeddings, retrieval fees, or tool charges. The arithmetic is `0.1 × input price + 0.02 × output price`:

| Candidate | Illustrative model charge per complete run |
|---|---:|
| GPT-5.6 Sol | $1.10 |
| GPT-5.6 Terra | $0.55 |
| Claude Fable 5 | $2.00 |
| Claude Opus 4.8 | $1.00 |
| Claude Sonnet 5 | $0.40 before September; $0.60 from September |
| Gemini 3.5 Flash | $0.33 |
| Gemini 3.1 Pro Preview (under 200K in one request) | $0.44 |

The token assumption must be replaced with measured traces. Agentic retries multiply both latency and cost; reasoning tokens are billable output; and long-context thresholds can change rates. Batch inference is useful for the offline qualification suite—Anthropic and Google document 50% batch discounts—but not for an interactive demo ([Claude pricing](https://platform.claude.com/docs/en/about-claude/pricing), [Gemini pricing](https://ai.google.dev/gemini-api/docs/pricing)). Prompt caching can lower repeated-corpus cost, but cache semantics and pricing differ and must remain an optimization, not a correctness dependency.

## Provider portability options

| Seam | Primary-source facts | Trade-off for a five-student build |
|---|---|---|
| Small Janus-owned adapter over native SDKs | Preserves each provider's exact request, citation, usage, and retention behavior | Least runtime infrastructure and clearest debugging; requires writing and testing three adapters and a canonical response model |
| Pydantic AI model layer | Calls itself model-agnostic, supports OpenAI, Anthropic, Gemini and other providers, describes capability flags such as tool and JSON-schema support, and can swap models without changing an agent | Strong typed contract and in-process portability. Its profiles still encode provider differences; portability tests remain necessary. ([model overview](https://pydantic.dev/docs/ai/models/overview/)) |
| LiteLLM Python SDK | Normalizes 100+ providers to OpenAI-style input/output and provides retries/fallbacks, cost tracking, and observability callbacks | Fastest broad adapter without another network hop. Normalization can hide native feature differences; fallback must be restricted to qualified model IDs. ([official docs](https://docs.litellm.ai/)) |
| LiteLLM Proxy / AI Gateway | Adds centralized keys, auth, budgets, logging, rate limits, routing, and an OpenAI-compatible endpoint | Useful shared boundary, but another deployable service. LiteLLM's documented production topology can include PostgreSQL, Redis, and object storage, which is disproportionate unless central governance is itself a course objective. ([source repository](https://github.com/BerriAI/litellm)) |

Provider portability should cover model calls, not silently move state into provider-hosted vector stores, conversations, or managed agents. Native File Search may be an optional experiment; the canonical corpus and audit evidence should remain exportable and provider-neutral.

## Orchestration options

| Option | Relevant facts | Trade-off for Janus |
|---|---|---|
| LangGraph | A low-level orchestration runtime for long-running stateful workflows. It provides graph state, durable execution, checkpoint persistence, streaming, and human interrupts. Checkpointer packages exist for SQLite and PostgreSQL. ([overview](https://docs.langchain.com/oss/python/langgraph/overview), [persistence](https://docs.langchain.com/oss/python/langgraph/persistence), [checkpointers](https://docs.langchain.com/oss/python/integrations/checkpointers/index)) | Explicit nodes/edges make the five agents, deterministic services, escalation, and approval boundary visible and testable. The cost is graph/state concepts, checkpoint schema, and careful idempotency. It is the working assumption in the brainstorm, but this ticket supplies evidence rather than ratifying it. |
| Pydantic AI agents + Pydantic Graph | Model-agnostic agents plus a typed async state-machine library. Its own docs say graphs require more setup and target advanced users; durable execution is supplied through integrations such as Temporal, DBOS, Prefect, and Restate. ([graph](https://pydantic.dev/docs/ai/graph/graph/), [durable execution](https://pydantic.dev/docs/ai/integrations/durable_execution/overview/)) | Excellent type-level agent boundaries and capability inspection. Adding an external durable engine would increase the operational surface; using only the graph leaves persistence/HITL choices to the app. |
| OpenAI Agents SDK | Lightweight primitives for agents, tools, handoffs, guardrails, sessions, HITL, and tracing. It can use other providers, but LiteLLM support is documented as best-effort beta and exact provider behavior must be validated. ([overview](https://openai.github.io/openai-agents-python/), [models](https://openai.github.io/openai-agents-python/models/), [tracing](https://openai.github.io/openai-agents-python/tracing/)) | Low conceptual overhead and strong built-in traces; the portability path is less mature and its default tracing destination/data choices need explicit configuration. |
| Plain Python workflow/state machine | No framework dependency; Pydantic models and functions can express deterministic steps and agent calls | Smallest dependency surface, but the team must build persistence, resumability, approval interrupts, visualization, and trace correlation—the very artifacts the course asks it to demonstrate. |

Whichever runtime is chosen, deterministic parsing, schema validation, retrieval, citation verification, rubric scoring, and report rendering should remain ordinary services. Models should be used for extraction, investigation planning, judgment, recommendation, relevance triage, and escalation—not as an expensive way to run an `if` statement.

## Data-store options

| Topology | Primary-source facts | Trade-off for Janus |
|---|---|---|
| PostgreSQL + pgvector | pgvector supports exact nearest-neighbor search and approximate HNSW/IVFFlat indexes; its docs show hybrid use with PostgreSQL full-text search. LangGraph provides a PostgreSQL checkpointer. ([pgvector](https://github.com/pgvector/pgvector), [LangGraph checkpointers](https://docs.langchain.com/oss/python/integrations/checkpointers/index)) | One stateful service can hold corpus/chunk metadata, embeddings, run records, approvals, and checkpoints with transactions. More schema/migration work than a local vector store, but fewer independently operated services. |
| Qdrant + relational audit store | Qdrant provides vector-specific filtering, hybrid and multi-stage queries, Docker development deployment, and snapshots. ([hybrid queries](https://qdrant.tech/documentation/search/hybrid-queries/), [filtering](https://qdrant.tech/documentation/search/filtering/), [installation](https://qdrant.tech/documentation/installation/), [snapshots](https://qdrant.tech/documentation/operations/snapshots/)) | Strong retrieval features and clean separation. Janus still needs a relational or equivalent store for runs, approvals, report lineage, and agent checkpoints, creating at least one extra stateful service. |
| Chroma + SQLite/files for a local profile | Chroma can run as a separate local server or Docker container with a persistent volume; collections hold embeddings and metadata and the product documents metadata filtering and full-text search. ([client/server](https://docs.trychroma.com/docs/run-chroma/client-server), [Docker](https://docs.trychroma.com/guides/deploy/docker), [collections](https://docs.trychroma.com/docs/collections/manage-collections)) | Very quick local setup. Corpus versioning, workflow state, approvals, migrations, and audit records still need separate treatment; parity with a later hosted topology must be tested. |

In all topologies, preserve each source document outside the embedding index with a stable source ID, original bytes, retrieval URL, effective/publication dates, ingestion timestamp, cryptographic hash, and parser/chunker version. Embeddings are a derived index that must be reproducible from that manifest.

## Auditability and evaluation gating

Framework checkpoints and observability traces help debugging, but neither should be the sole audit record. A Janus run record should capture at least:

- run and parent IDs, timestamps, application Git SHA, agent and prompt versions;
- provider, requested/returned model ID, model settings, API request ID where available;
- Architecture Descriptor hash and corpus-manifest version/hash;
- retrieved chunk IDs, ranks/scores, tool calls and tool results;
- raw structured outputs, schema-validation result, citation locators, quoted spans, and exact-match verification result;
- confidence/escalation outcome and every human approve/edit/reject event;
- input/output/reasoning/cache tokens, latency, retry count, and estimated cost;
- qualification-suite version and the approved-model-registry entry authorizing that call.

OpenAI Agents SDK tracing records generations, tool calls, handoffs, and guardrails; Langfuse and LangSmith similarly capture prompts, responses, retrieval, tools, tokens, costs, and nested traces. These systems can accelerate development, but logging full prompts and regulatory/customer descriptors creates a sensitive-data store with its own retention obligations ([Agents SDK tracing](https://openai.github.io/openai-agents-python/tracing/), [Langfuse tracing](https://langfuse.com/docs/observability/overview), [LangSmith observability](https://docs.langchain.com/langsmith/observability)). An application-owned relational run record can store required evidence while an observability exporter is enabled only for the environments and fields the team deliberately selects.

The quality gate should be a versioned, provider-neutral command that can run the same frozen cases against any candidate. It should include deterministic schema/citation checks, obligation and gap precision/recall, abstention and escalation behavior, architecture-component mapping, recommendation evidence coverage, adversarial/prompt-injection cases, latency, and cost. Each agent needs isolated cases with fixture services plus end-to-end cases. Model-based graders may supplement but not replace human-labelled references: OpenAI's evaluation guidance recommends continuous evaluation, pass/fail or pairwise criteria, and validating LLM judges against human labels ([evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices)). Pydantic Evals is one provider-neutral code-first option and supports exact/custom/LLM/span evaluators; plain pytest plus stored JSON fixtures is the lower-dependency option ([Pydantic Evals](https://pydantic.dev/docs/ai/evals/evals/)).

No automatic alias upgrade, provider fallback, prompt edit, chunker change, or embedding change should enter the supported path without rerunning the affected gates.

## Data handling differences

- OpenAI states that API data is not used for training unless the customer opts in; default abuse-monitoring logs may retain customer content for up to 30 days, with ZDR/modified monitoring available to eligible approved customers ([OpenAI data controls](https://developers.openai.com/api/docs/guides/your-data)).
- Anthropic documents ZDR for eligible API organizations/features, but Claude Fable 5 specifically requires 30-day retention and is not ZDR-eligible ([Claude API retention](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention)).
- Google states that prompts and responses sent through paid Gemini services are not used to improve its products; unpaid-service treatment differs, reinforcing why a free tier is not Janus's supported baseline ([Gemini terms](https://ai.google.dev/gemini-api/terms), [pricing tier distinction](https://ai.google.dev/gemini-api/docs/pricing)).

These are vendor terms and controls, not a legal conclusion. The deployment decision still needs to document jurisdiction, region, accounts, retention settings, secrets, and what data Janus actually sends.

## Containerization and deployment options

| Deployment profile | Primary-source facts | Operational trade-off |
|---|---|---|
| Laptop/CI Docker Compose | Compose defines services, networks, volumes, and configuration in one YAML file and runs the stack with one command. It supports development, test, CI, and deployment profiles. ([Docker Compose](https://docs.docker.com/compose/)) | Strongest reproducibility and demo fallback; no public availability, laptop/network dependency, and the team owns backup/restore of volumes. Paid model calls remain external. |
| Managed serverless container, represented by Cloud Run | Cloud Run deploys containers behind managed HTTPS/TLS, scales to zero by default, and bills used CPU/memory in 100 ms increments. Its container filesystem is disposable, so durable state must be external. ([overview](https://docs.cloud.google.com/run/docs/overview/what-is-cloud-run), [pricing](https://cloud.google.com/run/pricing)) | Low server operations and a shareable endpoint. Cold starts, cloud IAM, external PostgreSQL/object storage, migrations, egress, and spend controls must be designed. Long agent runs also need timeout/background-job validation. |
| Fixed small VM running containers, represented by AWS Lightsail | A fixed Linux bundle can run Docker/Compose; AWS currently illustrates a $5/month instance with 1 GB RAM, one vCPU, SSD, and transfer allowance. ([Lightsail pricing](https://aws.amazon.com/lightsail/pricing/)) | Predictable bill and close parity with local Compose. The team owns OS/container patching, TLS/reverse proxy, process supervision, backups, firewalling, and recovery; 1 GB may be too small once databases and observability are added. |
| Provider-managed agents/retrieval | OpenAI, Anthropic, and Google offer managed conversation, agent, file, and retrieval features with provider-specific state and retention | Fewer app components but the greatest provider lock-in and the weakest portability of audit/citation behavior. It is best treated as an optional adapter experiment, not assumed to be the canonical state plane. |

Self-hosting an open-weight model is not a free operational baseline: it adds GPU provisioning, serving, model/version security, and performance testing. It may be reconsidered only if a specific deployment passes the same qualification suite; this research found no reason to exempt it from the quality bar.

## Feasibility lens for the later decision

Before selecting a combination, count the deployable and stateful units explicitly:

- application/API and UI;
- model adapter or gateway (in-process versus proxy);
- workflow checkpoint/audit database;
- vector index if separate;
- immutable document storage;
- observability backend if self-hosted;
- cloud job/scheduler for Sentinel if the replay slice needs it.

Every added unit needs an owner, local fixture, health check, migration/restore story, secrets path, and failure fallback. The five agents can remain independently testable without five deployed services: give each agent a typed input/output contract, invoke it directly in tests, replace retrieval/model calls with fixtures, and reserve paid qualification runs for the versioned evaluation suite.

## Decision questions now made precise

1. **Model qualification:** What per-agent and end-to-end pass thresholds define the approved-model registry, and which exact paid model IDs are evaluated as default and qualified fallbacks?
2. **Portable model/citation contract:** What common JSON Schema subset and application-owned citation fields are mandatory, and which provider-native features are explicitly optional?
3. **Model access seam:** Does Janus use native SDK adapters, Pydantic AI, LiteLLM SDK, or a LiteLLM proxy, given the desired balance between feature fidelity, central budgets, and service count?
4. **Orchestration:** Does the working LangGraph assumption survive comparison with Pydantic Graph, the OpenAI Agents SDK, and a plain workflow under the required persistence, HITL, trace, and testing criteria?
5. **State topology:** Is one PostgreSQL+pgvector service sufficient for corpus, audit, approvals, and checkpoints, or does retrieval quality justify a separate Qdrant/Chroma service?
6. **Deployment profile:** Is the supported deliverable local Compose with an optional hosted demo, or a hosted container as the primary path with Compose as the fallback?

These are choices for later decision tickets. The research evidence does not select their answers.
