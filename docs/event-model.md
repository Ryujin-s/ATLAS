# ATLAS Event Model

All changes use events.

Event Structure

id
type
entity
entity_id
payload
timestamp
user_id

Event Types

created
updated
deleted
archived

Example

TaskCreated
TaskUpdated
TaskDeleted

Rules

No direct mutation
Events append only
State rebuilt from events

Goal

History
Undo
Automation triggers
