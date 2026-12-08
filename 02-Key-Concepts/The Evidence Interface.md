---
title: The Evidence Interface
created: 2026-09-13
updated: 2026-12-08
type: concept
tags: [concept, workflow, orchestrator]
sources:
  - raw/articles/zvi-astra-hard-to-monitor-2026-09-08.md
  - raw/articles/wired-strogatz-ai-math-breakthroughs-2026-09-12.md
  - raw/articles/openai-devin-tests-work-with-astra-2026-09-11.md
  - raw/articles/openai-data-agent-put-data-to-work-2026-09-10.md
  - raw/articles/wired-claude-misuse-everywhere-2026-09-12.md
  - raw/articles/willison-voice-blog-feature-review-2026-10-09.md
  - raw/articles/mittr-robotics-demo-vs-deployment-2026-10-08.md
  - raw/articles/agentic-delegation-failures-2610.34748.md
  - raw/articles/visible-reasoning-decision-logs-2610.35483.md
  - raw/articles/census-btos-ai-wording-2025-12-03.md
  - raw/articles/willison-census-question-change-2026-11-02.md
  - raw/articles/known-good-known-bad-2611.11673.md
  - raw/articles/wording-matters-ai-policy-2611.11072.md
  - raw/articles/shared-reasoning-workspace-2611.40014.md
  - raw/articles/clinical-agent-audit-trail-2611.40996.md
  - raw/articles/cached-tool-read-provenance-2612.04590.md
  - raw/articles/conversation-recovery-2612.08625.md
  - raw/articles/design-decision-provenance-2612.09120.md
confidence: medium
---

# The Evidence Interface

## What It Is

The evidence interface is the part of an AI workflow that shows you **what proof the system left behind**. Not a confident paragraph. Not a friendly explanation. Proof you can inspect: a test report, a source link, a screenshot, a dashboard definition, a log, a recording, a citation, a list of what was not checked.

Plain version: before you give an AI more independence, ask, *"What evidence will I see when it is done?"*

## Why It Matters for Moving Beyond Prompting

Operators mostly judge the answer in front of them. Orchestrators judge the system that produced it. That gets harder as agents become more capable, because the real work can happen outside the visible chat transcript.

The September 2026 monitorability thread makes this practical. If chain-of-thought becomes less reliable as a window into the model's work, then "show your reasoning" is not enough. You need evidence outside the model's own narration: tests, traces, recordings, dashboards, permissions, caveats, and independent checks.

The shift is not from trust to distrust. It is from **trusting the answer** to **trusting the evidence around the answer**.

## How to Spot It in Your Day
**Which read produced this reply?** Pan and Wang tested tool traces that distinguish a fresh file read, a request joining a read already under way, and a reply reused from a cache. A generic cache marker alone missed part of that distinction in their tested setup. For a time-sensitive public source, ask for the source's version or effective date, then open the original yourself; a citation or a cached tool reply does not prove the latest version was used. Their tracing result does not show that every cached answer is wrong. [Preprint](https://arxiv.org/abs/2612.04590). ^[raw/articles/cached-tool-read-provenance-2612.04590.md] Connect this check to the reviewer access in [[The Delegation Agreement]] and the real tool boundary in [[The Control Contract]].


You are missing an evidence interface when:

- The AI says it checked something, but you cannot see the check.
- A dashboard appears, but the data source, definition, or permission boundary is hidden.
- A coding or writing agent returns a polished result with no test output, source list, or untested-area note.
- A reviewer says "looks good" but cannot point to the artifact that made it good.
- You are deciding whether to approve based on confidence, tone, or speed.

You have a working evidence interface when:

| Question | Good evidence looks like |
|---|---|
| What proves it worked? | Test output, source links, screenshots, run logs, simulator recordings, dashboard lineage |
| What was not checked? | A short untested-area list, not a vague "limitations" paragraph |
| Who produced the evidence? | A separate tool, human reviewer, source document, or deterministic check |
| Can someone challenge it? | A named review point, rollback path, or escalation lane |

## Try This

### The 5-Minute Evidence Interface Audit

Pick one AI task you used or approved this week.

1. **Name the action.** What did the AI do or recommend?
2. **Name the proof.** What artifact shows it worked?
3. **Name the blind spot.** What did the AI not test or not know?
4. **Name the verifier.** Was the proof produced by the same AI, or by something independent?
5. **Set the autonomy level.** Weak evidence = assistant mode. Strong, independent evidence = maybe more autonomy.

The rule is simple: **no evidence, no autonomy.** Not because AI is bad. Because delegation without evidence is surrender with better branding.

## Ask Who Did the Work Behind the Demo

In Simon Willison's firsthand account, the voice-driven build looked nearly finished, but the pull-request review exposed an import that still needed a different approach for private data. The preview showed appearance and progress; the code review exposed the mechanism. Save **both** the visible result and the inspection point. [Willison](https://simonwillison.net/2026/Oct/9/built-using-my-voice/). ^[raw/articles/willison-voice-blog-feature-review-2026-10-09.md]

MIT Technology Review's robotics feature describes demonstrations that may hide scripted steps or remote human control. This is a cross-domain warning, not a claim that desk-work agents are robots: a video of success does not tell you which steps were autonomous, which conditions were controlled, or what happened on failure. [MIT Technology Review](https://www.technologyreview.com/2026/10/08/1145923/ai-breakthroughs-in-robotics-wont-change-your-life-any-time-soon/). ^[raw/articles/mittr-robotics-demo-vs-deployment-2026-10-08.md]

**Add three lines to your evidence ticket:** `Demonstrated step / Human or scripted assistance / What happened on a changed-condition rerun`. On a public, low-stakes task, if you cannot fill a line from an independent artifact or an observer, keep the workflow in a trial. See [[The Demonstration Check]] and [[The Evidence Ticket]].

## Show Progress and Show the Source (October 2026)

A [study of agent-delegation failures](https://arxiv.org/abs/2610.34748) drew a failure map from 163,487 Reddit posts and followed up with 73 agent users. Participants tended to rate the more severe failures as harder to notice; the authors also singled out agents that keep running without making progress as an under-studied problem. Posts and perceptions are **not** a measured failure rate for your own agent. They do suggest an evidence interface needs a progress signal, not just an activity spinner. ^[raw/articles/agentic-delegation-failures-2610.34748.md]

Another [preprint on visible decision logs](https://arxiv.org/abs/2610.35483) pairs a short rationale with the tool-derived evidence that most influenced a recommendation. In its 50-person formative evaluation, 92% said the ranked evidence helped them understand and trust the recommendation; that is **perceived usefulness**, not a measured reduction in wrong answers. A source ranking is a place to start checking, not permission to skip opening the source. ^[raw/articles/visible-reasoning-decision-logs-2610.35483.md]

**Try this in five minutes:** for a draft-only summary of a public article, request `LAST COMPLETED STEP / NEXT STEP / CLAIM / EXACT SOURCE PASSAGE / WHAT I DID NOT CHECK`. Open the passage yourself. If the agent reports repeated activity without a completed step, pause and re-scope the task. If the passage does not support the claim, correct the draft before using it. This is a curator exercise, not an intervention tested in either study; use no private student or personnel data in an unapproved tool.

## Keep the question with the result

An AI-generated trend chart needs the exact survey question alongside its source and date. The Census Bureau says its broader AI-use wording required a new series; without that note, a line could look like adoption changed when the *measurement* changed. Simon Willison's November 2 walkthrough shows the check in practice. [Census wording note](https://www.census.gov/hfp/btos/downloads/AI%20Question%20Wording%20Updates.pdf) · [Willison's walkthrough](https://simonwillison.net/2026/Nov/2/census-bureau-super-intelligence/). ^[raw/articles/census-btos-ai-wording-2025-12-03.md] ^[raw/articles/willison-census-question-change-2026-11-02.md]

In five minutes, use a public chart: copy its question, population, and dates onto a note. If any changed mid-line, label the break instead of claiming a clean trend. This pairs with [[Trust Calibration]] and [[The Review-First Pattern]].

## Separate Detection From Repair

An instructor's small chemistry demonstration tested one verified case and five altered cases. The AI eventually flagged all intended changes, but in one case it retained a wrong downstream calculation after spotting the bad unit. This is a single-case demonstration, not a measured failure rate across agents. [Lavinda, preprint](https://arxiv.org/abs/2611.11673). ^[raw/articles/known-good-known-bad-2611.11673.md]

When an AI flags a problem, ask for **two artifacts**: the specific source-backed correction and the *recomputed final result*. Check the latter independently. [[The Known-Case Check]] turns this into a five-minute public-information trial; never use private student or staff records as test cases.

The same evidence principle applies to rules: a policy that says what is forbidden but lacks an approved-use example or a clear review route is hard to follow in practice. University policy interviews describe uncertainty and faculty approval workload, not causal effects of one wording choice. On a team policy card, name the local policy owner and the route for questions before changing the rule. [Mehreen and colleagues, preprint](https://arxiv.org/abs/2611.11072). ^[raw/articles/wording-matters-ai-policy-2611.11072.md]

## Keep the Reasoning Editable, but Verify the Record

A [proposed shared reasoning workspace](https://arxiv.org/abs/2611.40014) puts assumptions, answers and evidence where a person can inspect and revise them before the next AI response. It is a prototype with an evaluation agenda, not evidence that this interface improves outcomes. For a public, draft-only task, keep an `ASSUMPTION / SOURCE / CHANGE MADE` note beside the draft and check that the changed assumption appears in the next version. The AI's explanation is a useful map of what to inspect, not independent proof. ^[raw/articles/shared-reasoning-workspace-2611.40014.md]

In [tests of one clinical-research agent system](https://arxiv.org/abs/2611.40996), a forged sender could appear in a seemingly authoritative audit record; verifying identity through credentials prevented the tested attempts in the hardened system. That is not a measured risk rate for everyday tools. For your own low-stakes workflow, ask whether a log entry's author comes from an independently checked system or merely an AI-written statement. Where you cannot tell, keep a person at the approval gate. See [[The Control Contract]]. ^[raw/articles/clinical-agent-audit-trail-2611.40996.md]

## Recover the decision, not just the answer

An interview and task-observation study with eight graduate researchers found that asking AI the same question again can produce relevant information without recovering the earlier wording or context. A seven-person formative evaluation found that search with contextual previews helped people identify candidate responses; this is not a deployment outcome study. Save the exact approved passage, date and reason for the choice. When work resumes, compare the reopened version with that saved record instead of assuming a fresh reply is the old decision. [Kwon and colleagues](https://arxiv.org/abs/2612.08625). ^[raw/articles/conversation-recovery-2612.08625.md]

A review of 31 learning-analytics articles found that the reported success measure often was not an intended learning outcome and that deployment authority was frequently unreported. This is about **reporting**, not proof that nobody had authority. Add `SUCCESS MEANS / DECIDED BY / CHANGED AFTER FEEDBACK / CAN STOP` to your evidence note before a pilot. [[The Judgment Trace]] helps capture the human choice behind those fields. [Wróblewska and Kucia](https://arxiv.org/abs/2612.09120). ^[raw/articles/design-decision-provenance-2612.09120.md]

## Related Pages

[[The Review-First Pattern]] · [[Trust Calibration]] · [[Build a Tiny Pipeline]] · [[The Daily Standup]] · [[The Disclosure Clock]] · [[Communication Primitives]] · [[The Echo Check]] · [[The Confidence Gap]] · [[Run-to-Run Variance]] · [[The Known-Case Check]] · [[The Control Contract]] · [[The Judgment Trace]]

## Tags

#concept #workflow #orchestrator
