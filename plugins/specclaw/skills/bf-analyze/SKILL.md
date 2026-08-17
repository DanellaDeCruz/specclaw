---
description: Reads the whole legacy/existing codebase in the current directory and writes a stack, entry-point, dependency, and subsystem inventory to .specclaw/analysis/codebase-report.md. Read-only — never modifies anything outside .specclaw/. First of the brownfield analysis commands (bf-analyze, then bf-architecture, then bf-domain). Use when the user wants to understand an existing/legacy codebase before migrating, rebuilding, or documenting it — phrasings like "analyze this codebase", "what's in this repo", "I need to understand this legacy app".
---

# specclaw bf-analyze

**First, run** `specclaw-ensure-init .specclaw`, then `specclaw-bf-analysis-init .specclaw`.

This command is **read-only**: it inspects the codebase in the current
directory but never edits, deletes, or runs any code from it. The only
thing it writes is `.specclaw/analysis/codebase-report.md` (and, if
uncertainty comes up, new entries in `.specclaw/analysis/pending-questions.md`).

1. Invoke the `bf-analyst` subagent (`Agent` tool, `subagent_type: "bf-analyst"`)
   with a prompt telling it to:
   - Produce the **codebase-report** document.
   - Follow the structure of `$CLAUDE_PLUGIN_ROOT/templates/analysis/codebase-report.md` exactly.
   - Read enough of the repo (package manifests, entry point files, top-level
     directory structure, config files, CI config, README) to fill in every
     section with cited evidence — stack, entry points, dependencies,
     directory map, subsystem inventory, size/complexity signals.
   - Where it hits a T1–T6 trigger, emit a `## New pending questions` block
     instead of guessing (see `agents/bf-analyst.md` for the trigger table).
2. Take the agent's returned document body and write it to
   `.specclaw/analysis/codebase-report.md` (`Write` tool). Fill `{{project_name}}`
   from `.specclaw/config.yaml`'s `project.name` and `{{date}}` with today's date.
3. If the agent returned a `## New pending questions` block: for each question,
   run `specclaw-bf-next-id .specclaw/analysis/pending-questions.md PQ` to get
   its id (increment locally for subsequent questions in the same batch — the
   script only needs to be re-run once you've actually written the prior id to
   the file, or you can reason the sequence forward from the single starting
   number it returns), then append each as `- **PQ-###:** <question> — trigger
   T<n> — <file:line>` under the `## Open` heading of
   `.specclaw/analysis/pending-questions.md`.
4. Report to the user: a short summary of what was found (stack, entry
   points, subsystem count) and how many pending questions were raised, with
   the file path so they can review it.

Do not proceed to `/specclaw:bf-architecture` or `/specclaw:bf-domain` until
the user has at least skimmed `codebase-report.md` — but don't hard-block
either; these commands are additive reads, not a gated lifecycle like
propose→plan→build.
