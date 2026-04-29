# ATLAS Event Bus

ATLAS uses an event-driven architecture.

All changes emit events.

Modules listen to events.

GAIA listens to events.

# Event Flow

Action
→ event
→ event bus
→ listeners
→ automation
→ agent

# Example

task.completed
→ planning update
→ journal entry
→ GAIA suggestion

# Event Types

entity.created
entity.updated
entity.deleted
automation.triggered
agent.action

# Module Listeners

Modules subscribe to events.

Example:

finance listens to bills
tasks listens to planning

# Agent Listeners

GAIA listens to:

overdue tasks
low inventory
budget alerts

# Requirements

All modules emit events.
All automation uses events.
Agents react to events.
