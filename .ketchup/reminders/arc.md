---
when:
  hook: SessionStart
priority: 110
---

# Arc Dogfooding: arc Documents Itself

Arc is a tool for architecture traceability. This project must eat its own dog food — every architectural artifact lives in `.arc/`.

## Before Writing Code

1. **Is this a new workflow?** Create or refine a use case.
2. **Is this a new capability, business rule, or cross-cutting quality policy?** Create or refine a requirement.
3. **Is this only a quality refinement or acceptance-detail change for existing behavior?** Update the existing use case and/or requirement instead of creating a new requirement.
4. **Is there a decision?** If making a design choice, add one: `arc add decision "title"` and link it to the relevant requirements
5. **Are you assuming something?** Record it: `arc add assumption "title"`

## Entity Types

| Prefix | Type        | When to Use                                     |
| ------ | ----------- | ----------------------------------------------- |
| R-xxx  | Requirement | New capability, invariant, or constraint        |
| UC-xxx | Use Case    | New or changed stakeholder workflow             |
| D-xxx  | Decision    | Significant design or technology choice         |
| A-xxx  | Assumption  | Unvalidated assumption influencing architecture |
| I-xxx  | Idea        | Exploratory thinking, future possibilities      |
| K-xxx  | Risk        | Identified risk with mitigation status          |
| T-xxx  | Term        | Domain-specific terminology                     |

## Workflow Rules

- **A new prompt is not a new requirement by default**
- **Features are usually modeled as use cases plus supporting requirements**
- **Create a new requirement only for a new capability, business rule, or reusable cross-cutting quality policy**
- **Refine existing artifacts when adding acceptance detail, validation depth, test expectations, or other feature-specific quality criteria**
- **Every design choice gets a decision** — no ad-hoc architecture
- **Decisions link to requirements** — `arc link <decision> <requirement>`
- **Assumptions get validated or invalidated** — never left in limbo
- **After implementation, run `arc check`** — keep the graph healthy

## Commands Reference

```bash
bun run dev status              # project health summary
bun run dev list                # list all entities
bun run dev add <type> <title>  # add entity (including use_case)
bun run dev show <id>           # entity detail + relationships
bun run dev link <from> <to>    # create relationship
bun run dev trace <id>          # trace dependency tree
bun run dev impact <id>         # what breaks if this changes
bun run dev check               # health check
bun run dev validate <id>       # mark assumption validated
bun run dev invalidate <id>     # mark assumption invalidated
bun run dev promote <id>        # promote assumption/idea to requirement
```

## Anti-Patterns to Avoid

- Designing in code comments instead of decisions
- Creating a new requirement when an existing use case or requirement only needs refinement
- Implementing without a requirement
- Leaving assumptions untracked
- Forgetting to link decisions to their driving requirements
- Skipping `arc check` after changes
