# ATLAS Build Specification (AI-Executable)

This document defines EXACT steps to build the ATLAS system.
Follow steps in order. Do NOT skip steps.

---

# GLOBAL RULES

* Use:

  * Frontend: Next.js (TypeScript + Tailwind)
  * Backend: FastAPI (Python)
  * Database: PostgreSQL
  * Cache: Redis
  * Vector DB: Qdrant
* Use Docker for all services
* Every step must result in RUNNABLE code
* Do NOT write pseudo code
* Each module must be isolated

---

# STEP 1 — PROJECT SETUP

## Goal

Create base project structure

## Requirements

Structure:

atlas/
frontend/
backend/
docker-compose.yml

## Done when:

* `docker-compose up` runs without errors
* frontend and backend containers start

---

# STEP 2 — CORE: AUTH SYSTEM

## Build:

Backend:

* POST /auth/register
* POST /auth/login
* JWT token generation

Database:

* Users table

Frontend:

* /login page
* /register page

## Done when:

* User can register
* User can login
* JWT is returned and stored

---

# STEP 3 — CORE: USERS & WORKSPACES

## Build:

Backend:

* GET /user/me
* POST /workspaces
* GET /workspaces

Database:

* Workspaces table
* WorkspaceMembers table

## Done when:

* User can create workspace
* User can fetch workspace

---

# STEP 4 — CORE: PERMISSIONS

## Build:

Roles:

* admin
* user
* viewer

Enforce roles on:

* workspace access

## Done when:

* Unauthorized users cannot access data

---

# STEP 5 — SYSTEM: MODULE SYSTEM

## Build:

* Modules table
* Enable/disable per workspace

API:

* GET /modules
* POST /modules/:id/enable
* POST /modules/:id/disable

## Done when:

* Modules can be toggled per workspace

---

# STEP 6 — DATA: KNOWLEDGE BASE

## Build:

Backend:

* POST /knowledge
* GET /knowledge
* DELETE /knowledge/:id

Database:

* KnowledgeNodes table

## Done when:

* User can create and fetch knowledge items

---

# STEP 7 — DATA: EMBEDDINGS

## Build:

* Generate embeddings for knowledge
* Store in Qdrant

## Done when:

* Each knowledge item has embedding vector

---

# STEP 8 — DATA: GRAPH

## Build:

Database:

* KnowledgeEdges

API:

* GET /graph

## Done when:

* Nodes and relations can be retrieved

---

# STEP 9 — INTELLIGENCE: SEARCH

## Build:

* POST /search

Features:

* semantic search (vector)
* keyword fallback

## Done when:

* Search returns relevant knowledge

---

# STEP 10 — INTELLIGENCE: AI AGENTS

## Build:

* POST /agents
* POST /agents/run

## Done when:

* Agent can process a query and return result

---

# STEP 11 — APPLICATION: DASHBOARD

## Build:

Frontend:

* /dashboard

Widgets:

* knowledge count
* recent queries
* modules enabled

## Done when:

* Dashboard loads real data

---

# STEP 12 — APPLICATION: UI SYSTEM

## Build:

Layout:

* Sidebar
* Topbar

Pages:

* all modules

## Done when:

* User can navigate entire app

---

# STEP 13 — DOCKER FINALIZATION

## Build:

Services:

* frontend
* backend
* postgres
* redis
* qdrant

## Done when:

* Entire system runs with:
  docker-compose up

---

# FINAL REQUIREMENT

System must support:

* Multi-user
* Multi-workspace
* Modular system
* Knowledge storage
* Search
* AI agents

---

# OUTPUT EXPECTATION

For each step:

1. Code
2. File structure
3. Explanation (short)
4. How to run

---

# EXECUTION RULE

Build step-by-step.
DO NOT jump ahead.
WAIT until each step works before continuing.

---
