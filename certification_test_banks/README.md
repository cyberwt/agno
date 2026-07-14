# Claude Certification Test Banks

This folder holds practice test banks and study guides for Anthropic's four Claude certifications. It is a work in progress and an **unofficial** community resource: it is not affiliated with, endorsed by, or sponsored by Anthropic. All questions in these test banks are **original practice material** written against the publicly documented exam blueprints — they are not exam dumps and do not reproduce real exam questions.

## The Four Certifications

Anthropic's certification program launched with the Claude Certified Architect – Foundations exam on March 12, 2026 and grew to four live exams by July 2026. Exams are proctored (delivered via Pearson VUE, with online-proctored and test-center options; early CCA-F sittings were proctored through Skilljar). Foundations exams are 60 questions / 120 minutes with a passing score of 720/1000; the Architect Professional exam is 63 questions / 120 minutes. Retakes are gated at 14/30/90 days with a maximum of 4 attempts per rolling 12 months. Credentials are valid for 12 months. All official Anthropic Academy prep courses are free; only the exam itself costs money.

| Certification | Level | Code | Exam fee | Official page |
|---|---|---|---|---|
| Claude Certified Associate – Foundations | Associate (100-level, business users) | CCAO-F | $99 | https://anthropic-partners.skilljar.com/claude-certified-associate-foundations-certification |
| Claude Certified Developer – Foundations | Developer (200-level, builders) | CCDV-F | $125 | https://anthropic-partners.skilljar.com/claude-certified-developer-foundations-certification |
| Claude Certified Architect – Foundations | Architect (300-level, system design) | CCA-F | $125 (was $99 before June 30, 2026) | https://anthropic.skilljar.com/claude-certified-architect-foundations-access-request |
| Claude Certified Architect – Professional | Architect (Professional, enterprise scale) | CCAR-P | $175 | https://anthropic-partners.skilljar.com/claude-certified-architect-professional-certification |

Note on codes: CCAO-F, CCDV-F, CCA-F, and CCAR-P are the codes used consistently by Anthropic's exam guides and most third-party vendors. A few sites (e.g. CertSafari) label the Architect Foundations exam "CCAR-F" — it is the same exam.

Other official starting points:

- Certification exam prep courses hub (free): https://anthropic-partners.skilljar.com/page/claude-certification-exam-prep-courses
- Certification FAQ: https://anthropic-partners.skilljar.com/page/faq-certifications
- Anthropic Academy free courses (Claude 101, Claude Code in Action, Building with the Claude API, Introduction to MCP, and more): https://anthropic.skilljar.com/
- Pearson VUE exam delivery page: https://www.pearsonvue.com/us/en/anthropic.html

## Folder Layout

Each certification has its own folder containing a study guide and an original test bank:

```
certification_test_banks/
├── README.md                                       # this file
├── claude_certified_associate_foundations/
│   ├── study_guide.md
│   └── test_bank.md
├── claude_certified_developer_foundations/
│   ├── study_guide.md
│   └── test_bank.md
├── claude_certified_architect_foundations/
│   ├── study_guide.md
│   └── test_bank.md
└── claude_certified_architect_professional/
    ├── study_guide.md
    └── test_bank.md
```

## External Practice Resources

Catalog of third-party practice exams, test banks, and study resources surveyed in July 2026. Prices change frequently (especially on Udemy, where courses sell for roughly $10–$20 during sales); treat listed prices as indicative. None of these are affiliated with Anthropic.

### Claude Certified Associate – Foundations (CCAO-F)

The Associate exam opened July 13, 2026, so the third-party ecosystem is still small.

| Resource | URL | Offers | Price | Assessment |
|---|---|---|---|---|
| Tutorials Dojo study guide | https://tutorialsdojo.com/ccao-f-claude-certified-associate-foundations-study-guide/ | Free written study guide covering the CCAO-F domains | Free | Solid domain-by-domain overview from an established cert-prep vendor |
| Tutorials Dojo practice exams | https://portal.tutorialsdojo.com/product/claude-certified-associate-foundations-ccao-f-practice-exams/ | Timed/review/section-based practice modes, explanations, cheat sheets, flashcards, 1-year access | Paid | Highest-quality paid option; Tutorials Dojo has a strong track record from AWS certs |
| Udemy: CCAO-F Practice Tests | https://www.udemy.com/course/claude-associate/ | 360 questions across 6 full-length timed exams, aligned to the July 2026 blueprint | Paid | Good volume; quality varies by instructor as with all Udemy test banks |
| Udemy: CCAO-F Mock Tests | https://www.udemy.com/course/claude-certified-associate-ccao-f-practice-tests/ | Mock exam sets | Paid | Alternative Udemy option; check ratings before buying |
| CertSafari CCAO-F | https://www.certsafari.com/anthropic/claude-certified-associate-foundations | Exam-style practice questions with explanations | Freemium | Large question pools, but a newer site with less reputation history |
| FindSkill.ai exam breakdown | https://findskill.ai/blog/claude-certified-associate-exam-cost-format-domains/ | Free article covering cost, format, and all 7 domains with weights | Free | Useful free orientation to the blueprint |
| Manifold AI Learning prep | https://learn.manifoldailearning.com/services/claude-associate-foundations-prep | Instructor-led prep course | Paid | Course-format alternative for people who prefer guided prep |

### Claude Certified Developer – Foundations (CCDV-F)

The newest technical exam (exam guide v1.0, July 2026); dedicated practice material is thin — the Architect Foundations resources overlap heavily on API, tools/MCP, and Claude Code content.

| Resource | URL | Offers | Price | Assessment |
|---|---|---|---|---|
| Tutorials Dojo study guide | https://tutorialsdojo.com/ccdv-f-claude-certified-developer-foundations-study-guide/ | Free study guide covering the 8 CCDV-F domains (Agents and Workflows, Applications and Integration, Claude Code, Eval/Testing/Debugging, Model Selection, Prompt/Context Engineering, Security, Tools and MCPs) | Free | Best free domain map for this exam |
| Tutorials Dojo practice exams | https://portal.tutorialsdojo.com/product/claude-certified-developer-foundations-ccdv-f-practice-exams/ | Section-based practice tests per domain, explanations, cheat sheets, flashcards, 1-year access | Paid | Currently the only substantial dedicated CCDV-F test bank |
| FlashGenius 4-exam guide | https://flashgenius.net/guides/claude-certifications-the-complete-2026-guide-to-all-four-anthropic-exams | Free guide with realistic practice questions, verified against the CCDV-F Exam Guide v1.0 | Free | Actively maintained and blueprint-verified; good free supplement |
| Cloud Authority prep guide | https://cloud-authority.com/the-complete-prep-guide-to-anthropic-s-claude-certifications-2026 | Deep written guide with domain weights, diagrams, cheat sheets, and high-value distinctions (e.g. Batch API 24h/50%-off tradeoff, streaming, stop_reason handling) | Free | One of the most technically detailed free write-ups; strong on Developer-exam content |

### Claude Certified Architect – Foundations (CCA-F)

The oldest exam and by far the richest third-party ecosystem. Domains: Agentic Architecture & Orchestration (27%), Claude Code Configuration & Workflows (20%), Prompt Engineering & Structured Output (20%), Tool Design & MCP Integration (18%), Context Management & Reliability (15%).

Dedicated prep platforms and test banks:

| Resource | URL | Offers | Price | Assessment |
|---|---|---|---|---|
| Tutorials Dojo practice exams | https://portal.tutorialsdojo.com/courses/claude-certified-architect-foundations-cca-f-practice-exams/ | Full practice exams with 4 training modes, explanations, cheat sheets, flashcards | Paid | Top-tier paid option from a proven vendor |
| Tutorials Dojo free sampler | https://portal.tutorialsdojo.com/product/free-claude-certified-architect-foundations-cca-f-practice-exams-sampler/ | Free sample question set | Free | Best way to gauge Tutorials Dojo quality before buying |
| Tutorials Dojo study guide + eBook | https://tutorialsdojo.com/cca-f-claude-certified-architect-foundations-study-guide/ | Free guide; paid study guide/cheat-sheet eBook (free PDF preview available) | Free / Paid | Concise, blueprint-aligned reference |
| AnthropicCertifications.com | https://www.anthropiccertifications.com/ | 500+ practice questions, 5 full mock exams, 150+ concept knowledge graph, AI tutoring, spaced repetition | Freemium (free to start) | Most feature-rich dedicated platform; independent despite the official-sounding domain name |
| CertificationPractice.com | https://certificationpractice.com/practice-exams/anthropic-claude-certified-architect-foundations | 6 practice exams x 60 questions (360 total), timed and study modes, explanations, analytics | Free | Large free bank with per-question explanations; good exam-condition simulation |
| Claude Certification Guide | https://claudecertificationguide.com/ | 30 lessons, 230+ practice questions, quick (28-q) and full (60-q/120-min) mock exams, hands-on exercises | Free | Well-structured free curriculum across all 5 domains; clear non-affiliation disclaimer |
| ClaudeCertifications.com | https://claudecertifications.com/claude-certified-architect | Free study guide and practice questions | Free | Lighter-weight free alternative |
| ClaudeCertification.com | https://claudecertification.com/ | Free mock exam and study guide | Free | Basic but free mock-exam practice |
| ClaudeCertifiedArchitects.com | https://www.claudecertifiedarchitects.com/ | CCA-F exam prep and practice tests | Freemium | Another dedicated prep site; less documented than the above |
| CertSafari | https://www.certsafari.com/anthropic/claude-certified-architect | 614 exam-style questions with explanations (listed as "CCAR-F") | Freemium | Largest advertised question count; verify quality via free questions first |
| CertStud | https://certstud.com/certifications/anthropic/claude-architect | 300+ free practice questions | Free | Big free pool; explanations less deep than paid banks |
| OpenExamPrep | https://open-exam-prep.com/practice/anthropic-cca-f | 100+ free practice questions plus a free study guide (https://open-exam-prep.com/study-guides/anthropic-cca-f) | Free | Decent free warm-up bank |
| SkillCertPro | https://skillcertpro.com/product/claude-certified-architect-foundations-cca-f-exam-questions/ | Paid CCA-F question sets | Paid (~$20-30 typical for this vendor) | Established budget vendor; historically variable question quality |
| CyberSkill mock exam | https://ccaf.cyberskill.world/ | Free simulated CCA-F exam (agent design, orchestration, tool contracts, failure handling) | Free | Faithful exam-condition simulator |
| FindSkill.ai prep course | https://findskill.ai/degrees/claude-certified-architect-prep/ | 34-lesson structured prep course (first 2 lessons free) plus exam-facts blog | Freemium | Structured course format with diagnostic-first approach |
| ReadRoost sample questions | https://readroo.st/blog/cca-foundations-practice-questions | 12 free practice questions (updated July 2026) | Free | Small but current sampler |

Udemy practice-test courses (all paid, typically $10–$20 on sale; ratings vary — check reviews):

| Course | URL | Offers |
|---|---|---|
| Claude Certified Architect (CCA-F) – 2026 Exam Prep | https://www.udemy.com/course/certified-claude-architect-masterclass-2026/ | Full structured course built domain-by-domain against the official blueprint (course + practice) |
| CCA-F 2026 – 6 Full Practice Tests | https://www.udemy.com/course/claude-certified-architect-cca-f-2026-6-full-practice-test/ | 350+ scenario-based questions: 5 x 60-question tests + 1 x 70-question final |
| Claude Certified Architect Exams – 6 Complete Practice Tests | https://www.udemy.com/course/claude-certified-architect-practice-tests/ | 6 timed exams, 60 questions / 120 minutes each, detailed explanations |
| Anthropic Claude Certified Architect – 3 Full Practice Exams | https://www.udemy.com/course/anthropic-claude-certified-architect-3-full-practice-exams/ | 3 full-length mock exams |
| CLAUDE Certified Architect Foundations [CCAF] EXAMS v2 | https://www.udemy.com/course/new-claude-certified-architect-foundations-cca-f-exams/ | Updated (v2) practice exam sets |
| [CCA-F] Claude Certified Architect Foundations Exams 2026 | https://www.udemy.com/course/claude-certified-architect-foundations-practice-exams/ | Practice exam sets |
| CCA-F Practice Exams (claude-tests) | https://www.udemy.com/course/claude-tests/ | Practice exam sets |
| CCA-F: Foundations Practice Exam | https://www.udemy.com/course/cca-f-claude-certified-architect-foundations-practice-exams/ | Practice exam sets |
| CCA-F Practice Tests | https://www.udemy.com/course/claude-certified-architect-cca-f-practice-tests/ | Practice test sets |
| CCA-F Foundations – Practice Tests | https://www.udemy.com/course/claude-certified-architect-foundations-practice-tests/ | Practice test sets |
| CCAF Practice Tests Exam | https://www.udemy.com/course/ccaf-practice-tests-exam/ | Practice test sets |
| Anthropic Claude Architect Certification Practice Exams 2026 | https://www.udemy.com/course/claude-architect-exam-practice-tests/ | Practice exam sets |
| Claude Certified Architect – Certification Practice Tests | https://www.udemy.com/course/claude-certified-architect-certification-practice-tests/ | Practice test sets |

Free GitHub study repos (all community-maintained, unaffiliated):

| Repo | URL | Offers | Assessment |
|---|---|---|---|
| daronyondem/claude-architect-exam-guide | https://github.com/daronyondem/claude-architect-exam-guide | Comprehensive written study guide (PDF/EPUB releases, CC BY 4.0); deliberately contains no exam-style questions | The most polished community study guide; teaches the knowledge domains |
| timothywarner-org/claude-architect | https://github.com/timothywarner-org/claude-architect | Study materials, code examples, practice scenarios, and community-sourced PRACTICE-QUESTIONS.md covering all 5 domains | Strong hands-on companion with doc-grounded answer explanations |
| paullarionov/claude-certified-architect | https://github.com/paullarionov/claude-certified-architect | Study guide (markdown + PDF, multiple languages); source of the community question set reused elsewhere | Good reference guide |
| hamzafarooq/claude-certified-architect | https://github.com/hamzafarooq/claude-certified-architect | Practice exam, domain cheat sheets, sample questions | Compact practice + cheat-sheet combo |
| Neerajkr7/cca-foundations-exam-practice | https://github.com/Neerajkr7/cca-foundations-exam-practice | Free open-source mock exam: 100 scenario-based questions, fully offline, no API key | Best free offline mock in repo form |
| OlivierAlter/Claude-Certified-Architect-Foundations-Certification-Exam | https://github.com/OlivierAlter/Claude-Certified-Architect-Foundations-Certification-Exam | 77 scenario-based questions plus an interactive Claude Code skill | Novel interactive-practice approach |
| zasmail/cca-prep | https://github.com/zasmail/cca-prep | Hands-on learning system, modular by domain with starter/intermediate/advanced tiers | Best for learning by building rather than quizzing |
| avidevelops/claude-architect-exam-prep | https://github.com/avidevelops/claude-architect-exam-prep | Scenario-based MCQ walkthroughs (agentic architecture, orchestration, context management) | Question-analysis format; useful for reasoning practice |
| dnacenta/claude-certified-architect | https://github.com/dnacenta/claude-certified-architect | Unofficial study guide | Additional guide option |
| kkaminsk/ClaudeStudyGuide | https://github.com/kkaminsk/ClaudeStudyGuide | Personal study materials | Informal notes |

Notable free articles and write-ups (CCA-F):

- Rick Hightower, "Claude Certified Architect: The Complete Guide to Passing the CCA Foundations Exam" (Towards AI): https://pub.towardsai.net/claude-certified-architect-the-complete-guide-to-passing-the-cca-foundations-exam-9665ce7342a8
- "The Complete Claude Architect Study Guide (With Code and Tutor Prompts)" (Data Science Collective, Medium): https://medium.com/data-science-collective/the-complete-claude-architect-study-guide-with-code-and-tutor-prompts-01f524e95c92
- Sathish Raju, "The Claude Certified Architect Exam: A Practical Guide with Real Code": https://medium.com/@sathishkraju/the-claude-certified-architect-exam-a-practical-guide-with-real-code-d01e123238ac
- JingleMind.Dev, "CCA-F Exam Study Notes": https://medium.com/@jinglemind.dev/claude-certified-architect-foundations-exam-study-notes-edfe87354236
- Nayan Paul, "How I Got Claude Certified in 90 Minutes": https://medium.com/@nayan.j.paul/how-i-got-claude-certified-in-90-minutes-and-how-you-can-too-69ba82b2f736
- DEV Community, "The Claude Certified Architect Exam: 5 Domains, 6 Scenarios, and Everything You Need to Know": https://dev.to/aws-builders/the-claude-certified-architect-exam-5-domains-6-scenarios-and-everything-you-need-to-know-4le3
- Zen van Riel, "Claude Certified Architect: Anthropic's First Official Certification": https://zenvanriel.com/ai-engineer-blog/claude-certified-architect-anthropic-certification-guide/
- FindSkill.ai, "Claude Certified Architect Exam: Cost, Format, Pass Rate (2026)": https://findskill.ai/blog/claude-certified-architect-exam-cost-format-pass-rate/
- aiarch.dev, "Anthropic certification: the Claude (CCA-F) credential, explained": https://aiarch.dev/anthropic-certification
- LowCode Agency, "Claude CCA-F Certification Guide": https://www.lowcode.agency/blog/how-to-become-claude-certified-architect

### Claude Certified Architect – Professional (CCAR-P)

63 questions / 120 minutes / $175; 7 domains led by Integration (19%), Solution Design (17%), and Evaluation (16%). No hard prerequisite, but 3+ years of architecture experience and 6+ months of production LLM work are recommended.

| Resource | URL | Offers | Price | Assessment |
|---|---|---|---|---|
| Tutorials Dojo study guide | https://tutorialsdojo.com/ccar-p-claude-certified-architect-professional-study-guide/ | Free study guide covering solution architecture, RAG, evaluation, governance, enterprise integration | Free | Best free CCAR-P domain reference |
| Tutorials Dojo practice exams | https://portal.tutorialsdojo.com/product/claude-certified-architect-professional-ccar-p-practice-exams/ | Practice exams with 4 training modes, explanations, cheat sheets, flashcards, Q&A board | Paid | Only major dedicated CCAR-P test bank as of July 2026 |
| FlashGenius interactive exam guide | https://flashgenius.net/guides/claude-certified-architect-professional-ccar-p-2026-interactive-guide | Free interactive guide with domain breakdown and practice questions | Free | Current and blueprint-aligned |
| FindSkill.ai exam breakdown | https://findskill.ai/blog/claude-certified-architect-professional-exam/ | Free article: cost, format, all 7 domains with weights | Free | Quick free orientation |
| Manifold AI Learning prep | https://learn.manifoldailearning.com/services/claude-architect-professional-prep | Instructor-led prep course | Paid | Guided-course option for the Professional tier |

### General Resources (All Four Exams)

| Resource | URL | Offers | Price |
|---|---|---|---|
| FlashGenius: Complete 2026 Guide to All Four Anthropic Exams | https://flashgenius.net/guides/claude-certifications-the-complete-2026-guide-to-all-four-anthropic-exams | Cost/domain/difficulty comparison of all 4 exams, free training paths, practice questions; updated July 2026 | Free |
| Cloud Authority: Complete Prep Guide (2026) | https://cloud-authority.com/the-complete-prep-guide-to-anthropic-s-claude-certifications-2026 | All four tracks: domains, weights, gotchas, prep path, diagrams, cheat sheets | Free |
| Claude Directory: certification program overview | https://www.claudedirectory.org/blog/anthropic-claude-certification-program | Program history, exam logistics, prep pointers | Free |
| Roan Brasil Monteiro (Medium): The Complete Guide to Anthropic's Claude Certifications | https://medium.com/@roanmonteiro/the-complete-guide-to-anthropics-claude-certifications-the-4-exams-the-prerequisite-that-blocks-4d1f743bc5c4 | All 4 exams, prerequisites, per-exam passing strategies | Free |
| FilledVaccum (Medium): Claude & Anthropic Certifications in 2026 | https://medium.com/@learningswapnil247/claude-anthropic-certifications-in-2026-the-complete-free-guide-to-every-course-the-claude-a9afc008d055 | Every free course plus the certification path | Free |
| Datrick: Claude Certifications 2026 | https://datrick.com/claude-certifications | Exams, costs, and certification paths overview | Free |
| Geeky Gadgets: Claude Certification Guide | https://www.geeky-gadgets.com/claude-certification-guide/ | News-style overview of the 2026 exams | Free |
| Pearson VUE: Claude Certification Program | https://www.pearsonvue.com/us/en/anthropic.html | Official exam registration, delivery options, retake policy | Exam fees only |

Not available as of July 2026: Whizlabs and ExamTopics have no Claude certification content.

## How to Use These Test Banks

1. Start with the official free prep course for your exam on Anthropic Academy (links above) and read the official exam guide to internalize the domains and their weights.
2. Read the `study_guide.md` in the relevant cert folder here, then work through `test_bank.md` untimed in study mode — read every explanation, including for questions you got right.
3. Score yourself by domain and go back to the official docs (Claude API, tool use, MCP spec, Claude Code docs, "Building Effective Agents") for any domain below roughly 80 percent.
4. Take at least one full-length timed simulation under exam conditions (60 questions in 120 minutes; no notes, no AI assistance) using this test bank or one of the external mocks above before booking.
5. Treat all practice questions — ours and third-party — as training material, not predictions of real exam items. If a source promises "real exam questions," avoid it: using dumps violates the exam agreement and can void your certification.
