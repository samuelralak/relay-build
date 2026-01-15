# NOSTR Relay Implementation Guide

A comprehensive, production-ready guide for building a NOSTR relay from scratch. This guide distills knowledge from analyzing NIP specifications and four major open-source relay implementations.

## Overview

This guide provides everything you need to implement a fully compliant NOSTR relay:

- **Protocol specification** with exact NIP-01 quotes and edge cases
- **Implementation patterns** extracted from production relays
- **Database schemas** optimized for NOSTR query patterns
- **Pseudo-code** that translates directly to any language
- **Source references** with file paths and line numbers from real implementations

## Analyzed Implementations

This guide synthesizes patterns from four leading relay implementations:

| Implementation                                              | Language | Database          | Key Strength                                |
| ----------------------------------------------------------- | -------- | ----------------- | ------------------------------------------- |
| [nostr-rs-relay](https://github.com/scsibug/nostr-rs-relay) | Rust     | SQLite/PostgreSQL | Enterprise auth (gRPC), Prometheus metrics  |
| [strfry](https://github.com/hoytech/strfry)                 | C++      | LMDB              | High throughput, plugin system, NIP-77 sync |
| [pyramid](https://github.com/fiatjaf/pyramid)               | Go       | mmm (mmap)        | NIP-29 groups, multi-layer storage          |
| [wot-relay](https://github.com/bitvora/wot-relay)           | Go       | BadgerDB          | Web of Trust filtering, archival sync       |

## Document Structure

| Document                                                   | Description                    | Key Topics                                                     |
| ---------------------------------------------------------- | ------------------------------ | -------------------------------------------------------------- |
| [00-INDEX.md](./00-INDEX.md)                               | Main index and quick reference | Implementation patterns, NIP support matrix, source references |
| [01-PROTOCOL.md](./01-PROTOCOL.md)                         | Core protocol specification    | Events, signatures, kinds, tags, serialization                 |
| [02-MESSAGES.md](./02-MESSAGES.md)                         | WebSocket message protocol     | REQ, EVENT, OK, EOSE, CLOSE, AUTH, NOTICE                      |
| [03-FILTERS.md](./03-FILTERS.md)                           | Filter implementation          | Matching logic, AND/OR semantics, tag indexing                 |
| [04-DATABASE.md](./04-DATABASE.md)                         | Database design                | Schemas, indexes, query optimization                           |
| [05-WEBSOCKET.md](./05-WEBSOCKET.md)                       | WebSocket server               | Connections, threading, backpressure                           |
| [06-EVENT-PIPELINE.md](./06-EVENT-PIPELINE.md)             | Event processing               | Validation, policy enforcement, storage                        |
| [07-SUBSCRIPTIONS.md](./07-SUBSCRIPTIONS.md)               | Subscription management        | State machine, EOSE, live matching                             |
| [08-AUTHENTICATION.md](./08-AUTHENTICATION.md)             | NIP-42 authentication          | Challenge-response, auth events                                |
| [09-SEARCH.md](./09-SEARCH.md)                             | NIP-50 search                  | Full-text search, backends, extensions                         |
| [10-ADVANCED-FEATURES.md](./10-ADVANCED-FEATURES.md)       | Advanced NIPs                  | Deletion, expiration, PoW, counting                            |
| [11-RAILS-IMPLEMENTATION.md](./11-RAILS-IMPLEMENTATION.md) | Ruby on Rails guidance         | ActionCable, AnyCable, ActiveRecord                            |
| [12-OPERATIONS.md](./12-OPERATIONS.md)                     | Operations                     | Configuration, monitoring, deployment                          |

## Getting Started

### Prerequisites

Before implementing a relay, you should understand:

- **WebSocket protocol** - Persistent bidirectional connections
- **JSON** - Message serialization format
- **Cryptography basics** - SHA-256, Schnorr signatures (secp256k1)
- **Your chosen database** - SQL (PostgreSQL/SQLite) or key-value (LMDB/BadgerDB)

### Reading Order

**For first-time implementers:**

1. Start with [01-PROTOCOL.md](./01-PROTOCOL.md) - Understand events and signatures
2. Read [02-MESSAGES.md](./02-MESSAGES.md) - Learn the WebSocket message protocol
3. Study [04-DATABASE.md](./04-DATABASE.md) - Design your storage schema
4. Implement [06-EVENT-PIPELINE.md](./06-EVENT-PIPELINE.md) - Build the validation pipeline
5. Add [07-SUBSCRIPTIONS.md](./07-SUBSCRIPTIONS.md) - Handle client subscriptions

**For Ruby on Rails developers:**

1. Skim protocol files (01-03) for context
2. Focus on [11-RAILS-IMPLEMENTATION.md](./11-RAILS-IMPLEMENTATION.md)
3. Reference other files as needed

**For adding specific features:**

- **Authentication**: [08-AUTHENTICATION.md](./08-AUTHENTICATION.md)
- **Search**: [09-SEARCH.md](./09-SEARCH.md)
- **Deletion/Expiration**: [10-ADVANCED-FEATURES.md](./10-ADVANCED-FEATURES.md)

## Key Concepts

### Event Lifecycle

```
Client                          Relay
  |                               |
  |------ ["EVENT", {...}] ------>|
  |                               |-- Parse JSON
  |                               |-- Validate structure
  |                               |-- Check expiration
  |                               |-- Verify ID (SHA-256)
  |                               |-- Verify signature (Schnorr)
  |                               |-- Apply policies
  |                               |-- Store in database
  |                               |-- Match to subscriptions
  |<----- ["OK", id, true] -------|
  |                               |-- Broadcast to subscribers
```

### Subscription Flow

```
Client                          Relay
  |                               |
  |-- ["REQ", "sub1", filter] --->|
  |                               |-- Query historical events
  |<---- ["EVENT", "sub1", e1] ---|
  |<---- ["EVENT", "sub1", e2] ---|
  |<---- ["EOSE", "sub1"] --------|  (End of Stored Events)
  |                               |
  |   ... time passes ...         |-- New event arrives
  |                               |-- Matches filter
  |<---- ["EVENT", "sub1", e3] ---|  (Live event)
  |                               |
  |------ ["CLOSE", "sub1"] ----->|
  |                               |-- Remove subscription
```

## Implementation Checklist (Minimum Viable Relay)

- [ ] WebSocket server accepting connections
- [ ] Parse and route JSON messages (EVENT, REQ, CLOSE)
- [ ] Event validation (structure, ID, signature)
- [ ] Event storage (database with basic indexes)
- [ ] Filter matching (ids, authors, kinds, tags, since, until, limit)
- [ ] Subscription management (register, query, EOSE, live matching)
- [ ] OK responses with appropriate prefixes

## Resources

### NIP Specifications

- [NIP-01: Basic Protocol](https://github.com/nostr-protocol/nips/blob/master/01.md) - Core event format and relay protocol
- [NIP-11: Relay Information](https://github.com/nostr-protocol/nips/blob/master/11.md) - Relay metadata document
- [NIP-42: Authentication](https://github.com/nostr-protocol/nips/blob/master/42.md) - Client authentication
- [NIPs Repository](https://github.com/nostr-protocol/nips) - All NIP specifications

### Libraries

- **Rust**: [nostr-rs](https://github.com/rust-nostr/nostr)
- **Go**: [go-nostr](https://github.com/nbd-wtf/go-nostr), [khatru](https://github.com/fiatjaf/khatru)
- **JavaScript**: [nostr-tools](https://github.com/nbd-wtf/nostr-tools)
- **Ruby**: [nostr-ruby](https://github.com/dtonon/nostr-ruby)
- **Python**: [pynostr](https://github.com/holgern/pynostr)

### Cryptography

- [BIP-340: Schnorr Signatures](https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki)
- [secp256k1 library](https://github.com/bitcoin-core/secp256k1)

## Version

- **Guide Version**: 1.0
- **Based on**: NIP specifications as of January 2026
- **Last Updated**: January 2026
