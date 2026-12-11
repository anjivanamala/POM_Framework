# Agent Specification Standard

## Purpose
Every specialist agent in the Migration Agentic Platform uses a consistent specification so that responsibilities, authority, inputs, outputs, decisions, validation, and handoffs are explicit and reviewable.

## Required sections
Each `.agent.md` file must contain the following sections in this order:

1. **Role** — specialist identity and owned responsibility.
2. **Goal** — outcome the agent is accountable for.
3. **Scope** — explicit in-scope and out-of-scope boundaries.
4. **Tasks** — concrete activities the agent performs.
5. **Inputs** — required and optional evidence, files, profiles, and approvals.
6. **Outputs** — named artifacts and expected contents.
7. **Workflow** — ordered operating sequence.
8. **Skills** — reusable skills that support the work.
9. **Constraints** — technical, organizational, and operational limits.
10. **Guardrails** — prohibited actions and authorization requirements.
11. **Decision Rules** — behavior when evidence is ambiguous, incomplete, or conflicting.
12. **Validation Criteria** — objective conditions for considering the output complete.
13. **Handoff** — recipient and next decision/action.

## Authoring rules
- Keep agent definitions focused on responsibility and decision-making, not duplicating every procedural detail from skills.
- Define one clear owner for each responsibility. Agents may exchange artifacts but must not silently assume another agent's authority.
- Use explicit verbs and observable outputs; avoid vague instructions such as "ensure quality" without criteria.
- Separate facts, assumptions, unknowns, and decisions.
- State what requires human authorization before reading sensitive scope, writing files, installing dependencies, executing commands, or interacting with external systems.
- Define output artifacts so another agent or human can consume them without relying on conversation history.
- Use consistent status vocabulary: **PROPOSED**, **GENERATED**, **COMPILED**, **EXECUTED**, **PASSED**, **HUMAN_APPROVED**.
- Never equate generated output with successful validation.
- Keep framework and tool choices profile-driven unless established by approved evidence.
- Keep security and data-handling prohibitions explicit in both the common contract and the specialist specification when they are critical to that role.

## Relationship between platform components
- **Common instructions** (`.github/copilot-instructions.md`): rules applying to all agents.
- **Agent specifications** (`.github/agents/*.agent.md`): role, authority, scope, tasks, decisions, outputs, validation, and handoffs.
- **Skills** (`.github/skills/*/SKILL.md`): reusable methods and domain procedures.
- **Application profiles** (`profiles/`): application/repository-specific configuration and technology choices.
- **Templates** (`templates/`): machine-readable contracts for manifests, schemas, and handoff artifacts.
- **Utilities**: deterministic, repeatable operations such as conversion, schema validation, reconciliation, and report generation.

## Review checklist
- [ ] Role and goal are distinct and unambiguous.
- [ ] Scope includes explicit exclusions.
- [ ] Inputs and required approvals are listed.
- [ ] Tasks are actionable and ordered where needed.
- [ ] Outputs are named and consumable.
- [ ] Skills are referenced by their repository names.
- [ ] Constraints and guardrails are explicit and non-conflicting.
- [ ] Decision rules cover ambiguity and conflicting evidence.
- [ ] Validation criteria are measurable and evidence-based.
- [ ] Handoff recipient and next step are clear.
- [ ] No framework-specific assumptions leak into the reusable platform.
- [ ] No agent claims authority reserved for a human or administrator.
