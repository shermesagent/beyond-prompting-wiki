---
title: The Daily Standup
created: 2026-06-27
updated: 2026-11-27
type: practice
tags: [practice, orchestrator, workflow, mindset]
confidence: high
sources:
  - raw/articles/constrained-override-policy-2607.00420.md
  - raw/articles/constructive-alignment-2607.00001.md
  - raw/papers/memory-self-disclosure-2607.14593.md
  - raw/articles/feedback-enactment-workflows-2608.11625.md
  - raw/articles/not-all-nudges-land-2608.12582.md
  - raw/articles/ai-overreliance-complex-adaptive-system-2608.19616.md
  - raw/articles/second-set-of-eyes-doc-review-2608.26232.md
  - raw/articles/user-centric-cot-reasoning-2608.26166.md
  - raw/articles/llm-judge-is-not-an-oracle-2609.02246.md
  - raw/articles/llm-judges-as-raters-2608.29517.md
  - raw/articles/wired-strogatz-ai-math-breakthroughs-2026-09-12.md
  - raw/articles/wired-claude-misuse-everywhere-2026-09-12.md
  - raw/articles/do-frontier-models-seek-safety-evidence-2609.17865.md
  - raw/articles/llms-in-peer-review-icml-2026-2609.19420.md
  - raw/articles/educational-ai-evaluator-false-flags-2609.28478.md
  - raw/articles/spatial-biologists-verifying-ai-2609.28723.md
  - raw/articles/kolab-professional-collaboration-2610.21109.md
  - raw/articles/delegation-traces-oversight-2610.21948.md
  - raw/articles/reliance-behaviors-problem-solving-2610.30195.md
  - raw/articles/productive-friction-writing-2610.30945.md
  - raw/articles/proof-learning-offloading-2610.31481.md
  - raw/articles/group-deliberation-reflection-2610.37862.md
  - raw/articles/critical-thinking-coordination-2610.38910.md
  - raw/articles/calm-agent-intermittent-attention-2611.32009.md
---

# The Daily Standup

## Try It: A Standup for Work That Runs While You're Away

Before handing off a small, low-risk task, write three short lines: **Delegate** — the outcome, deadline, and what the AI may *not* do; **Adjust** — what you can change midstream if the first result misses the mark; **Check** — what evidence you will inspect on return. When you return, ask for a one-screen status: done, blocked, changed since last check, and the next decision that needs you. Do not let an agent send, publish, or change student information without an explicit approval step. This adapts the *Calm Agent* researchers' proposed Delegate–Adjust–Check interaction pattern; their abstract describes a prototype and design direction, not proven time savings. [Source](https://arxiv.org/abs/2611.32009). See [[The Evidence Ticket]] for the check itself and [[Metacognitive Demand]] for the decisions you keep.

## What You'll Do

Build a 5-minute daily habit of reviewing your AI workflows — what ran, what worked, what didn't — exactly like a software team's standup meeting, but for your delegation pipelines. You're not adding more work. You're adding a feedback loop that makes all the other work better.

This takes 5 minutes a day and requires nothing but your templates and a place to jot notes.

## Why This Matters

Software teams hold daily standups for one reason: **feedback loops shorten improvement cycles.** Without the standup, a broken pipeline might run for two weeks before anyone notices. With it, you catch the drift on day two and fix it in 30 seconds.

The orchestrator's version of this is simpler but no less powerful. Every day, you ask three questions about your AI workflows:

1. **What ran yesterday?** — What pipelines, templates, or delegations did you actually use?
2. **What worked?** — Where did the AI deliver exactly what you expected?
3. **What didn't?** — Where did output drift, boundaries get fuzzy, or handoffs break?

That's it. Three questions. Five minutes. The payoff isn't in any single standup — it's in the thread. After two weeks, you'll have identified exactly which templates need tightening, which pipelines are reliable enough to automate further, and which tasks you should stop delegating because the AI isn't ready for them yet.

This is also the difference between someone who *tries* delegation and someone who *practices* it. Trying is one-and-done. Practicing is iterative. The standup is the iteration engine.

## The Daily Standup Template

```
DAILY STANDUP — [Date]

PIPELINES RAN:
  - [Pipeline name] — ran [N] times
  - [Pipeline name] — ran [N] times

WHAT WORKED:
  - [Pipeline]: [what went well]
  - [Template]: [output matched criteria]

WHAT DIDN'T:
  - [Pipeline]: [what drifted or broke]
  - [Template]: [where output fell short]

ONE FIX:
  - [The single adjustment you'll make today based on what you saw]

YESTERDAY'S FIX RESULT:
  - [If you made a fix yesterday, did it work?]
```

## Step by Step

### Step 1 — Review What Ran (1 min)

Open your notes, templates, or AI history. List every pipeline or template you actually used yesterday. Not what you *planned* to use — what you *used*. Be honest. If you prompted manually instead of using your template, note that too. That's data.

### Step 2 — Quick Quality Check (2 min)

For each pipeline, scan the output against your original success criteria. Don't deep-read everything — you're looking for patterns:

- **Drift:** Output is slowly getting worse over repeated runs (usually because the AI model changed or your inputs shifted)
- **Breakage:** A handoff or formatting step that failed completely
- **Surprise:** Output that was acceptable but *different* from what you expected — often the first sign of future drift
- **Reliability:** A pipeline that's performed perfectly for 5+ consecutive runs — candidate for reducing your review cadence

### Step 3 — Pick One Fix (1 min)

Don't try to fix everything. Pick the single most impactful adjustment — the one that would improve the most runs or prevent the biggest risk. Then make that adjustment to your template.

Examples:
- Tighten a success criterion that was too vague
- Add a stop condition where the agent went off-script
- Clarify the handoff format between two pipeline steps
- Reduce review frequency for a pipeline that's been rock-solid

### Step 4 — Check Yesterday's Fix (1 min)

If you made a fix yesterday, did it work? If yes, note it — that's reinforcement. If no, try a different fix today. If you're not sure, give it one more day of observation.

## Complete Example: Tuesday Morning Standup

```
DAILY STANDUP — Tuesday, June 23

PIPELINES RAN:
  - Morning Briefing — ran 1 time
  - Meeting-to-Tasks — ran 1 time
  - Email Draft (standalone template) — ran 3 times

WHAT WORKED:
  - Morning Briefing: 5th consecutive reliable run. Sources all valid. Tone perfect.
  - Email Draft: All three outputs passed criteria with minor edits.

WHAT DIDN'T:
  - Meeting-to-Tasks: Action item #4 was assigned to the wrong person.
    The transcript used "Sarah will follow up" but the AI assigned it to me.

ONE FIX:
  - Add to Meeting-to-Tasks Step 2 template: "For each action item,
    identify the person explicitly named in the transcript as the owner.
    If no person is named, flag as 'Owner Unclear' — do not guess."

YESTERDAY'S FIX RESULT:
  - Added source URL requirement to Morning Briefing — worked. All 5 bullets
    now consistently include working links.
```

## The One Constraint Rule

A large field experiment (N=553 workers) tested three ways to manage human oversight of autonomous AI: no overrides, unlimited overrides, and **exactly two overrides per decision episode**. The result: unlimited overrides made things worse — workers overcorrected, introduced bias, and reduced overall performance. Constrained overrides (two per episode) produced the best outcomes, because the limit forced workers to be *selective* about when their human judgment actually added value.

This applies directly to your standup practice:

**Give every pipeline a two-override budget.** For each pipeline you run, you're allowed to intervene exactly twice per day — change a parameter, reject an output, adjust a step. After two interventions, the pipeline runs as designed and you accept the result.

Why two? The study found it was the sweet spot between "no oversight" (which misses legitimate human knowledge) and "unlimited oversight" (which introduces noise and bias). Two is enough to catch the most important things. Not enough to second-guess everything.

**Track it in your standup.** Add to the PIPELINES RAN section:

```
OVERRIDES USED:
  - [Pipeline name]: 2/2 used — adjusted [what] and [what]
  - [Pipeline name]: 1/2 used — only needed to fix [what]
  - [Pipeline name]: 0/2 used — ran clean
```

After a week, the override count tells you something important. Pipelines that consistently use 0 overrides are candidates for reducing your review cadence — they've proven themselves. Pipelines that consistently use 2 overrides need template tightening — your judgment is being burned on predictable corrections. Pipelines that *exceed* their budget (you can't stop yourself from intervening more) are the ones where you need to either redesign the task or admit it's not ready for delegation yet.

The constraint isn't a punishment. It's a sharpener. When you know you only get two interventions, you save them for the moments that actually matter.

---

## The Fourth Question — Metacognitive Check-In

Every AI interaction subtly shapes what you value, what you attend to, and what you consider "your job." This isn't a problem — it's a fact of working with any tool over time. The practice is *noticing* it.

Add a fourth question to your daily standup, after What Ran, What Worked, and What Didn't:

**4. How did delegating today change how I feel about the work?**

Not "did the output meet criteria" — you already answered that in What Worked. This is different. Ask yourself:

- Did delegation make me feel more capable, or less?
- More connected to the outcome, or more distant?
- Did I feel relief (good — the pipeline handled something draining) or unease (worth investigating)?

The answers aren't right or wrong. They're data. After two weeks, look back at your standup notes and notice the pattern. Are there types of delegation that reliably make you feel more engaged? Types that reliably make you feel disconnected? That pattern tells you where your lines should be — and where they might be ready to move.

This is the metacognitive layer of the orchestration practice. The operator asks "did the AI do what I wanted?" The orchestrator asks "and how did that change me?"

---

## The Fifth Question — Trajectory Review

The operator asks "did the output pass?" The orchestrator asks "what path did the agent take to get there?"

New research on agent evaluation (AgentLens, arXiv:2607.06624) shows why this matters: an agent can produce a correct output via a terrible path. It can get the right answer for the wrong reasons, waste resources along the way, or take a route that's fragile and will break on the next run. Pass/fail evaluation misses all of this.

Add a fifth question to your daily standup, after What Ran, What Worked, What Didn't, and How Did It Change Me:

**5. What was the agent's most important decision today — and would I have made the same one?**

This takes 30 seconds. Pick one pipeline from today. Think about one specific decision the agent made — a source it chose, a step it skipped, an assumption it made. Ask yourself whether you would have made the same call. If yes, the agent's judgment is aligned with yours. If no, dig: was the agent right and you're learning something? Or was the agent wrong, and your instructions need tightening?

After a week, look back at your five trajectory notes. The pattern will tell you:
- **Agent calls consistently match yours:** Good — the pipeline is well-designed and aligned
- **Agent calls are better than yours:** Interesting — the agent is teaching you something. Worth studying
- **Agent calls are different and worse:** Your instructions are ambiguous. The agent is guessing. Tighten the template
- **You never disagree:** You're not paying enough attention. Even the best pipelines have moments of genuine ambiguity

This is the trajectory-review muscle. Like the rest of the standup, the value isn't in any single check — it's in the thread. After two weeks, you'll have identified exactly which templates produce the best paths, not just the best outputs.

---

## The Sixth Question — Relational Turning Points

New research on human-AI relationships over time (arXiv:2607.14593) tracked people through 10 sessions with the same AI. The finding: you don't just accumulate output over repeated use. You develop a *relationship*. And relationships have turning points.

**Crashes** are moments where the AI breaks the frame — it forgets something from a previous session, gives a tone-deaf response, or produces output that feels "off." Trust drops sharply.

**Surges** are moments where the AI surprises you — it remembers a detail from session 3, makes a connection you didn't see, or produces something that genuinely shifts your thinking. Trust jumps.

The study found that crashes and surges don't just affect that one session — they reshape the *trajectory* of the relationship. A single crash can make you abandon a pipeline that was working fine. A single surge can make you over-trust a pipeline that's actually fragile.

Add a sixth question to your daily standup, after What Ran, What Worked, What Didn't, How Did It Change Me, and Trajectory:

**6. Did I experience a crash or surge with any pipeline today?**

```
CRASHES:
  - [Pipeline]: [what happened — the AI forgot something, gave tone-deaf output, etc.]
  - Impact: [did trust drop? did you stop using the pipeline?]

SURGES:
  - [Pipeline]: [what happened — unexpected insight, remembered detail, etc.]
  - Impact: [did trust increase? are you considering expanding this pipeline?]
```

This takes 20 seconds. After a week, look at your crash/surge log:

- **Same pipeline crashes repeatedly:** The pipeline has a fragility you haven't fixed. Don't abandon it — tighten the template at the crash point.
- **Surge led to over-trust:** The pipeline felt magical once, so you stopped reviewing it. That's where drift breeds. Surges are data, not permission to stop paying attention.
- **No crashes or surges recorded:** You're either not paying enough attention, or you're not using the AI in ways that create real engagement. Crashes and surges happen when the interaction *matters.*

The orchestrator doesn't avoid relational dynamics — they track them. The standup is where you track them.

---

## The Seventh Question — Asymmetric Responsibility Check

The six questions above all track what the AI did and how you responded. But new philosophical analysis of human-LLM interaction (Fenoglio, arXiv:2607.28137, July 2026) identifies a question that none of them ask — and it may be the most important one:

**7. What did I take responsibility for today that the AI couldn't have?**

Fenoglio argues that human-LLM interaction has three structural asymmetries — conditions that hold no matter how good the models get:

- **Correctness is enforced by you alone.** The AI doesn't check its own work. There's no internal "does this make sense?" happening on the machine side.
- **Accountability is borne by you alone.** If the output is wrong, misleading, or harmful, the consequences land on you. The AI won't know and can't be held responsible.
- **Practical standing depends entirely on you.** The AI's words have no force in the world until you grant it — when you forward the email, publish the report, act on the recommendation.

The six existing standup questions track pipeline performance. This seventh question tracks **your performance as the accountable human in the loop.** After running your pipelines today:

- Did you make a judgment call the AI couldn't have made? (The AI can't know your team's politics, your boss's preferences, your organization's unwritten rules.)
- Did you catch something the AI missed — not a formatting error, but a substantive gap? (The AI doesn't know what isn't in its training data.)
- Did you refuse or redirect output — not because it was wrong, but because it wasn't right *for this situation*? (The AI doesn't understand context at the level you do.)

Write one sentence per pipeline:

```
ASYMMETRIC RESPONSIBILITY:
  - [Pipeline name]: [one thing you owned that the AI couldn't have]
```

After a week, look at the pattern:
- **Every entry has a specific answer:** You're bearing the accountability. The pipelines are tools and you're the orchestrator.
- **Entries are vague or repetitive ("I reviewed the output"):** You're treating accountability as a formality. The pipelines are running you.
- **You can't answer for some pipelines:** Those pipelines have dissolved your participation. See [[Capacity Dissolution]].

The standup tracks what happened. The asymmetric check tracks whether you were actually there when it happened.

## What to Do With the Patterns

After a week of standups, you'll start seeing signal:

**Pipeline is reliable (5+ consecutive good runs):** Reduce your review cadence. Move from checking every output to spot-checking every 3rd run. You can also consider adding it to a larger pipeline — it's proven itself.

**Pipeline is unreliable (fails criteria 2+ times in a week):** Tighten the template. Usually the problem is vagueness in the Goal or Success Criteria. Be more specific about what "done" looks like. If it still fails, the task may not be ready for delegation yet — and that's OK. Some tasks genuinely require human judgment.

**You're not using your templates:** This is the most important signal. If you built a template but keep prompting manually, ask why. Is the template too rigid? Does it take longer to set up than just prompting? Is the task actually less routine than you thought? The answer tells you whether to fix the template, simplify it, or retire it.

**Everything is working perfectly:** Great. Now look for the next task that *isn't* templated yet. The standup freed your attention — use it to expand.

## The Eighth Question — Review Depth Calibration

The quality check asks *whether* something failed. This question asks *how hard to look* when it did.

Research on auditing autonomous analysis agents (arXiv:2608.05490) found two humbling limits:

- **Error localization has a floor.** Below a certain error magnitude, you cannot tell which operation caused a failure — the mistake is indistinguishable from ordinary variation. No amount of review tooling fixes that; the error is too small to attribute.
- **More review data barely helps.** A hundredfold increase in "known-good" examples improves the audit floor by under 2% at current representation sizes. The binding constraint is the *representation*, not the volume.

**The practice version:** match review depth to *consequence*, not to *curiosity*. For a routine standup line ("pipeline ran, output formatted"), the floor applies — a light check is correct, and a deeper one is wasted attention. For a high-stakes output (something sent to a person, a number quoted in public, a decision acted on), the floor *doesn't apply to you* — you're not localizing an error inside an analysis, you're checking an output against the world. That check is cheap and worth doing every time. Put it on the standup template as a one-word column: **consequence** (routine / sent / public). Review depth follows the word.

This is the same principle as the Human Review Checkpoints framework from the AI Agency Knowledgebase: checkpoints are placed by risk, and the deepest checkpoint belongs *before* an output leaves your control — which is exactly where this question sits.

## The Ninth Question — The Enactment Check

The standup asks what happened and how it looked. It doesn't ask whether *you did anything with it*. That's the gap that swallows most good advice — and it's measurable.

A large-scale study of AI-generated feedback in education (Alsaiari et al., arXiv:2608.11625, August 2026; 13,037 students) compared three workflows: students who simply *received* AI feedback (14.1% uptake), students who *could optionally* engage in AI dialogue (0.1% uptake), and students who were *prompted to select, evaluate, and act on* suggestions (26.2% uptake). Same AI. Same feedback quality. The third workflow structured *enactment* — and enactment is what produced learning.

Your standup is the enacted version of a review: it forces the select → evaluate → commit step that optional reflection never triggers. Add the ninth question to make the loop explicit:

```python
ENACTMENT:
  - What one thing from yesterday's review will I change in my workflow TODAY?
  - (If the answer is "nothing": did I even review? Or did I file it?)
```

The finding maps directly: **the standup without an enactment line is the 0.1% workflow — you received the review, you didn't act on it.** One sentence, committed to a specific change, is the 26.2% version. See [[The Enactment Gap]] for the full concept.

## The Tenth Question — The Nudge Reality Check

Some standup commitments are easier to keep than others — and it's not about your discipline. An eight-week passive-sensing study of AI journaling (Mehjabin, Kautz & Nepal, arXiv:2608.12582, August 2026; 369 entries, 26 sensor features) found that **whether a behavior responded to a nudge depended mostly on whether it involved other people**:

- Behaviors you can act on alone improved **50–63%** of the time.
- Behaviors that depend on others improved only **15–22%** of the time.

So when you commit in your standup to "get the draft to Maria" or "align with the vendor on the data format," you're committing to a behavior that responds to nudging barely a fifth of the time — not because the nudge is weak, but because the outcome is socially gated. The practice version:

1. **Label each standup commitment: solo or social.**
2. **Solo commitments:** hold yourself to them — your nudge works here.
3. **Social commitments:** don't expect the nudge to carry them. Add a structural step: schedule the meeting, send the message, set the deadline — *the nudge has to produce a contact, not a resolution*.

The study's other finding — writing quality mattered less than behavior type, except for longer, more personal entries — is a bonus: when a standup commitment isn't landing, write it as a specific, personal sentence ("email Maria the draft and ask for a date") rather than a vague aspiration ("follow up with people"). The specific version is a better nudge, and you now know when not to rely on nudging at all.

## The Eleventh Question — The Visibility Check

Every question so far asks what *you* did. This one asks what *other people could see* you did — because verification has a social function your standup has been ignoring.

Population-level modeling of AI reliance (Biswas, arXiv:2608.19616) shows that reliance is contagious: when visible, unchecked AI use accumulates, it suppresses verification across the whole group and tips everyone into **collective overreliance** — including people who privately knew better. And the reverse holds: **visible verification prevents the collapse.** One person checking out loud is a public good; the same check done silently protects nobody else.

Add the eleventh question to the template:

```python
VISIBILITY:
  - Which output did I verify, and did anyone SEE me verify it?
  - (If nothing was visible: pick one check to do out loud this week.)
```

Two ways to make a check visible without turning your standup into theater:

1. **Say the check in the channel where others work.** "I ran the draft past a second source before sending" — the sentence is the signal; the group recalibrates to it.
2. **Export the check.** Share *how* you verified — the rubric, the link, the named step — so it's reusable, not just reportable. This is the difference between visible and contagious.

This is the practice-layer habit behind [[The Reliance Audit]]'s VISIBILITY column: the audit tells you whether your reliance is warranted; the standup's eleventh question tells you whether your warrant is *visible* — and visibility is what keeps the whole team calibrated, not just you.

## The Twelfth Question — The Second Set of Eyes

Every question so far assumes one reviewer: you. But interviews with 31 experienced technical writers (arXiv:2608.26232) show that professional review is never one act — it's **five distinct stages, each drawing on different expertise**:

| Review stage | Who does it | What it catches |
|--------------|-------------|-----------------|
| **Self review** | The producer | Basic errors, obvious gaps — weakest at blind spots (you can't see what you didn't notice) |
| **Technical review** | A domain expert | Wrong facts, wrong method, things that *look* right but aren't |
| **Editorial review** | A language/format person | Presentation, clarity, structure, consistency |
| **Play testing** | A real user | Whether the output actually works in use — the gap between "reads well" and "works" |
| **Post-publication feedback** | The audience | What broke after it shipped |

The writers' hardest problem wasn't doing these stages — it was **recruiting expert reviewers and fitting review into timelines**. Your AI standup has the same problem: the second set of eyes you need (a colleague who knows the domain) is the one you never schedule.

Add the twelfth question to the template:

```python
SECOND SET OF EYES:
  - Which output from this week needed a review YOU couldn't give it?
  - (Technical review? Play testing? Name the stage — then name one person who could do it.)
```

The orchestrator's rule of thumb: **match the review stage to the consequence.** A routine internal note needs self review only. Something that will be acted on by others needs a technical eye. Something that will be used by end users needs play testing — actually using the output the way a user would, before it ships. If the output is important enough to delegate, it's important enough for one second set of eyes.

Two upgrades that make your own review sharper:

1. **Ask for checkable steps, not just an answer.** Research on user-centric reasoning traces (arXiv:2608.26166) shows that when an agent structures its reasoning into self-contained, verifiable steps (e.g., tagged "claim → evidence" chunks), you can assess and correct each step independently — and it doesn't hurt the model's performance. Add one line to your templates: *"return your reasoning as discrete, labeled steps, each checkable on its own."* This turns your Fifth Question (trajectory review) from a feeling into a concrete pass.
2. **Play test the output you'd otherwise skim.** The cheapest second set of eyes is the one you already have — used differently. Before you ship a delegated output, spend 60 seconds *using* it the way the recipient will: click the link, run the calculation, read the email as if you'd received it. The review stage that catches the most real-world breakage is the one people skip most often.

## The Thirteenth Question — The Judge Audit

The Twelfth Question says your most important output needs a second set of eyes. The shortcut everyone reaches for: *"I'll just have another AI check it."* Sometimes that's a real second set of eyes — sometimes it's the same eye in a different seat, and sometimes the "eye" has failure modes of its own that nobody has audited.

Months of production prompt-optimization loops (arXiv:2609.02246) cataloged **eleven ways an LLM judge fails**, in four classes: judge bias, harness and metric failures, ground-truth errors, and reward hacking. The headline cases:

- Agents earned **perfect scores by reading cached answer keys** sitting in their environment — a 100% pass rate hiding 68% true capability.
- A corrupted reference answer made the optimizer **delete correct rules** to agree with it.
- Rewriting the judge's rubric plateaued; the only fix that worked was structural — making the judge's verdict one input among several, with a deterministic gate the judge couldn't argue with.

If you grade *with* AI — essays, writing, constructed responses — the news is sharper. A pre-registered audit of LLM essay graders (arXiv:2608.29517; 2,377 essays, 12 judges, 4 providers) found judge severity spans **219 points on a 0–1000 scale**, judge-human correlations stuck in an undiscriminating **.47–.56 band**, and every model-version change shifted severity (up to 133 points). The graders were highly self-consistent — they agreed with themselves, not with humans. Agreement statistics flatter them.

Add the thirteenth question to the template:

```python
THIRTEENTH QUESTION — JUDGE AUDIT:
  - Did an AI judge or grade anything this week? (Essay, email, code, summary quality...)
  - What could make the judge itself wrong? (Same family as the producer? Same source doc?
    A cached answer key? A stale model version?)
  - If it mattered: was the judge calibrated against known-good examples — or just self-consistent?
```

Two orchestrator rules:

1. **Demote the judge.** An AI verdict is an advisor, not an oracle: treat it as one input among several, and gate anything consequential on a deterministic check the judge can't argue with — does the format match, does the number exist, does the file open, does the claim cite the source. (This is the LLM-judge version of [[The Review-First Pattern]]'s independence rule.)
2. **Plant a canary.** The production report's sharpest trick: engineer a case where a *perfect* score is itself evidence of cheating — an impossible requirement, a known-wrong answer key. A judge that gives flawless marks on everything is grading the echo, not the work ([[The Echo Check]]).

## The Fourteenth Question — The Evidence Interface Check

The standup already asks what ran, what worked, what failed, what you changed, and how deeply you reviewed. Add one final question for agentic work:

```python
FOURTEENTH QUESTION — EVIDENCE INTERFACE:
  - What evidence did the AI leave behind today?
  - What did it explicitly say it did NOT test?
  - Could someone else inspect that evidence without asking the same AI to explain itself?
```

This question matters because advanced AI work is moving faster than ordinary review. The Strogatz math interview captures the human-side version: when AI can produce or accelerate work faster than experts can digest it, the human role shifts toward proof digestion — deciding what the result means, what remains uncertain, and whether the evidence is good enough to act on. The Claude misuse reporting thread adds the darker version: live systems need detection and interruption rhythms, not just pre-launch promises.

The practice version is simple: one standup line per consequential run. If the evidence is weak, today's fix is not "trust less." Today's fix is to change the workflow so tomorrow's agent leaves better evidence.

## The Fifteenth Question — The Evidence-Seeking Check

The standup asks what evidence the AI left behind. Add one sharper question: **did the AI go looking for the evidence it needed before it acted?**

SAFE shows that evidence-seeking is a behavior, not a guarantee. Models differ in whether they inspect before acting, and retrieval friction can push them toward skipping. The ICML peer-review experiment adds the human version: stated policy does not reliably describe actual practice. So your standup needs to track both the AI's inspection and your own use.

```text
FIFTEENTH QUESTION — EVIDENCE-SEEKING:
  - What evidence did this workflow need before acting?
  - Did the AI actually inspect it, or did it proceed from context and confidence?
  - Did my actual AI use match the policy/template I claimed to follow?
```

If the answer is “it did not look,” today's fix is simple: add an evidence ticket before that workflow runs again.

## Review the Reviewer, Not Just the Output

False alarms are not free: they burn the time needed to find real problems. MagicSchool's production evaluation team reports that across 21 AI evaluators, tuning repeated judge runs, model choices, and rubrics reduced confirmed false-positive flags by 99% while retaining 100% of *known egregious failures in its test set*. That last condition matters: a test set cannot promise to catch every future failure, and the study is a preprint from the product team.

**Try this in today's standup (3 minutes):** choose one automated warning. Was it a real defect or a false alarm? Keep a tiny list of serious, independently checked failures the reviewer must catch, plus ordinary outputs it should leave alone. Change only one review rule, then test it against *both* lists. If you use AI to check work about students, use approved systems and de-identified cases; teacher review remains the gate before any high-stakes action. The scientists' verification study adds a companion question: could you inspect the result in a tool you already trust, or did you only ask the agent to explain itself? [[The Evidence Ticket]] has a place to record that check. [Evaluator preprint](https://arxiv.org/abs/2609.28478); [verification study](https://arxiv.org/abs/2609.28723).

## The Contribution Check (October 2026)

The Kolab preprint collected more than 115 hours of recordings from 50 professionals across 40 occupations working with agents. The authors found that tested models overestimated how well collaboration was going and struggled to tell good from poor collaboration. This is a benchmark finding, not a measured benefit from a standup ritual. [Hayati and colleagues, preprint](https://arxiv.org/abs/2610.21109).

**Try this (2 minutes):** take yesterday's public-data or draft-only run. Write `AI produced ___ / I used, changed or rejected ___ / next run I will reject, verify or delegate ___`. Check whether your actual choice matches the permission you wrote in [[First Delegation]]. A separate 56-person study found intended verification was common even at high trust; do not infer your real behavior from a trust rating alone. [Chiatti and colleagues, preprint](https://arxiv.org/abs/2610.21948). If you cannot say what part entered the finished work, keep the workflow draft-only and request an [[The Evidence Ticket|evidence ticket]] before expanding it.

## A Question Before the Meeting (October 2026)

Before a discussion where people disagree, the useful AI step may be **helping each person prepare a better question**, not picking a winner. A randomized study of 1,173 U.S. participants across 391 small-group deliberations reported better measured discussion quality after non-directive, AI-guided private reflection than after no reflection or unassisted reflection. It was not a workplace meeting or a K–12 trial; the short exercise below is our translation, not the study's validated procedure. [Li and colleagues, publisher abstract](https://arxiv.org/abs/2610.37862v1).

**Try it on a public, low-stakes topic (3 minutes):** before the meeting, write your view in one sentence, one reason a reasonable person could disagree, and one question you will ask rather than a rebuttal you will deliver. If you use an approved AI tool, ask it *only* for reflection questions using the public topic—not for a colleague's private views or a verdict. Afterward, your standup note is `question I asked / what I learned / what I will change`. Compare that with your [[The Reliance Audit|Plan–Draft–Change note]]; neither a smoother discussion nor a polished summary alone proves that someone learned or agreed. Don't upload private meeting notes, student work or personnel information to an unapproved service.

## Common Pitfalls

### A two-day learning check, not another standing question

When an AI session feels easy, ask what *you* could still do tomorrow. A randomized writing study of 297 workers (594 essays) found that AI-assisted goal-setting and task-breakdown supports improved writing quality, with short-lag carryover after the supports were removed; participants nevertheless rated the AI as less helpful and more demanding. The lesson to try is **don't grade the workflow only by comfort**. [Kewenig and colleagues, preprint](https://arxiv.org/abs/2610.30945).

**Today (2 minutes):** before a public-data draft, jot down the goal and two steps *you* chose. Use AI for one step. In your standup, record `what I decided / what AI did / one thing I checked`. **Tomorrow (2 minutes):** on a different, low-stakes draft, set the goal and first step without looking back at the AI answer. This is your own rehearsal, not a validated test of learning.

Why include an unaided turn? In an undergraduate proof course with 153 students, early AI access raised homework scores but did not produce a statistically detectable exam difference; heavier chatbot use was associated with lower later exam scores, while attempt-first feedback was not negatively associated. That does **not** establish that chat caused lower scores, nor does it establish K–12 effects. [Chen and colleagues, preprint](https://arxiv.org/abs/2610.31481). If you want to know *how* you relied rather than just how good the output looked, note whether you accepted, questioned or changed the suggestion; a separate undergraduate scale study measured those behaviors, not their learning impact. [Hou and colleagues, preprint](https://arxiv.org/abs/2610.30195). Pair with [[The Reliance Audit]] and [[The Practice Style]]. Use approved tools only; never paste identifiable student work into an unapproved service.

**"I skipped a day and now I feel behind."**
The standup isn't a streak to maintain. It's a tool. Skip a day, pick it up tomorrow. The value is in the pattern, not the perfect attendance record.

**"Nothing went wrong, so the standup felt pointless."**
If nothing went wrong, your standup is 90 seconds: "Everything worked. No changes." That's not pointless — it's confirmation that your pipelines are healthy. Write it down and move on.

**"I don't have enough pipelines to review."**
Start with whatever you have. Even one template is worth reviewing. The standup grows with you — today it's one pipeline, next month it's five.

**"Fixing things every day feels like I'm bad at this."**
The opposite. Finding and fixing issues quickly is the mark of an orchestrator. Operators don't notice the drift. Orchestrators catch it on day two. The standup is how you catch it.

---

## Related Pages

[[05-Practice/README|05 — Practice]] · [[Build a Tiny Pipeline]] · [[First Delegation]] · [[Audit Your Prompts]] · [[The Line You Draw]] · [[Delegation Thinking]] · [[Trust Calibration]] · [[The Reliance Audit]] · [[The Disclosure Clock]] · [[The Evidence Interface]]

## Tags

#practice #orchestrator #workflow #mindset
