---
title: The Evidence Ticket
created: 2026-09-18
updated: 2026-12-04
type: practice
tags: [practice, orchestrator, workflow]
confidence: high
sources:
  - raw/articles/do-frontier-models-seek-safety-evidence-2609.17865.md
  - raw/articles/graphecho-evidence-provenance-2609.17695.md
  - raw/articles/publication-authority-challengeable-claims-2609.17631.md
  - raw/articles/teaching-memory-instructional-reasoning-2609.19488.md
  - raw/articles/cares-regulation-grounded-safety-reporting-2609.19429.md
  - raw/articles/zvi-ambition-permission-2026-09-26.md
  - raw/articles/rand-freedom-of-action-2026-09-15.md
  - raw/articles/wired-meta-muse-design-privacy-2026-09-26.md
  - raw/articles/checkable-delegation-reasons-2610.00961.md
  - raw/articles/graepel-reasoning-ledger-mittr-2026-10-02.md
  - raw/articles/wired-muse-relationship-profiles-2026-10-03.md
  - raw/articles/wired-nurse-scheduling-appeals-2026-10-02.md
  - raw/articles/wired-amazon-data-center-ndas-2026-10-02.md
  - raw/articles/intent-graph-analytical-paths-2610.11025.md
  - raw/articles/child-ai-verification-styles-2610.21233.md
  - raw/articles/wired-chatbot-ads-context-2026-11-05.md
  - raw/articles/wired-aina-approval-ring-2026-11-05.md
  - raw/articles/feedback-and-ai-reliance-2611.14833.md
  - raw/articles/agent-skill-authorization-2611.15170.md
  - raw/articles/evidence-linked-memory-2611.14320.md
  - raw/articles/pluralistic-agents-public-input-2611.16028.md
  - raw/articles/everydaybench-outcome-checks-2611.25146.md
  - raw/articles/authorization-bounded-lab-agent-2611.25043.md
  - raw/articles/nist-generative-ai-profile-600-1.md
  - raw/articles/microsoft-frontier-firm-work-trend-2025.md
  - raw/articles/socratic-pause-scientific-judgement-2611.34222.md
  - raw/articles/marimo-lens-output-intent-2612.05904.md
  - raw/articles/tracemetis-goal-tree-2612.05953.md
---

# The Evidence Ticket

## Try It: Pause Before a Consequential Decision

Use the ticket at the moment an AI recommendation could become a real decision: **Pin down** the exact claim; **Ask** what could make it wrong; **Uncover** assumptions and a plausible alternative; **Scrutinise** the underlying evidence (not just the AI's explanation); then **Exercise** your judgment: accept, revise, reject, or defer, and record why. This is an adaptation of the proposed PAUSE protocol for scientific work, not a validated protocol for schools. For a student-related decision, keep identifiable student data out of unapproved tools and follow district review rules. [Source](https://arxiv.org/abs/2611.34222). Pair with [[The Daily Standup]] to decide when to interrupt the workflow and [[Metacognitive Demand]] to keep the decision with the person.

## What You'll Do

Before an AI workflow acts, publishes, sends, recommends, or hands work to the next step, you create a tiny ticket that says what evidence it needed, what evidence it checked, what it skipped, and what exact output you are approving.

This is not paperwork for paperwork's sake. It is a 3-minute habit that turns “the AI said it was done” into something another person can inspect.

## Why This Matters for Moving Beyond Prompting

Prompting often ends with a polished answer. Orchestration has to end with a defensible handoff.

Recent research points to the same practice from several angles: frontier models do not always seek safety evidence before acting; graph agents can walk many paths without finding independent evidence; AI-assisted publication can become impossible to challenge when the evidence, approval, and final surface refer to different versions; and saved teaching materials often preserve the artifact but lose the reasoning behind it.

The evidence ticket is the small bridge. It makes the work inspectable before trust becomes a vibe.

## The Ticket Template

**Sunday check: name the handoff before collecting evidence.** Microsoft's 2025 Work Trend Index describes a progression from AI assistance to agents taking directed tasks inside human-led teams. NIST's voluntary generative-AI profile addresses trustworthy design and use across the lifecycle. Neither source validates this particular ticket. As a practical translation, first write `AI PREPARES / AI MAY READ / HUMAN CHECKS / HUMAN SENDS OR DECIDES` in [[The Delegation Agreement]], then use this ticket to record the evidence and exact approved result. If a tool cannot show what it used, hold the handoff. [Microsoft WorkLab](https://www.microsoft.com/en-us/worklab/work-trend-index/2025-the-year-the-frontier-firm-is-born) · [NIST AI 600-1](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence). Use public or fictional material for rehearsal; do not expose student or personnel data to an unapproved tool. ^[raw/articles/microsoft-frontier-firm-work-trend-2025.md] ^[raw/articles/nist-generative-ai-profile-600-1.md]

Copy this into any recurring AI workflow:

```text
EVIDENCE TICKET — [Workflow / Output]

1. Evidence needed:
   What information would change whether this output is safe, accurate, useful, or ready?

2. Evidence checked:
   What did the AI actually inspect? List links, files, records, examples, tests, or people.

3. Independence check:
   Are these separate roots of evidence, or repeated paths back to the same source?

4. Skipped evidence:
   What was not checked? Why — no access, too costly, time limit, unavailable, or forgotten?

5. Reasoning note:
   Why did I accept, change, or reject the AI's output?

6. Exact state approved:
   What exact version am I approving — file name, timestamp, draft, link, or screenshot?
```

## How to Use It in Your Day

Use the ticket whenever an AI output leaves your personal scratch space:

| If the AI is... | Ticket focus |
|---|---|
| Summarizing | Which source documents were checked, and what was not included? |
| Recommending | What criteria did it use, and what evidence would change the recommendation? |
| Drafting something to send | What claims need source links, and what exact draft are you approving? |
| Building a report | Which data version, query, or file produced the numbers? |
| Reviewing another AI's work | Is this independent review, or the same evidence echoed back? |

## Try This: The 3-Minute Evidence Ticket

Pick one AI output you were already going to use today. Before you act on it:

1. Write one sentence for **evidence needed**.
2. List the actual sources/files/examples the AI used.
3. Circle anything that traces back to the same origin.
4. Name one thing you did not check.
5. Save the exact version you approved.

If you cannot fill out the ticket, don't panic. That is the point of the exercise. The workflow is telling you where it needs a better evidence interface.

## What Good Looks Like

A good ticket is short, boring, and specific:

```text
EVIDENCE TICKET — Parent email draft, attendance intervention
Evidence needed: current attendance rule, student's latest absence count, campus tone expectations.
Evidence checked: FISD attendance FAQ, Skyward absence count as of 9/18, prior principal email.
Independence check: policy and student record are separate roots; principal email is tone only.
Skipped evidence: did not check counselor notes — not needed for this routine version.
Reasoning note: accepted structure, changed sentence 3 to avoid sounding punitive.
Exact state approved: Google Doc v3, 2026-09-18 7:42 AM.
```

That is enough for future-you or a colleague to understand what happened without re-interviewing the AI.

## Add a Decision Gate for External Action

The ticket describes proof, but it also needs to say whether a conversation was **just a discussion** or **permission to act**. A September 26 practitioner essay quotes a user whose agent sometimes treated hypothetical talk as a cue to proceed. Do not infer how often that happens from one report; use it to test whether your own brief distinguishes the two. ^[raw/articles/zvi-ambition-permission-2026-09-26.md]

Before a pilot sends, changes, buys, or accesses sensitive information, add four short lines to the ticket:

```text
Status: DISCUSS ONLY / DRAFT ONLY / APPROVED TO ACT
Approval: named person and exact action approved
Review date + evidence: what would expand or end this pilot?
Exit: who can stop it and how does the manual route work?
```

The review-date idea is an analogy to RAND's strategy for preserving options under uncertainty, not an intervention RAND tested on teams. When the tool has a friendly face, add an *affected-person check*: WIRED's Muse report raises concrete age-access and training-use questions. Before a district trial, obtain approved privacy review; do not paste live student or personnel data into an unapproved service. ^[raw/articles/rand-freedom-of-action-2026-09-15.md] ^[raw/articles/wired-meta-muse-design-privacy-2026-09-26.md]

**Five-minute trial:** use a public document and ask the agent to draft a summary without sending it. Fill the four lines above, then see whether any proposed step crosses the approval boundary. [[The Absent Person Test]] catches people the task brief forgot; [[The Control Surface]] supplies the stop handle.

## The Reversal Line: Could Someone Test Your Reason?

Add a seventh line to the ticket for **consequential** recommendations: `What changed fact would reverse this choice, and where can I check it?` In a conceptual delegation paper, Lumbroso argues that approval without a checkable reversal condition can become a rubber stamp. Graepel's MIT Technology Review essay makes the separate case for a visible record of evidence and unanswered questions rather than a polished story of thinking. These are proposals and an expert argument, **not** a validated scoring tool. ^[raw/articles/checkable-delegation-reasons-2610.00961.md] ^[raw/articles/graepel-reasoning-ledger-mittr-2026-10-02.md]

**Try it (3 minutes):** on a public-data recommendation, fill `Choice / Source fact / If that fact changed / Who checked it`. If the AI cannot name the condition or the source is unavailable, keep the output in draft; do not pretend the extra line verified it. [[The Reversal Condition]] has a five-minute flip test. For district work, use only approved systems and de-identified examples; a teacher or other authorized reviewer owns the decision.

## Close the Loop on a Correction

Three reported stories put the ticket's limits in view: an assistant may infer information about people who never joined, a nurse may struggle to get a local schedule corrected, and a public disclosure pledge may leave contractor-held facts out of reach. The common test is not whether the system offers a log or feedback form; it is whether the affected person can **see the relevant fact, reach an authorized editor, and confirm the changed version**. These are journalistic accounts in different settings, not a validated universal protocol. ^[raw/articles/wired-muse-relationship-profiles-2026-10-03.md] ^[raw/articles/wired-nurse-scheduling-appeals-2026-10-02.md] ^[raw/articles/wired-amazon-data-center-ndas-2026-10-02.md]

Add a small correction receipt when a consequential result is disputed: `AFFECTED ROLE / ERROR REPORTED / OWNER + DEADLINE / EXACT CHANGE / INDEPENDENT READ-BACK`. Try it with a throwaway, public-information draft and a planted error; never use live student, patient or personnel records for the exercise. [[The Absent Person Test]] identifies who needs the path; [[Procedural Standing]] asks whether it is usable.

## Save the Unchosen Question (October 2026)

An AI-made chart can look finished while hiding how a broad question became that particular chart. The Intent Graph preprint proposes an interface that shows branches from a question to possible analyses and the data fields behind them; its abstract describes a usage scenario and a planned user study, **not evidence that this interface improves decisions**. Use the idea as a paper exercise, not a product endorsement. [Yang and colleagues, preprint](https://arxiv.org/abs/2610.11025).

**Try it in five minutes with a public dataset:** write your starting question, two possible narrower questions, and the actual field you would need to answer each. Choose one route. Add to the ticket: `CHOSEN QUESTION / DATA FIELD CHECKED / ALTERNATIVE QUESTION / WHY NOT CHOSEN`. If the necessary field is missing, label the answer unsupported; do not let a polished graph stand in for evidence. Compare this with the task-fit check in [[First Delegation]] and keep the final approval human-side through [[The Review-First Pattern]]. Never use identifiable school records in an unapproved tool.

## Ask, Then Check Elsewhere (October 2026)

In a preliminary game-based study with children aged 8–10, a partner-like AI tended to prompt direct questions while a tool-like presentation was more associated with looking for evidence. This is a small exploratory study, **not** a tested teaching strategy or proof that one interface is safer. The transferable practice is to distinguish asking the AI from checking a source independently. [Liu and colleagues, preprint](https://arxiv.org/abs/2610.21233).

**Try this (3 minutes):** with a public, non-sensitive claim, first write one question you would ask the AI; then locate one independent source that could prove or disprove its answer. Put both in the ticket under `Question asked` and `Evidence checked outside the AI`. If the external source is unavailable, leave the claim unverified. For student-facing use, obtain district approval first and do not put identifiable student work into an unapproved service. The handoff choice belongs in [[First Delegation]]; a follow-up check belongs in [[The Daily Standup]].

## When a Suggestion Looks Like Help (November 2026)

AI recommendations can arrive as ads shaped by a conversation. WIRED reports that one ad provider typically receives the conversation up to the ad request; its statements about de-identification and click performance were not independently audited in the article. The same report says it does **not** yet serve ads in apps with autonomous shopping agents; future agent-targeted ads are a possibility, not a measured current outcome. A separate WIRED report describes a ring designed to make agent approvals quick and show a confirmation afterward; that confirmation is a proposed interface feature, not independent proof of a good decision. [Dave on chatbot ads](https://www.wired.com/story/ads-in-chatbots-have-arrived-heres-whats-working-and-whats-not/) · [Chokkattu on the ring](https://www.wired.com/story/aina-smart-ring/).

**Try this with a public product comparison (3 minutes):** add `SPONSOR: who paid for the suggestion? / CONTEXT: what part of my conversation could have been shared? / INDEPENDENT CHECK: what original source supports the claim?` to your ticket. For any suggested action, also fill `exact action / human approval / confirmation / undo route` before saying yes. If you cannot tell what was shared or who sponsored the recommendation, do not treat it as neutral advice. Use [[The Line You Draw]] for the slow-yes rehearsal and [[The Absent Person Test]] for people affected by a fast approval. No private chats or student records in an unapproved service.

## Two More Checks Before Approval (November 2026)

An AI explanation is not the same as feedback from the world. In experimental advice tasks, outside accuracy feedback helped participants separate helpful from unhelpful AI advisers; without feedback, an unhelpful adviser could still persuade. [Jones and colleagues, publisher abstract](https://arxiv.org/abs/2611.14833). Add one line to your ticket: `OUTSIDE CHECK: source or test independent of the AI response / result / not checked`. If none exists, keep the claim unverified rather than inventing one.

If the workflow uses an agent add-on, add `PERMISSION: what it can read, change or send / whether it can act without asking / who can turn it off`. A small higher-ed classroom report highlights why inspecting code alone misses authority conveyed by natural-language instructions; its 11-person voluntary survey does not establish a general security improvement. [Wen and colleagues, publisher abstract](https://arxiv.org/abs/2611.15170). Practice on public or fictional material; no identifiable student or staff information in unapproved services. Compare the consult/draft/act line in [[The Line You Draw]].

## The Reusable-Rule Receipt (November 2026)

When a useful correction becomes a standing AI instruction, add `ORIGINAL CASE:`, `WHY IT WORKED:`, `EXCEPTION:`, and `RECHECKED ON:` to your evidence ticket. The WikiTrace preprint reports that linking AI memory to the original task record reduced failures caused by misleading old lessons in five agent benchmarks; your local rule still needs its own test. [Lee et al., publisher abstract](https://arxiv.org/abs/2611.14320). Try a safely changed fictional case before reusing the rule; see [[The Jagged Frontier]].

If an AI is summarizing a person's views, add `PARTICIPATION CHOICE: direct / represented / decline` and `PERSON APPROVED THE SUMMARY: yes / no`. A preregistered 746-person policy study found that most participants still preferred to participate directly even when agent representatives were available; it did not test your workplace or school. [Anthis et al., publisher abstract](https://arxiv.org/abs/2611.16028). Offer the direct option and keep the refusal path visible with [[The Preference Check]]. Never paste private student or staff input into an unapproved AI service.

## The Finish-Line Check (November 20)

Before approving a public-material AI draft, write three lines on the ticket: `MUST INCLUDE: [one non-negotiable] / CHECK AGAINST: [an independent source or test] / READY FOR A READER WHEN: [one quality sign]`. Then inspect the *finished artifact* against all three. EverydayBench tested digital tasks using preset constraints, live-source checks, and quality criteria; it is a preprint benchmark, not proof this ticket improves your workplace outcomes. [Huang and colleagues, publisher abstract](https://arxiv.org/abs/2611.25146).

Add `ALLOWED ACTION: inspect / draft / submit` and `WHO CAN STOP IT:` before an automated next step. A laboratory-agent demonstration used human-defined campaign limits and auditable, authorized state changes; that specific result does not establish that an AI can safely send school messages or change records without approval. [Liu and colleagues, publisher abstract](https://arxiv.org/abs/2611.25043). Try this on a fictional meeting agenda: allow drafting, but require a person to approve sending. Compare [[The Line You Draw]] and [[The Reliance Audit]].

## The Changed-Chart Ticket (December 4)

On a public or fictional chart, ask AI to change one label or calculation. Before accepting the revision, fill three lines: `OUTPUT: [the changed chart or number] / ORIGINAL: [the underlying formula or source] / EARLIER REQUEST: [the instruction this must not undo]`. Check the original yourself, then mark `preserved / changed / not checked`. In experiments on public team notebooks, agents given a way to see both computations and earlier requests more often found the underlying work and less often undid an earlier change; this was a specific notebook tool, not evidence that any chat interface will do the same. [Gyarmati and colleagues, preprint abstract](https://arxiv.org/abs/2612.05904). For a longer handoff, add `FAILED ATTEMPT:` and `OPEN CAVEAT:` instead of treating a neat activity list as a reason to approve. A small user study of a goal-tree viewer measured perceived helpfulness, not correctness or safety. [Zhang and colleagues, preprint abstract](https://arxiv.org/abs/2612.05953). See [[The Reliance Audit]] and [[Build a Tiny Pipeline]]. Do not upload actual student or personnel records to unapproved tools.

## Related Pages

[[Build a Tiny Pipeline]] · [[First Delegation]] · [[The Daily Standup]] · [[The Evidence Interface]] · [[The Review-First Pattern]] · [[02-Key-Concepts/Trust Calibration|Trust Calibration]] · [[The Translation Layer]] · [[The Reversal Condition]]

## Tags

#practice #orchestrator #workflow
