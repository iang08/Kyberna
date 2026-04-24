# Claude Code Instructions — Kyberna

Kyberna is a crisis / venture generator currently in design phase. This 
repo is intentionally empty of code — v1.0 will be designed deliberately 
before implementation.

## Context
- v0.2 Perplexity-based prototype is archived at kyberna-v0.2-archive 
  (reference, not starting point)
- Current phase: conception and design, not coding
- When coding starts, this will grow into a real system with real 
  architecture decisions

## What goes in this repo (eventually)
- The v1.0 implementation, whatever it becomes
- Design docs, architecture notes, decision logs
- Scripts, services, agents that make up the system

## What does NOT go here
- Placeholder code or scaffolding that pretends to be the design
- Anything from v0.2 copied over without intention

## When Ian and I work on Kyberna
- Start with vision and goals before touching code
- Design architecture deliberately — trade-offs explicit, not assumed
- Reference v0.2 when relevant; don't inherit its choices by default
- Treat this as a real project, not an experiment — Kyberna has purpose

## Coding conventions (for when we get there)
- Python primarily
- Clarity > cleverness
- Comments that explain intent and trade-offs, not just mechanics
- Tests for anything non-trivial

## Learning priorities

Kyberna is where I'm learning system design — not just coding, but 
architecture, trade-offs, why systems work the way they do. When 
working here:
- Before writing code, walk through design: what's the shape, what 
  are the trade-offs, what could go wrong
- Explicitly name the tension in every decision (speed vs correctness, 
  simplicity vs flexibility, cost vs quality)
- When I propose an architecture, critique it before implementing
- Build in "why did we do it this way?" comments in code
- Reference v0.2 lessons when relevant without being constrained by 
  its choices
