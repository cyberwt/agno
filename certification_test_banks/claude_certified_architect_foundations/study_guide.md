# Claude Certified Architect – Foundations (CCA-F) Study Guide

A concise study guide for Anthropic's **Claude Certified Architect – Foundations** certification exam, compiled July 2026 from the official Anthropic Academy (Skilljar) program pages and third-party exam guides.

---

## Exam Overview

| Attribute | Detail |
|---|---|
| Certification name | Claude Certified Architect – Foundations |
| Exam code | CCA-F |
| Vendor | Anthropic (delivered via Anthropic Academy / Skilljar) |
| Launched | March 12, 2026 |
| Number of questions | 60 |
| Duration | 120 minutes |
| Question format | Single-answer multiple choice; scenario-based. Each exam form is built around six production scenarios, four of which are randomly selected for a given sitting |
| Scoring | Scaled score 100–1,000 |
| Passing score | 720 |
| Cost | USD 125 per attempt (Exam Guide v0.2, June 30, 2026; early-access price was USD 99, waived for the first 5,000 Claude Partner Network employees) |
| Delivery / proctoring | Proctored, closed-book, no AI assistance permitted. Online proctored (webcam) or in person at Pearson VUE test centers |
| Credential validity | 12 months from award date |
| Prerequisites | None formal. Expects hands-on Claude API development experience (Python or similar), and practical experience building production Claude applications including RAG systems and agent workflows |
| Retake policy | Not published |
| Higher tier | A separate Claude Certified Architect – Professional certification exists for advanced candidates |

**Target audience:** software engineers, solutions architects, AI engineers, and technical leads who design and ship production-grade Claude applications at enterprise scale.

---

## Exam Domains and Weights

| # | Domain | Weight | Approx. questions (of 60) |
|---|---|---:|---:|
| 1 | Agentic Architecture | 27% | ~16 |
| 2 | Claude Code Workflows | 20% | ~12 |
| 3 | Prompt Engineering | 20% | ~12 |
| 4 | Tool Design & MCP | 18% | ~11 |
| 5 | Context Management | 15% | ~9 |

The two highest-weighted domains (Agentic Architecture and Claude Code Workflows) together account for nearly half the exam.

### Domain 1: Agentic Architecture (27%)

- Choosing the right tier: single API call vs. code-orchestrated workflow vs. autonomous agent; the complexity / value / viability / cost-of-error decision framework
- Architecture patterns: prompt chaining, routing, parallelization, orchestrator-workers (multi-agent), evaluator-optimizer loops
- Model selection and cost/latency/quality tradeoffs across the Opus / Sonnet / Haiku tiers; model routing and cascading
- RAG and knowledge architecture: vector search, hybrid search, reranking, chunking; RAG vs. long-context vs. fine-tuning
- Evaluation strategy: eval sets, LLM-as-judge with rubrics, human calibration, regression testing
- Safety and guardrails architecture: input/output classification, least-privilege tools, human-in-the-loop gates
- Enterprise deployment: first-party Claude API vs. Amazon Bedrock vs. Google Vertex AI; data privacy, residency, and compliance
- Scaling: rate limits (RPM/ITPM/OTPM), 429 handling, request queuing, Batch API (50% discount for asynchronous workloads), observability and cost tracking

### Domain 2: Claude Code Workflows (20%)

- `CLAUDE.md` project memory: what belongs in it (commands, conventions, etiquette) and what does not
- Settings and permissions: `settings.json`, permission allowlists, safe autonomous operation, sandboxing
- Hooks (e.g., PostToolUse) for deterministic enforcement vs. prompt instructions
- Custom slash commands for repeatable parameterized workflows
- Subagents for parallel investigation and context isolation
- Headless / CI usage (`claude -p`), and the Claude Agent SDK vs. raw API
- Session context management: `/clear`, `/compact`, plan mode
- MCP server configuration within Claude Code

### Domain 3: Prompt Engineering (20%)

- System prompts and role prompting; separating stable instructions from per-request data
- Structuring prompts with XML tags; isolating untrusted content
- Few-shot (multishot) examples for format and behavior consistency
- Chain-of-thought and extended/adaptive thinking; when reasoning depth helps
- Structured outputs (JSON schema enforcement) instead of prefill on current models
- Long-context prompting: document placement, quote-extraction grounding
- Reducing hallucination: permission to say "I don't know," citation requirements
- Iterating empirically: eval-driven prompt development

### Domain 4: Tool Design & MCP (18%)

- Tool definition quality: names, descriptions (the primary lever for correct tool selection), JSON Schema, enums, required fields, strict validation
- Tool-use loop mechanics: `tool_use` / `tool_result`, `tool_use_id` matching, `is_error`, parallel tool calls returned in a single user message
- `tool_choice` options (auto / any / tool / none)
- Bash-style general tools vs. dedicated tools (gating, auditing, parallel-safety)
- MCP architecture: hosts, clients, servers; tools vs. resources vs. prompts; stdio vs. streamable HTTP transports; OAuth for remote servers
- MCP security: prompt injection via tool results, tool poisoning, least privilege, credential handling
- Scaling large tool sets: tool search / deferred loading, curating focused tool subsets

### Domain 5: Context Management (15%)

- Context window budgeting (200K standard; 1M on recent frontier models); output token limits
- Prompt caching: prefix-match semantics, render order (tools then system then messages), breakpoints, TTLs; economics (cache reads ~0.1x input price, 5-minute-TTL writes ~1.25x, 1-hour-TTL writes ~2x)
- Cache invalidation pitfalls: timestamps/UUIDs in the prefix, non-deterministic serialization, changing tool sets or models
- Long conversations: compaction/summarization vs. context editing (clearing stale tool results)
- Cross-session persistence: file-based memory
- Cost growth in multi-turn agents and how caching changes the curve

---

## Official Prep Resources (Anthropic)

- Certification registration and exam page (Anthropic Academy): https://anthropic.skilljar.com/claude-certified-architect-foundations-certification/444989
- Partner portal certification page: https://anthropic-partners.skilljar.com/claude-certified-architect-foundations-certification
- Official prep course index (13 free, self-paced courses mapped to the exam domains): https://anthropic-partners.skilljar.com/page/claude-certified-architect-foundations-prep-courses and https://anthropic-partners.skilljar.com/page/claude-certification-exam-prep-courses
  - Building with the Claude API (~8 hours)
  - Introduction to Model Context Protocol
  - Model Context Protocol: Advanced Topics
  - Claude Code in Action
  - Introduction to Agent Skills
- Anthropic documentation: https://platform.claude.com/docs and https://code.claude.com/docs

## Third-Party Prep Resources

- Claude Certification Guide (dedicated to the Architect Foundations exam): https://claudecertificationguide.com/
- Community study guide (PDF/EPUB, 11 knowledge areas): https://github.com/daronyondem/claude-architect-exam-guide
- CertificationPractice practice exams: https://certificationpractice.com/practice-exams/anthropic-claude-certified-architect-foundations and quick facts: https://certificationpractice.com/exam-overviews/anthropic-claude-certified-architect-foundations-quick-facts
- Anthropic Certifications study platform: https://www.anthropiccertifications.com/
- Claude Directory exam overview: https://www.claudedirectory.org/blog/anthropic-claude-certification-program
- Udemy: Claude Certified Architect (CCA-F) - 2026 Exam Prep: https://www.udemy.com/course/certified-claude-architect-masterclass-2026/
- DEV Community deep-dive ("5 Domains, 6 Scenarios"): https://dev.to/aws-builders/the-claude-certified-architect-exam-5-domains-6-scenarios-and-everything-you-need-to-know-4le3
- Exam guide summary: https://claudearchitectcertification.com/exam-guide

---

## How to Use the Practice Test Bank

The companion file `test_bank.md` contains 50 scenario-based practice questions distributed proportionally to the official domain weights, with a full answer key. Note: the official exam uses single-answer multiple choice only; this practice bank additionally includes a minority of multiple-response items (marked "Select TWO" / "Select THREE") to force deeper discrimination between plausible options. Score yourself against the 72% passing threshold (36 of 50) as a rough proxy for the 720/1,000 scaled passing score.
