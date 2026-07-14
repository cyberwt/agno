# Claude Certified Architect – Foundations (CCAR-F) Study Guide

**Sources of truth for all exam facts in this guide:**

- Official certification page (Anthropic Academy, partner portal): https://anthropic-partners.skilljar.com/claude-certified-architect-foundations-certification (public login: https://anthropic.skilljar.com/claude-certified-architect-foundations-certification)
- Official Exam Guide PDF, Version 1.0, Effective July 2026: https://everpath-course-content.s3-accelerate.amazonaws.com/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1783542750/Claude+Certified+Architect+%E2%80%93+Foundations+Exam+Guide.pdf
- Official earlier-edition Certification Exam Guide PDF: https://everpath-course-content.s3-accelerate.amazonaws.com/instructor/8lsy243ftffjjy1cx9lm3o2bw/public/1773274827/Claude+Certified+Architect+%E2%80%93+Foundations+Certification+Exam+Guide.pdf
- Official FAQ PDF: https://everpath-course-content.s3-accelerate.amazonaws.com/instructor/8lsy243ftffjjy1cx9lm3o2bw/public/1773276532/Claude+Certified+Architect+-+Foundations+(CCA-F)+FAQs+(1).pdf

Every exam fact below was verified against these official documents. Where the official materials do not state a fact, this guide says "Not published."

---

## What the Certification Validates

Per the official exam guide: the Claude Certified Architect – Foundations certification validates that practitioners can make informed decisions about tradeoffs when implementing real-world solutions with Claude. The exam tests foundational knowledge across **Claude Code, the Claude Agent SDK, the Claude API, and Model Context Protocol (MCP)** — the core technologies used to build production-grade applications with Claude. Questions are grounded in realistic scenarios drawn from actual customer use cases, and candidates must demonstrate practical judgment about architecture, configuration, and tradeoffs in production deployments.

## Exam Overview

| Attribute | Detail | Source |
|---|---|---|
| Credential | Claude Certified Architect – Foundations | Exam Guide v1.0 |
| Exam code | CCAR-F (the program's FAQ and marketing materials abbreviate the certification as "CCA-F") | Exam Guide v1.0; FAQ |
| Level | ~301-level technical exam | FAQ |
| Number of items | 60 | Exam Guide v1.0 |
| Item format | Multiple-choice and multiple-response items; each item states how many responses to select. (The earlier-edition guide described an all-multiple-choice format with one correct answer and three distractors; v1.0 supersedes it.) | Exam Guide v1.0 |
| Exam structure | Scenario-based: 4 scenarios presented per sitting, drawn at random from a published bank of 6 | Exam Guide v1.0 |
| Time limit | 120 minutes | Exam Guide v1.0 |
| Total seat time | Not published | — |
| Delivery | Proctored: online proctored and/or test center, per program policy. The program FAQ names ProctorFree as the proctoring partner | Exam Guide v1.0; FAQ |
| Passing score | Scaled score of 720 on a scale of 100–1,000 | Exam Guide v1.0 |
| Scoring rules | Unanswered questions scored as incorrect; no penalty for guessing; scaled scoring equates difficulty across exam forms | Exam Guide (earlier edition) |
| Result reporting | Pass/fail with scaled score (100–1,000), plus percent-correct by domain on the score report | Exam Guide v1.0 |
| Exam fee | $125 USD (Exam Guide v1.0). The earlier FAQ listed $99, and notes some participants may have a promo code through their partner organization | Exam Guide v1.0; FAQ |
| Attempts | One attempt permitted (per FAQ) | FAQ |
| Credential validity | 12 months from the date the credential is awarded | Exam Guide v1.0 |
| Badge | Passing candidates receive a shareable digital badge (LinkedIn) | FAQ |
| Availability | Offered first through the Claude Partner Network; planned to be available to the general public | FAQ |
| Prerequisites | No formal prerequisite. Recommended: completion of the 200-level Anthropic Academy courses, working familiarity with the Claude Agent SDK, and having built solutions with Claude Code, the Agent SDK, the Anthropic API, and MCP | FAQ |

**Intended audience (official):** a solution architect who designs and implements production applications with Claude, typically with **6+ months of practical experience** building with Claude APIs, the Agent SDK, Claude Code, and MCP. Hands-on experience expected in: agentic applications with the Agent SDK (multi-agent orchestration, subagent delegation, tool integration, lifecycle hooks); configuring Claude Code for team workflows (CLAUDE.md, Agent Skills, MCP servers, plan mode); designing MCP tool and resource interfaces; engineering prompts for reliable structured output (JSON schemas, few-shot, extraction patterns); managing context windows across long documents, multi-turn conversations, and multi-agent handoffs; integrating Claude into CI/CD pipelines; and making sound escalation and reliability decisions (error handling, human-in-the-loop, self-evaluation patterns).

---

## Official Exam Blueprint (Domains and Weights)

From the Exam Guide v1.0 content outline. Weights indicate the approximate proportion of scored items drawn from each domain.

| # | Content Domain | Weight |
|---|---|---:|
| 1 | Agentic Architecture & Orchestration | 27% |
| 2 | Tool Design & MCP Integration | 18% |
| 3 | Claude Code Configuration & Workflows | 20% |
| 4 | Prompt Engineering & Structured Output | 20% |
| 5 | Context Management & Reliability | 15% |
| | **Total** | **100%** |

### Domain 1: Agentic Architecture & Orchestration (27%)

Official task statements (Exam Guide v1.0):

- **1.1 Design and implement agentic loops** — the loop lifecycle (inspect `stop_reason`: continue on `"tool_use"`, terminate on `"end_turn"`); appending tool results to conversation history between iterations; model-driven decision-making vs. pre-configured decision trees; anti-patterns (parsing natural-language completion signals, arbitrary iteration caps as the primary stop, checking for assistant text as a completion indicator)
- **1.2 Orchestrate multi-agent systems with coordinator-subagent patterns** — hub-and-spoke coordination; subagents run with isolated context (no automatic inheritance of the coordinator's history); dynamic subagent selection; scope partitioning to minimize duplication; iterative refinement loops; routing all subagent communication through the coordinator for observability and error handling
- **1.3 Configure subagent invocation, context passing, and spawning** — the Task tool (and `allowedTools` including "Task"); explicitly passing prior findings into subagent prompts; structured formats that preserve attribution; spawning parallel subagents via multiple Task calls in a single response; goal-and-criteria coordinator prompts over step-by-step scripts
- **1.4 Implement multi-step workflows with enforcement and handoff patterns** — programmatic enforcement (hooks, prerequisite gates) vs. prompt-based guidance; blocking downstream tool calls until prerequisites complete (e.g., no `process_refund` before verified `get_customer`); structured handoff summaries for human escalation
- **1.5 Apply Agent SDK hooks for tool call interception and data normalization** — PostToolUse-style hooks to transform/normalize tool results; interception hooks that block policy-violating actions (e.g., refunds above a threshold); hooks for deterministic guarantees vs. prompts for probabilistic compliance
- **1.6 Design task decomposition strategies** — fixed prompt chaining vs. dynamic adaptive decomposition; per-file analysis plus cross-file integration passes; adaptive plans for open-ended tasks
- **1.7 Manage session state, resumption, and forking** — `--resume` for named sessions; `fork_session` for divergent exploration from a shared baseline; when to start fresh with a structured summary instead of resuming with stale tool results

### Domain 2: Tool Design & MCP Integration (18%)

Topics derived from the official scenario descriptions and target-candidate profile (detailed task statements are in the full official guide): designing MCP tool and resource interfaces for backend systems (e.g., `get_customer`, `lookup_order`, `process_refund`, `escalate_to_human`); tool schema and description quality; tool error handling; the Agent SDK's built-in tools (Read, Write, Bash, Grep, Glob) alongside MCP servers; integrating MCP servers into agents and Claude Code.

### Domain 3: Claude Code Configuration & Workflows (20%)

Topics derived from the official scenarios and target-candidate profile: configuring Claude Code for team workflows with CLAUDE.md files; custom slash commands; Agent Skills; MCP server integrations; plan mode vs. direct execution; integrating Claude Code into CI/CD pipelines for automated code review, test generation, and pull-request feedback.

### Domain 4: Prompt Engineering & Structured Output (20%)

Topics derived from the official scenarios and target-candidate profile: engineering prompts that produce reliable structured output; JSON schema validation; few-shot examples and extraction patterns; designing prompts for actionable CI review feedback that minimizes false positives; handling edge cases gracefully in extraction systems that integrate with downstream systems.

### Domain 5: Context Management & Reliability (15%)

Topics derived from the official scenarios and target-candidate profile: managing context windows across long documents, multi-turn conversations, and multi-agent handoffs; escalation and reliability decisions including error handling, human-in-the-loop workflows, and self-evaluation patterns.

---

## The Six Official Exam Scenarios

Each sitting presents 4 of these 6 scenarios (chosen at random), and questions are framed within them:

1. **Customer Support Resolution Agent** — Agent SDK agent handling high-ambiguity requests (returns, billing disputes, account issues) via custom MCP tools (`get_customer`, `lookup_order`, `process_refund`, `escalate_to_human`); target 80%+ first-contact resolution while knowing when to escalate. Primary domains: 1, 2, 5.
2. **Code Generation with Claude Code** — Claude Code for code generation, refactoring, debugging, documentation; custom slash commands, CLAUDE.md configurations, plan mode vs. direct execution. Primary domains: 3, 5.
3. **Multi-Agent Research System** — Agent SDK coordinator delegating to specialized subagents (web search, document analysis, synthesis, report generation) to produce comprehensive cited reports. Primary domains: 1, 2, 5.
4. **Developer Productivity with Claude** — Agent SDK tools helping engineers explore unfamiliar codebases, understand legacy systems, generate boilerplate, automate repetitive tasks; built-in tools (Read, Write, Bash, Grep, Glob) plus MCP servers. Primary domains: 2, 3, 1.
5. **Claude Code for Continuous Integration** — Claude Code in CI/CD for automated code review, test generation, and PR feedback; prompts that give actionable feedback and minimize false positives. Primary domains: 3, 4.
6. **Structured Data Extraction** — extracting information from unstructured documents, validating output with JSON schemas, handling edge cases, integrating with downstream systems. Primary domains: 4, 5.

---

## Official Prep Resources (Anthropic)

- Registration and certification page: https://anthropic-partners.skilljar.com/claude-certified-architect-foundations-certification (or https://anthropic.skilljar.com/claude-certified-architect-foundations-certification via standard login)
- Official practice exam (Anthropic Academy; the FAQ recommends scoring above 900/1,000 on it before sitting the certification exam): https://anthropic.skilljar.com/anthropic-certification-practice-exam
- Official exam guide PDFs (linked at the top of this document)
- Anthropic Academy prep course indexes: https://anthropic-partners.skilljar.com/page/claude-certified-architect-foundations-prep-courses and https://anthropic-partners.skilljar.com/page/claude-certification-exam-prep-courses (free self-paced courses including Building with the Claude API, Introduction to Model Context Protocol, Model Context Protocol: Advanced Topics, Claude Code in Action, and Introduction to Agent Skills)
- Anthropic documentation: https://platform.claude.com/docs and https://code.claude.com/docs
- Support: academy-support@mail.anthropic.com

## Third-Party Prep Resources (unofficial)

- Claude Certification Guide: https://claudecertificationguide.com/
- Community study guide (PDF/EPUB): https://github.com/daronyondem/claude-architect-exam-guide
- CertificationPractice practice exams: https://certificationpractice.com/practice-exams/anthropic-claude-certified-architect-foundations
- Anthropic Certifications study platform: https://www.anthropiccertifications.com/
- Claude Directory overview: https://www.claudedirectory.org/blog/anthropic-claude-certification-program
- Udemy: Claude Certified Architect (CCA-F) - 2026 Exam Prep: https://www.udemy.com/course/certified-claude-architect-masterclass-2026/

---

## How to Use the Practice Test Bank

The companion file `test_bank.md` contains 50 scenario-based practice questions grouped by the five official blueprint domains, with counts proportional to the official weights (14 / 9 / 10 / 10 / 7). Matching the official v1.0 item format, most items are single-answer multiple choice and roughly 20% are multiple-response items that state how many responses to select. Score yourself against 72% (36 of 50) as a rough proxy for the official 720/1,000 scaled passing score; the official FAQ additionally recommends exceeding 900/1,000 on Anthropic's own practice exam before scheduling the real exam.
