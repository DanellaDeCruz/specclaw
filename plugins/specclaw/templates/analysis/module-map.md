# Module Map: {{project_name}}

**Generated:** {{date}}
**Command:** `/specclaw:bf-domain`
**Status:** 🟡 PROPOSED — review the boundaries below, then change this line
to `✅ CONFIRMED by <name>, <date>`. The rebuild backlog (a later brownfield
phase) builds either way, but an unreviewed module boundary becomes the
shape of the whole migration.

Grouping is evidence-based (foreign keys, constructor injections, call
targets) — never directory names alone. An ambiguous boundary is a `PQ-###`
(trigger T3), placed provisionally, never silently assigned.

## MOD-001: {{module_name}}

- **Owned entities:** {{owned_entities}}
- **Referenced-but-not-owned entities:** {{referenced_entities}}
- **Services / routes:** {{services_routes}}
- **Screens:** {{screens}}
- **Rules:** {{dr_refs}}
- **Depends on:** {{module_deps}}
- **Evidence:** `{{file_path}}:{{line}}`

{{additional_modules}}

## Open Questions Raised

{{open_questions_raised}}
