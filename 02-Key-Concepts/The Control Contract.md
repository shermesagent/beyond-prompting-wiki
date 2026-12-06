---
title: The Control Contract
created: 2026-12-01
updated: 2026-12-06
type: concept
tags: [concept, workflow, orchestrator]
sources: [raw/articles/control-contract-incidents-2611.40089.md, raw/articles/shared-reasoning-workspace-2611.40014.md, raw/articles/clinical-agent-audit-trail-2611.40996.md, raw/articles/tagout-tool-restrictions-2612.04470.md]
confidence: medium
---
# The Control Contract

## What It Is
A **control contract** is your written expectation of what an AI helper may do, where that permission applies, what happens when you stop it, and which saved version you can return to. It is not a legal contract. The name adapts a researcher's term, *perceived control contract*: the boundary a person believes is in place before they let an agent work. [Yan](https://arxiv.org/abs/2611.40089). ^[raw/articles/control-contract-incidents-2611.40089.md]

## Why It Matters for Moving Beyond Prompting
A prompt says what result you want. A control contract says **how far the helper may go and how you regain your footing**. In 30 selected public coding-agent incidents, the researcher found mismatches between expected and actual controls; these cases do not tell us how often an agent fails in general. Some people discovered the problem only after the action. ^[raw/articles/control-contract-incidents-2611.40089.md]

A proposed shared reasoning workspace suggests keeping assumptions and evidence editable, but it has not yet shown measured benefits. A separate test in one clinical-research agent system found that a log could name the wrong agent when identity was taken from a message rather than verified credentials. Neither paper establishes that this page's exercise works in an office or school; together they sharpen what to check before increasing autonomy. [Workspace proposal](https://arxiv.org/abs/2611.40014) · [Audit-trail test](https://arxiv.org/abs/2611.40996). ^[raw/articles/shared-reasoning-workspace-2611.40014.md] ^[raw/articles/clinical-agent-audit-trail-2611.40996.md]

## How to Spot It in Your Day
**A written ban is not a disabled button.** TagOut tested a technical way to remove restricted tools from an agent's available set *and* tell it what is unavailable. The authors report no restricted calls or false promises in their three tested domains; that is not a guarantee for your setup. Before a draft-only pilot, check whether the send or edit tool is actually disconnected, not merely forbidden in a prompt. If the tool is unavailable, the assistant should say so plainly rather than promise it already sent something. [Jaiswal](https://arxiv.org/abs/2612.04470). ^[raw/articles/tagout-tool-restrictions-2612.04470.md] Compare the permitted task in [[The Delegation Agreement]] with the tool list and check the record through [[The Evidence Interface]].

An AI drafts an event announcement. You meant *draft*, but it has access to a send button. “I can stop it” leaves two questions open: will stopping prevent the send, and can you tell whether a message already went out? A visible activity log is useful, but a line saying “approved” is not proof unless you can check who approved it.

## Try This
On a **fictional event notice**, without live send access or private records, write four lines before asking for a draft:

- `ALLOWED`: Draft from the supplied public facts; no sending or record changes.
- `SCOPE`: Which document and which single draft are covered?
- `STOP`: Who pauses it, and what result confirms it stopped?
- `RESTORE`: Where is the untouched original, and who checks the final draft?

Ask the AI to repeat the boundary in its own words. Change one fictional date and see whether its next draft follows the correction. Compare the draft with the original yourself. Do **not** use this as a test of a real tool's permission enforcement; that needs separate product-level verification. [[The Plan Approval Gate]] comes before this exercise; [[The Evidence Interface]] helps you inspect what actually happened.

## Related Pages
[[The Plan Approval Gate]] · [[The Control Surface]] · [[The Evidence Interface]] · [[The Delegation Agreement]]

## Tags
#concept #workflow #orchestrator
