---
description: Extracts every business rule from the existing/legacy codebase in the current directory as a permanent DR-### id with file:line evidence, derives user-facing functional-spec.md, and proposes a module-map.md partitioning the system into MOD-### modules. Read-only. Third of the brownfield analysis commands, after bf-analyze and bf-architecture. Use when the user wants the business rules or module boundaries of an existing/legacy app documented before migrating or rebuilding it.
---

# specclaw bf-domain

**First, run** `specclaw-ensure-init .specclaw`, then `specclaw-bf-analysis-init .specclaw`.

Read-only, same guarantee as `/specclaw:bf-analyze` and `/specclaw:bf-architecture`.

This command produces three files, in this order, each building on the last:

## 1. `domain-model.md` — the business rules

1. Read `.specclaw/analysis/codebase-report.md` and `architecture.md` if
   present (context, not a hard prerequisite — same soft-dependency rule as
   `bf-architecture`).
2. Determine the current highest `DR-###` in use: run
   `specclaw-bf-next-id .specclaw/analysis/domain-model.md DR`. Remember the
   number it returns — this is where you'll start assigning ids.
3. Invoke the `bf-analyst` subagent to produce the **domain-model** document:
   follow `$CLAUDE_PLUGIN_ROOT/templates/analysis/domain-model.md`'s
   structure, extract every business rule it can find with a `file:line`
   citation, and use placeholder ids (`DR-XXX`) in document order rather than
   real numbers — you'll assign real ones next. Pass along
   `codebase-report.md`/`architecture.md` content for context. Emit a
   `## New pending questions` block for T1–T6 triggers.
4. Take the returned document: replace each `DR-XXX` placeholder with a real
   id, assigning sequentially starting from the number step 2 returned (first
   placeholder gets that number, each subsequent placeholder increments by
   one — this is a deterministic renumbering pass over a fresh batch, not a
   guess). Write the result to `.specclaw/analysis/domain-model.md`.
5. Merge any new pending questions into `pending-questions.md` (same
   mechanism as `bf-analyze`/`bf-architecture`).

## 2. `functional-spec.md` — user-facing behavior derived from the rules

6. Invoke `bf-analyst` again to produce the **functional-spec** document:
   follow `$CLAUDE_PLUGIN_ROOT/templates/analysis/functional-spec.md`'s
   structure, give it the finished `domain-model.md` (with real `DR-###`
   ids) as input, and have it group rules into user-facing capabilities,
   each citing its `DR-###` rules. No new ids needed here — this document
   only references existing `DR-###`s.
7. Write the result to `.specclaw/analysis/functional-spec.md`.

## 3. `module-map.md` — the proposed module partitioning

8. Determine the current highest `MOD-###`: run
   `specclaw-bf-next-id .specclaw/analysis/module-map.md MOD`.
9. Invoke `bf-analyst` a third time to produce the **module-map** document:
   follow `$CLAUDE_PLUGIN_ROOT/templates/analysis/module-map.md`'s structure,
   give it `domain-model.md` and `architecture.md` as input, and have it
   partition the system into modules using **evidence** (foreign keys,
   constructor injection, call targets) — never directory-name guessing.
   An ambiguous boundary is a `PQ-###` under trigger **T3**, placed
   provisionally, never silently assigned to one module. Use `MOD-XXX`
   placeholders the same way step 3 used `DR-XXX`.
10. Renumber placeholders sequentially from the step 8 starting number (same
    mechanism as step 4) and write to `.specclaw/analysis/module-map.md`.
    Leave its `Status:` line as `🟡 PROPOSED` — a human confirms it, this
    command never marks it `CONFIRMED` on its own.
11. Merge any new pending questions.

## 4. Report

12. Summarize to the user: rule count, capability count, module count, total
    pending-question count across all three documents, and remind them:
    *"Review `module-map.md` and set its Status line to `✅ CONFIRMED by
    <name>, <date>` once you've checked the boundaries — an unreviewed
    boundary becomes the shape of the whole migration."*
