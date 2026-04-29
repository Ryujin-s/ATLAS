Auth
POST   /auth/register
POST   /auth/login
GET    /auth/me

Workspace
GET    /workspaces
POST   /workspaces
POST   /workspaces/:id/invite

Modules
GET    /modules
POST   /modules/:id/enable
POST   /modules/:id/disable

Knowledge
POST   /knowledge
GET    /knowledge
DELETE /knowledge/:id

Graph
GET    /graph

Search
POST   /search

Agents
GET    /agents
POST   /agents
POST   /agents/:id/run

Dashboard
GET    /dashboard