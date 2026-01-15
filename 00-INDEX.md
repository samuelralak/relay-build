# NOSTR Relay Implementation Guide

A comprehensive guide for building a NOSTR relay from scratch, based on deep analysis of:

- **NIP specifications** (92 NIPs, focusing on NIP-01 core protocol)
- **nostr-rs-relay** (Rust/SQLite implementation)
- **strfry** (C++/LMDB high-performance implementation)
- **pyramid** (Go/Khatru multi-relay implementation)
- **wot-relay** (Go/Khatru Web of Trust implementation)

---

## Document Structure

| File                                                       | Description                                            |
| ---------------------------------------------------------- | ------------------------------------------------------ |
| [01-PROTOCOL.md](./01-PROTOCOL.md)                         | Core protocol: events, signatures, kinds, tags         |
| [02-MESSAGES.md](./02-MESSAGES.md)                         | WebSocket message protocol: all 8 message types        |
| [03-FILTERS.md](./03-FILTERS.md)                           | Filter implementation: matching logic, tag indexing    |
| [04-DATABASE.md](./04-DATABASE.md)                         | Database design: schemas, indexes, queries             |
| [05-WEBSOCKET.md](./05-WEBSOCKET.md)                       | WebSocket server: connections, threading, backpressure |
| [06-EVENT-PIPELINE.md](./06-EVENT-PIPELINE.md)             | Event processing: validation, policy, storage          |
| [07-SUBSCRIPTIONS.md](./07-SUBSCRIPTIONS.md)               | Subscription management: EOSE, live matching           |
| [08-AUTHENTICATION.md](./08-AUTHENTICATION.md)             | NIP-42 authentication: challenge-response flow         |
| [09-SEARCH.md](./09-SEARCH.md)                             | NIP-50 search: full-text search, backends, extensions  |
| [10-ADVANCED-FEATURES.md](./10-ADVANCED-FEATURES.md)       | Advanced NIPs: deletion, expiration, PoW, counting     |
| [11-RAILS-IMPLEMENTATION.md](./11-RAILS-IMPLEMENTATION.md) | Ruby on Rails specific guidance                        |
| [12-OPERATIONS.md](./12-OPERATIONS.md)                     | Configuration, monitoring, deployment                  |

---

## Quick Start

### What is a NOSTR Relay?

A relay is a WebSocket server that:

1. **Receives events** from clients (signed JSON objects)
2. **Validates events** (signature verification, policy checks)
3. **Stores events** (in a database with efficient indexes)
4. **Serves events** to clients via subscriptions (filters)
5. **Broadcasts events** to active subscribers in real-time

### Minimum Viable Relay

To build a basic relay, you need:

```
1. WebSocket Server
   ├── Accept connections
   ├── Parse JSON messages
   └── Route to handlers

2. Event Handler
   ├── Validate event structure
   ├── Verify Schnorr signature (secp256k1)
   ├── Store in database
   └── Broadcast to subscribers

3. Subscription Handler
   ├── Parse filter
   ├── Query historical events
   ├── Send EOSE
   └── Register for live updates

4. Database
   ├── Events table (id, pubkey, kind, created_at, content, sig)
   ├── Tags table (event_id, tag_name, tag_value)
   └── Indexes for efficient filtering
```

---

## Glossary

| Term                  | Definition                                                      |
| --------------------- | --------------------------------------------------------------- |
| **Event**             | The fundamental data unit - a signed JSON object                |
| **Event ID**          | SHA256 hash of the canonical event serialization                |
| **Pubkey**            | 32-byte secp256k1 public key (hex-encoded)                      |
| **Kind**              | Integer (0-65535) identifying the event type                    |
| **Tag**               | Array of strings attached to an event (e.g., `["p", "pubkey"]`) |
| **Filter**            | JSON object specifying which events to return                   |
| **Subscription**      | Client request to receive events matching filters               |
| **EOSE**              | "End of Stored Events" - signals switch to live streaming       |
| **Replaceable Event** | Only latest version per (pubkey, kind) is kept                  |
| **Addressable Event** | Only latest version per (pubkey, kind, d-tag) is kept           |
| **Ephemeral Event**   | Never stored, only broadcast to active subscribers              |

---

## Event Kinds Quick Reference

| Kind  | Name            | Type        | Notes                                       |
| ----- | --------------- | ----------- | ------------------------------------------- |
| 0     | User Metadata   | Replaceable | Profile info (JSON content)                 |
| 1     | Short Text Note | Regular     | Twitter-like posts                          |
| 3     | Follow List     | Replaceable | Contact list                                |
| 4     | Encrypted DM    | Regular     | Deprecated (use NIP-17)                     |
| 5     | Deletion        | Regular     | Request to delete events                    |
| 6     | Repost          | Regular     | Share kind:1 note                           |
| 7     | Reaction        | Regular     | Like/emoji reaction                         |
| 40-44 | Public Chat     | Regular     | NIP-28 channels (special replacement rules) |
| 10002 | Relay List      | Replaceable | User's preferred relays                     |
| 22242 | Auth Event      | Ephemeral   | NIP-42 authentication                       |
| 30023 | Article         | Addressable | Long-form content                           |

**Kind Ranges (per NIP-01):**

- `0, 3`: Specific replaceable kinds
- `10000-19999`: Replaceable events (latest per pubkey+kind)
- `20000-29999`: Ephemeral events (never stored)
- `30000-39999`: Addressable events (latest per pubkey+kind+d-tag)
- `1, 2, 4-44, 1000-9999`: Regular events (all versions stored)

---

## Reading Order

**For first-time implementers:**

1. Start with [01-PROTOCOL.md](./01-PROTOCOL.md) - understand events and signatures
2. Read [02-MESSAGES.md](./02-MESSAGES.md) - understand the WebSocket protocol
3. Study [04-DATABASE.md](./04-DATABASE.md) - design your schema
4. Implement [06-EVENT-PIPELINE.md](./06-EVENT-PIPELINE.md) - validation flow
5. Add [07-SUBSCRIPTIONS.md](./07-SUBSCRIPTIONS.md) - subscription handling

**For Ruby on Rails developers:**

1. Skim protocol files (01-03) for context
2. Focus on [11-RAILS-IMPLEMENTATION.md](./11-RAILS-IMPLEMENTATION.md)
3. Reference other files as needed

---

## Version

- Guide Version: 1.0
- Based on NIP specifications as of January 2026
- Analyzed implementations:
  - nostr-rs-relay v0.9.0
  - strfry (latest)
  - pyramid (latest)
  - wot-relay (latest)
