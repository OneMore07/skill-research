---
type: research-plan
topic: "{{TOPIC}}"
created: {{DATE}}
status: in-progress
depth: {{DEPTH_LEVEL}}
domain: {{DOMAIN}}
---
# Research Plan: {{TOPIC}}

## Research Goal

What the user will understand after this research is complete:
- {{PRIMARY_GOAL}}
- {{SECONDARY_GOALS}}

## Context Discovery

- **Domain**: {{DOMAIN}} (software | business | science | finance | general)
- **Depth**: {{DEPTH_LEVEL}} (quick | standard | deep_dive)
- **Existing notes**: {{LIST_OR_NONE}}
- **Related projects**: {{PROJECT_OR_NONE}}
- **User knowledge level**: {{LEVEL}} (beginner | intermediate | advanced)

## Research Strategy

Selected strategy: `{{DOMAIN}}`

### Search Plan

- [ ] **Primary sources**: {{PRIMARY_SOURCES_FOR_DOMAIN}}
- [ ] **Secondary sources**: {{SECONDARY_SOURCES_FOR_DOMAIN}}
- [ ] **Validation**: {{VALIDATION_APPROACH}}
- [ ] **Avoid**: {{SOURCES_TO_AVOID}}

### Specific Questions to Answer

1. {{QUESTION_1}}
2. {{QUESTION_2}}
3. {{QUESTION_3}}

## Output Structure

### Planned Outputs

| Output | Path | Status |
|--------|------|--------|
| Main note | `{VAULT_ROOT}/{articles}/{{DOMAIN}}/{{TOPIC}}/{{TOPIC}}.md` | pending |
| Concept: {{C1}} | `{VAULT_ROOT}/{concepts}/{{CAT}}/{{C1}}.md` | pending |
| Canvas map | `{VAULT_ROOT}/{articles}/{{DOMAIN}}/{{TOPIC}}/{{TOPIC}}_Map.canvas` | pending (deep_dive only) |
| Examples | `{VAULT_ROOT}/{articles}/{{DOMAIN}}/{{TOPIC}}/examples/` | pending |

## Clarification Questions (Optional)

**Q:** What is your current knowledge level on this topic?
**A:** {{ANSWER_OR_BLANK}}

**Q:** Is this for a specific project or general learning?
**A:** {{ANSWER_OR_BLANK}}

**Q:** Do you prefer theory-first or example-driven approach?
**A:** {{ANSWER_OR_BLANK}}

**Q:** Any specific sub-topics to prioritize or skip?
**A:** {{ANSWER_OR_BLANK}}

## Execution Checklist

- [ ] Context discovery complete
- [ ] Primary sources identified
- [ ] Main note drafted
- [ ] Core concepts extracted
- [ ] Examples created (if applicable)
- [ ] Canvas map created (deep_dive only)
- [ ] Sources logged with quality ratings
- [ ] Cross-references added
- [ ] Plan archived to `{VAULT_ROOT}/{plans_archive}/`

## Resumption State

Used by the resume feature to continue interrupted research.

- **last_completed_step**: {{LAST_COMPLETED_STEP}}
- **remaining_steps**: {{REMAINING_STEPS}}
- **blockers**: {{BLOCKERS_OR_NONE}}

## Source Log

| # | Source | Type | Quality | Key Contribution |
|---|--------|------|---------|-----------------|
| | | | | |

---
*Review and modify before confirming execution.*
