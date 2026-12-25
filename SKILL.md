---
name: spec-driven-development
description: >-
  Drives implementation from locked specifications (PRD, CONSTRAINTS.md, task graphs,
  and verification gates) with approve-once autonomous execution. Use when executing a
  multi-task feature or project from formal specs and constraint files.
license: MIT
compatibility: Spec-driven repositories using .specs/, CONSTRAINTS.md, and .agent/state.md
metadata:
  author: Henry
  version: "1.1.0"
  category: fullstack-squad
allowed-tools: read_file write_file edit_file run_command
---

# Spec-Driven Development

## Overview

Prevents scope drift and mid-flight rewrites by locking requirements (`PRD`), non-negotiable quality bars (`CONSTRAINTS.md`), and verifiable task gates before coding.

Follow `references/shared/git-policy.md` for commits, and see [eval-cases.md](references/eval-cases.md).

## When to Use

- **Use when:** Executing a multi-step feature or build governed by `.specs/`, `CONSTRAINTS.md`, or formal acceptance criteria.
- **NOT for:** Quick exploratory prototypes or 1-line bug fixes.

## Core Process

1. **Lock Spec & Constraints:** Verify `PRD` (scope + Non-Goals) and `CONSTRAINTS.md` (security, latency, license, test gates) exist and are approved before editing source files.
2. **Decompose into Verifiable Slices:** Break the spec into atomic 2–5 minute tasks in `.agent/state.md`, each naming exact target files and an automated verification command.
3. **Approve Once, Execute Sequentially:** Execute tasks in order; never expand scope into `Non-Goals` without explicit user sign-off.
4. **Enforce Two-Pass Gate:** Pass 1 verifies acceptance criteria and tests (`test-driven-development`); Pass 2 runs YAGNI/dead-code cleanup (`code-simplification`).
5. **Sync State & Verify:** Update `.agent/state.md` in-place and confirm every `CONSTRAINTS.md` invariant passes.

## Common Rationalizations

| Excuse | Rebuttal |
| :--- | :--- |
| "Add this extra helper feature; the user will like it." | Unrequested features violate Non-Goals and inflate surface area; stick to the spec. |
| "Skip writing `CONSTRAINTS.md`; I'll keep quality in mind." | Unwritten constraints get forgotten under time pressure; write them down upfront. |

## Red Flags

- Writing code while `PRD` acceptance criteria or `CONSTRAINTS.md` remain unapproved.
- Implementing features explicitly listed in `Non-Goals`.

## Verification

- [ ] Every spec task maps to passing tests/builds and `CONSTRAINTS.md` checks pass ([eval-cases.md](references/eval-cases.md)).
