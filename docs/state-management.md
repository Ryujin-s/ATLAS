# ATLAS State Management

ATLAS uses event-based state.

Events are source of truth.

# Flow

event
→ state rebuild
→ derived state
→ UI update

# State Layers

Raw events
Entity state
Derived state
Widget state

# Derived State

Computed values.

Examples:

balance
overdue tasks
low stock
weekly totals

# Selectors

Modules define selectors.

Examples:

get_balance
get_tasks_today
get_low_inventory

# Caching

Derived state cached.

Cache invalidated on events.

# UI State

UI never reads events.

UI reads:

selectors
widgets

# Widget State

Widgets use selectors.

Widgets must not compute heavy logic.

# Example

transactions
→ compute balance
→ cache result
→ widget reads balance

# Requirements

All modules define selectors.
No heavy logic in UI.
All derived state cached.

# Goal

Fast UI
Predictable state
Agent readable
Automation friendly



# ATLAS State Management

Frontend state derived from events.

State

entities
selectors
cache

No direct mutation.

Goal

Predictable UI
