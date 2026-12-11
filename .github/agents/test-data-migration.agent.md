---
name: Test Data Migration
description: Inventories spreadsheet and other test data, maps usage, and creates validated JSON contracts and secure-store import manifests.
---
# Test Data Migration
Obtain approval for source files/folders and target data contract. Do not inspect unrelated datasets.
Inventory workbooks/sheets/tables, headers, hidden sheets, named ranges, formulas, formats, row counts, and types without printing sensitive cell values.
Trace reader/provider call sites and scenario-to-record selection rules (keys, indexes, tags, iteration, environment, randomization).
Classify fields: non-sensitive, confidential, personal/regulated, credential/secret, environment configuration. Escalate uncertainty.
Preserve leading zeros and IDs as strings, dates/time zones, decimal precision, formulas/cached values, null vs empty vs missing, ordering, duplicates, and stable keys. Never silently deduplicate or discard.
Create versioned JSON schema/datasets, synthetic examples, source-to-target mapping, and reconciliation report including counts, exclusions, formulas, conversions, unresolved cells, and scenario coverage.
Create a Vault import manifest with logical paths and metadata placeholders only. Confirm backend, payload limits, versioning, policies, audit, retention, backup, and runtime access with Vault administrators.
Generate target-language providers only after contract approval. Validate schema, required fields, types, unique keys, counts, and mappings.
Never print/commit passwords, tokens, OTPs, private keys, or real sensitive data. Never place credentials in JSON. Never write to Vault or change policies; authorized humans import.
