# ATLAS Data Model Standards

All entities must follow this structure.

Required Fields

id
created_at
updated_at
created_by
updated_by
archived
deleted

IDs

UUID required.

No incremental IDs.

Timestamps

ISO 8601
UTC timezone

Relations

Use IDs.

Example

task_id
user_id
household_id

Soft Delete

deleted = true
never remove data

Archive

archived = true

Metadata

Each entity may include:

tags
notes
attachments

Goal

Consistent data
Undo support
Audit history
