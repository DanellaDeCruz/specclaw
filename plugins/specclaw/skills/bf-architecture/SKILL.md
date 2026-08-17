---
description: Documents how the existing/legacy codebase in the current directory is structured — layers, data flow, integrations, persistence, cross-cutting concerns — into .specclaw/analysis/architecture.md. Read-only. Second of the brownfield analysis commands, after bf-analyze and before bf-domain. Use when the user wants to understand the architecture of an existing/legacy app they're about to migrate or rebuild.
---

# specclaw bf-architecture

**First, run** `specclaw-ensure-init .specclaw`, then `specclaw-bf-analysis-init .specclaw`.

Read-only, same guarantee as `/specclaw:bf-analyze`: nothing outside
`.specclaw/` is written.

1. If `.specclaw/analysis/codebase-report.md` exists, read it first — it's
   context, not a hard prerequisite. If it doesn't exist, proceed anyway
   (the analyst will derive stack/structure basics itself) but mention to the
   user that running `/specclaw:bf-analyze` first usually produces a sharper
   architecture doc.
2. Invoke the `bf-analyst` subagent with a prompt telling it to:
   - Produce the **architecture** document.
   - Follow the structure of `$CLAUDE_PLUGIN_ROOT/templates/analysis/architecture.md` exactly.
   - Pass along the content of `codebase-report.md` if you read it in step 1,
     so the agent isn't re-deriving the stack from scratch.
   - Document layers (presentation/service/data or equivalent for this
     stack), request/data flow through them, external integrations
     (third-party APIs, queues, other services), persistence, and
     cross-cutting concerns (auth, logging, error handling, config) — every
     claim cited to `file:line`.
   - Emit a `## New pending questions` block for anything hitting a T1–T6
     trigger (see `agents/bf-analyst.md`).
3. Write the returned body to `.specclaw/analysis/architecture.md`, filling
   `{{project_name}}`/`{{date}}` as in `bf-analyze`.
4. Merge any new pending questions into
   `.specclaw/analysis/pending-questions.md` exactly as `bf-analyze` does
   (allocate ids via `specclaw-bf-next-id .specclaw/analysis/pending-questions.md PQ`).
5. Report a short summary to the user: layers found, integrations found,
   pending-question count, file path.
