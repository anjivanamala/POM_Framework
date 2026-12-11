# Pilot and adoption
1. Select a representative, low-risk migration unit.
2. Create an application profile.
3. Run Framework Analyst in read-only mode and review evidence.
4. Run Migration Architect and approve the target blueprint.
5. Inventory associated spreadsheet/data dependencies and approve the JSON contract.
6. Confirm Vault storage design with administrators before import.
7. Authorize Automation Migrator for selected paths only.
8. Execute target tests and retain evidence.
9. Run Migration Reviewer, remediate findings, and obtain human PR approval.

## Portability
Validate custom-agent and skill discovery in the organization's supported VS Code, Copilot CLI, and Cloud Agent surfaces. Do not assume feature parity.

## Reuse
Copy the .github/agents, .github/skills, and .github/copilot-instructions.md assets into target repositories through an approved distribution process. Add one application profile per application. Keep framework-specific findings in per-migration reports, not in these reusable definitions.
