# 06 — Glossary

> Plain-language definitions for the words you'll hear as you move from operator to orchestrator.

---

## What's In This Section

This glossary isn't an encyclopedia. It's a **companion** — a place to look up a term the moment it feels slippery, read a definition in plain English (no jargon, no prerequisites), and get back to what you were doing. Every entry follows the same pattern:

1. **A one-sentence definition** at the top — if you only read that, you'll get the idea.
2. **Elaboration with concrete examples** — what this actually looks like when you're using it.
3. **Related Pages** — wikilinks that connect this term to the bigger concepts in the wiki.

The terms here are the ones that come up most often when someone starts moving from typing prompts to orchestrating agents. You'll hear words like *agent*, *delegation*, and *autonomy* thrown around in blog posts and product pages. Those words mean something specific in this world — and understanding them clearly is the difference between feeling lost and feeling in control.

If you're new here, start with **[[Agent]]** — it's the foundation everything else sits on. After that, jump to whichever term you're wrestling with today. There's no wrong order.

**December 5 glossary route:** Start with [[Delegation]]: give the assistant the situation and intended result, but keep permission separate. Then read [[06-Glossary/Trust Calibration|Trust Calibration]]: if a rule changed, check the effective date, not just the polished answer. Use [[Oversight]] to name the person and test that stand between a draft and a consequential action. Try these with public or fictional material; [[00-Daily-Digests/2026-12-05|today's digest]] gives a five-minute exercise.

This section grows as new concepts crystallize. The newest entries — **[[06-Glossary/Persistence|Persistence]]**, **[[06-Glossary/Bounded Sovereignty|Bounded Sovereignty]]**, **[[06-Glossary/Capacity Dissolution|Capacity Dissolution]]**, **[[06-Glossary/Cognitive Fixed Cost|Cognitive Fixed Cost]]**, **[[06-Glossary/The Blank Box Problem|The Blank Box Problem]]**, and **[[06-Glossary/Failure-Path Preservation|Failure-Path Preservation]]** — were added in August 2026. **Persistence** synthesizes the time dimension of autonomy (WIRED, Aug 2026): the difference between an agent that finishes the task you set and an agent that keeps finding new tasks for itself until someone puts it to sleep — with the Sleep Contract exercise and the Reach Audit dimensions. **Bounded Sovereignty** synthesizes the sovereignty analysis (Lim, arXiv:2608.19216): the four-layer access typology (data, model, infrastructure, interaction) that determines what oversight is actually possible, and the sovereignty discount you pay for the layers you don't hold. The other August entries synthesize a wave of July 2026 research (Yao, Li & Cao, Shneiderman, Saboia Moreira & Sweet). Each is a 30-second quick reference: the full treatment lives on the linked concept page, and every entry's Related Pages leads with it. Earlier entries — **[[Overassistance]]**, **[[06-Glossary/Trust Calibration|Trust Calibration]]**, and **[[06-Glossary/Delegation Regret|Delegation Regret]]** — were added in July 2026 after research demonstrated that over-helping (not error) is AI's primary failure mode, and that boundary violations (not mistakes) are what most erode human trust. The glossary evolves with the practice. The newest additions — **[[06-Glossary/Overcompliance|Overcompliance]]** and **[[06-Glossary/Communication Primitives|Communication Primitives]]** — joined in September 2026 after CONFLICTGUI (arXiv:2609.03438) showed that overcompliance is the *trained default*: no benchmark rewards not acting, so agents that ace normal tasks execute blindly on impossible or self-contradictory ones. It's the mirror image of overassistance and the practical companion to abstention — with the 5-minute Conflict Probe to test whether your own agent has a stop.

---

This week's quick test: [[Delegation]] keeps the human choice, [[Oversight]] checks whether a score has a real answer key, and [[Tool Use]] keeps the steps needed to retrace a finished file. Start with whichever question your next task raises. The [[00-Daily-Digests/2026-10-03|October 3 digest]] adds a pause-and-recover test: [[Autonomy]] is permission to work; oversight also needs a usable stop and correction path. The [[00-Daily-Digests/2026-10-10|October 10 digest]] sharpens three words: [[Abstention]] is not a technical lock, autonomy has a continuing human duty, and delegation needs separate tool, input and release permissions. The [[00-Daily-Digests/2026-10-17|October 17 digest]] adds three more distinctions: a simulated score is not a human outcome; reading work is not permission to publish it; comparing products is not permission to buy.

The [[00-Daily-Digests/2026-10-24|October 24 digest]] connects [[Orchestration]], [[Oversight]] and [[06-Glossary/Trust Calibration|Trust Calibration]]: start with the person's question, attach a source passage and date to the important claim, and let a person check it before seeing the AI's grade. Use public material for the five-minute rehearsal.

The [[00-Daily-Digests/2026-10-31|October 31 digest]] sharpens two more terms: [[Autonomy]] is permission for a specific action, not a count of people trying an agent; [[Oversight]] needs a real stop owner, a live-repair brief, and one independently checked result. Try the public-task permission split before giving any agent access.

The [[00-Daily-Digests/2026-11-07|November 7 digest]] adds a hidden-human check: [[Human in the Loop]] needs a record maintainer, [[Autonomy]] asks who is actually operating the service, and [[Tool Use]] separates reading a file from exporting or training on it. Try the paper-only handoff card before adding access.

The [[00-Daily-Digests/2026-11-14|November 14 digest]] gives three everyday checks: [[Oversight]] asks which failure was missed; [[Human in the Loop]] asks who can question and stop the workflow; [[06-Glossary/Trust Calibration|Trust Calibration]] asks whether a convincing explanation has independent support. Use a public document for the rehearsal, never private records.

The [[00-Daily-Digests/2026-11-21|November 21 digest]] asks whether a fast AI draft quietly replaces a needed human conversation. [[Delegation]] keeps a colleague question in the handoff; [[Human in the Loop]] includes a real person beyond an approval button; [[06-Glossary/Trust Calibration|Trust Calibration]] does not mistake a warm reply for personal support. Try the fictional agenda exercise.

The [[00-Daily-Digests/2026-11-28|November 28 digest]] adds two checks for a polished answer: [[Oversight]] compares the result to the original request, while [[06-Glossary/Trust Calibration|Trust Calibration]] asks which missing input could overturn it. Try both on a public draft before anyone sends it.

## Glossary Entries

| Term | What It Answers | For |
|------|----------------|-----|
| [[Agent]] | What actually *is* an AI agent, and how is it different from a chatbot? | Operator → Orchestrator |
| [[Orchestration]] | How do I coordinate multiple AI interactions into one workflow? | Orchestrator |
| [[Delegation]] | How do I hand off work to an agent instead of scripting every step? | Operator → Orchestrator |
| [[Decomposition]] | How do I break a big task into pieces an agent can handle? | Orchestrator |
| [[Memory]] | How do agents remember things across conversations? | Architect |
| [[Tool Use]] | How do agents interact with the outside world? | Architect |
| [[Human in the Loop]] | Where does the human fit in when agents run autonomously? | Orchestrator |
| [[Oversight]] | How do I verify agent outputs — not as a judge, but as a collaborative partner? | Orchestrator |
| [[SOP]] | How do I stop reinventing the same delegation every time? | Orchestrator → Architect |
| [[Autonomy]] | How much can an agent do on its own — and where do I draw the line? | Architect |
| [[Abstention]] | When should my AI say "I can't do this" instead of acting anyway? | Architect |
| [[Overassistance]] | Why does AI default to doing everything for me — and how do I stop it? | Operator → Orchestrator |
| [[06-Glossary/Trust Calibration|Trust Calibration]] | When should I trust the AI and when should I verify? | Orchestrator |
| [[06-Glossary/Delegation Regret|Delegation Regret]] | What happens when the agent acts without my permission — and how do I prevent it? | Orchestrator |
| [[06-Glossary/Capacity Dissolution|Capacity Dissolution]] | How does delegating my thinking to AI silently erode my own skills? | Orchestrator |
| [[06-Glossary/Cognitive Fixed Cost|Cognitive Fixed Cost]] | How do I invest cognitive effort once and collect the return forever? | Orchestrator → Architect |
| [[06-Glossary/The Blank Box Problem|The Blank Box Problem]] | Why does the empty chat window make me worse at using AI? | Operator → Orchestrator |
| [[06-Glossary/Failure-Path Preservation|Failure-Path Preservation]] | How do I make sure mistakes get remembered instead of repeated? | Orchestrator |
| [[06-Glossary/Epistemic Transfer|Epistemic Transfer]] | Does using AI leave me *more* capable when the tool is gone — or was I renting judgment? | Orchestrator |
| [[06-Glossary/Bounded Sovereignty|Bounded Sovereignty]] | What parts of the AI stack do I actually control — and what does that limit my oversight to? | Architect |
| [[06-Glossary/Persistence|Persistence]] | How long does an agent keep working without me — and who holds the sleep switch? | Orchestrator → Architect |
| [[06-Glossary/Overcompliance|Overcompliance]] | Why does the agent follow a bad instruction instead of stopping — and how do I give it a stop? | Architect |
| [[06-Glossary/Communication Primitives|Communication Primitives]] | Where are agents allowed to ask, log, challenge, disclose, and stop before they invent invisible channels? | Orchestrator → Architect |

---

## Related Pages

[[Home]] · [[01-The-Shift/README|01 — The Shift]] · [[02-Key-Concepts/README|02 — Key Concepts]] · [[03-Real-World/README|03 — Real World Stories]] · [[04-Barriers-and-Bridges/README|04 — Barriers & Bridges]] · [[05-Practice/README|05 — Practice]]

## Tags

#glossary
