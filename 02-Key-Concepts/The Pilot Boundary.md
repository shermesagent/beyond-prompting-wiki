---
title: The Pilot Boundary
created: 2026-11-25
updated: 2026-11-29
type: concept
tags: [concept, workflow, orchestrator]
sources: [raw/articles/jamn-bot-policy-assistant-2611.32266.md, raw/articles/simulated-survey-pretest-2611.31532.md, raw/articles/rapid-exploratory-maps-2611.31693.md, raw/articles/metr-control-assessment-proposal-2026.md]
confidence: medium
---
# The Pilot Boundary

## What It Is
The line between **trying a helper** and **trusting it with a real decision**. A pilot can show where an AI assistant is useful, but a good draft answer or simulated response does not prove that a person, policy or community agrees.

## Why It Matters for Moving Beyond Prompting
When you move from a one-off prompt to a repeatable workflow, the same unchecked mistake can happen again and again. Three different research settings show distinct boundaries: a university policy assistant was tested with 43 questions, including privacy and out-of-scope requests; simulated survey answers helped prioritize candidate questions before real respondents answered; and fast AI-assisted maps helped frame policy-review questions. None makes the resulting answer a substitute for a policy owner, a real respondent or a completed evidence review. [University assistant](https://arxiv.org/abs/2611.32266) · [survey pretest](https://arxiv.org/abs/2611.31532) · [evidence maps](https://arxiv.org/abs/2611.31693). The last article offers two illustrative policy-review cases; broader usefulness remains unassessed.

## How to Spot It in Your Day
- **Policy lookup:** The assistant finds the paragraph; a person checks the current policy and decides how it applies.
- **Survey design:** AI suggests which question may confuse people; actual people tell you what they mean.
- **Evidence gathering:** AI groups studies; a reviewer checks the original studies before recommending action.

**A visible alert is not a completed review.** METR's proposal for assessing internal AI agents separates three questions: was the activity recorded, did a warning reach a person, and did that person respond in time? It proposes tests, not measured results for a school or business. In a draft-only pilot, write down these handoff points before giving a helper more access. [METR proposal](https://metr.org/blog/2026-10-14-control-assessment-proposal/). ^[raw/articles/metr-control-assessment-proposal-2026.md]

## Try This
Use a *public* policy or fictional customer FAQ and write three questions: one answered directly, one ambiguous, and one outside the document. Ask a helper to cite the exact passage or say it cannot confirm. Check each response yourself. Record **PASS / NEEDS REVIEW / STOP**, the source line and who would approve a real release. Leave sending, purchasing and student-facing actions disabled. Never put identifiable student, accommodation or personnel data in an unapproved tool.

For one harmless run, trace `draft created → source checked → exception noticed → person accepts or stops`. If you cannot name who receives an exception or locate the draft, do not widen the pilot. Record the gap in [[The Evidence Ticket]] and set reviewer access in [[The Delegation Agreement]].

## Related Pages
[[The School District Shift]] · [[Small Business Automation]] · [[The Evidence Ticket]] · [[Verification Debt]] · [[The Delegation Agreement]]

## Tags
#concept #workflow #orchestrator
