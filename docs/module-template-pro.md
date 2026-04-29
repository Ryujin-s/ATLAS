# ATLAS Module Template PRO

All modules must follow this template.

This ensures professional functionality and consistent UX.

# REQUIRED CRUD

Every module must support:

create
read
update
delete
archive
restore

Soft delete required.

Undo must be supported.

# REQUIRED UI VIEWS

Every module must include:

list view
detail view
create view
edit view

Optional

kanban view
timeline view
calendar view

# REQUIRED LIST FEATURES

Lists must support:

search
filter
sort
pagination
bulk select
bulk delete
bulk edit

# REQUIRED ENTITY FEATURES

Each entity must support:

edit
delete
archive
duplicate
link to other modules

# REQUIRED FIELDS

Every entity must include:

id
created_at
updated_at
created_by
updated_by
archived

# REQUIRED AUTOMATION

Each module must define:

triggers
conditions
actions

Example

task overdue
→ create notification

# REQUIRED AGENT TOOLS

Each module must expose:

create
update
delete
query
execute

Agent must be able to control module.

# REQUIRED WIDGETS

Each module must include:

summary widget
recent items widget
alerts widget
chart widget

# REQUIRED VISUALIZATIONS

Each module must support:

list
cards
chart
timeline

# REQUIRED DASHBOARD SUPPORT

Widgets must support:

drag
resize
collapse
duplicate
stack

# REQUIRED NOTIFICATIONS

Each module must emit:

created notification
updated notification
alerts

Example

budget exceeded
task overdue

# REQUIRED PERMISSIONS

Each module must support:

read
write
delete
admin

# REQUIRED SEARCH SUPPORT

Entities must be searchable.

Search fields:

name
description
tags

# REQUIRED RELATIONS

Modules must allow:

link to tasks
link to notes
link to files
link to users

# REQUIRED SETTINGS

Each module must define:

automation toggle
default view
default widgets

# REQUIRED HISTORY

Each entity must support:

history log
event history
changes

User must see changes.

# REQUIRED API

Each module must expose:

entities endpoint
events endpoint
tools endpoint
widgets endpoint

# REQUIRED VALIDATION

Forms must validate:

required fields
types
limits

# GOAL

Professional modules
Editable data
Undo support
Automation ready
Agent ready
Dashboard ready
