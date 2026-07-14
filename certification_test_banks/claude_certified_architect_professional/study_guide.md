# Claude Certified Architect – Professional (CCAR-P) Study Guide

A concise study guide for Anthropic's professional-tier architect certification.

**Sources of truth:** the official certification page on the Anthropic Partner Academy — https://anthropic-partners.skilljar.com/claude-certified-architect-professional-certification — and the official **Claude Certified Architect – Professional Exam Guide (v1.0, Effective July 2026, exam code CCAR-P)** PDF downloadable from it: https://everpath-course-content.s3-accelerate.amazonaws.com/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1783542810/Claude+Certified+Architect+%E2%80%93+Professional+Exam+Guide.pdf

All exam facts below (code, format, duration, passing score, fee, prerequisites, domains, weights, objectives, policies) are taken directly from that official exam guide. Verify against the current guide before scheduling — it is "subject to change without notice." Where a fact is not stated in official material, this guide says "Not published."

---

## Exam Overview

| Attribute | Detail |
|---|---|
| Credential | Claude Certified Architect – Professional |
| Exam code | CCAR-P |
| Guide version | v1.0, effective July 2026 |
| Number of items | 63 |
| Item format | Multiple-choice and multiple-response; each item states how many responses to select |
| Time limit | 120 minutes |
| Delivery | Proctored via Pearson VUE — online proctored or test center |
| Passing score | Scaled score of 720 on a 100–1,000 scale (criterion-referenced) |
| Exam fee | $175 USD (partner-tier discounts may apply at checkout) |
| Prerequisites | None mandatory — credential is awarded on exam performance alone |
| Recommended experience | 3+ years systems architecture or platform engineering; 6+ months hands-on with Claude or comparable LLM systems in production; end-to-end delivery experience |
| Validity period | 12 months; free non-proctored renewal assessment on the Anthropic Partner Academy if renewed on time; lapsed credential requires full retake at full fee |
| Retake policy | Waiting periods of 14 days (after 1st fail), 30 days (2nd), 90 days (3rd); max four attempts per rolling 12 months; fee applies per attempt |
| Result reporting | Pass/fail with scaled score plus percent-correct by domain |
| Availability | Registration through the Anthropic Partner Academy (currently for Claude Partner Network organizations) |

**Target audience:** Mid- to senior-level solution architects, AI/ML engineers, technical leads, and senior software engineers who design, build, and deliver production-grade Claude solutions — including model selection, prompt/context engineering, orchestration, RAG, integration, evaluation, security, compliance, and stakeholder engagement. Not intended for entry-level developers or roles limited to isolated prompt writing.

---

## Exam Domains and Weights (Official Blueprint)

| # | Domain | Weight |
|---|---|---|
| 1 | Solution Design & Architecture | 17% |
| 2 | Claude Models, Prompting & Context Engineering | 13% |
| 3 | Integration | 19% |
| 4 | Evaluation, Testing & Optimization | 16% |
| 5 | Governance, Safety & Risk Management | 14% |
| 6 | Stakeholder Communication & Lifecycle Management | 14% |
| 7 | Developer Productivity & Operational Enablement | 7% |

Integration (19%), Solution Design (17%), and Evaluation (16%) together account for over half the exam. Note that 14% of the exam (Domain 6) tests stakeholder and lifecycle skills, not technology.

---

## Key Topics per Domain

### Domain 1 — Solution Design & Architecture (17%)
- Translate ambiguous business problems into defensible Claude-based architectures
- End-to-end design: input → processing → output → feedback loops
- Architectural pattern selection: workflow (deterministic chains) vs agentic (autonomous loops) vs augmented LLM
- Multi-agent systems and orchestration strategies (orchestrator-worker, when to decompose vs keep a single agent)
- Decomposition techniques for complex problems (map-reduce over long inputs, task routing)
- Deployment surface trade-offs: first-party Claude API vs AWS Bedrock vs GCP Vertex AI (data residency, existing cloud commitments, feature parity, failover)
- Migration strategies (shadow traffic, eval-gated cutover) and failure-mode analysis
- Aligning solutions to business value pillars: efficiency, transformation, productivity, cost, performance SLAs

### Domain 2 — Claude Models, Prompting & Context Engineering (13%)
- Model selection trade-offs (capability vs cost vs latency); model routing and cascading
- System prompt design, templates, and guardrails; instruction hierarchy
- Prompt engineering techniques: zero-shot, few-shot, chain-of-thought, extended thinking budgets
- Context window optimization and token management; compaction/summarization for long-running agents
- Prompt reuse strategies: prompt caching (breakpoints, static-prefix ordering, TTLs), modular prompts, Skills

### Domain 3 — Integration (19%) — highest weight
- RAG pipeline design: chunking and indexing strategies matched to document structure
- Retrieval strategy matched to data shape and query pattern: semantic vs hybrid (BM25 + vector), reranking, contextual retrieval/contextual embeddings
- Connection protocol selection: MCP vs direct API/CLI vs agent-to-agent
- Tool/agent configuration hygiene — detecting and fixing capability bloat; least privilege
- Authentication and authorization analysis; identity propagation; confused-deputy risks
- Accuracy–latency trade-offs and configuration justification
- Observability at scale: tracing, monitoring strategy selection
- Progressive discovery vs monolithic context strategies for large tool inventories

### Domain 4 — Evaluation, Testing & Optimization (16%)
- Defining eval metrics: accuracy, latency, cost, safety, security
- Eval dataset design and mixed-methodology test frameworks (code-graded, LLM-as-judge, human review)
- A/B testing and iterative improvement; regression testing across prompt and model changes
- Diagnosing system issues: prompt failure vs hallucination vs retrieval failure vs model mismatch
- Token, latency, and cost-performance optimization: prompt caching, Batch API (50% discount), model right-sizing, streaming, TTFT vs total latency
- Production monitoring with logging and observability tools

### Domain 5 — Governance, Safety & Risk Management (14%)
- Guardrails and safety controls; layered (defense-in-depth) design and what happens when a control fails
- Prompt injection defense (untrusted retrieved content, tool-result taint), data exfiltration prevention (egress controls)
- Risk, limitation, and failure-mode identification for LLM systems
- Human-in-the-loop validation strategies — where to place approval gates
- Regulatory compliance: GDPR (data residency, deletion), HIPAA (BAAs, PHI), FedRAMP, SOC 2 alignment
- Ethical AI: bias, fairness, transparency

### Domain 6 — Stakeholder Communication & Lifecycle Management (14%)
- Structured discovery and requirements gathering; defining success metrics up front
- Communicating architectural decisions and trade-offs (including to executives); architecture decision records
- Stakeholder feedback loops and expectation alignment, including SLAs/SLOs
- Documentation and implementation guidance; operational handoff
- Lifecycle phases: discovery, design, handoff, monitoring, iteration; model version/deprecation management; phased rollout and governance

### Domain 7 — Developer Productivity & Operational Enablement (7%)
- Configuring Claude tools and environments for teams (e.g., Claude Code: CLAUDE.md, checked-in settings, permission policies)
- Improving developer workflows with AI-assisted tooling (including headless/CI usage with scoped permissions)
- Supporting debugging and operational issue resolution

---

## Question Style

Professional-level items are scenario-based: multi-constraint "the system is broken — what is the fix?" or "given these constraints, which design is best?" stems rather than definition recall. Multiple-response items always state how many options to select. The exam is criterion-referenced — you pass against a fixed standard (720 scaled), not a curve. Official sample questions (with rationales) appear in Section 8 of the exam guide.

---

## Official Prep Resources

- Certification page (registration, exam guide download): https://anthropic-partners.skilljar.com/claude-certified-architect-professional-certification
- Official CCAR-P prep course (Anthropic Partner Academy): https://anthropic-partners.skilljar.com/path/claude-certified-architect-professional — covers translating ambiguous business problems into defensible architectures, taking a PoC to enterprise-ready production, and designing the full safety stack
- All exam prep courses: https://anthropic-partners.skilljar.com/page/claude-certification-exam-prep-courses
- Certification FAQ: https://anthropic-partners.skilljar.com/page/faq-certifications
- Official Exam Guide PDF (v1.0): https://everpath-course-content.s3-accelerate.amazonaws.com/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1783542810/Claude+Certified+Architect+%E2%80%93+Professional+Exam+Guide.pdf
- Official Anthropic documentation to study: Claude API, models, prompt engineering, prompt caching, Batch API, MCP, and Skills docs
- Support: certifications-support@anthropic.com

**Official preparation advice (from the exam guide):** study the blueprint and self-assess per objective; review official docs for the Claude API, models, prompt engineering, MCP, and Skills; build and operate at least one end-to-end Claude solution including RAG, evaluation, and observability; practice architectural decision-making on model selection, integration protocols, and security trade-offs.

## Third-Party Prep Resources

- FlashGenius CCAR-P interactive exam guide: https://flashgenius.net/guides/claude-certified-architect-professional-ccar-p-2026-interactive-guide
- Tutorials Dojo CCAR-P study guide: https://tutorialsdojo.com/ccar-p-claude-certified-architect-professional-study-guide/
- FindSkill.ai Professional exam breakdown: https://findskill.ai/blog/claude-certified-architect-professional-exam/
- Preporato CCAR-P cheat sheet: https://preporato.com/blog/claude-certified-architect-professional-cheat-sheet-2026
- Manifold AI Learning CCAR-P prep: https://learn.manifoldailearning.com/services/claude-architect-professional-prep
- Claude Directory certification program overview: https://www.claudedirectory.org/blog/anthropic-claude-certification-program
- Cloud Authority complete prep guide (all Claude certs): https://cloud-authority.com/the-complete-prep-guide-to-anthropic-s-claude-certifications-2026
- Claude Certification Guide free mock exam: https://claudecertificationguide.com/mock-exam
- AnthropicCertifications.com exam guide (Foundations-focused, useful baseline): https://www.anthropiccertifications.com/exam-guide

---

## Companion Practice Test

See `test_bank.md` in this directory for a 50-question scenario-based practice bank organized by the official domains, with question counts proportional to the blueprint weights and a full answer key with explanations.
