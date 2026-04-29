# ATLAS Schema Versioning

Schemas must support versioning.

Fields

schema_version
migrated_at

Migration

old schema
→ migration
→ new schema

Rules

never break old data
migrate on load

Example

v1: amount
v2: amount + currency

Goal

Safe upgrades
Backward compatibility
