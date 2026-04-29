# Database Schema

Users
- id (uuid)
- email
- password_hash
- created_at
- updated_at

Workspaces
- id
- name
- owner_id

Modules
- id
- name
- enabled
- workspace_id

KnowledgeNodes
- id
- workspace_id
- title
- content
- embedding
- created_at

KnowledgeEdges
- id
- from_node
- to_node
- relation

Agents
- id
- workspace_id
- name
- config

Queries
- id
- workspace_id
- query
- response
- created_at


Users (
  id UUID PK,
  email TEXT UNIQUE,
  password_hash TEXT,
  created_at TIMESTAMP
)

Workspaces (
  id UUID PK,
  name TEXT,
  owner_id UUID
)

WorkspaceMembers (
  id UUID,
  user_id UUID,
  workspace_id UUID,
  role TEXT
)

Modules (
  id UUID,
  workspace_id UUID,
  name TEXT,
  enabled BOOLEAN
)

KnowledgeNodes (
  id UUID,
  workspace_id UUID,
  title TEXT,
  content TEXT,
  embedding VECTOR,
  created_at TIMESTAMP
)

KnowledgeEdges (
  id UUID,
  from_node UUID,
  to_node UUID,
  relation TEXT
)

Agents (
  id UUID,
  workspace_id UUID,
  name TEXT,
  config JSON
)

Queries (
  id UUID,
  workspace_id UUID,
  query TEXT,
  response TEXT,
  created_at TIMESTAMP
)