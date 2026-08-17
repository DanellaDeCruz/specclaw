# Domain Model: {{project_name}}

**Generated:** {{date}}
**Command:** `/specclaw:bf-domain`
**Reads:** `codebase-report.md`, `architecture.md` (if present)

Every business rule below carries a permanent `DR-###` id — once assigned,
an id is never reused or renumbered, even if the rule is later removed.
Every rule cites at least one `file:line`.

## Business Rules

### DR-001: {{rule_title}}

- **Rule:** {{rule_statement}}
- **Evidence:** `{{file_path}}:{{line}}`
- **Notes:** {{notes}}

{{additional_rules}}

## Entities

{{entities}}

## Open Questions Raised

{{open_questions_raised}}
