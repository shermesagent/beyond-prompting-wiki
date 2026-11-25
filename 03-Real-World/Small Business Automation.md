# Small Business Automation

## Try a small pilot before promising automation (November 25 research lens)

The bakery below is invented. For a real small team, start with one public-facing FAQ or a practice survey, not live orders or customer data. A university team tested a policy-answer assistant on 43 questions, including privacy and out-of-scope requests; they reported that AI scoring only partly matched human judgment ([Farinas and colleagues](https://arxiv.org/abs/2611.32266)). That supports testing answers with people; it does **not** establish that a bakery chatbot is safe or effective.

Try five fictional customer questions, including one with no answer in your published policy. Record the draft answer, the exact policy line it uses, whether it should decline, and the person who approves it. Keep sending and ordering turned **off**. See [[The Pilot Boundary]] and [[The Review-First Pattern]]. A separate prospective survey study suggests simulated responses may help choose what to ask next, not tell you what customers actually believe ([Bafna and colleagues](https://arxiv.org/abs/2611.31532)). Ask real customers before changing a service.

> **Illustrative composite, not verified business results.** Rise & Rye, its owners, dialogue, savings and financial figures are invented examples. Do not cite the story's numbers as observed outcomes; use the separately cited research sections for evidence.

## What It Is

A story about a two-person bakery in Austin, Texas, that turned its entire back office into a set of agent workflows: inventory tracking and ordering, customer follow-ups, scheduling, and bookkeeping prep. Total setup time: three afternoons. No custom software. No engineering background. Just a willingness to stop doing assembly-line work by hand.

This is an illustrative scenario, not a documented business case. All figures and names in the bakery story are invented; do not present them as measured results.

---

## The Before

Em runs the front of house — counter, customers, social media. Jules runs the back — baking, ordering, books. Together they own Rise & Rye, a sourdough bakery that does about $340K in annual revenue and ships nationwide twice a week.

In spring 2025, their week looked like this:

- **Inventory and ordering**: Every Tuesday, Jules sat down with last week's sales data, this week's wholesale orders, the walk-in inventory, and three supplier websites. She'd cross-reference everything in a spreadsheet, place orders, and hope she hadn't missed anything. Time: ~4 hours.
- **Customer follow-ups**: Wholesale customers (coffee shops, restaurants) got irregular check-ins. Some went six weeks without contact. Em felt guilty about it constantly but didn't have a system. Time: ~2 hours/week, inconsistently.
- **Scheduling**: Two employees, plus Em and Jules. Weekly schedule done on Saturday morning in a Google Sheet. Time: ~90 minutes.
- **Bookkeeping prep**: Receipts, invoices, expense categorization — everything got dumped into a folder and handed to their accountant quarterly, who charged them extra for the cleanup. Time: ~3 hours/week of Jules's time.

Total backend hours: roughly **10-12 hours per week** for a two-person business. That's time not spent baking, not spent with customers, not spent sleeping.

Em put it this way: "We opened a bakery because we love bread. We spend more time in spreadsheets than in front of the oven."

---

## The Shift

The shift started when Em heard about the review-first pattern from a small business Meetup. The idea: AI produces a draft. You review and approve. No prompting back-and-forth. No starting from scratch.

She and Jules spent three afternoons building workflows — one for each pain point. Not custom software. Task descriptions fed into an agent tool that could read from spreadsheets, search the web, and write to Google Docs.

### 1. Weekly Inventory and Ordering

**The task description:**
*"Here is last week's sales data and current walk-in inventory. Check what we have. Check what we sold. Calculate what we need for next week's wholesale orders plus walk-in demand. Generate a purchase order for each supplier: flour, butter, eggs, packaging. Flag anything that's running lower than the 2-week safety threshold. I will review and approve before anything is ordered."*

**What it replaced:** Four hours of Jules cross-referencing spreadsheets and supplier sites.

**What it produced:** A complete purchase order draft with quantities, supplier links, and one flagged item (croissant butter running below threshold). Jules reviewed it in 15 minutes, adjusted one quantity, and approved.

### 2. Wholesale Customer Check-Ins

**The task description:**
*"Here is the wholesale customer list with last contact date and order history. For any customer we haven't contacted in 3+ weeks, draft a short, personal check-in email: how's it going, anything we can do better, here's what's new on the menu. Use the customer's name, reference their last order, and keep it to three sentences. Do not send — draft only. I will personalize and send."*

**What it replaced:** Guilt and irregular check-ins.

**What it produced:** Five draft emails every Monday morning. Em spent 10 minutes personalizing each — adding a specific memory, a joke, a genuine note. The check-ins became consistent without becoming robotic.

### 3. Weekly Schedule

**The task description:**
*"Here is employee availability, last week's schedule, and projected busy periods based on order volume. Generate a draft schedule that covers all shifts, respects availability, avoids back-to-back closing/opening shifts, and distributes weekend shifts evenly. Flag any coverage gaps."*

**What it replaced:** 90 minutes of manual scheduling every Saturday.

**What it produced:** A draft schedule in under two minutes. Jules reviewed it in 5 minutes, swapped one shift, and posted it.

### 4. Bookkeeping Prep

**The task description:**
*"Here is a folder of receipts, invoices, and bank transactions for the week. Categorize each expense (ingredients, packaging, shipping, equipment, marketing, utilities, rent). Summarize by category. Flag anything that doesn't fit or looks unusual. Output a weekly P&L summary."*

**What it replaced:** Three hours of Jules sorting through a shoebox.

**What it produced:** A categorized expense report with a weekly profit-and-loss summary. Their accountant's cleanup fee dropped by 60%.

---

## The After

| Metric | Before | After |
|--------|--------|-------|
| Weekly backend hours (combined) | 10-12 | 2-3 |
| Inventory ordering errors per month | 2-3 | ~0 (one flagged, caught in review) |
| Wholesale customer check-in consistency | Irregular | Every Monday |
| Accountant cleanup fee | Full rate | Reduced 60% |
| Time spent baking per week (Jules) | ~20 hours | ~28 hours |
| New wholesale accounts (6 months) | 3 | 7 |

But the number that mattered most to Em: "We stopped dreading Tuesdays. Tuesdays used to mean spreadsheets. Now they mean we both get to be in the kitchen together."

---

## What Made It Work

**They automated the assembly line, not the art.** Jules still creates every recipe. Em still decides which wholesale partnerships to pursue. The workflows handle the cross-referencing, the drafting, the categorization — the parts that feel like data entry. The parts that require taste, relationship, and creativity stay human.

**They used the review-first pattern for everything.** No workflow takes action without a human review step. The purchase order is a draft until Jules approves. The customer emails are templates until Em personalizes. The schedule is a proposal until someone checks it. This isn't just safety — it's what made them trust the system enough to use it.

**They started with the most painful thing.** Jules didn't try to automate the whole business at once. She automated inventory first — the thing that ate her Tuesday and made her resent her own spreadsheet. When that worked, the momentum carried them to the next workflow.

**They didn't buy anything new.** The agent tool was a $20/month subscription. Everything ran through Google Sheets and Docs, which they already used. Total technology spend: $20/month. Total time saved: ~35 hours/month.

This is the small business version of what happened at Farmersville ISD in [[The School District Shift]] and what Mara experienced in [[From Prompt to Pipeline]]. Different scale. Same pattern: stop doing assembly-line work by hand. Build a review-first workflow. Get your time back for the parts of the job that actually need you.

---

## The Real Numbers Behind the Story

Rise & Rye is fictional, but the numbers track with what's being reported across the small business AI landscape in 2026:

- A vendor running AI agents in production (Viktor, April 2026) reported replacing **~18 hours/week** of cross-tool work for their own team with review-first workflows
- Gartner expects 30% of generative AI projects to be abandoned after POC — but the ones that succeed share a common pattern: **scoped, repeatable tasks with defined inputs and outputs, reviewed before execution**
- Small business AI adoption in 2026 is shifting from "ask ChatGPT for help" to task-specific delegated workflows — with the review-first pattern as the default architecture

The 2-person bakery isn't an edge case. It's the sweet spot. Small teams have less process inertia, fewer approval chains, and a clearer picture of what's tedious and what matters. When a 2-person team saves 35 hours a month, that's not efficiency improvement. That's almost a full work week — returned to the work they started the business to do.

---

## Delegation Regret: When You Delegate Beyond the Boundary

Elena's clients trust her because she reviews before sending. There's a name for what happens when that review step gets skipped: **delegation regret.** A controlled study (arXiv, July 2026) with university students using a general-purpose AI agent identified this specific dissatisfaction pattern: users regretted not that the agent made errors, but that it acted beyond what they would have authorized.

For a small business, delegation regret has real costs. Imagine Elena's agent sent a client communication without her approval — one with the wrong tone, a missed nuance, or a commitment she can't keep. The error might be small. The relationship damage wouldn't be. The study found that irreversibility combined with external visibility (someone else sees what the agent did) drives the sharpest trust withdrawal. Small business relationships are built on personal trust. An agent acting beyond its authorization boundary isn't just a workflow failure — it's a relationship risk.

The fix isn't to stop delegating. It's to build the boundary statement into every delegation: "You may draft. You may not send. You may research. You may not contact a client. You may generate options. You may not choose." For Elena, the automation already has this boundary built in — she reviews every output before it reaches a client. That review step isn't overhead. It's the delegation architecture that prevents regret.

This maps to a larger pattern: a community-based AI education study (arXiv, June 2026) with 54 adults in a Midwestern city found that when people are given locally grounded training — delegation decisions rooted in their specific work context — abstract fears about AI shift to concrete, actionable questions. "What should I delegate?" replaces "is AI going to take my job?" The small business owner who can answer that question for their own workflow has crossed the bridge from fear to agency. See [[Delegation Regret]] for the full concept.

---

## The Verification Edge

New research gives Em and Jules's review-first approach a quantifiable advantage. A July 2026 study of real-world conversational AI use found that **only ~1% of AI-assisted information seeking episodes include any verification.** People almost never check the AI's work.

This isn't a small finding. It means the review-first pattern — AI produces a draft, human reviews and approves, *nothing goes out without human eyes* — is essentially an unused competitive advantage. While competitors are sending unverified AI drafts to customers, Em and Jules are spending ten minutes checking every purchase order, personalizing every customer email, and reviewing every schedule. That ten minutes isn't overhead. It's what separates their AI use from everyone else's.

The verification gap also explains why the small business AI horror stories happen. When a vendor reported their worst production failure — an agent auto-sending "we apologize for the delay" to a customer who'd already received their refund — the fix wasn't a better model or a better prompt. It was **review-first by default, non-skippable for customer-facing actions.** The structure prevented the failure mode that no amount of prompting could have caught.

For the 2-person business, the verification edge is the difference between "we use AI" (like everyone else) and "we use AI in a way that actually protects our relationships" (like almost no one). The orchestrator's signature move — review before execution — is rare enough that doing it consistently *is* the competitive advantage.

**Source:** Iannelli & Ai, "The New Shape of Search," arXiv 2607.04282 (July 2026)

---

## Failure-Path Preservation: What the Bakery Would Lose Without a Substrate

New research from three deployed case studies (Saboia Moreira & Sweet, 2026) formalizes something Em and Jules do implicitly: **publications and code repositories structurally cannot preserve what didn't work.** When Jules tries a purchase order format that fails — quantities miscalculated, supplier links broken, a seasonal item ordered out of season — and then fixes it, the failed version vanishes. Only the working version survives in the Google Doc. The failure path — what went wrong and why — evaporates.

This matters because the next person who builds a bakery workflow (or Jules herself, six months later when she's forgotten the details) has no way to know that the broken approach was already tried and abandoned. She'll repeat the failure. The orchestrator's fix is a **substrate** — a persistent, append-only record that preserves failures alongside successes. For the bakery, this could be as simple as a running document called "What We Tried and Why It Didn't Work." The important property isn't the tool — it's the *preservation of the negative result.*

The paper's most striking finding: in a two-author project using the llm-wiki pattern, a retroactive audit exposed claims that didn't hold up — two experiments originally reported as 20-of-20 evidence-based answers were revised down to 14 and 12. Without the wiki substrate, the overclaim would have stood forever. With it, the audit was possible. The fix brought both experiments to 18-of-20. The failure path — from overclaim → audit → correction — is preserved for anyone who comes after.

For a small business, failure-path preservation has concrete value:

| Without Substrate | With Substrate |
|---|---|
| Failed ordering approaches disappear | Failed approaches are documented with date and reason |
| Process improvements are invisible | Process evolution is tracked and auditable |
| New employees (or your future self) repeat known mistakes | Institutional memory prevents re-learning |
| "We used to do it differently" is a vague memory | "We tried X on 2026-02-14, it failed because Y, we switched to Z" is a searchable entry |

Em and Jules don't need a fancy system. A single markdown file — "Bakery Process Log" — that records every workflow change with date, what was tried, what happened, and why the change was made — would give them failure-path preservation. The orchestrator builds the substrate alongside the workflow. The operator builds the workflow and hopes they'll remember what went wrong.

**Source:** Saboia Moreira, P. & Sweet, C.R. "Beyond Memory: A Templated Substrate for Heterogeneous Collaborative Knowledge Work with LLM Agents." arXiv 2607.24759 (July 2026). Three deployed case studies demonstrating failure-path preservation, agent honesty, and collaborative appropriation as sociotechnical properties of the llm-wiki pattern.

---

## The Industrial Playbook: Organize Experience Like a $1B Recommendation System

Em and Jules keep their workflow descriptions in a Google Doc. A 2026 industrial system (Jiang et al., arXiv 2608.04625) shows why that simple habit is secretly a competitive advantage — and how to make it sharper.

**A/B Agent** is a closed-loop system for optimizing recommendation strategies at industrial scale. Strategy iteration in these systems has always meant experts designing strategies, configuring experiments, analyzing results, and adjusting parameters by hand — and the valuable knowledge from historical experiments stays fragmented, "making systematic reuse difficult through manual expert effort alone."

The design has three parts:

- **Hierarchical experience tree** — historical strategies organized by business scenario → recommendation stage → optimization objective → experimental context. Not a flat pile of old experiments.
- **Multi-path Tree-RAG retrieval** — pulls transferable evidence from the right branch of the tree, avoiding the mismatched retrieval of flat storage.
- **Experiment-guided self-evolution** — online A/B feedback tunes the strategy *and* updates the experience tree, so the system gets better at iterating, not just at executing.

The real-world result: **+4.829% GMV in a live short-video e-commerce recommendation system** while maintaining positive gains across **all guardrail metrics**.

The small-business translation is direct:

1. **Flat experience is the silent killer.** The paper's diagnosis of existing agents — experience stored flat produces mismatched retrieval and no cross-scenario transfer — is exactly what happens when a business keeps one undifferentiated doc of "stuff we tried." The fix is the same at any scale: organize lessons by scenario. Ordering lessons under *ordering*, customer emails under *emails*, schedule failures under *scheduling*. When you reach for a lesson, you want the one from the same situation, not a vague memory of a similar one.
2. **Every experiment is knowledge — recorded or not.** Each price test, promo, and email campaign is an A/B test whether you planned it or not. Write down what worked and what didn't, with the context. That's the bakery's private experience tree.
3. **Self-evolution beats re-prompting.** The agent improves by closing the loop: run → feedback → update. When Jules tweaks a workflow description after a bad week, she's doing experiment-guided self-evolution by hand — the only missing piece is making the update explicit and dated so the tree keeps growing.
4. **Guardrails are measurable.** The industrial system maintained positive guardrail metrics alongside the GMV gain. For a bakery that translates to: no workflow change should make the customer experience worse while it makes the books better. Pick your guardrail metric (response time, complaint count, rework rate) and check it alongside the win.

The substrate section above says *preserve* failures. This says *organize* successes by scenario so the next iteration starts from evidence instead of scratch — the same habit, one level up.

**Source:** Jiang, Z. et al. "A/B Agent: A Self-Evolving Agent for Strategy Iteration in Industrial A/B Testing." arXiv 2608.04625 (August 2026).

---

## The Industry Reality Check: Responsible AI Is Still Being Figured Out

Before the bakery's workflow feels like an edge case, here's the honest industry-wide picture: after a half decade of empirical research on responsible AI practices in real companies (Deng et al., arXiv:2608.10431, August 2026 — a synthesis of 161 empirical studies), the field knows far more about *what practitioners do* than about *whether it works*, and the dominant finding is that responsible AI is **still being figured out inside companies of every size**.

The patterns that keep showing up:

- **Guidelines are not practice.** Documents exist; adoption doesn't follow. Principles don't change behavior by existing.
- **Training is thin and often cosmetic.** Practitioners report limited training and uneven organizational support — most people are expected to pick it up on the job.
- **Day-to-day interventions are the missing layer.** The research repeatedly lands on the same conclusion: what moves the needle is not another principle statement but **embedded, day-to-day interventions** in how work actually happens — checklists at the point of use, review steps inside the workflow, explicit roles for who verifies what.

Now re-read the bakery story with this in mind. Em and Jules didn't install a responsible-AI program. They did the three things the literature says actually matter: **day-to-day interventions** (the review-first pattern — every automated output gets a human look before it ships), **explicit verification roles** (Em checks, Jules checks, the workflow says who), and **failure-path preservation** (the substrate doc keeps the manual method alive as the reference standard). The research suggests the bakery is accidentally ahead of most enterprises — not because they have better values, but because they built the review into the workflow instead of the mission statement.

The uncomfortable corollary for the rest of us: responsible AI in a small business is not a policy. It's the review step you refuse to automate away.

**Source:** Deng, W.H., Balayn, A., Selbst, A., Hong, J.I., Eslami, M., Holstein, K., Wallach, H., Wortman Vaughan, J. & Barocas, S. "What We Know about Responsible AI Practices in Industry: A Half Decade of Empirical Research." arXiv 2608.10431 (August 2026).

---

## The Readiness Question: "Ready for What?" Beats "Ready or Not?"

The bakery's owners had a specific automation in mind — the weekly ordering workflow. That specificity matters more than most readiness checklists admit. A 2026 study of 982 participants rating 17 different AI and robotics challenges (Wang et al., arXiv:2608.17520) found something counterintuitive:

- **Readiness is challenge-specific, not a personality trait.** People who generally rate challenges as complex do *not* report systematically lower readiness (p = 0.29, not significant). But the *same* person rates a challenge one point more complex than usual as ~0.21 points *less* ready (p < 0.001). Averaging readiness across challenges hides exactly the barriers that matter.
- **Significance helps; complexity hurts.** Challenges seen as more significant score higher on readiness — but unusually high complexity weakens that alignment.
- **The constraint question is the diagnostic.** When a community (or a business) isn't ready, the likely constraint is one of four kinds: **implementation** (we don't know how to build it), **capability** (we don't have the skill to run it), **assurance** (we can't verify or trust it), or **resources** (we can't afford or staff it). Naming the constraint type points at the fix.

**What this means for you:** don't ask "am I ready for AI?" — ask "ready for *which* AI, doing *what*?" The bakery was ready for the ordering pipeline (resource + implementation constrained, but simple) and rightly wary of anything touching customer relationships. A small business that says "we're not ready for AI" usually means "we're not ready for *this specific* thing" — and the four constraint types turn that vague feeling into a to-do list: if it's implementation, find a template; if capability, budget training; if assurance, build a review checkpoint; if resources, start smaller. Readiness is a property of the pairing, not of you.

**Source:** Wang, P., Adel, N., Morgan, A.E., Aina, F., Parapanos, D., Mackevicius, V. & Salahudeen, T.O. "Ready for What? Rethinking AI and Robotics Preparedness for Adoption and Policy." arXiv 2608.17520 (August 2026).

---

## The Warm Expert Layer: Who Set Up Your Workflows?

Em and Jules learned the review-first pattern from someone at a small business Meetup. That person was their **warm expert** — and new research (arXiv:2608.24297, August 2026) explains why the bakery's adoption stuck where other people's adoption stalls.

The warm expert is the trusted human who translates a new technology for someone else. In the AI era, the research shows, that role has expanded: warm experts don't just fix things — they help people **judge appropriate uses, decide what to disclose, assess whether an output is credible, and decide when AI advice is safe to act on.** That's exactly what the Meetup contact did for Em and Jules: not "here's a tool," but "here's how to think about whether to hand something off."

The study's warning applies directly to small business adoption: **because AI rarely produces visible breakdowns, the supporter has limited signals for when help is actually needed** — and help often solves the immediate problem *without leaving reusable calibration knowledge*. The person whose cousin "set everything up for them" has a running system and zero judgment about it. The first time the AI quietly does something wrong, they won't know to look.

The bakery got the other version: the warm expert's help was **learning-oriented** — they built the workflows themselves across three afternoons, with the pattern explained, not the problem solved. The research calls this preserving **task ownership**: the person being helped stays the owner of the task, and the help builds their ability to judge it.

**What this means for you:**

- **If you have a warm expert** (the friend, the kid, the consultant who set up your automation): ask them to explain their *checks*, not just their fixes. "How will I know when it's wrong?" is the most valuable question in the adoption conversation.
- **If you ARE the warm expert** (the person everyone in your network comes to): use the **consentful-help pattern** — ask whether they want you to do it or do it *with* them — and end every session by naming the judgment, not just the steps. Help that leaves a check behind is help that compounds.
- **For the bakery's next hire:** the warm expert layer is why onboarding should include "here's how we review the workflow output," not just "here's how to run the workflow." See [[The Warm Expert]] for the full concept and the 5-minute Warm Expert Swap.

**Source:** "When AI 'Works,' When Does Help Begin?: Intergenerational Support Around Older Adults' LLM Usage." arXiv 2608.24297 (August 2026).

---

## The AI Storefront: Being Recommendable Is Now a Business Function

The bakery automated its back office. But there's a front door it can't see in its web analytics: **what AI assistants say about the business — or fail to say — when a customer asks.** New measurement research (arXiv:2606.10907) tracked what happens when ChatGPT, Claude, or Gemini mentions a brand to a user with no recent engagement with it: same-name Google searches rose **+4.3 percentage points**, visits to the brand's own site **+2.4pp**, and retailer-page visits **+1.0pp** — effects invisible to standard referrer-based and last-click attribution, because the customer's journey started inside an assistant conversation, not on your website.

Three findings matter for a small business:

1. **Incidental mentions barely move behavior; direct recommendations do.** A passing "your Netflix download" does almost nothing (+1.8/+1.1/+0.3). A deliberate "here's a brand that fits what you asked for" moves people. The effect lives in *being the answer*, not being mentioned.
2. **The effect is mostly search-mediated.** The assistant changes what the customer searches for next — which means your Google Business Profile, your website's clarity about what you do, and your local-search presence decide whether the assistant's nudge converts.
3. **You can't see this channel.** No dashboard reports it. The only way to know what assistants say about you is to *ask them* — which is exactly the move an orchestrator makes.

**What this means for the bakery — and any small business:**

- **Run the quarterly assistant audit.** Ask three different assistants (ChatGPT, Claude, Gemini — or the assistants your actual customers use) "best [your category] near [your town]" and "I need [your product/service] — what do you recommend?" Record what they say about you, about your competitors, and whether you appear at all. That transcript is your storefront.
- **Make yourself describable.** Assistants answer from what they can find: consistent hours, a clear one-line description of what you do, current menus/prices, and reviews. Fuzzy web presence = fuzzy recommendations.
- **Treat "being recommendable" as a workflow, not a wish.** The same review-first habit applies: the assistant is a first draft of your reputation — check what it says, correct what's wrong (claim profiles, fix inaccuracies), re-ask next quarter.

This is [[The Just Ask ChatGPT Trap]] in reverse: the trap is trusting an assistant's answer as if it were complete; the opportunity is understanding that *your customers do exactly that* — and making sure the answer they get is accurate. You can't prompt your way into recommendations, but you can audit and correct your way there.

**Source:** Iannelli, M. & Ai, A. "From Prompt to Purchase: How AI Brand Recommendations Move Consumers on the Open Web." arXiv 2606.10907 (June 2026).

---

## Available but Unclaimed: Why AI Advice Needs a Checkpoint

Em and Jules use AI because it saves time. But a September 2026 reasoning study adds the uncomfortable caveat: **AI help being available does not mean the human-AI team actually claims the benefit.**

In a 535-person study, participants solved reasoning problems either alone or with a frontier model. The models were often helpful, and human performance improved more when the model was stronger on the item. But only about half of the model's accuracy gain carried through to the assisted human. Worse, after seeing AI advice, people's confidence became less useful as a signal of whether they were right.

For a small business, that translates cleanly: the AI can improve the purchase order, the customer email, or the schedule — but only if the human knows when to defer and when to push back. The review step is not “look it over.” It is selective deference:

| Review Question | Why it matters |
|---|---|
| What did I accept from the AI? | Makes useful deference visible |
| What did I reject? | Preserves independent judgment |
| What rule or evidence decided it? | Keeps confidence from becoming the standard |

The flight-planning literature offers a stronger version for high-stakes decisions: a **decision-assurance layer** that checks semantic stability, structured consistency, and domain-rule validity before assigning a readiness level. Em and Jules do not need aviation software. But they can steal the habit: if an AI-generated purchase order changes wildly when reworded, violates a supplier rule, or cannot explain the quantities, it is not ready to approve.

See [[The Task Scaffold]] for the lightweight version: required checks, missingness categories, and a decision rule before the AI output becomes business action.

**Sources:** Welsch et al., “Available but Unclaimed,” arXiv 2609.16793 (September 2026); Barreto et al., “Toward a Decision-Assurance Layer,” arXiv 2609.13552 (September 2026).

---

## You Can Do This Too

If you run a small business or team of 1-10 people:

1. **List everything you do in a week that feels like data entry.** Not the creative work. Not the customer conversations. The cross-referencing, the template-filling, the number-checking. That's your workflow roadmap.
2. **Pick the most painful one.** The thing that makes you dread a specific day of the week. Build a workflow for that one thing first.
3. **Write it as an outcome, not a process.** "Here's the data. Here's what I need. Produce a draft. I'll review it." Don't write step-by-step instructions. Describe what "done" looks like and let the agent figure out the steps.
4. **Review, don't rewrite.** When you get the draft back, mark what needs changing. Don't do it yourself. Give it back to the agent with your annotations and ask it to incorporate them. You're the editor, not the co-author.
5. **Run it for two weeks before judging.** The first few outputs will feel wrong — not because they're bad, but because you're not used to reviewing instead of producing. Give yourself time to adjust to the new role.

The shift from operator to orchestrator doesn't require an engineering team. It requires the willingness to let go of the middle — the part where you do the assembly — and invest your attention in the beginning (the spec) and the end (the review). That's a mindset shift, not a budget line item.

---

## Teach-Back Before the Purchase Order

ShowTellArena, a new benchmark of **50 narrated business workflows and 502 questions**, asks whether an agent learned a rule or merely copied a demonstration. Its selected pilot attempts are exploratory and cannot rank vendors. The practical move for the bakery is smaller: show a **non-sensitive** ordering example, then ask the AI which item needs human sign-off, what to do when supplier stock is missing, and whether an incomplete quantity can ever be filled in by guesswork. Check those answers against Jules's real rules before letting the system prepare the next draft. [Source: Garg et al., arXiv:2609.25467](https://arxiv.org/abs/2609.25467).

The agent's ability to reproduce last week's form is not the same as understanding what makes an order safe to place. See [[The Demonstration Check]] and [[The Review-First Pattern]].

---

## The Translation Review: Whose Judgment Comes Along?

Korean Wikipedia editors used a community-built AI translation tool, WikiVault. In a study combining ten interviews, platform analysis and matched comparisons, experienced editors produced more and longer articles and spent more time reviewing and importing. The authors also found that **English Wikipedia's editorial judgments traveled with the translated content**. This is a community-specific observational study, not a tested small-business rollout. [Song et al., 2026](https://arxiv.org/abs/2610.07660).

For Em and Jules, the analogue is a customer email or menu translated for a new audience. Ask a bilingual reviewer to compare one public, real menu or published message with its source: does the translated text preserve a claim, or smuggle in an assumption about ingredients, delivery or tone? Approve the local wording before sending. Delegating translation changes who writes; it does not change who owns the promise. See [[From Author to Editor]] and [[The Review-First Pattern]].

## Can the Owner Still Check the Work Next Week?

A study of 20 professionals using an agent on a data-science hiring assessment found a tradeoff: greater delegation went with more completed work but also more invalid solutions. It does **not** test bakeries or purchase orders. For an approved, non-sensitive ordering trial, Jules can keep one original quantity and supplier rule beside the draft order, then explain why she approved or changed it without asking the agent. The check is not “does this look finished?” but “can I defend this choice?” [Ma et al., 2026](https://arxiv.org/abs/2610.14660). See [[The Review-First Pattern]].

Review also has to remain doable. In a three-month study of eight tutors supervising an AI learning assistant, reviewers struggled with repetition, uncertain impact and distance from the people the system helped; interface fixes had mixed results. This is a **tutoring analogy**, not a bakery outcome. After two public-data, draft-only runs, Em or Jules can record `what I changed / whether next week's draft improved / minutes spent checking`. If nobody can see the effect or sustain the check, shrink the workflow rather than switching on automatic send or ordering. [Faas et al., 2026](https://arxiv.org/abs/2610.16410). See [[The Observability Gap]].

## Ask Before the Assistant Acts

A small study of a proactive screen-and-speech assistant let people set **what it could observe** separately from **what it could do**. Participants in a 16-person civic-dashboard study sometimes left perception on while reducing participation to “Ask” or “Silence”; some also changed their behavior once they saw what the assistant used. This is a design probe, **not** evidence that monitoring a bakery's real customer messages is safe or desirable. [Khan, Ali & Huang, arXiv:2611.22431](https://arxiv.org/abs/2611.22431).

For the fictional bakery, write two separate permissions for an *approved, non-sensitive* trial: `may read this sample order?` and `may send or change anything?` The first “yes” never implies the second “yes.” Start with a public sample, let AI prepare a **draft only**, and name who approves any actual purchase or customer message. If the sample contains customer, financial or employee details, stop and use a fictional version until the right system and permissions are in place. See [[The Review-First Pattern]] and [[Human in the Loop]].

## Related Pages

[[The School District Shift]] · [[From Prompt to Pipeline]] · [[The Review-First Pattern]] · [[Delegation Thinking]] · [[Task Decomposition]] · [[Doom Researching]] · [[03-Real-World/README|03 — Real World Stories]]

## Tags

#story #orchestrator #workflow
