---
title: The Engagement Gap
created: 2026-07-04
updated: 2026-12-10
type: concept
tags: [barrier, orchestrator, workflow]
confidence: high
sources:
  - https://www.microsoft.com/en-us/worklab/work-trend-index/agents-human-agency-and-the-opportunity-for-every-organization
  - https://www.weforum.org/stories/2026/06/ai-workplace-adoption-readiness/
  - https://executiveeducation.wharton.upenn.edu/thought-leadership/wharton-at-work/2026/04/a-solution-to-ai-adoption/
  - raw/articles/ai-adaptation-gap-higher-ed-2608.25063.md
  - raw/articles/wired-macmillan-noa-rollout-2026-10-28.md
  - raw/articles/words-deeds-dialogue-prediction-2610.36813.md
  - raw/articles/wired-uk-ai-forecast-sponsor-2026-11-04.md
  - raw/articles/delegation-preferences-2611.09730.md
  - raw/articles/champion-tool-diffusion-2612.02884.md
  - raw/articles/education-implementation-cases-2612.14118.md
  - raw/articles/online-community-question-stewardship-2612.14424.md
---

# The Engagement Gap

## What It Is

The Engagement Gap is the distance between *having* AI available for a task and *actually using it*. It's the simplest barrier in the beyond-prompting shift, and the most overlooked: you've classified the task, you've built the template, you've set up the pipeline — and nobody opens the AI.

This isn't a technology problem. It's a human behavior problem hiding inside a technology rollout.

## Why It Matters for Moving Beyond Prompting

Every framework in this wiki — the Four Decision Labels, Delegation Thinking, task decomposition — assumes that once you've done the thinking, the AI will get used. The Engagement Gap says: that assumption is wrong.

Stanford's SCALE research found that students given access to AI tutors used them for just 2-5 minutes per week. Microsoft's 2026 Work Trend Index identified what they call the "Transformation Paradox": employees are ready to reinvent how they work, but the metrics, incentives, and norms around them reinforce the old way. The World Economic Forum's "5 faces of human readiness" (June 2026) found that top-down AI messaging is colliding with employee reality, producing inconsistent or outright resistant AI use.

For the orchestrator, the Engagement Gap is a design problem. You can't just hand people a tool and a label. Offer an approved, useful place to try it inside the real workflow, keep the task's human route available, and learn from the people who choose not to use it.

## The Three Drivers

**1. Habit Inertia.** People do what they've always done. Opening a new tool — even one that would save time — requires breaking a habit. The first 10 uses are friction. After that, it becomes the new default.

**2. Trust Threshold.** People won't use AI for consequential work until they've seen it succeed on low-stakes work. If the first thing you ask someone to delegate is a high-visibility report, they'll default to their own judgment.

**3. Incentive Misalignment.** People optimize for what they're measured on. If performance reviews reward "tasks completed" rather than "leverage gained," AI adoption is a penalty, not a benefit.

## How to Close It

Wharton's 2026 research provides the core insight: **end-to-end workflow redesign fosters engagement more effectively than tool deployment alone.** The fix isn't "train people harder" — it's "make AI the obvious path."

Three moves that work:

- **Start absurdly small.** Not "use AI for your reports" — "use AI for the subject line." One 30-second task builds the habit without the fear. Stack from there.
- **Build AI into existing workflows, not alongside them.** If people live in Slack, the AI output should appear in Slack. If people work in a shared doc, the AI draft should be already in the doc. Don't make them go somewhere else.
- **Measure leverage, not usage.** Don't track "minutes spent with AI." Track "time saved on recurring tasks" and "new work enabled." People engage when they see the value, not when they see the dashboard.

## How to Spot It in Your Day

You're facing the Engagement Gap when:

- You've built a great template or pipeline that nobody uses
- Someone agrees AI could help with a task — but never opens the tool
- Your team's AI adoption looks good in pilots but flatlines in production
- You hear "I keep meaning to try that" more than "I used it today"

A useful test: if people need constant reminders, ask whether the tool saves *them* work and whether their material is approved for it. Non-use may be a reasonable choice, not a problem to route around.

## The Enterprise View: Adoption at Scale

What does the gap look like when thousands of organizations buy the same tool? A large-scale study of **ChatGPT Enterprise** usage (arXiv:2608.12236, August 2026) provides the first broad picture of firm-level adoption — and it complicates the "people just won't engage" story in three ways:

1. **Adoption is real but concentrated.** ChatGPT Enterprise usage clusters in larger, more valuable, and more R&D-intensive firms. The gap isn't between "adopters" and "non-adopters" — it's between organizations that can absorb AI into existing R&D/technical infrastructure and those that can't.
2. **Usage spans roles, not just tech jobs.** The data shows AI use across a wide range of worker functions — which means the engagement gap isn't a skills-access problem at the individual level. It's an organizational design problem: the firms where AI shows up in many roles have *built the workflows* for it to show up in.
3. **Firms are still actively learning how to integrate.** The paper describes organizations in the middle of figuring out what AI is for — usage patterns evolving, task categories being discovered. Even the adopters are on the [[Knowledge Debt]] side of the ladder; the infrastructure to deploy AI *well* is still being built everywhere.

**What this means for the engagement gap:** the individual story on this page ("start absurdly small, build into existing workflows") is the micro version of what the enterprise data shows at macro scale — engagement follows *organizational infrastructure*, not enthusiasm. The firms with the deepest adoption didn't have employees who were more open to AI; they had coordination, technical absorptive capacity, and the ladder rungs already in place (see [[Knowledge Debt]] for the ladder mechanism).

Two practical reads for your context:

- **If your engagement gap persists, check the infrastructure before the attitudes.** The enterprise data says adoption tracks absorptive capacity, not motivation. Is the tool inside the workflows, or alongside them? Are the review and integration patterns built, or is everyone improvising?
- **You're not behind for a personal reason.** The study's headline — even large, well-resourced firms are still learning how to integrate — is the strongest evidence yet that the gap is systemic, not individual. The countermove is the same as always: build one small rung of the ladder, and let the next adoption be cheaper because you did.

**Source:** arXiv:2608.12236 — "How Organizations Use AI: Evidence from ChatGPT"

## The Structural Read: When the Interface Collapses Engagement

There's a version of the engagement gap where the problem isn't the people at all — it's the *shape of the tool*. A 2026 study of LLM-assisted writing (arXiv:2608.17326) gives a **structural account of disengagement**: students who disengage from AI writing tools aren't simply under-regulated; the interface itself replaces their iterative process with a single finished output, shifting the task from *generation* to *comprehensive evaluation* — and evaluation of a whole polished artifact is so costly that shallow engagement becomes the rational default. The paper calls this **[[02-Key-Concepts/Procedural Collapse|Procedural Collapse]]**: a structural failure mode of LLM interfaces, not a dispositional failure of users.

Why this matters on this page: the engagement gap is usually read as "people won't use the tool." Procedural collapse is the mirror image — *the tool is used, and the engagement it produces is structurally shallow*. Both gaps live on the same spectrum: whenever the interface asks for one big evaluation instead of a series of small moves, the human-side thinking evaporates and the workflow feels hollow.

**The bridge it adds to this page:**

- **Audit the interaction shape, not just the adoption rate.** Before asking "why won't my team open the AI?", ask "when they do, what is the AI asking them to do?" If the default interaction is "produce the whole thing at once," procedural collapse is being induced — and the counter-move is design, not motivation: decomposed stages, goal elicitation first, single-level outputs (the paper's three design directions).
- **Engagement follows structure in both directions.** The enterprise data on this page showed engagement follows organizational infrastructure. The writing study shows engagement follows *interface* infrastructure. Same principle, one level down: design the move to be cheap and the engagement will survive.

**Source:** arXiv:2608.17326 — "Procedural Collapse: A Structural Account of Disengagement in LLM-Assisted Writing" (Kim & Mei).

## The Adaptation Gap: Roles Adapt at Different Speeds

The engagement gap isn't just between *people* and *tools* — it's between **roles in the same building.** A large survey of a teacher-education university (N = 2,121: 1,809 students, 250 faculty, 62 administrative staff; arXiv:2608.25063) found a **pronounced AI adaptation gap across the three groups**:

- **Students reported the highest AI-use intensity and perceived usefulness.** They're already living in the tools — using them more, liking them more.
- **Faculty and administrative staff reported stronger academic-integrity concerns and greater endorsement of responsible-use norms.** They're more cautious — and more convinced the cautiousness is right.
- The gap isn't a personality split; it's a **role split**. The people who write the policies are the most worried about the tool, and the people who use it most are the ones the policies are about.

And here's the number that matters most for closing the gap: in the pooled trust model, **perceived usefulness was the strongest driver of trust in AI (β = 0.402)** — nearly twice the contribution of **institutional policy clarity (β = 0.223)**. Usefulness built trust about twice as effectively as policy did.

**What this means for the engagement gap:** the cautious group (faculty, administrators, and — in your building — the leaders writing the guidance) won't be moved by more policy. They'll be moved by *usefulness they can see*. The policy that helps (β = 0.223) is real but secondary; the winning move is showing the worried group one concrete, low-stakes task where the AI demonstrably helps *them* — not the students, not the tech-forward colleagues. The adaptation gap closes fastest when the most cautious role gets the most personal demonstration.

**Source:** arXiv:2608.25063 — "The AI Adaptation Gap in Higher Education: Students, Faculty, and Administrative Staff"

## When a Rollout Gets a Party but Not a Job

WIRED's Macmillan reporting describes a workplace chatbot that staff say was introduced with a celebration, then sunset in 2025 after some employees found it unreliable or ill-suited to their work. Macmillan's spokesperson disputes how the rollout was described but did not identify specific inaccuracies in the article. This is a contested account, not proof that all publisher AI pilots fail. The useful question is smaller: **what work did staff actually choose to return to the tool for, and could they say no?** ^[raw/articles/wired-macmillan-noa-rollout-2026-10-28.md]

**Try this before a launch:** on a public, non-confidential sample, ask one worker to pick a repetitive task, define a useful result and try a draft-only version. Write down what they would keep, what they would redo and whether the input is approved for that tool. A usage target is not a substitute for their answer. Do not upload manuscripts, student information or performance-review material to an unapproved system. [[The Absent Person Test]] catches people whose material could be included without their say; [[Procedural Standing]] gives them a route to stop or correct it.

## A Promise to Try Is Not a Trial

In a small repeated-game preprint, models that added participants' statements to their past decisions did not improve overall prediction; they leaned too heavily on promises that some participants did not keep. This is an artificial game with 42 users, **not a finding that staff misreport AI use**. Its narrow workplace analogy is useful: stated enthusiasm at a kickoff is not the same as an optional tool solving a real task. ^[raw/articles/words-deeds-dialogue-prediction-2610.36813.md]

**Try this:** invite a voluntary, public-material draft trial. Ask whether the worker kept, changed or discarded the result and why. Do not score an employee's attitude or monitor private tool use as a substitute for asking; retain a human path that works without the AI. [[Human Readiness Archetypes]] helps you meet different starting points without making adoption mandatory.

## A Big Forecast Is Not an Adoption Plan

WIRED reports that UK officials repeatedly cited a £400 billion potential AI benefit from a Google-commissioned 2023 report, while a later government estimate gave a £120 billion central figure by 2030 and a £55 billion–£140 billion range. The report's producer says differing adoption assumptions partly explain the change. These are uncertain forecasts, **not** measured savings or evidence about any school system's return. ^[raw/articles/wired-uk-ai-forecast-sponsor-2026-11-04.md]

**The bridge:** before a team hears a headline productivity promise, put four questions beside it: Who funded this number? What year and adoption assumptions produced it? What would a successful *local* pilot measure? What would make us stop or revise? On a public-material draft, record the actual time saved *and* the time spent checking; never treat tool activation as proof of a benefit. [[The Evidence Ticket]] makes the claim checkable; [[Procedural Standing]] gives workers a route to challenge the plan.

## Ask What People Want to Keep

Non-use is not always reluctance to learn. In a scenario survey of 289 U.S. adults who had previously used AI, preferences for automation varied across 45 everyday and work situations. People who expected a task to feel less fulfilling when automated tended to prefer less automation; open responses often favored AI doing substantial work **while a person kept a say or the final decision**. These are stated preferences in hypothetical scenarios, not proof of what a particular team will do at work. ^[raw/articles/delegation-preferences-2611.09730.md]

**Try this before asking for adoption:** describe one *public, low-stakes* task and ask a colleague which part they would gladly hand off, which part they want to do together and which decision they want to keep. Offer a manual path. If the proposed workflow takes away the part they value, change the workflow before calling the gap an attitude problem. If the resulting label could affect someone else, use [[The Fairness Dashboard Trap]] to test it and [[The Absent Person Test]] to identify the person who was not asked.

## A Listing Still Needs a Handoff

An LLM-agent simulation inspired by a South Korean public-sector AI champion program found that working tools often stopped at passive listings; direct colleague handoffs were rare. The authors used no real-program data, so this is a question to test locally, not proof about public-sector staff. ^[raw/articles/champion-tool-diffusion-2612.02884.md]

**Try this with an approved, low-risk tool:** name one willing colleague, one public-material task, a test date and a way to report what they kept or rejected. If nobody can try it, do not call a catalog entry adoption. Before sharing inputs, use [[The Absent Person Test]]; before declaring success, use [[04-Barriers-and-Bridges/Trust Calibration|Trust Calibration]] to ask for an independent quality check.

## Let People Shape the Trial (December 10)

A review of **78 vendor-published education AI implementation cases** found impact evaluation, user-centered design and customization among its most frequently reported factors. The cases were selected and described by vendors; the review does **not** prove these factors caused better learning or that a particular district's rollout worked. Use them as questions for a small trial, not as a sales checklist. ^[raw/articles/education-implementation-cases-2612.14118.md]

**Try this before adopting a workflow:** invite a teacher to choose a public, low-stakes task; agree what a useful draft looks like; let them keep, edit or discard it; and record the actual checking burden. Ask who can correct or stop the process. Another study of online communities found volunteer moderators were consulted on AI trials without an option to refuse; that does not describe school pilots, but it is a useful reminder that consultation without a real choice is thin participation. ^[raw/articles/online-community-question-stewardship-2612.14424.md] For an individual question-first rehearsal, see [[Prompt as Safety Blanket]]; for a decision about who is empowered to pause a trial, see [[Procedural Standing]]. Never enter student or personnel information into an unapproved tool.

## Related Pages

[[The Four Decision Labels]] · [[Delegation Thinking]] · [[Why This Matters]] · [[The Orchestrator Mindset]] · [[Human Readiness Archetypes]] · [[Knowledge Debt]]

## Tags

#barrier #orchestrator #workflow
