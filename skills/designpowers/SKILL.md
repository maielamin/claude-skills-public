---
name: designpowers
description: Router entry for the Designpowers multi-agent design workflow. Use when running end-to-end inclusive design processes, taste-aware design direction, and coordinated specialist agent handoffs.
---

# Designpowers Router

This is the top-level entry point for the Designpowers pack.

## How to use
When this skill is invoked, immediately read and follow:

- `skills/using-designpowers/SKILL.md`

That file is the canonical router and contains:
- Mode handling (Direct vs Auto)
- Agent handoff orchestration
- Design workflow routing from discovery through review and shipping
- Design state and taste-memory coordination

## Notes
- Prefer the canonical router above over duplicating logic here.
- Invoke nested skills directly only when the user asks for a specific phase/skill.
