# ATLAS API Standards

ATLAS exposes module APIs.

Each module defines its own routes.

# Base Route

/api/modules/{module}

# Standard Endpoints

GET /entities
GET /entities/{id}
POST /entities
PATCH /entities/{id}
DELETE /entities/{id}

# Events

POST /events

# Widgets

GET /widgets

# Tools

POST /tools/{tool_name}

# Response Format

All responses:

success
data
error

Example

{
success: true,
data: {},
error: null
}

# Error Format

{
success: false,
data: null,
error: {
code,
message
}
}

# Query Support

limit
offset
filter
sort

Example

/entities?limit=20&sort=created

# Pagination

All lists paginated.

Default limit: 50

# Permissions

All endpoints check:

user
permissions
module enabled

# Agent Calls

Agents call:

/tools/{tool}

Not entities directly.

# Versioning

API version:

/api/v1/

# Goal

Consistent
Agent friendly
UI friendly
Extendable


# ATLAS API Standards

REST style endpoints.

Modules

/api/module/entities
/api/module/events
/api/module/widgets

Methods

GET list
POST create
PATCH update
DELETE delete

Responses

consistent structure

data
error

Goal

Consistent API
