This is the **arc** repository — a CLI tool for architecture traceability (Architecture, Requirements, Assumptions, Decisions).

## Dogfooding: arc documents itself

**All architectural decisions, requirements, assumptions, risks, and ideas in this project must be recorded using arc itself.** The `.arc/` directory is the single source of truth for the project's architecture.

This means:

- **Decisions** (D-xxx): Every significant design or technology choice must be added as a decision via `arc add decision`, linked to the requirements that drive it.
- **Requirements** (R-xxx): New capabilities and constraints must be captured as requirements before or alongside their implementation.
- **Assumptions** (A-xxx): Unvalidated assumptions that influence the architecture must be made explicit and tracked until validated or invalidated.
- **Ideas** (I-xxx): Exploratory thinking and future possibilities go here, not in code comments or scattered docs.
- **Risks** (K-xxx): Identified risks must be tracked with their mitigation status.
- **Terms** (T-xxx): Domain-specific terminology should be defined in the glossary.
- **Use Cases** (UC-xxx): Structured use cases with actors, preconditions, main flows, and acceptance criteria.
- **Entity Models** (EM-xxx): Structured domain models with entities, attributes, and relationships.

### Workflow

1. **Before implementing a feature**, first identify whether the request is a new stakeholder workflow, a new system capability/constraint, or only a refinement of existing behavior.
2. **Use cases model workflows**. Create or update a use case when the request adds or changes a stakeholder flow.
3. **Requirements model capabilities and constraints**. Create a new requirement only when the request introduces a new system capability, business rule, or cross-cutting quality policy with its own lifecycle.
4. **Prefer refining existing artifacts**. If the request only adds acceptance detail, verification depth, error handling, e2e coverage, or another quality refinement for an existing feature, update the existing use case and/or requirement instead of creating a new requirement.
5. **Before making a design choice**, add a decision linked to what drives it: `arc add decision "title" --driven-by=R-001,A-001`
6. **If you're assuming something**, record it: `arc add assumption "description"`
7. **After implementation**, run `arc check` to verify graph health
8. **Always set `driven_by`** on decisions — decisions without backing are orphans

### Modeling Policy

- A new prompt is **not** sufficient reason to create a new requirement.
- Feature work should usually be represented as **use case + supporting requirement(s)**.
- General quality concerns belong in a smaller set of reusable cross-cutting requirements.
- Feature-specific quality refinements usually belong in the **acceptance criteria or description of an existing use case/requirement**.
- Tests are normally **evidence** that a requirement is satisfied, not a standalone requirement, unless the testing rule itself is a reusable governance policy.


### R vs D — a quick decision aid

- **Requirement (R)**: *what* the system must do — a capability or constraint someone cares about. "Is this built?"
- **Decision (D)**: *how* we chose to satisfy it — an architectural or design choice. "Why this approach?"
- "We need X" / "the system must Y" → R. "Use Z" / "do it with Q" → D, and the D must be `driven_by` the R.

### Commands

```bash
arc status              # project health summary
arc list                # list all entities
arc add <type> <title>  # add an entity (requirement|assumption|decision|idea|stakeholder|risk|term|use_case|entity_model)
arc show <id>           # show entity detail + relationships
arc link <from> <to>    # create a relationship
arc trace <id>          # trace dependency tree
arc impact <id>         # show what breaks if this changes
arc check               # health check
arc validate <id>       # mark assumption as validated
arc invalidate <id>     # mark assumption as invalidated
arc promote <id>        # promote assumption/idea to requirement
arc graph --format dot  # visualize the graph
arc skill               # output skill file for AI agents
arc skill --install     # install skill file into .hermes/skills/arc/
arc init-agent          # append ARC instructions to AGENTS.md
```

### Skill file for AI agents

ARC ships a skill file that teaches AI agents how to use it. To install it into the current project:

```bash
arc skill --install
```

This creates `.hermes/skills/arc/SKILL.md` which documents all entity types, relationships, lifecycles, and workflow patterns. Agents working in this project should load this skill before making architectural changes.

### Development

```bash
bun install
bun run dev -- init          # Run during development
bun test                     # Run tests
bun run build                # Compile to standalone binary
```
