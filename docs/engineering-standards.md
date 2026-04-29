# ATLAS Engineering Standards

ATLAS follows clean architecture principles.

# Layer Separation

UI Layer
Service Layer
Domain Layer
Storage Layer

UI must never access storage directly.

UI → services → domain → storage

# Module Structure

Each module must follow:

module_name/

entities.py
events.py
services.py
automation.py
tools.py
widgets.py
api.py

# Responsibilities

entities
data models only

events
event definitions

services
business logic

automation
rules and triggers

tools
agent callable functions

widgets
UI data providers

api
http endpoints

# Rules

No business logic in UI
No storage calls in UI
No cross module imports
Modules communicate via events

# Dependency Rules

Modules depend on:

core
shared

Modules must not depend on other modules directly.

# Naming Conventions

Entities: PascalCase
Events: Past tense
Tools: snake_case
API routes: kebab-case

# Example

TaskCreated
task.create
tasks-summary-widget

# File Size

Files must stay small.

Max 300 lines per file.

Split when larger.

# Documentation

All functions must include:

description
inputs
outputs
side effects

# Goal

Maintainable
Modular
Agent compatible
Future proof
