---
title: Write Ruthless Router Sections (Defaults First)
summary: Make SKILL.md a decision tree with ruthless defaults for agent routing.
status: active
read_when: Building or improving SKILL.md; making defaults unmissable.
---
# Write Ruthless Router Sections (Defaults First)

A good SKILL.md router is not a reference doc. It is a **decision tree with ruthless defaults** that an agent can follow under uncertainty.

## Goal
Make the "what do I do first" path unmissable, so an agent does not:
- skip preflights
- jump to a tempting mutation
- guess owners/identities
- declare completion early

## The required structure

### 1) Add a top section: "Ruthless Defaults (Do This First)"
This section must:
- be near the top (before detailed sections)
- be 3 to 6 bullets/steps max
- contain the *first commands/nodes to run* when unsure
- include at least one hard stop rule ("do not guess", "do not mutate before X")

### 2) Add an explicit branch for common inputs
Examples:
- Notes/audio → sync issues first → summarize last
- Ambiguous name → directory lookup → disambiguate → only then assign
- Auth weirdness → doctor/init → verify identity/scope → retry

### 3) Add completion criteria
Include a checklist node and make the router point to it:
- "Before completion, confirm: …"
- If any item is missing, the workflow is incomplete.

## Router writing rules (ruthless)
- Prefer verbs and outcomes: "Resolve person to email" not "Users".
- Do not include optional branches in the default path.
- If a step prevents irreversible damage (writes/sends), it belongs in the defaults.
- If a detail repeatedly causes ugly output (formatting), it must be a linked atomic node and referenced in every node that writes that field.

## Quick template

```md
## Ruthless Defaults (Do This First)
1) [[doctor / verify auth]]
2) [[verify identity / scope]]
3) [[enforce guardrails]]

Then branch:
- If input is notes/audio: [[notes → sync issues]]
- Else if ambiguous term: [[fuzzy resolve]]
- Else: [[search / list]]

Before completion: [[completion checklist]]
```
