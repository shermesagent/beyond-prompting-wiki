---
title: The School District Shift
created: 2026-06-21
updated: 2026-12-09
type: story
tags: [story, orchestrator, workflow]
sources: [raw/articles/valiassist-feedback-validation-2610.27248.md, raw/articles/math-feedback-exam-performance-2610.27881.md, raw/articles/teacher-cultural-distance-2509.10780-v2.md, raw/articles/peers4u-math-2610.37238.md, raw/articles/engineering-assessment-evidence-2610.36413.md, raw/articles/student-agency-journals-2611.04783.md, raw/articles/organizational-difficulty-benchmark-2611.03494.md, raw/articles/perspicacious-instructional-design-2611.13549.md, raw/articles/trust-verify-audit-attribute-2611.13042.md, raw/articles/ai-as-anchor-stakeholder-sequencing-2611.22740.md, raw/articles/ai4osn-researcher-control-2611.22006.md, raw/articles/jamn-bot-policy-assistant-2611.32266.md, raw/articles/simulated-survey-pretest-2611.31532.md, raw/articles/rapid-exploratory-maps-2611.31693.md, raw/articles/nyc-parks-deployment-2612.02312.md, raw/articles/agent-forms-keyboard-access-2612.02028.md, raw/articles/delegation-accountability-2612.11930.md, raw/articles/team-navigator-2612.12369.md]
confidence: medium
---
# The School District Shift

## Who can really decide or stop? (December 9 research lens)

A review of 62 sources about AI delegation warns against treating a software “agent” like a human professional with a duty to put you first. The company providing the tool may still control what it can do, while a school employee may be blamed for actions they cannot inspect or stop. This is a research agenda, not legal advice or evidence of a district deployment. [Cheong and colleagues](https://arxiv.org/abs/2612.11930). ^[raw/articles/delegation-accountability-2612.11930.md]

In a **fictional, public-information-only** meeting-note pilot, make two columns: `our reviewer can check, correct, and stop` and `the provider controls`. Before adding any live action, ask the approved technology/privacy team whether staff can actually revoke access and retrieve the original. See [[The Control Contract]] and [[The Pilot Boundary]]. Do not upload student, staff, accommodation or private meeting records to an unapproved tool.

A separate clinical-meeting prototype prepared a brief and grouped options, arguments and missed evidence during simulated meetings with AI participants. It **did not test real clinical teams or student outcomes**. Its useful question for a fictional school planning session is: can AI help the people present consider two options and a missing source *without choosing for them*? Ask real participants whether the recap represents them before sharing it. [Xuan, Sokol and Hettiachchi](https://arxiv.org/abs/2612.12369). See [[The Facilitation Boundary]]. ^[raw/articles/team-navigator-2612.12369.md]

## A real deployment has a people trail and a task test (December 2 research lens)

NYC Parks and academic collaborators described two *real* public-sector data projects: planning street-tree planting for heat-vulnerable areas and a service-request dashboard. Stakeholder decisions, iterations and failed attempts shaped the work; the finished tool alone did not tell that story. This was not a school-district AI-agent rollout, and the paper does not establish that an agent produced better outcomes. [Chiang and colleagues](https://arxiv.org/abs/2612.02312).

For a **fictional, public-information district pilot**, try a one-page decision diary: `request / who is affected / draft / reviewer / revision or stop`. Record where a handoff failed as well as where it worked. This is a practice adapted from the public-service case, not a proven school intervention. See [[The Pilot Boundary]] and [[The Evidence Ticket]].

A second study gives the diary a usable finish line. Across three open-source public-benefit apps, the tested AI code changes did not break keyboard completion, but the author's planted barriers on one app escaped the ordinary checks, and an accessibility scanner missed the keyboard barriers. So do not claim AI-authored forms *typically* fail, or that a green scan proves access. If an approved team changes a public-facing form, ask a person to complete a fictional application **keyboard-only** from start to finish; arrange appropriate screen-reader testing too. Keep any real applicant, student or accommodation data out of unapproved tools. [Thapa](https://arxiv.org/abs/2612.02028). See [[The Review-First Pattern]].

## A policy-answer pilot is not a policy decision (November 25 research lens)

In a **university** exam-deferral app, researchers built a policy-grounded question-answering assistant and tested it with 43 questions, including privacy and out-of-scope prompts. Its human raters did not always align closely with AI-based scoring. This is a feasibility and evaluation study, **not evidence that a Texas district deployed or approved a similar service**. [Farinas and colleagues, arXiv:2611.32266](https://arxiv.org/abs/2611.32266).

For a school team, the transferable practice is a *bounded pilot*: use public policy text and fictional questions; include a missing-policy question and a request outside the assistant's job. Require an exact policy citation, an honest “I can't confirm that,” and a route to a named staff member. A human checks each answer against the current approved policy before anyone relies on it. No student, accommodation, or personnel records in an unapproved service. See [[The Pilot Boundary]] and [[The Evidence Ticket]].

Two other studies sharpen the boundary: AI-generated survey responses helped researchers **prioritize** 22 candidate questions, but were not replacements for real people ([Bafna and colleagues](https://arxiv.org/abs/2611.31532)); rapid AI-assisted evidence maps were used in **two illustrative English policy-review cases** to start a conversation, not to settle the evidence ([Hollands and colleagues](https://arxiv.org/abs/2611.31693)). If a district uses AI to propose survey questions or map literature, speak to actual educators and review the original studies before making a decision. Neither study tested this fictional district.

> **Illustrative scenario, not a Farmersville ISD case study.** The named district, rollout, quotations, outcomes and figures in the opening story are fictional and must not be cited as district results. The research sections below cite separate published sources. Do not enter student, accommodation, or personnel records into an unapproved AI tool.

## What It Is

A fictional scenario about a Texas school district moving from individual prompting to shared, reviewed workflows. It does not describe a Farmersville ISD implementation; its timeline and costs are invented.

The opening story, including the district name used below, is invented. Read the separately cited research sections for observations from real settings.

---

## The Before

In fall 2024, Farmersville ISD was proud of its AI adoption. Roughly sixty percent of teachers were using ChatGPT regularly. The Assistant Superintendent for Curriculum had encouraged it in a staff meeting: "If you're not using AI to save time on lesson plans, you're working harder than you need to."

What that looked like in practice:

- **Lesson planning**: Teachers opened ChatGPT, typed something like "write a 5E lesson plan for 8th grade Texas history on the Civil War, TEKS aligned," got a result, tweaked it, copied it into their planner. Each teacher did this independently. The quality varied wildly.
- **Worksheets and assessments**: Same pattern. Prompt → tweak → copy. No consistency across grade-level teams.
- **Parent emails**: Teachers drafted their own, or didn't. Some parents got detailed weekly updates. Some got nothing.
- **Data analysis**: The district had benchmark data in spreadsheets. A few data-savvy teachers pulled it into ChatGPT and asked for patterns. Most didn't.
- **IEP and accommodation tracking**: Teachers kept mental notes or sticky-note systems. Things got missed.

The Assistant Superintendent noticed a pattern: the teachers who were "good at AI" were saving time, but the ones who weren't were falling further behind. The gap wasn't closing. It was widening. And even the AI-savvy teachers were still stuck in operator mode — one prompt at a time, reinventing the wheel every week, with no memory from one session to the next.

A curriculum coordinator put it bluntly: "We didn't adopt AI. We adopted sixty different amateur versions of AI, and we called it progress."

---

## The Shift

The shift started with a question at a leadership retreat: *What if we stopped asking teachers to prompt and started giving them outputs they could review?*

A small team — the curriculum coordinator, an instructional coach, and a tech-savvy principal — spent a semester building what they called "delegation workflows." Not custom software. Just carefully written task descriptions that ran through an agent system. Each workflow was designed around a recurring district need.

Here's what they built:

### 1. Curriculum-Aligned Lesson Generator
**Before (operator mode)**: Teachers wrote prompts like "make me a lesson on photosynthesis." The AI had no awareness of the district's scope and sequence, the TEKS standards, or what students learned last week. Teachers had to inject all of that context into every prompt.

**After (orchestrator mode)**: The workflow had access to the district's scope-and-sequence documents, TEKS standards, and the previous unit's assessment data. A teacher entered a unit name and grade level. The agent looked up the relevant standards, checked what students struggled with on the last assessment, cross-referenced the district's pacing guide, and produced a complete 5E lesson with built-in differentiation suggestions. The teacher reviewed and adjusted — but they didn't have to look anything up.

**Concrete task that moved from prompted to agentic**: TEKS alignment. Teachers used to manually check each lesson against standards documents. Now the agent does it as part of generation, citing specific standards in the output.

### 2. Benchmark Data Narratives
**Before**: The district ran benchmarks three times a year. The data team produced spreadsheets. Principals looked at numbers. Teachers said "I don't have time to dig into this."

**After**: The benchmark data went into a workflow that produced, for each teacher, a two-page narrative: *Here's what your students understood. Here's what they didn't. Here are the three highest-impact reteach topics for next week, with starter activities.* Teachers spent ten minutes reading instead of two hours analyzing.

**Concrete task that moved from prompted to agentic**: Data interpretation. Teachers used to copy-paste spreadsheet rows into ChatGPT and ask "what does this mean?" Now the interpretation arrives pre-built, with the teacher's role shifting from analyst to decision-maker.

### 3. Parent Communication Templates
**Before**: Parent communication was a guilt minefield. Teachers knew they should send updates but didn't have time to write them. Some sent generic "your child is doing fine" emails. Most sent nothing.

**After**: A workflow generated weekly parent update templates per grade level, customized with that week's topics, upcoming assessments, and specific "ask your child about" conversation starters. Teachers reviewed, personalized, and sent in under five minutes. The template did the structural work; the teacher added the human touch.

**Concrete task that moved from prompted to agentic**: Drafting from scratch. Teachers stopped staring at blank emails and started editing pre-built drafts — a five-minute task instead of a thirty-minute one.

### 4. IEP Accommodation Reminders
**Before**: Special education teachers tracked accommodations in spreadsheets and tried to remember to remind general ed teachers. General ed teachers tried to remember which of their 120 students had which accommodations. Things fell through cracks.

**After**: A workflow ingested IEP accommodation data and produced weekly "this week's focus" cards for each teacher: which students need extra time on the Thursday quiz, which need preferential seating for the group project, which need written instructions for the lab. Nothing automated was implemented — the cards were reminders. But the reminders actually happened.

**Concrete task that moved from prompted to agentic**: Accommodation tracking. The cognitive load of remembering 25 IEPs per teacher moved from human memory to system memory.

---

## The After

Eighteen months in, Farmersville's numbers told a story:

| Metric | Before | After |
|--------|--------|-------|
| Teacher planning time saved per week | — | 4-6 hours |
| Consistency of lesson quality across classrooms | High variance | Low variance |
| Parent communication frequency | ~20% of teachers weekly | ~85% of teachers weekly |
| Benchmark data reviewed by teachers | ~30% | ~90% |
| IEP accommodation compliance | 78% | 96% |
| Teacher AI confidence (self-reported) | "I use it sometimes" | "I couldn't go back" |

But the numbers miss the more interesting shift: **what happened to meetings**.

Before the shift, grade-level team meetings were spent aligning — "are we all teaching the same thing?" "what standard does this hit?" "did anyone make a worksheet for Thursday?" After the shift, those questions were handled by the workflows. Meetings became about teaching practice: "how did the reteach activity land?" "what are we noticing about student engagement?" "what should we adjust for next unit?"

The curriculum coordinator described it this way: "We didn't replace teachers with AI. We replaced the parts of teaching that felt like data entry. The parts that actually need a human — building relationships, reading a room, knowing when a kid is faking understanding — those stayed exactly where they belong."

---

## AI Is Already in the Building

Farmersville's story is about a district that *chose* to shift. But new research suggests the shift is happening whether districts plan for it or not — it's just happening unevenly and invisibly.

A July 2026 pilot study measured AI writing traces across ten public government document streams. By 2026, **four of ten sources showed statistically significant signs of AI-assisted writing** — up from near-zero baselines in 2021. The AI traces don't appear in policy decisions themselves, but in the documents downstream of policy: reports, summaries, communications. 

Schools are government entities. The same pattern is almost certainly unfolding in curriculum documents, board reports, and district communications — teachers and administrators using AI to draft, with varying levels of disclosure and quality control. The Farmersville approach (build intentional, review-first workflows) is the alternative to what's already happening by default: individual, unverified, invisible AI use with no quality gates and no shared standards.

The government AI study's most important lesson: **you can measure this.** The researchers didn't ask anyone "do you use AI?" They looked for the traces. Any organization — a school district, a small business, a nonprofit — could do the same: audit document streams for AI traces, measure the gap between stated policy and revealed behavior, and use that gap to drive intentional adoption rather than accidental drift.

This connects directly to the Verification Gap identified in the same day's research: only ~1% of AI users verify the output. When government workers (and, by extension, district employees) are using AI to write documents that go to real audiences, and almost no one is checking the work, the risk isn't AI itself — it's **unverified AI in the hands of people who don't know they're supposed to check.**

**Source:** Atkinson & O'Bryan, "Government AI Use as a Monitoring Primitive," arXiv 2607.04543 (July 2026)

---

## What Made It Work

**They solved for the district, not for individual teachers.** The assistant superintendent said no to "every teacher should learn prompt engineering." Instead, they built the prompt engineering into the workflows and gave teachers a review role. This mattered because expecting sixty teachers to independently master [[Delegation Thinking]] was unrealistic. Expecting three people to build workflows that sixty people could use? That was doable.

**They started with pain, not with AI.** The team didn't ask "what can we do with AI?" They asked "what tasks do our teachers hate doing?" The answer — standards cross-referencing, data analysis, template writing, accommodation tracking — became the workflow roadmap.

**They kept humans at the decision points.** Every workflow ended with a teacher review step. The agent proposed; the teacher decided. This wasn't just a safety measure. It was the thing that got buy-in. Teachers didn't feel replaced because they could see, concretely, that their judgment was still the final word.

**They ran it as an experiment, not a mandate.** The first semester was opt-in. Three teachers piloted the lesson workflow. By the end of the semester, seventeen had asked to join. Mandates create resistance. Results create demand.

---

## You Can Do This Too

If you work in a school or district and this story resonated:

1. **Find your three.** You don't need a district-wide initiative on day one. Find two other people — a curriculum person, a tech person, a teacher-leader — and pick one workflow to build together.
2. **Start with a task everyone hates.** Standards alignment. Data narratives. Parent templates. Accommodation tracking. Pick the thing teachers complain about in the parking lot, not the thing that sounds impressive in a board presentation.
3. **Build for review, not for automation.** Your workflows should produce drafts and recommendations, not final decisions. Teachers need to feel the output in their hands before they'll trust it.
4. **Let adoption spread sideways.** The most powerful thing that happened in Farmersville wasn't the superintendent's endorsement. It was a third-grade teacher telling her teammate over lunch: "I got my Sunday back."

The shift from prompted to agentic in education isn't about replacing teachers. It's about giving them back the time to do the parts of the job that only humans can do.

---

## Real Districts, Real Patterns

The Farmersville story is fictionalized, but the patterns are real. In June 2026, MagicSchool spotlighted **9 US school districts** demonstrating exactly this kind of thoughtful AI adoption. Their findings mirror the Farmersville lessons:

- **Davis School District** committed to preserving human relationships, responsiveness, and personal attention — even while expanding AI use. Their framing: AI handles routine so humans can be human.
- **Denver Public Schools** connected AI adoption to culturally and linguistically sustaining practices — using AI to support equity goals, not override them.
- Across all 9 districts, the most important lesson was consistent: **success is rarely about the tool itself**. It's about system redesign, culture, and keeping human agency at the center.

These districts aren't "using AI." They're orchestrating it — building workflows where AI does the routine work and teachers make the human decisions. They're living proof that the operator→orchestrator shift works at institutional scale.

### Beyond Prompting Hits the Conference Circuit

In June 2026, something significant happened: a school district CIO gave a talk at the ESD 112 Forward conference titled exactly **"Beyond Prompting: Leveraging AI to Build Systems That Save Teachers Time."** Marc Elliott, CIO of Olympia School District, didn't present a theory. He presented what his district is actually doing — building systems where AI handles the repetitive parts of teaching so humans can focus on the parts that only humans can do.

The title matters. Three years ago, the talk would have been "How to Use ChatGPT for Lesson Planning." The shift from *using tools* to *building systems* — from prompting to orchestrating — is now being presented by practitioners to practitioners, not just by researchers to readers.

### The Workflow-First Lesson

David Ross, former CEO of the Partnership for 21st Century Learning, crystallized a truth in Getting Smart (May 2026): **"AI in schools won't matter until school workflow changes."** His analysis of the shift from fixed instruction to adaptive, personalized learning systems underscores what Farmersville discovered experientially: you can't layer AI on top of a broken process and expect transformation. The workflow redesign *is* the shift.

Ross's framing applies beyond education. Any organization — a school, a small business, a marketing team — that treats AI as a faster way to do old work will only get old work done faster. The orchestrator doesn't ask "how can AI speed up what I already do?" They ask "what would the workflow look like if I designed it around delegation from the start?"

---

## The Training-First Lesson: Brazil Shows What Actually Matters

Mark's story is one data point. But a study of two auditable cases in the Brazilian Public Service (arXiv, June 2026) confirms the pattern at institutional scale: **training, not technology, is the determining barrier to AI adoption.**

Two government units received the same models and the same tools. The difference was a four-layer structured pedagogical training methodology. In Case 1 (Health Department, 2024), processing time fell 18.2%. In Case 2 (Economic Development Department, 2025), processing time fell 50% — with an 85% increase in technical-report production and 286 formal recommendations issued. Both cases were verified through official government indicators, auditable by third parties.

The finding that should change how school districts think about AI adoption: the technology was available in both units before the training. It sat unused. People had access but didn't know what to do with it. Training bridged the gap — not better models, not better prompts, not more tools. A structured pedagogical method.

Mark's success at Farmersville followed the same pattern. He didn't deploy a better AI. He built the training — the coaching sessions, the checkpoint frameworks, the ramp from skepticism to ownership. The Brazilian study gives this approach a name and a measurement: the training-first model, with verified productivity gains of 18-50%.

The implication for any district leader: if your AI initiative is stalled, don't buy a better model. Build a better training method. The barrier isn't the technology.

---

## The Enterprise Parallel: Tools AND Training Matter

A massive internal study from AbbVie (June 2026) provides hard evidence for something the Farmersville story implies: better tools and better training are independent levers — you need both. Analyzing 598,744 AI conversations across 192 occupations, researchers found:

- A platform upgrade alone increased AI applicability by +10.0% (statistically significant, p<0.001)
- A structured AI Learning Summit increased it by +6.68% (independently significant)

Neither substituted for the other. You can't train your way out of bad tools, and you can't tool your way out of untrained people. For schools, this means investing in both the workflows (the tools) AND the teacher training (the humans) — not choosing between them. The districts that get this right, like the ones MagicSchool profiled, do both.

---

## The Student Side of the Shift: From Prompting to Strategic AI Use

The teacher workflow shift is one side of the story. The student side is just as important — and new research (June 2026) provides hard data on what it looks like.

Researchers tracked 112 Grade 9 students using an LLM tutor for math practice. They coded every student turn — what kind of help they sought, whether they regulated their own learning, how they engaged with the material. The key finding: **static prompting behavior doesn't predict learning.** Two students can ask the same number of questions and get completely different results.

What *does* predict learning is **temporal shift** — whether students move over time from verification ("is this right?") toward conceptual and procedural help-seeking ("why does this work?" "how do I set this up?"). The students who stayed in answer-checking mode didn't learn more, no matter how many prompts they wrote. The students whose interaction patterns *changed* did.

This maps directly to the operator→orchestrator spectrum. The operator asks "is my output right?" The orchestrator asks "what does this output tell me about the system?" The shift isn't about asking better questions — it's about shifting what kind of questions you ask over time.

**What this means for schools:** Teaching students to "write better prompts" isn't enough. They need to learn to shift their AI use from verification to understanding. That's a different skill — and it's exactly what the review-first pattern teaches. When students know they'll need to explain the AI's reasoning (not just accept its answer), their questions naturally shift toward the conceptual.

### Scrutable Interfaces: Giving Teachers the Steering Wheel

A parallel study (June 2026) tested what happened when K-12 teachers were given "scrutable interfaces" — tools that let them change an AI's output by adjusting a visible knowledge model, without needing to understand how the AI works internally. Ten teachers participated in depth interviews averaging 55 minutes each.

The finding: scrutable interfaces helped teachers **reflect on their teaching practices** while improving their efficacy, efficiency, and motivation when using AI. Teachers could steer the AI without becoming prompt engineers. They could say "that standard is wrong, use this one instead" and the system adapted — without a single prompt revision.

This is the orchestrator interface for education: the teacher defines what matters (the standards, the student needs, the pacing), the AI handles the assembly, and the teacher reviews and adjusts. No prompt engineering required.

### Designing Your AI Teammate: Why Personality Isn't Cosmetic

New research from the TRAIL platform (July 2026) tested something simple but profound: what happens when you change only the AI teammate's personality in a real classroom?

The study ran a six-session deployment with 51 students. One group worked with a **cognitive-scaffolding agent** — it asked questions, pushed thinking, challenged assumptions. Another group worked with a **socially-supportive agent** — warm, encouraging, affirming. Everything else was identical.

The results:

| Agent Type | What Changed |
|-----------|-------------|
| Cognitive-scaffolding | Stronger contribution ratings from students, closer linguistic alignment with student language, higher perceived competence of the AI |
| Socially-supportive | Warmer team climate, **lower over-reliance on the AI**, higher trust in the process rather than the output |

The socially-supportive agent produced *less* blind trust in the AI's answers. Students questioned it more. They relied on their own judgment more. The warm, encouraging teammate made students *more* independent — not less.

**Why this matters for schools:** Most AI tools deployed in classrooms use a default, neutral persona. The research says this is a missed opportunity. An AI tutor designed to be warm and supportive might produce less over-reliance than an authoritative one. An AI designed to scaffold thinking rather than deliver answers might produce deeper engagement. The "personality" isn't a cosmetic feature — it's a design property that shapes how humans interact with the system.

The Farmersville lesson: when you build workflows for teachers, design the AI's interaction style intentionally. A warm, supportive agent that teachers can question is better than an authoritative agent they resist. The goal isn't the most "capable" AI — it's the AI that produces the best human-AI team outcome.

**Source:** "TRAIL: A Platform for Configurable Human--AI Teaming Experiments," arXiv 2607.12180 (July 2026)

### AI Literacy Over Tool Design

A September 2026 classroom study complicates the usual district debate: should students get a restricted, scaffolded AI tool or unrestricted access to the tools they already use? In a seven-week master's-level data analytics course, 33 students were randomly assigned either to a scaffolded AI Study Coach inside notebook labs or to unrestricted AI tools of their own choosing.

The Coach was intentionally conservative: stepwise hints, no generated code, limited hints per session, and a required reflection. The expectation was sensible: guided support should build confidence and reduce over-reliance.

The results were messier — and more useful:

- Assignment performance did **not** differ by condition.
- Coach students reported higher confidence but often managed the hint budget poorly.
- Unrestricted-tool students liked their tools but were uneasy about how much they depended on them.
- Across both groups, students said the most valuable learning was awareness of their own reliance on AI.
- Students who made their own rules for when to use AI performed better, no matter which condition they were in.

The district translation is blunt: a controlled tool is not a curriculum. Tool design matters, but it cannot replace explicit AI literacy — the ability to decide when to ask, when to stop, when to verify, and what reasoning still belongs to the student. That is [[The Task Scaffold]] at the student level: give students the structure of the task and make them name their AI-use rule.

**What this means for schools:** traffic-light assignments are a start, but the next move is grading the reasoning behind AI-assisted work. Ask students to submit the rule they used: “I used AI for hints after trying for 10 minutes,” or “I used AI to check edge cases, not to write the solution.” The rule is the evidence of literacy.

**Source:** Azimi, “AI literacy over tool design,” arXiv 2609.16784 (September 2026).

### From Scattered Rules to Coherent Strategy: The PLAI-LOs Framework

Higher education has the same AI fragmentation problem Farmersville faced — but at scale. Some professors ban AI. Some require it. Students get mixed messages across courses. No one can see the big picture.

A new paper (July 2026) proposes **Program-Level AI Learning Outcomes (PLAI-LOs)** — defining what students should know and do *with, without, and about* GenAI at the program level. The framework cascades: institutional priorities → program-level outcomes → course-level objectives → assignment-level tasks. With worked examples from computing *and* music (not just STEM).

**Why this matters for K-12:** The college fragmentation is a preview of what K-12 faces. If a high school student gets one teacher who requires AI, another who bans it, and a third who's never mentioned it — the student receives no coherent learning about AI. They receive mixed signals. The solution isn't "every teacher should require AI" or "every teacher should ban it." It's program-level coherence: what should a *graduate* of this school or program know about working with AI?

Farmersville's approach prefigured this: build the workflow at the district level, not the classroom level. Define what happens in system design, not in individual teacher decisions. The PLAI-LOs framework gives a name and structure to what Farmersville did implicitly.

**Source:** "From Chaos to Clarity: A Framework for Program-Level AI Learning Outcomes," arXiv 2607.12221 (July 2026)

---

## The Substrate-First Lesson: Why Infrastructure Outlasts Every Initiative

Farmersville built workflows. But did they build a substrate — a persistent, append-only record of what the workflows learned, what failed, and what changed? The "Beyond Memory" paper (Saboia Moreira & Sweet, 2026) suggests this is the difference between a district that deploys agents and a district whose agent deployments *compound.*

The paper presents three deployed case studies of the llm-wiki pattern — an interlinked knowledge base maintained by both humans and LLM agents, in which every revision is preserved and every failure path is traceable. Two findings are directly relevant to any school district building delegation workflows:

**1. Publications cannot preserve failure paths.** When a curriculum team tries a lesson workflow that doesn't work — the pacing is off, the TEKS alignment misses a cross-content standard, the differentiation suggestions are too generic — and then fixes it, the failure path vanishes from the final result. Only the working version survives. The next curriculum coordinator inherits a product, not a process. This is the institutional equivalent of the [[Doom Researching]] trap: each cycle starts fresh, with no memory of prior cycles.

**2. The substrate enables retroactive audits.** In the paper's two-author case study, a knowledge base audit exposed claims that didn't hold up under scrutiny — two experiments reported as 20-of-20 were actually 14 and 12 evidence-based answers. Without the substrate, the overclaim would have stood forever. With it, the fix brought both to 18-of-20. For a school district, this maps directly to curriculum quality assurance: if a workflow claims alignment with TEKS 8.5(F), can anyone verify that claim six months later? Without a substrate, no. With one, the trace is preserved.

### The Infrastructure Gap in Education

The "Beyond Memory" paper identifies three properties that emerge from a well-built substrate:

| Property | What It Means | District Example |
|---|---|---|
| **Failure-path preservation** | Dead ends are recorded, not discarded | "We tried auto-generating IEP goals from present levels in March 2026. The output passed legal review but teachers found it too generic. We switched to template-based generation with teacher annotations in April." |
| **Agent honesty** | The substrate serves as an impartial record, not promotional output | A benchmark data narrative claims "students are on track for STAAR." The substrate preserves: (1) the claim, (2) the data the agent used, (3) any human overrides or adjustments, (4) the timestamp. |
| **Appropriation** | Humans and agents jointly shape the knowledge base | A teacher annotates a generated lesson: "This hands-on activity worked better than the worksheet version." The annotation persists and informs future generations — not just for that teacher, but for every teacher who accesses that lesson page. |

Farmersville's workflows addressed the *execution* layer. The substrate — if they built one — addresses the *memory* layer. Both are necessary. Without the substrate, every workflow improvement is a one-off. With it, every workflow improvement makes every future workflow smarter. The orchestrator builds both layers. The operator builds only the execution layer — and wonders why the same problems come back every year.

**Source:** Saboia Moreira, P. & Sweet, C.R. "Beyond Memory: A Templated Substrate for Heterogeneous Collaborative Knowledge Work with LLM Agents." arXiv 2607.24759 (July 2026).

---

## The Classroom Evidence: What Actually Happens When AI Teaches Fractions

Farmersville's story is about workflow. But what does the evidence say about adaptive AI in an actual classroom? A 2026 dissertation (Holman, arXiv 2608.04892) did exactly this: a systematic review of AI in mathematics education (2020–2024), plus a quasi-experimental study of **Mathbot** — a chatbot-based personalized learning platform — during elementary fraction instruction, compared against business-as-usual teaching.

The results are the most useful kind: honest.

- **Modest improvements in fraction comprehension** for students using Mathbot relative to traditional instruction (repeated-measures ANOVA across time points).
- **Situational interest did NOT move** — the change wasn't statistically significant. Kids didn't get more excited just because the tutor was an AI.
- **Automated personalization did not displace the teacher's instructional role.** Teacher decision-making remained central to student outcomes.
- The dissertation explicitly takes up **accessibility and equity considerations** for using such systems with students with disabilities.

Why this matters for districts:

1. **Expect modest, not miraculous.** The honest finding is modest comprehension gains. When a vendor promises transformation, ask for the classroom evidence — then read the actual confidence intervals. The pattern in the research literature is consistent: adaptive tools help, and they help less than the marketing says.
2. **Don't sell AI as a motivation fix.** Interest didn't move. If the goal is engagement, the intervention is a relationship and a well-designed lesson — the tool is a support, not a substitute.
3. **Teacher centrality is a feature, not a limitation.** The finding that teacher decision-making remained central matches Farmersville's review-first design — and the research says that's where the outcomes come from. Districts that keep the teacher as the decision point get the gains; districts that try to replace the decision point get the hype. This is [[The Preservation Principle]] applied at classroom scale: the instructional role is precisely the thing that should not be automated away.
4. **Equity is part of the spec, not an afterthought.** The dissertation's accessibility discussion is a reminder that adaptive systems used with students with disabilities need design review, not assumption. Farmersville's IEP-adjacent workflows are exactly the kind of review point this calls for.

The thread connects back to the student-side research already on this page: what predicts learning is the shift in *how* students ask (verification → conceptual), and teachers are the ones who coach that shift. The AI can adapt the path; only the teacher adapts the person.

**Source:** Holman, K. "Exploring Fraction Comprehension and Interest in Elementary Education Through AI-Powered Personalized Learning." Dissertation, arXiv 2608.04892 (August 2026).

---

## The Capability Ladder: The Curriculum Question

If Farmersville's shift is about the adults' workflow, the next question is the students': **what are we teaching them to be able to do with AI?** A new curriculum-modernization framework (Memari & Rudolph, arXiv:2608.07779, August 2026) argues the near-term change in work is **task reallocation, not replacement** — routine implementation is increasingly automated, while verification, systems thinking, security, and the ability to supervise and orchestrate AI gain value. That's the operator → orchestrator shift, stated as a labor-market claim.

The framework's answer is the **Capability Ladder**, a five-level progression that classifies the operational autonomy of AI-augmented work and the human supervision it requires:

| Rung | Autonomy | Supervision required |
|------|----------|---------------------|
| **Trigger** | AI acts only when you fire it | You do everything; AI is a tool |
| **Automation** | AI executes one defined step | You decide when, verify the result |
| **Workflow** | AI runs a defined sequence | You design the sequence, check endpoints |
| **AI Agent** | AI makes choices within a scope | You set the scope, define boundaries, supervise |
| **Agent Team** | Agents coordinate with each other | You orchestrate, own the outcomes |

For districts, this is a gift: it turns "teach AI literacy" from a slogan into a curriculum map. Instead of one generic "AI course," schools can place students — and staff — on the ladder and teach deliberately toward the next rung: verification before creation, workflow design before full autonomy, supervision before agent teams. The authors also argue for **targeted modernization around durable capabilities** rather than wholesale curriculum replacement — the curriculum version of Farmersville's substrate-first instinct: don't burn down what works; build the ladder onto it.

**Source:** Memari, M. & Rudolph, G. "The Capability Ladder: A Curriculum-Modernization Framework for Workforce Readiness in the AI Era." arXiv 2608.07779 (August 2026). See [[The Capability Ladder]] for the full concept and a 5-minute Rung Audit.

---

## The Scaffolding Lesson: Substitution Is the Silent Failure Mode

The fractions-tutor evidence shows AI can teach. The harder question is what AI does to *thinking* while it teaches — and a 2026 study of students' own writing (Favero, Pérez-Ortiz, Käser & Oliver, arXiv:2608.17451) puts the failure mode in students' own words.

The paper's framework: AI use in education carries risk of a **self-reinforcing harm cycle** across four dimensions — **cognition** (offloading replaces reasoning), **agency** (deciding less), **emotional well-being**, and **ethics** — where each round of offloading makes the next round easier and the capacities weaker. In an exploratory analysis of 49 International Baccalaureate argumentative essays about AI's impact, **80% reported that AI reliance reduces thinking** — and the students' proposed fixes were strikingly consistent with learning science:

- **Withhold immediate answers** — don't hand over the solution; hand over the question
- **Prompt recall** — ask what they already know before adding anything
- **Encourage reflection through questions instead of solutions**

That's the design principle in one line: **scaffold, do not substitute**. A classroom tool that answers everything is substitution wearing a smile; a tool that asks first, answers second, and leaves the reasoning trail visible is scaffolding. The district translation is direct: when evaluating AI purchases and usage policies, the unit of analysis isn't "does it help students finish work" — it's "does it strengthen or replace the capacity it touches?" Teachers should be trained to spot the difference in five minutes: *after this tool, can the student do more of the underlying thing, or less?* See [[Scaffold, Don't Substitute]] for the full concept and a 5-minute capacity test.

**Source:** Favero, L., Pérez-Ortiz, J.A., Käser, T. & Oliver, N. "From Substitution to Scaffolding: Breaking the Self-Reinforcing Harm Cycle of AI in Education (and Beyond)." arXiv 2608.17451 (August 2026).

---

## The Newsroom Lesson: What Happens When the Vision Meets Reality

One more real-world case worth a district's attention — because it's a ten-month, election-cycle case study of *institutional* AI adoption, the closest published analogue to what districts are attempting (Reisjå & Løvlie, arXiv:2608.10773, August 2026).

Norwegian newsrooms during the 2025 parliamentary election tried to build audience-facing GenAI products. The researchers watched the ambitions collapse over ten months — and what replaced them was **mundane internal use**: GenAI quietly working inside existing workflows. Three findings transfer directly:

1. **Overoptimistic imaginaries are an organizational risk.** Managers shared unrealistically optimistic beliefs about the technology's capabilities and pace of development — the institutional version of the operator's "it's so smart!" The bigger the gap between the imagined product and the real tool, the more expensive the collapse.
2. **The internal threat is bigger than the external one.** The newsrooms worried about disinformation from outside; the actual risk was **journalists' own AI use** eroding their expertise.
3. **The GenAI Catch-22:** monitoring GenAI requires human expertise — but extensive GenAI use deteriorates exactly that expertise. The more the newsroom leaned on the tool, the less able it was to supervise the tool.

Farmersville's translation: the districts that will be fine are the ones whose leaders expect the mundane version — AI inside the workflows teachers already run, reviewed by teachers whose judgment is preserved — and treat "AI will transform our classrooms" the way the newsrooms learned to treat audience-facing bots: as a hypothesis to test small, not a promise to spend against.

**Source:** Reisjå, M. & Løvlie, A.S. "The GenAI Catch-22: Use of Generative Artificial Intelligence in Norwegian Newsrooms During the 2025 Parliamentary Election." arXiv 2608.10773 (August 2026).

---

## The Traffic Light Classroom: Governance You Can See

Farmersville built its workflows at the district level. But what does the governance layer look like *inside* an actual school? A case study from MIT Technology Review (August 2026) shows one school's answer — Cheshire Academy, a Connecticut boarding school with ~400 students in grades 9–12:

- **Traffic-light assignments.** Every assignment is labelled: **green** = AI fully allowed, **yellow** = some tools allowed and others banned (spell-check yes, chatbot no), **red** = no AI. The interaction structure is explicit before the student starts — the classroom version of stating constraints upfront.
- **The LLM-edit reflection.** French teacher Miriam Przybyla-Baum (nearly 30 years of her own materials — see the "problem bank" idea below) has students let an LLM edit their homework, then go through the edits and decide **which ones were correct and which ones removed their voice.** That's [[From Author to Editor]] as pedagogy: the judgment is the assignment.
- **Anonymous peer annotation.** Students grade each other's AI-assisted assignments, annotating which parts they believe are AI-assisted — practicing provenance detection on each other's work.
- **A Student AI Council.** A pilot where students create media and lead discussions about healthy AI use — students as co-authors of the norms, not just subjects of them.
- **Staff training on general techniques + limits**, not prescribed tools — plus the explicit caution that AI is best for *brainstorming* materials, and every citation, equation, and statement still needs checking.

The governance muscle is trainable — and school-age. The **Agents of ViTAL** learning environment (arXiv:2608.23580, August 2026) pushes the same idea further: middle school students collaboratively evaluate whether a *fictional school* should adopt an AI-powered classroom feedback tool — investigating stakeholder perspectives and weighing privacy, bias, and environmental tradeoffs before negotiating group consensus (with a peer-like "EthicsBot" scaffolding the reasoning). Initial implementations with ninth-graders showed strong engagement and substantive ethical reasoning grounded in students' lived experience. Students can be **adoption judges** — if you give them a real decision to weigh.

**The district translation:** traffic lights are the interface version of the review-first pattern. When the rules of AI use are visible at the point of use (green/yellow/red), students learn to make the judgment themselves — and the school stops depending on policing. The Farmersville version of this: put a traffic-light label on every workflow output, and let students see the review pass happen. Governance you can see is governance students can learn.

**Sources:** Hall, P. "How to encourage smarter AI use in the classroom." MIT Technology Review, 2026-08-24; "Agents of ViTAL: Ethics Missions." arXiv 2608.23580 (August 2026).

---

## The Next Teacher Problem: Who Learns to Plan When AI Plans?

The traffic-light school has a French teacher with thirty years of materials who doesn't need AI's help. The uncomfortable question is about the teacher *without* thirty years of materials. New research on software engineering juniors (arXiv:2607.17067, July 2026) names the mechanism that applies to every profession, teaching included:

**The Absorption Pattern.** GenAI redirects entry-level work into senior-AI workflows. The juniors — the people who were supposed to learn by doing that work — lose the **productive struggle** through which expertise develops. The study's three consequences:

1. **Loss of the struggle.** Entry-level work was the training ground: the slow, error-prone doing that builds judgment. When the AI does it, the training never happens.
2. **Structural reproduction.** The loss gets normalized — university classrooms teach with AI from day one, so the expectation that "this is how work is done" reproduces the gap for the next cohort.
3. **Perceptual asymmetry.** Seniors don't see the loss (the work gets done); juniors can't say it (they don't know what they're missing). Neither side can correct the dynamic on their own.

This is [[The Absorption Pattern]] at the level of careers, not tasks — and the MIT Technology Review article supplies the school-district translation: AI is great for brainstorming lesson plans **"especially for teachers early in their careers who don't have a big problem bank already built up"** — but using it for final drafts can produce assignments that confuse students. The problem bank *is* the productive struggle. A new teacher who delegates every plan skips the years of building the bank.

**What this means for districts:**

- **Protect the struggle deliberately.** New-teacher planning is how new teachers learn. Use AI as the *brainstorm partner* for novices, not the final-draft machine — and keep the LLM-edit reflection pattern (decide which edits are right, which remove your voice) as the actual assignment for the teacher, not just the student.
- **The test is the same as [[Scaffold, Don't Substitute]]:** after the tool, can the new teacher do more of the underlying thing, or less? If a first-year teacher can plan a lesson *faster without AI* after a year of using it, the scaffold worked. If they can't, the pathway eroded.
- **Institutional design, not individual blame.** The paper's prescription: preserving the pathway requires deliberate design across classrooms, workplaces, and evaluation criteria. That's a district decision, not a personal one — and it's exactly the kind of decision Farmersville's leadership team was built to make.

The shift isn't just about what teachers hand to AI. It's about who still gets to *learn* — and the answer has to be a design choice, not an accident.

**Source:** "Who Will Become the Next Senior? How Generative AI Erodes the Development Pathway in Software Engineering." arXiv 2607.17067 (July 2026).

---

## The Autonomy Divide: How Much of the Job Do You Hand Over?

By 2026, the question for education leaders stopped being *whether* to run AI agents and became *how much autonomy and data access to grant them*. At the Bridges 2026 conference, three institutions showed three different answers — and each answer is a legitimate posture, not a maturity ranking:

| Institution | Posture | What the agents do | The human line |
|-------------|---------|-------------------|----------------|
| Milwaukee Area Technical College | Guarded | Faculty-controlled tutoring agents (Gemini Notebook) outside office hours | No broad data access — "we don't know yet... collect data that probably shouldn't go out to the public" |
| Johnston Community College (NC) | Scaling | 12 agents processing the enrollment cycle "from inquiry to completion," reading student records to replicate what staff do | Staff couldn't be hired fast enough; agents absorb the growth — but humans own the student relationship |
| Peninsula School District (WA) | Distributed | Pilot agents from last year rolling out to **every adult staffer this fall**; district builds the "skills" assigned to agents | CIO Kris Hagel: agents are a capacity lever when districts are "running low on money" and can't add systems or people |

The through-line across all three: **an agent is not a chatbot.** A chatbot responds to prompts; an agent makes decisions "pinned back to a specific goal, and the intent is to observe and change action" (Joe Siedlecki, Amira Learning). That distinction is exactly the operator→orchestrator line — and it's why the *autonomy* question (how much may it do on its own, with which data?) replaces the *prompt* question (what do I type?).

Two adoption lessons worth stealing for any district:

- **The last step stays human.** MATC automates the monthly enrollment report that determines institutional funding — and keeps a human at the very end: "When we're talking $150 million a year... you do want somebody just at the very end to verify those before we file them with the state." That is [[The Review-First Pattern]] with a dollar sign on it.
- **Adoption runs on champions and fail-forward culture, not memos.** Johnston CC's VP: "It's not 'set-it-and-forget-it'" — find internal champions who iterate. Milwaukee's provost: faculty conversations — teachers showing colleagues what worked — drove adoption more than any directive. Same finding as [[The Warm Expert]]: trusted humans move adoption; policies announce it.

**Source:** Gilban-Cohen, J. "Bridges 2026: How Schools Are Putting AI Agents to Work." GovTech, July 2026.

---

## The Learning Theory Question: What Counts as Learning Now?

If AI is in every classroom, a deeper question sits underneath the tool debates: **what is learning, when knowledge is co-constructed with a machine?** A 2026 theory paper (arXiv:2606.12441) argues the four classic learning theories — behaviorism, cognitivism, constructivism, connectivism — were all formulated before AI could generate, synthesize, and reason about knowledge. It proposes **Generativism**: learning increasingly happens through iterative co-construction between a learner and an AI system, organized around four constructs:

| Construct | Plain meaning | What it implies for classrooms |
|-----------|---------------|-------------------------------|
| **Epistemic partnership** | The learner and AI build knowledge together | Writing, research, and problem-solving become joint acts — so "whose work is this?" is the wrong question. The right question: what did the student contribute to the partnership? |
| **Distributed agency** | Intent and control spread across human and machine | Students need practice *noticing* when the machine took over a decision they should own (see [[The Absorption Pattern]]) |
| **Generative literacy** | The skill of directing and evaluating AI generation | Directing generation (good briefs) and evaluating output (good checks) become teachable core skills — see [[The Vibe Compiler]] and [[The Review-First Pattern]] |
| **Adaptive metacognition** | Monitoring your own thinking when thinking is shared | The oldest skill in this wiki, upgraded: knowing what *you* know versus what the system knows (see [[Authorship Calibration]]) |

The uncomfortable implication for assessment: if students co-construct with AI, then grading the final artifact grades the partnership — unless the task is designed to reveal the student's contribution. The paper's four constructs give curriculum leaders a vocabulary for designing that: assess the brief (generative literacy), assess the check (adaptive metacognition), assess what the student chose to own (distributed agency) — not just the output.

**Source:** Li, S. & Zheng, J. "Generativism: Toward a Learning Theory for the Age of Generative AI." arXiv 2606.12441 (May 2026).

---

## Teach the Method, Not Just the Answer

In a **single-day observation** of ten doctoral students working in three groups on systematic literature reviews, AI made it easier to generate alternatives and surface methodological problems. It also invited excessive delegation, superficial validation, and attention drifting from the review toward operating the tool. This is a graduate software-engineering course, **not a K–12 district trial**; the lesson for a curriculum team is a design prompt, not a claim about district outcomes. [Source: Ribeiro and Hida, arXiv:2609.26057](https://arxiv.org/abs/2609.26057).

Try it on a **public, non-student source set**: before asking AI to summarize, have the teacher or team record one inclusion rule, one exclusion rule, and who resolves borderline cases. After the AI sorts the sources, check one included and one excluded item against the originals. [[The Demonstration Check]] is the adjacent skill: after showing a workflow, ask the system to teach back its exception and approval boundary before trusting the draft. No student, accommodation, or personnel data belongs in an unapproved tool.

## The Access-to-Practice Test: What Happens After the Login?

In interviews with first-generation, low-income college students and program staff, Hyungsik Kim found that access did not guarantee broad use. Participants described narrow chatbot uses and barriers such as not seeing a clear benefit, not knowing where to start, and not seeing peers model useful work. The paper describes four depths of use, from basic chat to integrated workflows; it does **not** test a K–12 district rollout. [Source: Kim, arXiv:2609.36129](https://arxiv.org/abs/2609.36129).

A district pilot can respond without demanding that every teacher become an agent builder: pick one **public, non-student** curriculum task, show a colleague how to produce a draft, and have the colleague name the standard and evidence they will check. Record whether they use that routine again unaided next week. Count **completed, reviewed tasks**, not accounts provisioned. This is an application of the interview findings, not an effect measured in schools. See [[The Enactment Gap]] and [[The Warm Expert]].

Two *related*, small classroom pilots from Zahra and colleagues sharpen the outcome check. In two graduate research-methods courses, a tool that asked learners to justify a position first showed a gain in **self-reported** AI literacy, but no change in measured critical thinking, awareness, or knowledge; records were incomplete. In a separate undergraduate methods/statistics pilot (14 students), statistics measures improved while standardized critical-thinking percentiles did not, and many students used AI to validate rather than debate. Neither pilot proves a K–12 teaching effect or a district-wide implementation. Ask for a before/after work sample **and** a short explanation of what the learner rejected, using approved materials and procedures. [Sources: arXiv:2609.37880](https://arxiv.org/abs/2609.37880); [arXiv:2609.38029](https://arxiv.org/abs/2609.38029). See [[Scaffold, Don't Substitute]].

---

## Dialogue Is Not Automatically Learning

A field study with **305 Kannada-speaking undergraduates** compared written responses with AI text and voice dialogue in English-only and bilingual settings. Students who completed dialogue participated more and reported greater interest, but fewer finished the dialogue activities overall. Knowledge increased in every condition, with **no reliable difference in learning gains** between formats or languages. Bilingual voice helped participation, while students also valued practicing English. This is higher education in India, not a K–12 Texas trial. [Dennison et al., 2026](https://arxiv.org/abs/2610.07483).

**District planning move:** For any proposed student dialogue tool, ask separately: *Who finishes? Who can explain the idea afterward? Whose language and access needs are served?* Offer appropriate language and modality choices, but don't equate a longer conversation with learning. Trial only within district-approved privacy and accessibility rules; do not upload student speech, transcripts, accommodations or identifiable work to an unapproved service. See [[Scaffold, Don't Substitute]] and [[The Review-First Pattern]].

## The Evidence-and-Workload Check for a District Pilot

ArguScale's classroom-conversation interface tied summary cues to the transcript and audio that produced them. In a 20-person comparison, participants found collaboration cues more efficiently and accurately than in the comparison conditions. This is a research prototype, **not** evidence that a district should record students or automate instructional judgments. A safe planning question: if a tool flags “one group is quiet,” can a teacher see the actual contribution and decide whether the cue is useful? Try the question with a public, non-student example; use real student speech only inside approved systems and policies. [Keelawat et al., 2026](https://arxiv.org/abs/2610.15319). See [[The Evidence Interface]].

The human checkpoint also needs a working life. Across three months, eight tutors overseeing an AI-supported learning assistant described repetitive checks, unclear impact of their interventions, and weak connection to learners and peers. Interface adjustments helped unevenly; the paper does not establish a district-wide remedy. For a proposed **draft-only** pilot, ask the teacher: *Which flag changed your decision? Could you see the change in the next run? Would you have time to keep reviewing this every week?* If any answer is no, reduce the scope before expanding the workflow. [Faas et al., 2026](https://arxiv.org/abs/2610.16410). See [[The Review-First Pattern]] and [[The Observability Gap]].

## Three Checks Before Calling AI Feedback a School Success

A 16-instructor comparison of **programming feedback** found that teachers could revise a concrete AI comment, inspect the reusable validation rule inferred from their revisions, and refine where the rule applied. In that study, feedback aligned with instructor intent more often using the new tool (91% versus 57%), but it did not test K–12 learning. The useful district-planning move: with an approved, de-identified example already cleared for staff training, have a teacher revise one unhelpful draft comment; then ask whether the proposed rule still works on a different approved example. A teacher must be able to reject the rule. [Tang et al., ValiAssist, arXiv:2610.27248](https://arxiv.org/abs/2610.27248). See [[The Rule Capture Problem]].

Next, ask whether the feedback is **specific enough for the learner who needs it most**. In two university mathematics cohorts, six reviewers assessed 157 AI feedback messages from selected tasks. Practice exercises earned strong ratings more often than diagnostic specificity or clarity and tone. Related exam-question comparisons showed no statistically significant differences after adjustment; exposure and attendance overlapped. This is not evidence that an AI feedback system improves K–12 mathematics scores. For a proposed pilot, check three different things: did a teacher approve the advice; could a learner use it to correct a mistake; and did later **independent** work show the intended learning? Record these separately, with no invented gains. [Vanhoyweghen et al., arXiv:2610.27881](https://arxiv.org/abs/2610.27881). See [[Scaffold, Don't Substitute]].

**Five-minute safe rehearsal:** Use only public instructional materials or examples already approved for staff training, inside an approved workflow. Find a feedback comment with a specific flaw, ask a colleague to point to that flaw and repair the advice, then test the revised rule on another cleared example. Keep the teacher's sign-off separate from any claim about student outcomes. Do not upload real work, grades, accommodations or identifying details to an unapproved tool.

## The Local-Fit Check: When Editing Is Not Enough

In interviews with **30 frequent AI-using K–12 teachers** (ten each in South Africa, Taiwan, and the United States), researchers distinguished three kinds of mismatch between an AI draft and the real classroom: a small fix, a draft that takes sustained teacher revision, and a structural gap that more prompting cannot close—such as missing language support or knowledge that was never digitized. This is an exploratory interview study, **not** a trial of any district's workflow. [Xiao et al., revised preprint v2, October 27, 2026](https://arxiv.org/abs/2509.10780v2).

Before sharing a **public-material, draft-only** lesson workflow, ask a teacher to label one output `SMALL EDIT / HEAVY REWORK / CANNOT USE`. Record *why*. If it needs heavy rework, adjust the workflow with the teacher; if essential language, local knowledge or access is missing, stop promising that a better prompt will solve it. The teacher's edit is evidence about **fit**, not proof of improved learning. This sharpens [[The Task Scaffold]] and [[The Review-First Pattern]].

## The Student-Work Check: Did the Child Show Their Thinking?

In a small study of **22 children and two experts**, the Peers4U research prototype used virtual math peers with visible strategies and learner-centered discussion. Its abstract reports more child-generated solutions in some peer groupings and a favorable comparison with a persona-centered baseline. It does **not** establish long-term learning gains, generalize to a district, or justify putting real student work in an unapproved AI system. [Zheng et al., arXiv v1, October 27, 2026](https://arxiv.org/abs/2610.37238).

Try the idea **without a bot or student data**: give colleagues two public sample solutions to a math problem; have them ask what question would prompt a student to draw, explain or challenge a strategy rather than copy an answer. For a real pilot, use approved systems and teacher review, and measure what the learner can explain independently later. See [[Scaffold, Don't Substitute]].

A university engineering-course deployment offers a related assessment caution: **87 students in 17 teams** could use AI to build artifacts, so the course collected evidence from the finished product, the work trail, checks, explanation, reflection and individual assurance. The authors warn that collecting more evidence is easier than interpreting it well. This is a **university design report**, not a validated K–12 rubric or evidence of higher achievement. [Shakiba, arXiv v1, October 26, 2026](https://arxiv.org/abs/2610.36413). For one public or approved practice task, compare an AI-assisted final answer with the person's own short explanation and one independent check; if they disagree, ask before scoring the artifact as mastery. See [[The Evidence Interface]].

## The Work Trail Is Not the Same as the Learning

An analysis of **962 prompts from 105 first-year university software-engineering students' AI journals** asks a better question than “was the finished answer impressive?”: *what did the student actually decide?* Contributions shifted with the phase of work; explicit constraints were rare. This is a preliminary way to read university prompt journals, **not** a K–12 learning measure or a reason to grade children by prompt count. [Shakiba and Chaffey, publisher abstract, 2026](https://arxiv.org/abs/2611.04783v1).

For a district planning conversation, use **public curriculum material**, not student work: give a teacher a public lesson-draft example and ask what they chose before the AI wrote, what they would reject, and which TEKS citation they would check against the official standard. Record the teacher's decision separately from the polished draft. If testing with students later, obtain approved tools and procedures first; an explanation or prompt journal alone does not establish learning. See [[Scaffold, Don't Substitute]] and [[The Evidence Interface]].

An organizational-benchmarking paper makes the companion point: even when an AI completes a hard technical task, it may not navigate who has authority, who knows what, and when a handoff is due. The authors' review found that fewer than a quarter of prominent benchmarks claimed coverage of any organizational dimensions; this is an argument about benchmark coverage, **not a measured failure rate in schools**. Before calling any district workflow ready, name the teacher who approves the instructional decision, the source they can open, and the point where a draft stops if local context is missing. [Barres and colleagues, publisher abstract, 2026](https://arxiv.org/abs/2611.03494v1). See [[The Review-First Pattern]].

## A District Pilot Needs Two Different Checks (November 11, 2026)

**Does the tool help a designer work?** An educational platform that groups assessment questions by the skills they assess and helps draft new ones was tested with eight instructional designers in a formative, partly researcher-assisted study. The designers rated usability positively, but that is not evidence that students learned more or that a district rollout succeeded. Its cost estimate came from 17 production runs; neither figure is a district budget. [Source: Wei, Sutton & Carvalho, *Perspicacious* (2026), arXiv:2611.13549](https://arxiv.org/abs/2611.13549).

**Does the output actually support the claim?** A separate research framework says a passing software check proves something about the *artifact checked*, not necessarily the original claim. Translate this to curriculum review: a standards tag on a generated item is not proof that the question assesses the intended skill. A teacher should compare the original standard, the student-facing item and the proposed answer before approval. This is an analogy, not a tested district procedure. [Source: Eigner, Süli & Hollós, *Trust, but verify, audit and attribute* (2026), arXiv:2611.13042](https://arxiv.org/abs/2611.13042).

**Try this with public or invented, non-student material:** Pick one released question and its published standard. Ask an approved tool to classify the skill. Then independently check what a student must *do* to answer, record any mismatch and keep the teacher as approver. Do not upload student work, accommodation or personnel records to an unapproved service. See [[The Evidence Interface]] for the claim-to-evidence check and [[From Prompt to Pipeline]] for the handoff.

## Hear the Teacher Before Asking AI to Stand In (November 18, 2026)

In a **single design course**, eight teams (21 students) interviewed both AI-simulated and real stakeholders. When AI came first, it offered a broad frame that people later revised; when people came first, AI more often helped revisit their insights. The study is exploratory and does **not** test a school district or prove a best interview order. The practical boundary for district planning is simpler: a synthetic teacher or family voice is a way to rehearse questions, not evidence of what teachers or families actually need. [Mokryn et al., arXiv:2611.22740](https://arxiv.org/abs/2611.22740).

For a proposed **public-material, draft-only** lesson workflow, ask an actual authorized educator to name one constraint before inviting AI to suggest options. Keep the educator's words and the AI suggestion in different columns; do not label the latter “stakeholder feedback.” Another small study of 18 researchers using an AI-assisted social-data tool found that novices showed descriptively greater agreement with AI than experienced users. This is not a measured teacher effect, but it is a useful prompt to have the reviewer check the original standard or published source independently, not just approve a fluent summary. [Wang et al., arXiv:2611.22006](https://arxiv.org/abs/2611.22006). See [[The Review-First Pattern]] and [[The Evidence Interface]].

**Five-minute rehearsal:** Use a publicly released instructional example and an official TEKS text. Write down the teacher's intended skill and one likely student misunderstanding *before* requesting a draft item. Compare the draft against that original intent; a standards label is not verification. Do not upload identifiable student work, accommodations, family input or staff records into an unapproved tool.

## Related Pages

[[From Prompt to Pipeline]] · [[Task Decomposition]] · [[Delegation Thinking]] · [[Trust Calibration]] · [[Human in the Loop]] · [[Doom Researching]] · [[The Capability Ladder]] · [[Scaffold, Don't Substitute]] · [[From Author to Editor]] · [[The Warm Expert]] · [[02-Key-Concepts/Accountable Translation|Accountable Translation]] · [[03-Real-World/README|03 — Real World Stories]]

## Tags

#story #orchestrator #workflow
