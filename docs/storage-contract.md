# ATLAS Storage Contract

ATLAS uses storage abstraction.

Storage implementations:

json
sqlite
postgres

# Storage Interface

append_event
get_events
get_entities
save_snapshot

# Event Store

Events append only.

No mutation.

# State Rebuild

events
→ rebuild entities
→ cache

# Requirements

Modules never access storage directly.
Modules use services.
Storage replaceable.
