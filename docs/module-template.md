# ATLAS Module Template

All modules must follow this template.

Modules are plugins that integrate with automation, GAIA, dashboard and event system.

# Required Structure

modules/

module_name/

entities.py
events.py
services.py
automation.py
tools.py
selectors.py
widgets.py
visualizations.py
settings.py
permissions.py
api.py

# Data Layer

Entities define data.

Example:

Transaction
Task
InventoryItem

# Events

Events define changes.

Examples:

TransactionCreated
TaskCompleted
InventoryLow

All state changes must emit events.

# Services

Services contain business logic.

Examples:

create_transaction
complete_task
update_inventory

Services must emit events.

# Automation

Automation rules defined here.

Examples:

low inventory
→ create groceries

overdue task
→ create alert

Automation must listen to events.

# Agent Tools

Tools exposed to GAIA.

create
update
delete
query
execute

Example:

create_transaction
plan_week
generate_report

# Selectors

Selectors provide derived state.

Examples:

get_balance
get_tasks_today
get_low_stock

Selectors used by widgets and UI.

# Widgets

Each module must define widgets.

Required widgets:

summary
recent items
alerts
chart

Widgets must support:

drag
resize
collapse
stack

# Visualizations

Modules must include:

chart
list
timeline
stats

Charts:

line
bar
pie

# Settings

Modules must define settings.

Examples:

automation enabled
thresholds
defaults

# Permissions

Modules must define:

read
write
automation
agent access

# API

Each module exposes API.

entities
events
tools
widgets

# Default Requirements

Each module must include:

automation rules
agent tools
selectors
widgets
charts
settings

Modules without these are invalid.

# Cross Module Integration

Modules must emit events usable by others.

Example:

inventory low
→ groceries

task completed
→ journal entry

# Dashboard Integration

Modules must expose widgets.

Widgets customizable.

User can:

move
resize
combine

# Agent Integration

Modules must expose tools.

GAIA can call tools.

Tools must be:

typed
documented
permission controlled

# Quality Requirements

Small files
Typed schemas
Event driven
Modular
Documented

# Goal

Fully functional modules
Automation built in
Agent ready
Dashboard ready
Production quality
