# Claude Certified Developer - Foundations (CCDV-F) Study Guide

A concise study guide for Anthropic's **Claude Certified Developer - Foundations** certification exam.

> **Source of truth:** The official certification page is
> https://anthropic-partners.skilljar.com/claude-certified-developer-foundations-certification
> and the authoritative reference for all exam facts is the official
> **Claude Certified Developer - Foundations Exam Guide** (Version 1.0, effective July 2026, exam code CCDV-F):
> https://everpath-course-content.s3-accelerate.amazonaws.com/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1783542875/Claude+Certified+Developer+%E2%80%93+Foundations+Exam+Guide.pdf
>
> Every exam fact in this guide (format, item count, duration, passing score, fee, and the domain blueprint with weights) was taken directly from that exam guide. Where a detail is not stated in official material, this guide says "Not published" rather than guessing. Note: some third-party sources report 60 questions for this exam; the official exam guide states 53 items, which is what this guide uses.

---

## Exam Overview

| Attribute | Detail |
|---|---|
| Credential | Claude Certified Developer - Foundations |
| Exam code | CCDV-F |
| Number of items | 53 (per the official exam guide) |
| Item format | Multiple-choice and multiple-response; each item states how many responses to select |
| Time limit | 120 minutes (total seat time including check-in: Not published) |
| Delivery | Proctored: online proctored and/or test center, per program policy (delivered via Pearson VUE) |
| Passing score | Scaled score of 720 on a scale of 100-1,000 (criterion-referenced) |
| Exam fee | $125 USD (partner-tier discounts may apply per the certification page) |
| Validity period | 12 months from the date the credential is awarded |
| Result reporting | Pass/fail with scaled score, plus percent-correct by domain |
| Prerequisites | No mandatory prerequisites or courses (per the exam guide); the Partner Academy certification page notes registration there requires a Claude Partner Network email address |
| Retake policy | Not published |

**Target audience:** Technical professionals who build, integrate, and ship production-grade AI applications, agents, and workflows with Claude — AI/ML engineers, technical leads, and senior software engineers. Recommended experience: 1-5 years of software engineering, at least 6 months hands-on with Claude or comparable LLM systems, proficiency in Python and/or TypeScript, fluency with REST APIs and CLI tools, and a working understanding of LLM fundamentals, agents, context management, and MCP.

---

## Exam Domains and Weights

From the official CCDV-F exam guide content outline (blueprint):

| # | Domain | Weight |
|---|--------|--------|
| 1 | Agents and Workflows | 14.7% |
| 2 | Applications and Integration | 33.1% |
| 3 | Claude Code | 3.1% |
| 4 | Eval, Testing, and Debugging | 2.6% |
| 5 | Model Selection and Optimization | 16.8% |
| 6 | Prompt and Context Engineering | 11.0% |
| 7 | Security and Safety | 8.1% |
| 8 | Tools and MCPs | 10.6% |

### Domain 1: Agents and Workflows (14.7%)

- **Agent Architecture (4.5%)** — Workflow vs. agent decision criteria; manager/supervisor hierarchies; role of subagents in improving task execution.
- **Agent Construction with Claude (5.3%)** — Claude Agent SDK; custom agent loops and harnesses; managed agent deployment models (self-hosted vs. Anthropic-hosted); hooks for deterministic actions.
- **Agent Patterns and Frameworks (4.9%)** — Tool-use loops, subagents, memory, context-window management; agentic abstraction frameworks (e.g., Strands, LangGraph, PydanticAI).

Key topics: when a deterministic workflow beats an open-ended agent; the tool-use loop (call model, execute tools, return results, repeat until the model stops requesting tools); subagents for context isolation and parallelism; the difference between the Agent SDK (full Claude Code harness with built-in tools) and the API tool runner (loop over your own tools).

### Domain 2: Applications and Integration (33.1%) — the heaviest domain

- **Understanding Requirements (3.4%)** — Functional and infrastructure requirements from business needs.
- **Systems Life Cycle (2.8%)** — SDLC concepts for developing, operating, and maintaining systems.
- **Claude API Mechanics (6.8%)** — Messages API structure, tools, streaming, vision, thinking, prompt caching, third-party platforms (Bedrock/Vertex), Batch API, realtime vs. batch tradeoffs.
- **Software Engineering Foundations (7.4%)** — REST, JSON, async programming, version control, code review, refactoring.
- **Claude Application Design (8.6%)** — How Claude interprets instructions across surfaces (Claude Code, Desktop, claude.ai, API, SDKs); content boundaries; schema design; session hygiene; plugin management.
- **Configuration Management (4.1%)** — CLAUDE.md files, settings.json, model version pinning, prompt versioning, plugin dependencies.

Key topics: required Messages API parameters (`model`, `max_tokens`, `messages`) and headers (`x-api-key`, `anthropic-version`, `content-type`); the API is stateless — send full conversation history; response `content` is an array of typed blocks; `stop_reason` values (`end_turn`, `max_tokens`, `tool_use`, `stop_sequence`, `pause_turn`, `refusal`); SSE streaming event sequence (`message_start`, `content_block_start`, `content_block_delta`, `content_block_stop`, `message_delta`, `message_stop`); Batch API (asynchronous, 50% discount, results keyed by `custom_id`); vision via image content blocks (base64, URL, or Files API); error codes and SDK retry behavior (429/5xx retried with exponential backoff; 4xx not retried).

### Domain 3: Claude Code (3.1%)

- **Claude Code Operation (3.1%)** — Core components (Rules, Skills, Commands, Agents, Agent Memory); session management; built-in and custom slash commands; headless mode; streaming mode; auto-mode; CLAUDE.md hierarchy; repository initialization; settings.json configuration.

Key topics: CLAUDE.md as persistent project instructions (hierarchical: enterprise/user/project/directory); `claude -p` headless mode for CI and scripting; hooks configured in settings.json.

### Domain 4: Eval, Testing, and Debugging (2.6%)

- **Debugging and Error Handling (2.6%)** — Error type identification; recovery strategy selection; trace analysis to identify failure modes; isolating problems between the integration layer and model output.

Key topics: reading traces to distinguish "my code built a bad request / mishandled the response" from "the model produced a wrong output"; retryable vs. non-retryable errors; validating structured output.

### Domain 5: Model Selection and Optimization (16.8%)

- **LLM Fundamentals (5.2%)** — Tokens, context windows, sampling, non-determinism, next-token generation; model options (fast mode, extended/adaptive thinking, effort levels); zero-shot, single-shot, multi-shot prompting.
- **Technical Fundamentals (6.1%)** — SDKs wrapping REST APIs, websockets, basic engineering practices.
- **Model Selection and Tradeoffs (2.7%)** — Opus vs. Sonnet vs. Haiku use cases; quality/latency/cost tradeoffs; breaking behavior changes across model releases.
- **Cost and Token Management (2.8%)** — Token usage tracking, cost modeling, prompt caching and cache checkpointing.

Key topics: Opus = most capable (complex reasoning, long-horizon agents), Sonnet = balanced speed/intelligence for production workloads, Haiku = fastest and cheapest for simple high-volume tasks; prompt caching is a prefix match (stable content first, `cache_control` breakpoints, cache reads ~0.1x input price, writes ~1.25x); verify caching via `usage.cache_read_input_tokens`; count tokens with the `count_tokens` endpoint (model-specific — never tiktoken); `max_tokens` caps output, and input + output must fit the context window; pin model versions in production.

### Domain 6: Prompt and Context Engineering (11.0%)

- **Context Engineering (3.8%)** — Context window management; preventing context drift and bloat (tool output pruning, compaction); context isolation via subagents or multi-step workflows.
- **Prompt Engineering (4.6%)** — Instruction clarity; few-shot examples; system vs. user placement; output constraints; prompt placement across components; iterative refinement; input sanitization.
- **Output Handling (2.6%)** — Structured output patterns; response validation; defensive parsing; skepticism toward confident output.

Key topics: XML tags to delimit document/data sections; multishot (few-shot) examples to lock in format; chain-of-thought / extended thinking for complex reasoning; role and behavioral rules in the system prompt, task data in user messages; structured outputs (JSON schema) plus defensive parsing and validation.

### Domain 7: Security and Safety (8.1%)

- **AI Application Security (3.2%)** — Prompt injection awareness and mitigation; jailbreak defense; untrusted input handling; data leakage prevention; PII handling; authN/authZ.
- **Guardrails and Safe Deployment (2.3%)** — Content policy, guardrail layering, secure-by-design, least privilege.
- **Claude Hooks (1.0%)** — Hooks as deterministic guardrails preventing destructive actions.
- **Identity, Secrets, and Key Management (1.6%)** — Managing secrets and API keys across dev and production; identity validation; access monitoring.

Key topics: treat tool results and retrieved content as untrusted input (prompt injection vector); layer guardrails (input validation, output filtering, human approval for destructive actions); API keys in environment variables or secret managers — never in code, prompts, or client-side apps; hooks run deterministic code (e.g., block dangerous bash commands) that the model cannot override.

### Domain 8: Tools and MCPs (10.6%)

- **Tool Implementation (4.4%)** — Tool use and function calling; tool description writing; error handling; usage patterns (agentic harness dispatch, client-side vs. server-side tools, approval patterns); tool set construction.
- **MCP Server Development (2.1%)** — Server authoring, deployment, integration; MCP resources, tools, and prompts; communication patterns (stdio, sockets/HTTP, client vs. server).
- **Agentic Customization (4.1%)** — Tradeoffs among built-in tools, custom tools, Skills, and MCPs.

Key topics: tool definitions require `name`, `description`, `input_schema` (JSON Schema); Claude decides tool use from descriptions — write them prescriptively; `tool_use` blocks come back with `stop_reason: "tool_use"`; return `tool_result` blocks (matching `tool_use_id`) in a user message, with `is_error: true` for failures; parallel tool calls return all results in a single user message; `tool_choice` options (`auto`, `any`, `tool`, `none`); MCP standardizes connections to external systems via three primitives (tools, resources, prompts) over stdio or HTTP transports.

---

## Official Prep Resources

| Resource | Link |
|---|---|
| Official certification page (source of truth) | https://anthropic-partners.skilljar.com/claude-certified-developer-foundations-certification |
| Official CCDV-F Exam Guide (PDF, v1.0 July 2026) | https://everpath-course-content.s3-accelerate.amazonaws.com/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1783542875/Claude+Certified+Developer+%E2%80%93+Foundations+Exam+Guide.pdf |
| Claude Certified Developer - Foundations Prep Course (Skilljar) | https://anthropic-partners.skilljar.com/path/claude-certified-developer-foundations |
| Certifications FAQ (Partner Academy) | https://anthropic-partners.skilljar.com/page/faq-certifications |
| Anthropic Courses (Claude 101, Building with the Claude API) | https://anthropic.skilljar.com/ |
| Pearson VUE - Claude Certification Program | https://www.pearsonvue.com/us/en/anthropic.html |
| Claude API documentation | https://platform.claude.com/docs/ |
| Claude Code documentation | https://code.claude.com/docs/ |
| Model Context Protocol documentation | https://modelcontextprotocol.io/ |

## Third-Party Prep Resources

| Resource | Link |
|---|---|
| Tutorials Dojo CCDV-F Study Guide | https://tutorialsdojo.com/ccdv-f-claude-certified-developer-foundations-study-guide/ |
| Tutorials Dojo CCDV-F Practice Exams | https://portal.tutorialsdojo.com/product/claude-certified-developer-foundations-ccdv-f-practice-exams/ |
| Cloud Authority - Complete Prep Guide to Claude Certifications (2026) | https://cloud-authority.com/the-complete-prep-guide-to-anthropic-s-claude-certifications-2026 |
| Datrick - Claude Certified Developer Foundations Guide | https://datrick.com/claude-certified-developer-foundations |
| FlashGenius - Claude Certifications: The Complete 2026 Guide | https://flashgenius.net/guides/claude-certifications-the-complete-2026-guide-to-all-four-anthropic-exams |

---

## Study Tips

1. **Weight your time like the blueprint.** Applications and Integration (33.1%) plus Model Selection and Optimization (16.8%) are half the exam. Claude Code (3.1%) and Eval/Testing/Debugging (2.6%) together are barely two questions' worth per 50.
2. **Build something.** The exam targets hands-on developers — implement a tool-use loop, enable prompt caching and verify hits in `usage`, run a batch job, and wire up one MCP server before test day.
3. **Know the wire format.** Request/response shapes (content blocks, `stop_reason`, streaming events, `tool_result` semantics) are heavily testable.
4. **Practice the tradeoff questions.** Opus/Sonnet/Haiku, realtime vs. batch, built-in tool vs. custom tool vs. Skill vs. MCP, workflow vs. agent — most scenario stems reduce to a cost/latency/capability/control tradeoff.
5. **Use the practice bank.** See `test_bank.md` in this directory for 50 exam-style questions distributed per the official domain weights.
