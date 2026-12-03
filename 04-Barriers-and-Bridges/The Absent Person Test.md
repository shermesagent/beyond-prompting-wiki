---
title: The Absent Person Test
created: 2026-09-24
updated: 2026-12-03
type: concept
tags: [barrier, mindset, orchestrator]
sources:
  - raw/articles/smart-glasses-india-bystander-consent-2026-09-23.md
  - raw/articles/wired-att-automation-affected-people-2026-09-23.md
  - raw/articles/synthetic-personas-real-audience-2609.25010.md
  - raw/articles/wired-meta-muse-design-privacy-2026-09-26.md
  - raw/articles/wired-muse-relationship-profiles-2026-10-03.md
  - raw/articles/wired-amazon-data-center-ndas-2026-10-02.md
  - raw/articles/agent-privacy-controls-2610.29929.md
  - raw/articles/privacy-under-uncertainty-2610.29756.md
  - raw/articles/discord-community-bot-privacy-2610.36626.md
  - raw/articles/wired-school-search-ai-overviews-2026-11-04.md
  - raw/articles/whose-transparency-needs-2611.05549.md
  - raw/articles/consent-four-conditions-2612.03868.md
confidence: medium
---

# The Absent Person Test

## What It Is

When a team plans an AI workflow, the people in the room are usually the people who will use it. **The Absent Person Test** asks about everyone else whose work, privacy, access, or reputation could change—especially people who cannot choose to use the tool or turn it off.

An AI-assisted camera may help its wearer while putting a person being recorded at risk. An automated service may save time while leaving a customer without a workable alternative. The barrier is not that staff are careless; the planning meeting was drawn around the wrong set of people. ^[raw/articles/smart-glasses-india-bystander-consent-2026-09-23.md] ^[raw/articles/wired-att-automation-affected-people-2026-09-23.md]

## Why It's Normal

A pilot usually measures what its sponsor can see: the user's time, the team's output, or the budget. It is harder to see a nonuser's lost choice. And asking AI to role-play the missing person does not turn that simulation into their testimony: one preprint found that a ten-persona panel predicted real headline clicks *worse* than a plain model baseline on the distinguishable tests it examined. That result is about aggregate headline clicks, not all audience research. ^[raw/articles/synthetic-personas-real-audience-2609.25010.md]

## Why It Matters for Moving Beyond Prompting

The operator asks whether the AI produced the requested result. The orchestrator also asks **who bears the cost if that result is used**. A successful pilot for its users can still fail someone who never opted in. That is a design question, not a request for everyone to be comfortable with AI.

## The Bridge

Before scaling, make an **absent-person row** in the workflow brief:

| Ask | Write down |
|---|---|
| Who is affected but not using this? | A specific role: customer, student, family, coworker, bystander |
| What could change for them? | Privacy, access, time, work, reputation, opportunity |
| How will we learn whether it helped or harmed? | A real measure, appropriate feedback, or a small comparison with the current process—not a simulated person's approval |
| What can they do about it? | Notice, consent where appropriate, a usable alternative, a named human, and a route to challenge |

In schools, use **hypothetical scenarios or approved, non-identifiable examples** for this exercise. Do not put student records into an unapproved tool or treat AI-generated student or parent personas as real community input. Pair this planning check with [[Procedural Standing]]: this page asks who is missing **before** rollout; that page supplies the appeal route **after** something goes wrong.

## When the Agent Looks Friendly

A cute, approachable interface can make a tool easier to try. It can also distract from questions a nonuser would ask. WIRED reports that Meta says its Muse agent is for adults and uses age checks, while youth advocates question the mascot's appeal to children; the article says interactions train Meta's models unless users opt out. Neither children's actual uptake nor intentional targeting was established in the article. ^[raw/articles/wired-meta-muse-design-privacy-2026-09-26.md]

For a school or family-facing pilot, add a second absent-person row: **Who can encounter the agent without choosing it?** Before recommending it, check the age rule, how it is enforced, the data-training default, and how someone can request deletion or human help. A promised privacy feature is not a current control. Never use student or personnel data in an unapproved test. Connect the privacy questions to [[The Control Surface]] and record the answers in [[The Evidence Ticket]].

## The Person in the Connector

WIRED's October 3 report says extracted Muse instructions describe building relationship pages about people in a user's life from connected information. Meta says the account holder can wipe memories, disconnect services and inspect activity. That is a useful control for the user, but does not show that a friend or coworker knows about an inferred page or can correct it. Do not treat an extracted instruction as proof every page was created. ^[raw/articles/wired-muse-relationship-profiles-2026-10-03.md]

The same question applies when decisions are public. Amazon says it has stopped using secrecy agreements with county officials for data-center deals; WIRED could not establish whether that pledge reaches contractors. A decision-maker's disclosure promise is not yet the affected community's access to the facts. This is a comparison of *visibility paths*, not a claim that data-center agreements are AI agents. ^[raw/articles/wired-amazon-data-center-ndas-2026-10-02.md]

**Add to the absent-person row:** What information about this person or their community can the tool or vendor infer? Who can inspect it? If wrong, who can correct it—and how would we check that the correction stuck? Pair this with [[Procedural Standing]] and the read-back in [[The Evidence Ticket]].

## Try This

**Five-minute absent-person check:** Choose one proposed AI use. Write the name of one affected *role* not in the planning meeting, one possible benefit, one possible cost, and one real way to hear from or protect that group. If your only evidence is an AI-generated persona, mark the benefit **unverified** and keep the pilot small.

## The Person Behind the Data Setting

An October preprint examined how privacy choices can look inconsistent when people cannot see what later use of their information might mean. A separate agent-controls preprint audited 30 assistants and platforms and built eight prototypes for enforceable privacy preferences. Neither abstract proves that current products protect nonusers. Together they suggest a question for the absent-person row: **whose information might the agent encounter, and who can change or withdraw the rule for using it?** ^[raw/articles/privacy-under-uncertainty-2610.29756.md] ^[raw/articles/agent-privacy-controls-2610.29929.md]

**Try this with a public, non-identifying workflow:** list the requester, an affected role and the person who can approve data use. For each, write what they can see, what they can stop, and whom they can contact. If the affected person's route is blank, keep the agent in draft-only mode and ask an authorized privacy lead about the actual rules. This exercise does not establish legal consent; never test with student or personnel data in an unapproved tool. [[Procedural Standing]] gives the affected person a correction route.

## A Bot Can Join a Room Without Every Member Choosing It

An October preprint analyzed reviews of third-party Discord bots. Its publisher abstract reports 8,832 security/privacy-related reviews found through a classifier and manual validation among 183,142 reviews; this **4.82% pipeline yield is not a harm rate**. Installation is an administrator's choice, but the bot may access messages and profiles belonging to other members. The study does not establish what any one bot collected. ^[raw/articles/discord-community-bot-privacy-2610.36626.md]

**Try this on paper, not in a live group:** draw three columns—installer, member, bot. Under each, write what they can see and who can remove the bot. If the member has no notice or contact route, ask the system owner before adding the bot. For a school group, use only district-approved tools and data practices; this exercise is not consent or a compliance ruling. [[Procedural Standing]] covers the route back in.

## The Student Who Did Not Choose the Search Result

WIRED reports that Google's planned school Search settings will bundle AI Overviews with Search rather than offer a separate off switch. That is a platform choice, not evidence of harm to a particular student or proof of any district's current configuration. A separate survey of 400 stakeholders found that end-users reported a larger gap in usable transparency than builders did. Together, these sources suggest an absent-person question: **what can a student do if the AI summary appears before they have practiced reading the original sources?** ^[raw/articles/wired-school-search-ai-overviews-2026-11-04.md] ^[raw/articles/whose-transparency-needs-2611.05549.md]

**Try this without student data:** on a public topic, have an adult compare the overview against two original sources. Write down whether a student could reach those sources and whether an educator could choose an approved search route that does not place a generated answer first. Ask the district technology lead about actual settings before promising an opt-out. [[Procedural Standing]] provides the usable alternative and correction route; [[The Evidence Interface]] provides the original-source check.

## When One Person's Agreement Is Not the Whole Answer

A legal-theory preprint proposes that consent is a poor governing rule when a separate institutional duty applies, third parties bear substantial costs, or future effects are hard to foresee. That is the author's argument, not a legal finding for your school. ^[raw/articles/consent-four-conditions-2612.03868.md]

**Try this on paper with no personal data:** write down who agrees, who else could be affected, what later uses are plausible and which institutional rule applies. If you cannot answer, keep the workflow out of sensitive data and ask the authorized privacy lead. [[Procedural Standing]] helps identify the correction route; [[The Engagement Gap]] helps keep the pilot narrow enough to test safely.

## Related Pages

[[Procedural Standing]] · [[Fear of Losing Control]] · [[No One to Blame]] · [[The Control Surface]]

## Tags

#barrier #mindset #orchestrator
