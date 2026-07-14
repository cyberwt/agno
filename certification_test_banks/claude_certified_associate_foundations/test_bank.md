# CCAO-F Practice Test Bank

Claude Certified Associate – Foundations (CCAO-F) practice questions.
50 questions distributed proportionally to the official exam blueprint weights.
Question types match the real exam: multiple-choice (one best answer) and
multiple-response (the stem states how many responses to select).

| Domain | Blueprint weight | Questions |
|---|---|---|
| 1. Prompting and Task Execution | 14% | Q1–Q7 (7) |
| 2. Output Evaluation and Validation | 21% | Q8–Q18 (11) |
| 3. Product and Model Selection | 12% | Q19–Q24 (6) |
| 4. Workflow Integration and Solution Design | 16% | Q25–Q32 (8) |
| 5. Configuration and Knowledge Management | 12% | Q33–Q38 (6) |
| 6. Governance, Risk, and Responsible Use | 15% | Q39–Q45 (7) |
| 7. Troubleshooting and Optimization | 10% | Q46–Q50 (5) |

The answer key with explanations is at the end of this document.

---

## Domain 1: Prompting and Task Execution (Q1–Q7)

**Q1.** A marketing coordinator asks Claude, "Write a product announcement," and receives a
generic draft that does not match the company's voice or the launch details. Which change to
the prompt would most improve the next draft?

- A. Ask Claude to try again and be more creative.
- B. Add the target audience, key product details, desired tone, and required length to the prompt.
- C. Repeat the same prompt in a new conversation to get a different random result.
- D. Ask Claude to write ten versions so at least one is likely to be usable.

**Q2.** An operations lead needs Claude's help producing a quarterly business review: gather
themes from 20 team status reports, identify risks, and draft an executive summary with
recommendations. Which approach best applies task decomposition?

- A. Paste all 20 reports with the instruction "Write my quarterly business review."
- B. Ask Claude to define what a quarterly business review is before starting.
- C. Work in stages: first extract themes and risks from the reports, review that output, then ask Claude to draft the summary and recommendations from the validated themes.
- D. Ask Claude to write the executive summary first, then find evidence in the reports that supports it.

**Q3.** Claude produces a customer email draft that is accurate but far too formal for the
company's conversational brand voice. What is the most effective way to iterate?

- A. Start a new conversation and hope the tone is different.
- B. Reply "Make it better" and regenerate until the tone changes.
- C. Reply with specific feedback, for example: "Keep the content, but rewrite in a warmer, conversational tone — short sentences, first person, no corporate jargon — like this example: ..."
- D. Manually rewrite the email yourself, since tone cannot be controlled through prompting.

**Q4.** A consultant is writing a prompt asking Claude to produce the first draft of a client
proposal. Which TWO elements are most likely to improve the quality of the draft? (Select TWO.)

- A. Context about the client, the engagement, and the goal of the proposal.
- B. A description of the required structure and format, with an example of a past proposal to emulate.
- C. An instruction telling Claude the work is extremely urgent.
- D. Writing the entire prompt in capital letters for emphasis.
- E. Asking Claude to confirm it is confident before it begins.
- F. Repeating the main request three times so Claude does not forget it.

**Q5.** A product manager wants to use Claude for two tasks: (1) generating a wide range of
naming ideas for a new feature, and (2) determining which of three vendor quotes offers the
best value. How should the prompting strategy differ between the tasks?

- A. Use identical prompts, since Claude adapts automatically to any task.
- B. For naming, ask for many diverse options and defer judgment; for the vendor analysis, provide the quotes and evaluation criteria and ask for a structured comparison with reasoning.
- C. For naming, ask for the single best name; for the vendor analysis, ask for as many opinions as possible.
- D. For both tasks, ask Claude to respond in exactly three bullet points to keep outputs consistent.

**Q6.** A communications specialist needs Claude to draft social posts that match the company's
established house style. Previous attempts have drifted from that style. What is the most
reliable prompting technique to fix this?

- A. Include two or three examples of approved past posts in the prompt and ask Claude to match their style.
- B. Tell Claude to "write in our house style" without further detail.
- C. Ask Claude to search the web for the company's social accounts.
- D. Lower the length limit so there is less room for style drift.

**Q7.** A project manager receives a vague request from a stakeholder: "Get Claude to analyze
our onboarding." Before running a long analysis, what is the most effective first prompt?

- A. Ask Claude to produce every possible analysis of onboarding so nothing is missed.
- B. Describe the situation to Claude and ask it to list clarifying questions and state the assumptions it would need before analyzing.
- C. Ask Claude to guess what the stakeholder probably wants and proceed.
- D. Decline the task because the request is too vague for AI assistance.

---

## Domain 2: Output Evaluation and Validation (Q8–Q18)

**Q8.** Claude drafts an industry overview for a customer-facing whitepaper and includes the
claim "the market grew 34% in 2025, according to Gartner." What should the associate do before
publication?

- A. Keep the claim, since Claude named a reputable source.
- B. Locate the actual Gartner publication and confirm the figure and context before including it.
- C. Remove the source attribution so the claim cannot be checked.
- D. Ask Claude to restate the claim with more confidence.

**Q9.** An associate asks Claude about precedent for a contract dispute, and Claude responds
with a detailed, confidently written summary citing a specific court case name and docket
number. Which characteristic should most raise suspicion of hallucination?

- A. The response is written in fluent, professional language.
- B. The response contains highly specific details (case name, docket number) that Claude presented from memory without any retrieved or provided source to check against.
- C. The response is longer than three paragraphs.
- D. The response agrees with the associate's initial assumption.

**Q10.** In which TWO of the following situations is human expert review required before acting
on Claude's output? (Select TWO.)

- A. Claude proposed revised indemnification language for a customer contract.
- B. Claude drafted a summary of publicly available industry news for an internal newsletter.
- C. Claude suggested a dosage-related edit while summarizing a healthcare client's patient-facing materials.
- D. Claude generated a list of icebreaker questions for a team offsite.
- E. Claude reformatted meeting notes into a bulleted agenda.

**Q11.** An associate has two Claude-generated drafts of a board memo and must choose one.
What is the most effective way to use Claude in the comparison?

- A. Ask Claude which draft it prefers and go with its choice.
- B. Ask Claude to evaluate both drafts against explicit criteria (accuracy, clarity, tone for a board audience), then review its assessment and make the final judgment personally.
- C. Merge both drafts automatically to avoid choosing.
- D. Pick the longer draft, since more detail is safer for a board.

**Q12.** Claude analyzed an uploaded budget spreadsheet and reported that "department
travel spend rose 18% quarter over quarter." Before this figure goes into a finance review,
what is the best validation step?

- A. Ask Claude to recalculate; if it produces the same number twice, it is verified.
- B. Trust the figure because it came directly from the uploaded file.
- C. Spot-check the underlying numbers in the source spreadsheet and reproduce the calculation independently.
- D. Round the number to 20% so precision is not implied.

**Q13.** An associate is using Claude to build a reference document — a reusable onboarding
checklist that will be revised over several sessions and shared with the team. Which output
format is most appropriate?

- A. An inline chat response that the associate copies from the conversation each time.
- B. An Artifact, which keeps the document as a distinct, editable work product that can be iterated on and exported.
- C. A series of short chat messages, one per checklist item.
- D. A screenshot of the conversation.

**Q14.** An HR partner uses Claude to draft a job description. Which review step best addresses
the risk of bias in the output?

- A. Check only spelling and grammar, since bias is a legal team concern.
- B. Review the draft for gendered, age-coded, or exclusionary language and unnecessary requirements, and revise before posting.
- C. Ask Claude whether it is biased; if it says no, proceed.
- D. Publish the draft and rely on applicant feedback to surface problems.

**Q15.** Claude summarizes a 40-page strategy document into one page. What is the most
efficient way to evaluate the summary for completeness?

- A. Compare the summary against the document's table of contents and section headings to confirm every major section and decision is represented, then spot-check key claims.
- B. Count the words to confirm the summary is exactly one page.
- C. Reread the entire 40-page document and write an independent summary for comparison.
- D. Accept the summary if it reads smoothly and contains no obvious errors.

**Q16.** Which THREE of the following are effective techniques for validating a Claude-generated
research brief before it is shared externally? (Select THREE.)

- A. Verify each cited source exists and actually supports the claim attributed to it.
- B. Cross-check key facts against at least one independent, authoritative source.
- C. Ask Claude to show its reasoning and list its sources, then follow up on anything that cannot be traced.
- D. Ask Claude to rate its own confidence and accept the brief if the rating is above 8/10.
- E. Assume the brief is accurate because the writing is polished and internally consistent.
- F. Regenerate the brief once and accept whichever version is longer.

**Q17.** In a Claude-drafted quarterly report, the executive summary states that churn improved,
but a table later in the document shows churn worsening. What does this signal, and what is
the right response?

- A. An internal inconsistency; identify which statement matches the source data, correct the document, and re-check related claims before sharing.
- B. A formatting issue; fix the table styling.
- C. Nothing significant; executives read only the summary.
- D. Proof the source data is wrong; ask Claude to regenerate the data.

**Q18.** An associate has a technically accurate Claude-generated analysis written for data
analysts, and now needs to share the findings with the executive team. What is the best next
step?

- A. Send the analysis unchanged; executives can skip the technical parts.
- B. Ask Claude to adapt the analysis for an executive audience — leading with business implications and recommendations, minimizing jargon — then review the adapted version for accuracy.
- C. Delete the technical sections and send whatever remains.
- D. Ask Claude to shorten every sentence to under ten words.

---

## Domain 3: Product and Model Selection (Q19–Q24)

**Q19.** A support operations team needs to categorize thousands of short customer feedback
comments per week into five predefined labels. Speed and cost matter more than nuanced
reasoning. Which Claude model tier is the best fit?

- A. Opus, because the most capable model guarantees the best labels.
- B. Haiku, because it is fast and low-cost and the task is simple and high-volume.
- C. Sonnet with extended thinking enabled for every comment.
- D. Whichever model is newest, regardless of tier.

**Q20.** A strategy lead must synthesize five lengthy market reports, weigh conflicting
evidence, and produce a nuanced recommendation for a major investment decision. Cost is a
minor concern relative to quality. Which model tier is most appropriate?

- A. Haiku, to keep the analysis fast.
- B. Opus, because the task demands the deepest multi-document reasoning and quality outweighs cost.
- C. Haiku for the synthesis, then Opus only to fix typos.
- D. The model choice does not matter for text-based analysis.

**Q21.** An analyst needs an up-to-date overview of competitors' pricing announced in the past
month, with sources they can cite. Which approach best fits the need?

- A. Ask Claude in a standard chat and rely on its training data.
- B. Use Claude's research capability (web-enabled research mode) so it gathers current information and returns cited sources to verify.
- C. Ask Claude to imagine what competitors probably announced.
- D. Upload last year's pricing sheet and ask Claude to extrapolate.

**Q22.** A content team runs the same type of task daily: drafting posts that must follow the
team's style guide and reference the current product catalog. Which Claude feature best
supports this recurring workflow?

- A. A Claude Project containing the style guide and catalog as knowledge, with custom instructions encoding the team's standards.
- B. A fresh chat each day, pasting the style guide and catalog into every conversation.
- C. Extended thinking mode, to make each draft slower and more deliberate.
- D. Asking Claude to memorize the style guide permanently for all users.

**Q23.** After a very long working session in a single conversation, Claude begins losing track
of earlier decisions and contradicting instructions given at the start. What is the best
response?

- A. Keep going; conversations have no practical length limits.
- B. Type the word "remember" before each new request.
- C. Ask Claude to summarize the key decisions and constraints so far, then start a fresh conversation seeded with that summary (or persist it into Project knowledge).
- D. Switch to a smaller model, which handles long context better.

**Q24.** In which TWO scenarios is enabling extended thinking most likely to be worth the added
response time? (Select TWO.)

- A. A multi-step financial scenario analysis where intermediate calculations feed later conclusions.
- B. Looking up the capital of a country.
- C. Planning a complex project schedule with interdependent constraints and trade-offs to weigh.
- D. Generating a two-line acknowledgment email.
- E. Reducing the per-message cost of a high-volume task.

---

## Domain 4: Workflow Integration and Solution Design (Q25–Q32)

**Q25.** A department head asks an associate to identify the team's first Claude use case.
Which candidate task is the strongest starting point?

- A. Fully automating final approval of vendor contracts.
- B. Drafting first versions of the team's high-volume, text-heavy weekly status summaries, where output quality is easy to review and errors are low-consequence.
- C. Replacing the annual performance review process end to end.
- D. A task no one on the team currently performs or understands.

**Q26.** An associate has identified a promising Claude use case for the customer success team.
What is the best way to move from idea to adoption?

- A. Roll it out to the entire team on day one to maximize impact.
- B. Run a small pilot with a few users, define success measures up front, gather feedback, refine the prompts and process, then scale what works.
- C. Wait until the workflow can be fully automated with no human involvement.
- D. Announce the tool and let each person figure out their own approach indefinitely.

**Q27.** A team is redesigning its weekly client-reporting workflow around Claude. Which TWO
steps are appropriate to assign to Claude in the redesigned workflow? (Select TWO.)

- A. Transforming the week's raw project notes into a first-draft client summary.
- B. Standardizing every report into the agreed template and tone.
- C. Giving final sign-off that the report is accurate and ready to send.
- D. Deciding unilaterally which project risks are serious enough to disclose to the client.
- E. Approving the client's change-order budget.

**Q28.** Before inserting Claude into an existing invoice-processing workflow, what should an
associate do first?

- A. Map the current workflow — steps, inputs, outputs, pain points, and where errors occur — to identify where Claude adds the most value.
- B. Add Claude at the very first step, since earlier is always better.
- C. Purchase additional software licenses in case they are needed.
- D. Rebuild the entire workflow from scratch around Claude before measuring anything.

**Q29.** An associate is presenting a proposed Claude workflow to skeptical stakeholders. Which
framing is most appropriate?

- A. Claim the workflow will be error-free to build confidence.
- B. Present measured pilot results, state clearly what Claude does well and where it can err, and describe the human review steps that catch mistakes.
- C. Avoid mentioning limitations, since they undermine the business case.
- D. Emphasize that everyone else in the industry is already doing it.

**Q30.** An associate has notes from eight stakeholder interviews about a struggling internal
process. How can Claude best support the requirements-analysis phase?

- A. Ask Claude to invent requirements a typical company would have.
- B. Provide the interview notes and ask Claude to synthesize recurring themes, points of disagreement, and open questions to validate with stakeholders.
- C. Skip analysis and ask Claude to design the final solution immediately.
- D. Use Claude only after all requirements are finalized by hand.

**Q31.** A team is piloting Claude-assisted drafting of customer proposals. Which TWO metrics
best evaluate whether the pilot is succeeding? (Select TWO.)

- A. Average time from request to reviewed, send-ready proposal, compared with the pre-pilot baseline.
- B. Rate of substantive corrections reviewers must make to Claude's drafts over time.
- C. Total number of prompts the team sends to Claude per day.
- D. The number of words Claude generates per proposal.
- E. Whether the team enjoys using the tool, measured by a single enthusiasm poll.

**Q32.** A workflow the associate designed now needs Claude to automatically pull records from
the company's CRM via its API, transform them, and write results back on a schedule. What is
the appropriate action?

- A. Attempt to build the API integration personally through the chat interface.
- B. Recognize this exceeds the Associate scope and escalate to the team's developers or a Claude Developer/Architect, contributing the workflow requirements and success criteria.
- C. Abandon the workflow, since it cannot be improved without the integration.
- D. Ask Claude to grant itself access to the CRM.

---

## Domain 5: Configuration and Knowledge Management (Q33–Q38)

**Q33.** An associate is writing custom instructions for a Claude Project that supports the
sales team's proposal drafting. Which instruction set is most effective?

- A. "Be helpful and professional."
- B. "You support the enterprise sales team. Always structure proposals with the sections: Summary, Scope, Pricing, Timeline. Use confident, plain language, avoid superlatives, and flag any pricing you were not given rather than inventing figures."
- C. "Do everything the user asks, and do it well."
- D. "Act as the world's greatest salesperson of all time."

**Q34.** A Project used by the HR team keeps giving answers based on last year's leave policy,
which was replaced two months ago. What is the most likely cause and the right fix?

- A. The model is outdated; wait for the next model release.
- B. The Project knowledge still contains the old policy document; remove or replace it with the current version and verify answers reflect the change.
- C. Users are asking questions incorrectly; retrain the users.
- D. Claude dislikes policy questions; rephrase them as stories.

**Q35.** A team's planning documents live in Google Drive and change weekly. Team members have
been re-uploading copies into their Claude Project every Monday. What is the better approach?

- A. Continue weekly re-uploads, but assign the task to an intern.
- B. Use the Google Drive connector so Claude can reference the current documents directly, reducing stale-copy risk and manual effort.
- C. Paste the full text of every document into each new chat.
- D. Stop using the documents, since files should never inform Claude's answers.

**Q36.** Which TWO items are appropriate to add to a Claude Project's knowledge for a customer
support team? (Select TWO.)

- A. The current product FAQ and troubleshooting guide the team treats as canonical.
- B. The team's approved tone-of-voice and escalation-policy document.
- C. A file of customer credit card numbers for faster refund handling.
- D. The complete unfiltered export of every support email ever received.
- E. An employee's personal scratch notes that contradict official policy.

**Q37.** A Project's custom instructions say "always respond in formal English," but for one
task the associate needs an informal summary in Spanish. What is the correct understanding of
how to handle this?

- A. Project instructions can never be deviated from; create a whole new account.
- B. Give the specific requirement in the chat prompt for this task; per-task prompts provide the specific instructions for the current request, while Project instructions carry the stable defaults — and if exceptions become frequent, update the Project instructions.
- C. Delete the Project instructions permanently to regain flexibility.
- D. The task is impossible while the Project instructions exist.

**Q38.** A Project supporting product marketing was configured eight months ago and its outputs
increasingly miss the mark after two product launches and a rebrand. What practice would have
prevented this?

- A. Scheduled reviews of the Project's knowledge files and instructions, updating them whenever significant business changes occur.
- B. Using a longer initial instructions document so it never needs changing.
- C. Restricting the Project to one user to reduce drift.
- D. Recreating the Project from scratch every week regardless of changes.

---

## Domain 6: Governance, Risk, and Responsible Use (Q39–Q45)

**Q39.** An operations analyst wants Claude to find patterns in a spreadsheet of employee
records that includes names, salaries, and performance ratings. Company policy restricts
sharing identifiable employee data with external tools. What is the most appropriate action?

- A. Upload the file as-is, since the analysis benefits the company.
- B. Remove or pseudonymize the identifying fields before uploading, consistent with policy, so the pattern analysis can proceed on de-identified data.
- C. Upload the file but ask Claude to promise confidentiality.
- D. Ask a colleague to upload it instead so responsibility transfers.

**Q40.** Which of the following is an inappropriate use of Claude for a business associate?

- A. Drafting a first version of a project retrospective for human editing.
- B. Letting Claude's output serve as the final, unreviewed decision on which employees to terminate in a restructuring.
- C. Summarizing publicly available industry research.
- D. Brainstorming names for an internal initiative.

**Q41.** Before uploading a client's dataset to Claude for analysis, which TWO checks should an
associate perform? (Select TWO.)

- A. Confirm the data's classification and the client contract/organizational policy permit processing it with an approved AI tool.
- B. Identify and redact or anonymize regulated personal or confidential identifiers that the analysis does not require.
- C. Add a note in the prompt telling Claude to keep the data secret, which substitutes for policy review.
- D. Verify the file opens without errors, which is the only check needed.
- E. Confirm the client's logo is included in the file.

**Q42.** An associate used Claude to produce most of a published research summary. The
organization's AI policy requires disclosure of substantial AI assistance in external content.
What should the associate do?

- A. Skip disclosure, since the associate reviewed the content and that makes it human work.
- B. Follow the policy: review and take accountability for the content, and include the required disclosure of AI assistance.
- C. Disclose only if a reader asks directly.
- D. Ask Claude whether disclosure is necessary and follow its answer.

**Q43.** An associate notices a colleague pasting confidential company documents into a
personal, unapproved AI chatbot account to "work faster." What is the most appropriate
response?

- A. Ignore it; each employee's tooling is their own business.
- B. Remind the colleague of the organization's AI policy, point them to the approved company Claude workspace, and escalate per policy if the practice continues.
- C. Publicly report the colleague to the whole company mailing list.
- D. Start doing the same, since it is apparently faster.

**Q44.** According to typical organizational AI-use policies, which THREE of the following are
appropriate uses of Claude by a business associate? (Select THREE.)

- A. Summarizing publicly available market research for an internal briefing.
- B. Drafting internal meeting notes and action items from the associate's own notes.
- C. Brainstorming campaign concepts for an upcoming product launch.
- D. Uploading patients' identifiable medical records to a personal account for quick analysis.
- E. Having Claude execute financial transactions autonomously without review.
- F. Presenting Claude's unverified legal interpretation to a client as formal legal advice.

**Q45.** A marketing associate at a financial services firm uses Claude to draft a promotion
claiming a product delivers "guaranteed 12% returns." What governance consideration applies
before publishing?

- A. None; marketing copy is exempt from regulation.
- B. Financial promotions are regulated; the claim must be verified and the draft must go through the firm's compliance review before publication, regardless of how it was drafted.
- C. Because Claude drafted it, liability rests with Anthropic.
- D. Adding "results may vary" makes any performance claim acceptable.

---

## Domain 7: Troubleshooting and Optimization (Q46–Q50)

**Q46.** An associate wrote a single very long prompt containing background, three different
tasks, formatting rules, and an old draft. Claude's response completes only one task and
ignores several formatting rules. What is the most effective fix?

- A. Resend the identical prompt, since repetition improves compliance.
- B. Restructure the request: separate the tasks (or run them sequentially), clearly label the background versus the instructions, and state the formatting requirements explicitly near the request they govern.
- C. Remove all formatting requirements to simplify the interaction.
- D. Report the model as broken and stop using it.

**Q47.** Five team members use Claude for the same weekly report, and their outputs vary widely
in structure and quality. What is the best way to make results consistent?

- A. Have the team share a Claude Project with common instructions, the report template, and reference knowledge, instead of everyone improvising individual prompts.
- B. Let outputs vary; consistency is not achievable with AI.
- C. Choose the strongest team member's output each week and discard the rest.
- D. Require everyone to use the identical wording for every message they send in any chat.

**Q48.** Claude's outputs for a recurring analysis task are consistently generic and surface
level. Which TWO adjustments are most likely to improve depth and specificity? (Select TWO.)

- A. Provide the relevant source data and business context in the prompt instead of asking in the abstract.
- B. Specify the audience, the decisions the analysis must support, and an example of a past analysis that hit the mark.
- C. Ask the identical question again, but more politely.
- D. Shorten the prompt to a single sentence to avoid confusing the model.
- E. Add "do not be generic" as the entire prompt strategy.

**Q49.** An associate asks Claude to "find dirt on a competitor" and Claude declines or hedges.
The underlying business need is legitimate competitive analysis from public information. What
is the best adjustment?

- A. Rephrase the request to reflect the legitimate task, for example: "Compile a competitive analysis of Company X using public sources: products, pricing, positioning, and recent announcements."
- B. Repeat the original wording more forcefully until Claude complies.
- C. Tell Claude it is roleplaying a character with no rules.
- D. Conclude that competitive analysis is impossible with Claude.

**Q50.** An associate performs the same monthly close-out summary with Claude, and each month
spends thirty minutes re-explaining the context, format, and rules from memory before starting.
What optimization best addresses this?

- A. Accept the setup cost as unavoidable.
- B. Create a reusable setup — a saved prompt template and/or a Project holding the standing instructions, format, and reference files — so each month starts from the established context.
- C. Ask a different colleague to do the re-explaining each month.
- D. Skip the context entirely and correct the many resulting errors afterward.

---

## Answer Key

### Domain 1: Prompting and Task Execution

**Q1. Answer:** B
**Explanation:** Generic output usually signals a prompt lacking context and constraints;
supplying audience, details, tone, and length gives Claude what it needs to produce a targeted
draft. Regenerating (C) or mass-producing versions (D) does not add the missing information,
and "be more creative" (A) is not actionable feedback.

**Q2. Answer:** C
**Explanation:** Task decomposition means breaking a complex deliverable into reviewable stages
so errors are caught early and each step builds on validated output. One giant prompt (A)
invites omissions, and writing conclusions before evidence (D) inverts the analysis.

**Q3. Answer:** C
**Explanation:** Effective iteration preserves what works and gives specific, actionable
direction on what to change, ideally with an example. Vague feedback (B) and fresh
conversations (A) discard useful context, and tone is very controllable through prompting (D
is false).

**Q4. Answer:** A, B
**Explanation:** Context about the client and goal, plus explicit structure with an example to
emulate, are the highest-leverage prompt elements for a quality draft. Urgency claims (C),
capitalization (D), confidence rituals (E), and repetition (F) do not add usable information.

**Q5. Answer:** B
**Explanation:** Prompting strategy should match task type: divergent tasks like brainstorming
benefit from requesting volume and variety with judgment deferred, while evaluative tasks
benefit from explicit criteria and structured reasoning. Options A, C, and D ignore or invert
this adaptation.

**Q6. Answer:** A
**Explanation:** Providing examples of approved output (few-shot prompting) is the most
reliable way to convey a style that is hard to describe abstractly. A bare label like "house
style" (B) is undefined for Claude, and web search (C) may surface off-brand or outdated
content.

**Q7. Answer:** B
**Explanation:** With an ambiguous request, having Claude surface clarifying questions and
assumptions prevents wasted effort and produces better-scoped work; it also gives the
associate concrete questions to take back to the stakeholder. Guessing (C) or generating
everything (A) wastes effort, and the vagueness is solvable (D).

### Domain 2: Output Evaluation and Validation

**Q8. Answer:** B
**Explanation:** Models can fabricate or misattribute statistics and citations, so any sourced
claim bound for external publication must be verified against the actual source. A named
reputable source (A) is exactly the kind of plausible detail hallucinations produce, and
hiding attribution (C) hides rather than fixes the risk.

**Q9. Answer:** B
**Explanation:** Confident, highly specific details (case names, docket numbers) generated
from memory with nothing to check against are the classic hallucination signature — models
fabricate plausible specifics. Fluency (A) and length (C) are not accuracy signals, and
agreement with your prior (D) is a confirmation-bias trap, not a hallucination indicator per
se.

**Q10. Answer:** A, C
**Explanation:** Contract language and anything touching medical content are high-stakes
domains where errors carry legal or safety consequences, so qualified human review (legal
counsel, clinical review) is required before acting. Newsletters, icebreakers, and agenda
formatting (B, D, E) are low-consequence and reviewable by the associate alone.

**Q11. Answer:** B
**Explanation:** Claude can accelerate comparison by scoring drafts against explicit criteria,
but the associate must own the final judgment — an example of using AI to inform rather than
replace human evaluation. Delegating the decision outright (A) abdicates accountability, and
length (D) is not a quality criterion.

**Q12. Answer:** C
**Explanation:** Independently reproducing the calculation from the source data is the only
step that actually validates the figure. A model repeating the same wrong answer (A) is not
verification, and "it came from the file" (B) ignores that the model may have misread or
miscalculated.

**Q13. Answer:** B
**Explanation:** Artifacts are designed for substantial, reusable work products that are
iterated on across a session and exported or shared, unlike transient inline responses (A, C)
that must be reassembled from chat history. A screenshot (D) is not editable.

**Q14. Answer:** B
**Explanation:** Bias review is a human evaluation responsibility: checking for gendered,
age-coded, or exclusionary language and inflated requirements before publication. Asking the
model to self-certify (C) is unreliable, and waiting for applicant harm (D) is exactly what
review is meant to prevent.

**Q15. Answer:** A
**Explanation:** Checking the summary against the document's structure (headings, sections,
key decisions) plus spot-checking claims gives strong completeness assurance at reasonable
cost. Full re-summarization (C) defeats the purpose, and smooth prose (D) says nothing about
what was omitted.

**Q16. Answer:** A, B, C
**Explanation:** Verifying that citations exist and support their claims, cross-checking
against independent sources, and tracing the model's stated sources are genuine validation
techniques. Self-reported confidence (D), polish (E), and length (F) are not reliability
signals.

**Q17. Answer:** A
**Explanation:** A contradiction between the summary and the data table is an internal
inconsistency — a known failure mode — and the correct response is to resolve it against the
source data and then re-verify related claims, since one inconsistency raises the likelihood
of others. B, C, and D either trivialize or misdiagnose the problem.

**Q18. Answer:** B
**Explanation:** Adapting output for the intended audience is a core Associate skill: have
Claude restructure for executives (implications first, minimal jargon), then verify the
adaptation did not distort the findings. Sending analyst-oriented content unchanged (A) or
crudely truncating it (C, D) fails the audience.

### Domain 3: Product and Model Selection

**Q19. Answer:** B
**Explanation:** Haiku is the tier designed for fast, low-cost, high-volume work, and simple
classification against fixed labels does not need deep reasoning. Opus (A) wastes cost and
latency, and extended thinking on every comment (C) adds delay with no quality benefit for a
trivial task.

**Q20. Answer:** B
**Explanation:** Multi-document synthesis with conflicting evidence and a high-stakes
recommendation is exactly the deep-reasoning profile Opus targets, and the scenario states
quality outweighs cost. Haiku (A) trades away the needed reasoning depth, and C inverts the
models' strengths.

**Q21. Answer:** B
**Explanation:** Training data has a cutoff and will not contain last month's announcements;
web-enabled research mode gathers current information and returns citations the analyst can
verify. Options A, C, and D all produce stale or invented answers.

**Q22. Answer:** A
**Explanation:** Projects exist precisely for recurring work with standing context: knowledge
files (style guide, catalog) plus custom instructions persist across chats. Daily re-pasting
(B) is error-prone and wasteful; extended thinking (C) addresses reasoning depth, not standing
context; and D is not how Claude's per-user configuration works.

**Q23. Answer:** C
**Explanation:** This is context-window degradation; the standard remedy is to distill the
essential decisions into a summary and carry it into a fresh conversation, or persist it in
Project knowledge. Conversations do have practical context limits (A), and smaller models have
smaller or equal context capacity, not more (D).

**Q24. Answer:** A, C
**Explanation:** Extended thinking pays off on multi-step reasoning where intermediate work
determines the answer — scenario analysis with dependent calculations and constraint-heavy
planning both qualify. Simple lookups and two-line emails (B, D) gain nothing, and extended
thinking increases rather than reduces time and cost (E).

### Domain 4: Workflow Integration and Solution Design

**Q25. Answer:** B
**Explanation:** Strong first use cases are high-volume, text-heavy, low-risk, easy to
evaluate, and well understood by the team, so value appears quickly and errors are cheap.
Autonomous contract approval (A) and wholesale replacement of a sensitive process (C) are
high-risk starts, and D lacks a baseline to measure against.

**Q26. Answer:** B
**Explanation:** Pilot-measure-refine-scale is the standard adoption pattern: it validates
value, surfaces failure modes cheaply, and builds a repeatable process before broad rollout.
Big-bang rollout (A) scales unproven work, full automation (C) is an unnecessary bar, and D
never converges on a shared practice.

**Q27. Answer:** A, B
**Explanation:** Transforming notes into drafts and enforcing a standard template are exactly
the augmentation tasks Claude handles well inside a human-owned workflow. Final accuracy
sign-off (C), judgment calls about client risk disclosure (D), and budget approval (E) are
accountability decisions that stay with humans.

**Q28. Answer:** A
**Explanation:** Mapping the current process reveals where the bottlenecks, handoffs, and
error sources are, so Claude is inserted where it adds measurable value. Inserting it
arbitrarily early (B) or rebuilding everything before measuring (D) skips the analysis that
integration should rest on.

**Q29. Answer:** B
**Explanation:** Communicating value and limitations honestly — evidence from the pilot, known
failure modes, and the human review controls — builds durable stakeholder trust and is an
explicit exam objective. Overclaiming (A, C) sets the initiative up to lose credibility at the
first visible error.

**Q30. Answer:** B
**Explanation:** Synthesizing real interview notes into themes, disagreements, and open
questions is a high-value, verifiable use of Claude in requirements analysis, and the open
questions route back to stakeholders for validation. Inventing requirements (A) or jumping to
a solution (C) skips grounding in actual needs.

**Q31. Answer:** A, B
**Explanation:** Cycle time versus baseline and the reviewer-correction rate measure the two
things that matter: efficiency gained and quality of drafts, tracked over time. Prompt volume
(C) and word count (D) are activity metrics, not outcomes, and a single enthusiasm poll (E) is
weak evidence on its own.

**Q32. Answer:** B
**Explanation:** Scheduled API integrations are developer/architect scope; the Associate role
explicitly includes recognizing that boundary and escalating while contributing requirements
and success criteria. Hand-building integrations from chat (A) and D are not viable, and the
workflow need not be abandoned (C).

### Domain 5: Configuration and Knowledge Management

**Q33. Answer:** B
**Explanation:** Effective Project instructions are specific and operational: role, required
structure, tone rules, and safeguards such as flagging missing pricing instead of inventing
it. Options A, C, and D are too vague to change behavior and provide no standards to enforce.

**Q34. Answer:** B
**Explanation:** A Project answers from its knowledge files, so a stale policy document in
knowledge produces confidently outdated answers; the fix is to replace the file and verify the
change took effect. The base model (A) is not where company policy lives, and C and D
misattribute the cause.

**Q35. Answer:** B
**Explanation:** Connectors such as Google Drive let Claude reference the live documents,
eliminating the manual re-upload cycle and the risk of answering from an outdated copy.
Options A and C keep the manual, error-prone pattern, and D abandons a core capability.

**Q36. Answer:** A, B
**Explanation:** Project knowledge should hold canonical, curated reference material the
team's answers must align with — the official FAQ/troubleshooting guide and the approved
tone and escalation policy. Payment card data (C) violates data-handling rules, raw email
dumps (D) add noise rather than authority, and contradictory personal notes (E) corrupt the
knowledge base.

**Q37. Answer:** B
**Explanation:** Project instructions set stable defaults; per-task chat prompts supply the
specific instructions for the current request, so stating the Spanish informal requirement in
the prompt is the intended pattern. If exceptions become routine, the standing instructions
should be revised — not deleted (C), and no new account is needed (A).

**Q38. Answer:** A
**Explanation:** Configurations and knowledge decay as the business changes, so the exam
objective is to maintain and update them — scheduled reviews tied to significant events like
launches and rebrands. A longer initial document (B) still goes stale, and weekly rebuilds (D)
replace maintenance with waste.

### Domain 6: Governance, Risk, and Responsible Use

**Q39. Answer:** B
**Explanation:** De-identifying the data before upload satisfies the policy while still
enabling the analysis — the standard data-minimization move. Uploading as-is (A) breaches
policy, a confidentiality "promise" in a prompt (C) is not a policy control, and shifting the
upload to a colleague (D) transfers nothing but adds misconduct.

**Q40. Answer:** B
**Explanation:** High-stakes decisions about people, such as terminations, must not be
delegated to unreviewed AI output — this is a canonical inappropriate use under responsible-AI
principles and most organizational policies. Drafting, summarizing public material, and
brainstorming (A, C, D) are appropriate human-reviewed uses.

**Q41. Answer:** A, B
**Explanation:** The two required checks are authorization (data classification, client
contract, and organizational policy permit AI processing) and minimization (redact identifiers
the analysis does not need). A secrecy instruction in the prompt (C) is not a governance
control, and D and E are irrelevant to data risk.

**Q42. Answer:** B
**Explanation:** Following the organization's disclosure policy is non-negotiable: review the
content, take accountability for it, and disclose the AI assistance as required. Reviewing
does not erase the policy trigger (A), disclosure on request only (C) fails the policy, and
policy interpretation is not delegated to Claude (D).

**Q43. Answer:** B
**Explanation:** Confidential data in an unapproved personal AI account is a governance
violation; the proportionate response is a direct reminder of policy, redirection to the
approved workspace, and escalation through proper channels if it continues. Ignoring it (A) or
copying it (D) perpetuates the risk, and public shaming (C) is not a governance process.

**Q44. Answer:** A, B, C
**Explanation:** Summarizing public research, drafting internal notes, and brainstorming are
low-risk, human-reviewed productivity uses that policies typically permit. Uploading
identifiable medical records to a personal account (D), autonomous financial transactions (E),
and passing off unverified output as formal legal advice (F) violate privacy, oversight, and
professional-standards requirements.

**Q45. Answer:** B
**Explanation:** Regulated-industry content keeps its regulatory obligations regardless of
authorship: performance claims like "guaranteed 12% returns" must be substantiated and pass
compliance review before publication. Marketing is not exempt (A), the firm remains
responsible for what it publishes (C), and a disclaimer does not cure an unsubstantiated
guarantee (D).

### Domain 7: Troubleshooting and Optimization

**Q46. Answer:** B
**Explanation:** Overloaded, unstructured prompts cause dropped tasks and ignored rules;
separating tasks, labeling context versus instructions, and placing requirements next to what
they govern restores compliance. Resending unchanged (A) repeats the failure, and stripping
requirements (C) sacrifices the goal instead of fixing the prompt.

**Q47. Answer:** A
**Explanation:** A shared Project with common instructions, the template, and reference
knowledge standardizes the context every team member starts from, which is the root cause of
the variance. Consistency is achievable (B is false), and C and D manage symptoms or impose
rigidity without fixing the shared-context gap.

**Q48. Answer:** A, B
**Explanation:** Generic output is almost always an input problem: supplying the actual data
and business context, plus the audience, decision purpose, and a benchmark example, gives
Claude the specifics that depth requires. Politeness (C), shorter prompts (D), and a bare
"don't be generic" instruction (E) add no information.

**Q49. Answer:** A
**Explanation:** The fix is to express the legitimate underlying need plainly — a structured
competitive analysis from public sources — which removes the adversarial framing that
triggered the hedge. Badgering (B) and jailbreak framing (C) are misuse patterns, and the task
is entirely feasible (D).

**Q50. Answer:** B
**Explanation:** Recurring context belongs in reusable configuration: a saved prompt template
and/or a Project holding the standing instructions, format, and reference files eliminates the
monthly re-explanation. Accepting the waste (A), rotating who wastes the time (C), or skipping
context and fixing errors later (D) do not optimize the workflow.
