---
title: The Delegation Agreement
created: 2026-11-22
updated: 2026-12-06
type: concept
tags: [concept, workflow, orchestrator]
confidence: medium
sources:
  - raw/articles/stanford-future-of-work-agents.md
  - raw/articles/nist-generative-ai-profile-600-1.md
  - raw/articles/microsoft-frontier-firm-work-trend-2025.md
  - raw/articles/openai-embedded-assessments-2026.md
  - raw/articles/apollo-embedded-evaluations-pilot-2026.md
  - raw/articles/orgworld-coworker-benchmark-2612.04464.md
  - raw/articles/cached-tool-read-provenance-2612.04590.md
---

# The Delegation Agreement

## What It Is

A short agreement between the person doing a job and the person setting up AI help: **what the AI may prepare, what it may access, who checks the result, and what remains a human decision**. It can be a note on a page, not a contract or a new software system.

## Why It Matters for Moving Beyond Prompting

An operator can ask for a draft without changing a workflow. An orchestrator has to decide where the draft goes next and who has permission to act. Stanford's worker research reports a preference for substantial human agency in many collaborations; Microsoft's Work Trend Index describes task-directed agents inside human-led teams. Neither proves this specific agreement improves outcomes. The agreement is our practical way to make the handoff visible. [Stanford SALT Lab](https://futureofwork.saltlab.stanford.edu/) · [Microsoft WorkLab](https://www.microsoft.com/en-us/worklab/work-trend-index/2025-the-year-the-frontier-firm-is-born). ^[raw/articles/stanford-future-of-work-agents.md] ^[raw/articles/microsoft-frontier-firm-work-trend-2025.md]

NIST's voluntary generative-AI risk profile provides a broader reason to think about risks throughout design and use. The four questions below are a curator exercise, **not a NIST-endorsed checklist**. [NIST AI 600-1](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence). ^[raw/articles/nist-generative-ai-profile-600-1.md]

## How to Spot It in Your Day

**Sunday cross-section check — a handoff is complete only when every required piece is done.** In ORGWorld, an agent had to finish an entire simulated company workday without a prohibited action; the leading tested model solved 69.6% of those constructed days. This is not a real-office success rate. It is a reason to review the *whole handoff*, not the first attractive draft. Add `ALL REQUIRED OUTPUTS: ___ / FORBIDDEN ACTION: ___ / UNFINISHED STEP OWNER: ___` to your agreement. A separate tool-tracing study shows why the reviewer also needs to know whether evidence came from a fresh read, shared work or an older cached result; a plausible reply alone does not settle that question. [ORGWorld](https://arxiv.org/abs/2612.04464) · [Pan and Wang](https://arxiv.org/abs/2612.04590). ^[raw/articles/orgworld-coworker-benchmark-2612.04464.md] ^[raw/articles/cached-tool-read-provenance-2612.04590.md] See [[The Control Contract]] for actual permissions and [[The Evidence Interface]] for the source check.

A team asks AI to prepare a meeting recap. Everyone agrees it may use the public agenda, one colleague checks the recap against their notes, and the team lead sends the approved version. No one quietly gives the tool access to private personnel or student files.

**Sunday cross-check — the reviewer needs an agreement too.** OpenAI and Apollo describe an assessor pilot with agreed access to records and limits on what can be disclosed. Apollo argues reviewers must also be allowed to explain what they could not examine. These are plans, not completed safety findings. For a small team, the parallel is simple: name which original documents the checker can open and how they flag a missing source. Someone who only sees the AI's finished paragraph cannot check its evidence. [OpenAI](https://openai.com/index/our-first-phase-of-embedded-assessments/) · [Apollo](https://www.apolloresearch.ai/blog/pilot-towards-embedded-evaluations). ^[raw/articles/openai-embedded-assessments-2026.md] ^[raw/articles/apollo-embedded-evaluations-pilot-2026.md]

## Try This

**Five-minute rehearsal, using only public or fictional material:** Write four lines for one recurring task: `AI PREPARES: ___ / AI MAY READ: ___ / HUMAN CHECKS: ___ / HUMAN DECIDES OR SENDS: ___`. Ask the person who does the work whether that division is actually useful. If they disagree, change the agreement before building the automation. Keep personal or confidential data out of unapproved tools. Put the check and exact approved version in [[The Evidence Ticket]]; use [[The Facilitation Boundary]] when the output shapes a group decision.

Add one line: `REVIEWER CAN SEE: ___ / REVIEWER CANNOT SEE: ___ / HOW TO FLAG A GAP: ___`. If the checker cannot open the original public source, stop at draft. See [[The Pilot Boundary]] before widening the pilot.

## Related Pages

[[The Facilitation Boundary]] · [[The Evidence Ticket]] · [[First Delegation]] · [[The Authority Switch]] · [[The Pilot Boundary]]

## Tags

#concept #workflow #orchestrator
