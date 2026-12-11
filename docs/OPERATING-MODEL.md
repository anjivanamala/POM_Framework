# Operating model
## Five specialist agents
1. Framework Analyst: read-only discovery and dependency mapping.
2. Migration Architect: target design and source-to-target mapping.
3. Automation Migrator: implementation of an approved migration unit.
4. Test Data Migration: spreadsheet inventory, JSON contract, reconciliation, and secure-store import planning.
5. Migration Reviewer: independent quality, behavior, security, and evidence review.

No sixth orchestrator is required initially. Invoke agents independently; the migration manifest is the hand-off and audit record.

## Workflow
Select one feature/specification and dependency closure. Run Analyst. Approve the dependency map. Run Architect and approve the blueprint. Run Test Data Migration and approve schema/mapping. Authorize Migrator for scoped paths. Execute approved tests. Run independent Reviewer. Human owner approves PR.

## Status semantics
PROPOSED = plan only. GENERATED = artifacts created. COMPILED = build succeeded. EXECUTED = tests ran, whether pass or fail. PASSED = required tests passed with evidence. HUMAN_APPROVED = designated human approval. Never conflate these states.

## Parallel work
Assign one owner per shared page/component abstraction, fixture, hook, utility, and dataset contract. Parallelize feature work only when shared dependencies and merge boundaries are explicit.

## Security
JSON is not a security boundary. Classify data first. Keep secrets out of datasets. Vault use requires administrator validation of backend, payload limits, versioning, policies, audit, retention, backup, and runtime identity. Agents create manifests; authorized operators import.

## Metrics
Track migration units/scenarios, generated-to-accepted ratio, build/execution pass rates, behavioral gaps, defects, review iterations, time saved, and AI credits per unit. Establish pilot baselines rather than inventing targets.
