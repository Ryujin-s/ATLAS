# ATLAS Tool Registry

Modules expose tools that can be used by GAIA.

Each module registers tools.

Tools must be discoverable.

# Tool Interface

Each tool must define:

name
description
input schema
output schema
permissions
side effects

# Example

finance.create_transaction
tasks.create_task
planning.create_event

# Tool Registry

All tools register globally.

GAIA queries registry.

GAIA selects tools dynamically.

# Tool Categories

create
update
delete
query
execute

# Example Flow

User: plan my week

GAIA:

planning.create_event
tasks.create_task
groceries.create_list

Tools executed sequentially.

# Requirements

All modules must register tools.
Tools must be typed.
Tools must be permission controlled.
