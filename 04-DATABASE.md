# 04 - Database Design

This document covers database schema design, index strategies, event storage, and query patterns based on production implementations.

---

## Table of Contents

1. [Schema Design](#1-schema-design)
2. [Index Strategy](#2-index-strategy)
3. [Event Storage](#3-event-storage)
4. [Query Patterns](#4-query-patterns)
5. [Replaceable Event Handling](#5-replaceable-event-handling)
6. [Performance Optimization](#6-performance-optimization)

---

## 1. Schema Design

### 1.1 Core Tables

```pseudo
// Primary events table
Table: events {
    id:              BIGINT PRIMARY KEY AUTO_INCREMENT
    event_id:        BINARY(32) UNIQUE NOT NULL     // SHA256 hash (raw bytes)
    pubkey:          BINARY(32) NOT NULL            // Author public key
    created_at:      BIGINT NOT NULL                // Unix timestamp
    kind:            INTEGER NOT NULL               // Event kind (0-65535)
    content:         TEXT NOT NULL                  // Event content
    sig:             BINARY(64) NOT NULL            // Schnorr signature
    tags_json:       TEXT                           // Original tags as JSON (optional)
    first_seen_at:   BIGINT NOT NULL                // When relay received event
    expires_at:      BIGINT                         // NIP-40 expiration (nullable)
    d_tag:           VARCHAR(255)                   // For addressable events
    hidden:          BOOLEAN DEFAULT FALSE          // Soft delete flag
}

// Tags table for efficient filtering
Table: event_tags {
    id:              BIGINT PRIMARY KEY AUTO_INCREMENT
    event_id:        BIGINT NOT NULL                // FK to events.id
    tag_name:        CHAR(1) NOT NULL               // Single character (e, p, t, etc)
    tag_value:       VARCHAR(255) NOT NULL          // First value of tag
    // Denormalized for covering indexes
    created_at:      BIGINT NOT NULL                // Copy from event
    kind:            INTEGER NOT NULL               // Copy from event

    FOREIGN KEY (event_id) REFERENCES events(id) ON DELETE CASCADE
}
```

#### Implementation Notes

> **BINARY vs VARCHAR for hex:** Storing pubkey and event_id as BINARY(32) instead of VARCHAR(64) saves 50% space and enables faster comparisons. Convert to/from hex at application layer.

> **BLOB vs TEXT Tradeoffs:**
> | Approach | Pros | Cons | Used By |
> |----------|------|------|---------|
> | **BLOB/BINARY** | 50% smaller, faster comparisons, efficient indexes | Harder to debug (not human-readable), requires conversion | strfry (LMDB) |
> | **TEXT/VARCHAR** | Human-readable, easier debugging, simpler queries | 2x storage size, slower string comparisons | nostr-rs-relay (SQLite) |
>
> **Recommendation:** Use BLOB for production performance, TEXT for development/debugging. Consider a hybrid: store as BLOB, create a view with hex conversion for debugging.

> **Denormalization:** Storing `created_at` and `kind` in the tags table enables covering indexes that don't need to join back to events table.

> **Source reference:** `nostr-rs-relay:src/repo/sqlite_migration.rs` - Schema evolution

> **Source reference:** `strfry:src/events.cpp` - PackedEvent binary format

### 1.2 Alternative Storage Formats

```pseudo
// Option A: JSON column for tags (PostgreSQL)
// Simpler schema, use JSONB operators for queries
Table: events_jsonb {
    id:              BIGINT PRIMARY KEY
    event_id:        BYTEA UNIQUE NOT NULL
    pubkey:          BYTEA NOT NULL
    created_at:      BIGINT NOT NULL
    kind:            INTEGER NOT NULL
    tags:            JSONB NOT NULL                // Native JSON storage
    content:         TEXT NOT NULL
    sig:             BYTEA NOT NULL

    // Create GIN index on tags for fast lookups
    INDEX idx_tags_gin ON events_jsonb USING GIN (tags)
}

// Query example:
// SELECT * FROM events_jsonb
// WHERE tags @> '[["p", "abc123..."]]'

// Option B: Key-value store (BadgerDB, LMDB)
// Store serialized event under event_id key
// Maintain separate indexes as additional key-value pairs
KeyValueSchema {
    // Primary storage
    "event:<event_id>" => serialized_event

    // Indexes (key => event_id)
    "idx:author:<pubkey>:<created_at>" => event_id
    "idx:kind:<kind>:<created_at>" => event_id
    "idx:tag:<name>:<value>:<created_at>" => event_id
    "idx:created:<created_at>" => event_id
}
```

#### Implementation Notes

> **PostgreSQL JSONB:** Good for flexibility. Use `@>` containment operator for tag queries. GIN indexes make it efficient.

> **Key-value stores:** LMDB (strfry) and BadgerDB (wot-relay) use this pattern. Requires manual index maintenance but very fast.

> **Source reference:** `wot-relay:main.go` - BadgerDB integration

---

## 2. Index Strategy

### 2.1 Essential Indexes

```pseudo
// These indexes are critical for performance
Indexes {
    // Primary lookup by event ID
    idx_event_id:
        UNIQUE INDEX ON events(event_id)
        // Used for: duplicate detection, direct lookups
        // nostr-rs-relay: event_hash_index

    // Author queries
    idx_pubkey:
        INDEX ON events(pubkey)
        // Used for: "show all posts by this user"

    // Kind filtering
    idx_kind:
        INDEX ON events(kind)
        // Used for: "show all kind:1 events"

    // Time-based queries (most common)
    idx_created_at:
        INDEX ON events(created_at DESC)
        // Used for: reverse chronological feeds

    // Composite: kind + time (very common query pattern)
    idx_kind_created:
        INDEX ON events(kind, created_at DESC)
        // Used for: "latest kind:1 events"

    // Composite: author + kind
    idx_pubkey_kind:
        INDEX ON events(pubkey, kind)
        // Used for: "user's profile (kind:0)"

    // Composite: author + time
    idx_pubkey_created:
        INDEX ON events(pubkey, created_at DESC)
        // Used for: "user's recent activity"

    // Tag lookups
    idx_tag_lookup:
        INDEX ON event_tags(tag_name, tag_value)
        // Used for: "events with #p tag matching X"

    // Covering index for tag queries
    idx_tag_covering:
        INDEX ON event_tags(tag_name, tag_value, created_at DESC, event_id)
        // Returns all needed data without joining events table
}
```

#### Implementation Notes

> **Covering indexes:** An index that includes all columns needed by a query can be satisfied entirely from the index without reading the table. This is a huge performance win.

> **DESC ordering:** Most queries want newest-first. Storing indexes in DESC order avoids reverse scans.

> **Source reference:** `nostr-rs-relay:src/repo/sqlite_migration.rs` - 18 migrations showing index evolution

### 2.2 Index Evolution (nostr-rs-relay)

```pseudo
// nostr-rs-relay evolved its indexes over 18 migrations
// This shows what was learned:

Migration_v1:  // Initial
    - event_hash_index (unique)
    - author_index
    - created_at_index

Migration_v7:  // Added composites
    - event_composite_index (kind, created_at)
    - delegated_by_index

Migration_v8:  // Removed redundant
    - DROPPED kind_index (covered by composite)
    - DROPPED created_at_index (covered by composite)
    - RE-ADDED created_at_index (needed for time-only queries)

Migration_v12: // Author composites
    - kind_author_index

Migration_v13: // Kind composite
    - kind_created_at_index

Migration_v14: // More composites
    - author_created_at_index
    - author_kind_index

Migration_v15: // Tag covering index
    - tag_covering_index (name, kind, value, created_at, event_id)

Migration_v16: // Expiration
    - event_expiration (expires_at) WHERE expires_at IS NOT NULL
```

#### Implementation Notes

> **Partial indexes:** `WHERE expires_at IS NOT NULL` creates a smaller index containing only events that expire. More efficient for cleanup queries.

> **Lesson learned:** Start simple, add indexes based on actual query patterns. Profile before optimizing.

> **Source reference:** `nostr-rs-relay:src/repo/sqlite_migration.rs` - Full migration history

### 2.3 Tag Index Design

```pseudo
// Tags need special attention for efficient filtering

// Option A: Separate tags table with covering index (recommended)
Table: event_tags {
    event_id:    BIGINT NOT NULL
    tag_name:    CHAR(1) NOT NULL
    tag_value:   VARCHAR(255) NOT NULL
    created_at:  BIGINT NOT NULL      // Denormalized
    kind:        INTEGER NOT NULL     // Denormalized
}

// Covering index: returns all columns needed for most queries
INDEX idx_tag_covering ON event_tags(
    tag_name,
    tag_value,
    kind,
    created_at DESC,
    event_id
)

// Query can be satisfied entirely from index:
// SELECT event_id FROM event_tags
// WHERE tag_name = 'p' AND tag_value = 'abc...'
// AND kind IN (1, 7) AND created_at > 1704067200
// ORDER BY created_at DESC LIMIT 100

// Option B: Composite key for LMDB/BadgerDB
Key format: "<tag_name><tag_value><created_at><event_id>"
// Enables prefix scans for tag queries
// strfry uses: dbi_Event__tag
```

#### Implementation Notes

> **Why denormalize:** Without `created_at` and `kind` in tags table, every tag query must JOIN events table. With denormalization, the covering index has everything.

> **Tag value limits:** strfry limits tag values to 255 bytes due to its binary format. Longer values are not indexed (but still stored in event).

> **Source reference:** `strfry:src/events.cpp` - Tag extraction with size limits

---

## 3. Event Storage

### 3.1 Insert Flow

```pseudo
function store_event(event, db):
    // Step 1: Check for duplicate
    existing = db.query("SELECT id FROM events WHERE event_id = ?", event.id)
    if existing:
        return {stored: false, reason: "duplicate: already have this event"}

    // Step 2: Handle replaceable events
    if is_replaceable_kind(event.kind):
        result = handle_replaceable(event, db)
        if not result.should_store:
            return result

    // Step 3: Handle addressable events
    if is_addressable_kind(event.kind):
        result = handle_addressable(event, db)
        if not result.should_store:
            return result

    // Step 4: Insert event
    db.begin_transaction()
    try:
        event_row_id = db.insert("events", {
            event_id: hex_to_bytes(event.id),
            pubkey: hex_to_bytes(event.pubkey),
            created_at: event.created_at,
            kind: event.kind,
            content: event.content,
            sig: hex_to_bytes(event.sig),
            tags_json: json_serialize(event.tags),
            first_seen_at: current_timestamp(),
            expires_at: extract_expiration(event),
            d_tag: extract_d_tag(event)
        })

        // Step 5: Insert indexed tags
        for tag in event.tags:
            if is_indexable_tag(tag):
                db.insert("event_tags", {
                    event_id: event_row_id,
                    tag_name: tag[0],
                    tag_value: tag[1],
                    created_at: event.created_at,
                    kind: event.kind
                })

        db.commit()
        return {stored: true}

    catch error:
        db.rollback()
        return {stored: false, reason: "error: " + error.message}

function is_indexable_tag(tag):
    // Only index single-letter tags with at least 2 elements
    return len(tag) >= 2 AND
           len(tag[0]) == 1 AND
           is_letter(tag[0])
```

#### Implementation Notes

> **Transaction wrapping:** Event and tags must be inserted atomically. If tags insert fails, rollback the event too.

> **Duplicate handling:** Use `INSERT OR IGNORE` or check-before-insert. The duplicate check must happen early to avoid wasted work.

> **Source reference:** `nostr-rs-relay:src/repo/sqlite.rs:persist_event()` - Complete insert logic

### 3.2 Batch Insert

```pseudo
// For bulk imports or sync, batch inserts are much faster

function store_events_batch(events, db):
    // Sort by created_at for efficient replaceable handling
    events.sort(by: e => (e.created_at, e.id))

    // Deduplicate within batch
    seen_ids = Set()
    unique_events = []
    for event in events:
        if event.id not in seen_ids:
            seen_ids.add(event.id)
            unique_events.append(event)

    // Check existing in bulk
    existing_ids = db.query(
        "SELECT event_id FROM events WHERE event_id IN (?)",
        unique_events.map(e => hex_to_bytes(e.id))
    )
    existing_set = Set(existing_ids)

    // Filter to truly new events
    new_events = unique_events.filter(e => hex_to_bytes(e.id) not in existing_set)

    // Batch insert
    db.begin_transaction()
    for event in new_events:
        // Handle replaceable/addressable within transaction
        if is_replaceable_kind(event.kind):
            handle_replaceable(event, db)
        if is_addressable_kind(event.kind):
            handle_addressable(event, db)

        db.insert("events", ...)
        for tag in event.tags:
            if is_indexable_tag(tag):
                db.insert("event_tags", ...)

    db.commit()

    return {stored: len(new_events), duplicates: len(events) - len(new_events)}
```

#### Implementation Notes

> **Sort before insert:** Sorting by `(created_at, id)` ensures deterministic handling of replaceable events within the batch.

> **Bulk duplicate check:** One query to check all IDs is much faster than N individual checks.

> **Source reference:** `strfry:src/events.cpp:writeEvents()` - Batch write implementation

---

## 4. Query Patterns

### 4.1 Filter to SQL Translation

```pseudo
function filter_to_sql(filter):
    conditions = []
    params = []

    // IDs filter (with prefix support)
    if filter.ids:
        id_conditions = []
        for id_prefix in filter.ids:
            id_bytes = hex_to_bytes(id_prefix)
            if len(id_prefix) == 64:
                // Exact match
                id_conditions.append("event_id = ?")
            else:
                // Prefix match using BETWEEN
                id_conditions.append("event_id >= ? AND event_id < ?")
                params.append(id_bytes)
                params.append(increment_bytes(id_bytes))
            params.append(id_bytes)
        conditions.append("(" + " OR ".join(id_conditions) + ")")

    // Authors filter (with prefix support)
    if filter.authors:
        author_conditions = []
        for author_prefix in filter.authors:
            author_bytes = hex_to_bytes(author_prefix)
            if len(author_prefix) == 64:
                author_conditions.append("pubkey = ?")
            else:
                author_conditions.append("pubkey >= ? AND pubkey < ?")
                params.append(author_bytes)
                params.append(increment_bytes(author_bytes))
            params.append(author_bytes)
        conditions.append("(" + " OR ".join(author_conditions) + ")")

    // Kinds filter
    if filter.kinds:
        placeholders = ",".join(["?"] * len(filter.kinds))
        conditions.append("kind IN (" + placeholders + ")")
        params.extend(filter.kinds)

    // Time range
    if filter.since:
        conditions.append("created_at >= ?")
        params.append(filter.since)

    if filter.until:
        conditions.append("created_at <= ?")
        params.append(filter.until)

    // Build query
    where_clause = " AND ".join(conditions) if conditions else "1=1"
    sql = "SELECT * FROM events WHERE " + where_clause
    sql += " ORDER BY created_at DESC"

    if filter.limit:
        sql += " LIMIT ?"
        params.append(filter.limit)

    return {sql: sql, params: params}

function increment_bytes(bytes):
    // For prefix range queries: increment last byte
    result = bytes.copy()
    for i in range(len(result) - 1, -1, -1):
        if result[i] < 255:
            result[i] += 1
            return result
        result[i] = 0
    return result  // Overflow (all 0xFF)
```

#### Implementation Notes

> **Prefix with BETWEEN:** For prefix matching on BINARY columns, use `>= prefix AND < prefix+1`. This leverages B-tree indexes efficiently.

> **Source reference:** `nostr-rs-relay:src/repo/sqlite.rs:query_from_filter()` - SQL generation

### 4.2 Tag Query with JOIN

```pseudo
function filter_to_sql_with_tags(filter):
    // Start with events table
    sql = "SELECT DISTINCT e.* FROM events e"
    params = []

    // Add JOIN for each tag filter
    join_index = 0
    for tag_name, values in filter.tag_filters:
        alias = "t" + str(join_index)
        sql += " INNER JOIN event_tags " + alias + " ON e.id = " + alias + ".event_id"
        join_index += 1

    // Build WHERE clause
    conditions = []

    // Non-tag conditions on events table
    if filter.kinds:
        conditions.append("e.kind IN (" + placeholders(filter.kinds) + ")")
        params.extend(filter.kinds)

    if filter.since:
        conditions.append("e.created_at >= ?")
        params.append(filter.since)

    // Tag conditions
    join_index = 0
    for tag_name, values in filter.tag_filters:
        alias = "t" + str(join_index)
        conditions.append(alias + ".tag_name = ?")
        params.append(tag_name)
        conditions.append(alias + ".tag_value IN (" + placeholders(values) + ")")
        params.extend(values)
        join_index += 1

    // Combine
    sql += " WHERE " + " AND ".join(conditions)
    sql += " ORDER BY e.created_at DESC"

    if filter.limit:
        sql += " LIMIT ?"
        params.append(filter.limit)

    return {sql: sql, params: params}
```

#### Implementation Notes

> **DISTINCT:** When joining tags, an event with multiple matching tags appears multiple times. Use DISTINCT or subquery to deduplicate.

> **Alternative: Subquery:** Instead of JOIN, use `WHERE id IN (SELECT event_id FROM event_tags WHERE ...)`. May be faster for small result sets.

### 4.3 Using Covering Index

```pseudo
// Query that uses covering index (no events table access needed)
function query_tag_filter_optimized(tag_name, tag_values, kinds, since, until, limit):
    // This query can be satisfied entirely from idx_tag_covering
    sql = """
        SELECT event_id
        FROM event_tags
        WHERE tag_name = ?
        AND tag_value IN (?)
        AND kind IN (?)
        AND created_at >= ?
        AND created_at <= ?
        ORDER BY created_at DESC
        LIMIT ?
    """

    // Get event IDs from covering index
    event_ids = db.query(sql, tag_name, tag_values, kinds, since, until, limit)

    // Fetch full events in batch
    events = db.query(
        "SELECT * FROM events WHERE id IN (?)",
        event_ids
    )

    return events
```

#### Implementation Notes

> **Two-phase query:** First get IDs from covering index (fast), then fetch full events. Often faster than one big JOIN.

> **Source reference:** `nostr-rs-relay:src/repo/sqlite.rs` - Uses covering index pattern

---

## 5. Replaceable Event Handling

### 5.1 Replaceable Events (kinds 0, 3, 10000-19999)

```pseudo
function handle_replaceable(event, db):
    // Query for existing event with same (pubkey, kind)
    existing = db.query_one("""
        SELECT id, created_at, event_id
        FROM events
        WHERE pubkey = ? AND kind = ?
    """, event.pubkey, event.kind)

    if existing:
        // Check if existing is newer
        if existing.created_at > event.created_at:
            return {
                should_store: false,
                reason: "duplicate: have newer version"
            }

        // Same timestamp: compare IDs (lower wins)
        if existing.created_at == event.created_at:
            if existing.event_id < hex_to_bytes(event.id):
                return {
                    should_store: false,
                    reason: "duplicate: have event with lower id"
                }

        // Delete existing (incoming is newer or has lower ID)
        db.delete("DELETE FROM events WHERE id = ?", existing.id)

    return {should_store: true}
```

#### Implementation Notes

> **Check before insert:** nostr-rs-relay checks before inserting, then deletes older versions after. This avoids temporary duplicates.

> **Timestamp tie-breaking:** Per NIP-01, when timestamps are equal, the event with the lexicographically LOWER ID wins. This ensures deterministic behavior.

> **Source reference:** `nostr-rs-relay:src/repo/sqlite.rs:105-246` - Replaceable handling

### 5.2 Addressable Events (kinds 30000-39999)

```pseudo
function handle_addressable(event, db):
    // Extract d-tag value (empty string if not present)
    d_tag = ""
    for tag in event.tags:
        if tag[0] == "d" AND len(tag) >= 2:
            d_tag = tag[1]
            break

    // Query for existing event with same (pubkey, kind, d_tag)
    existing = db.query_one("""
        SELECT id, created_at, event_id
        FROM events
        WHERE pubkey = ? AND kind = ? AND d_tag = ?
    """, event.pubkey, event.kind, d_tag)

    if existing:
        if existing.created_at > event.created_at:
            return {
                should_store: false,
                reason: "duplicate: have newer version"
            }

        if existing.created_at == event.created_at:
            if existing.event_id < hex_to_bytes(event.id):
                return {
                    should_store: false,
                    reason: "duplicate: have event with lower id"
                }

        db.delete("DELETE FROM events WHERE id = ?", existing.id)

    return {should_store: true, d_tag: d_tag}
```

#### Implementation Notes

> **Empty d-tag:** An addressable event without a d-tag is treated as having d_tag = "". This is still a valid addressable event.

> **d_tag column:** Store the extracted d-tag in the events table for efficient lookups. Don't re-parse tags on every query.

> **Source reference:** `strfry:src/events.cpp` - Uses dbi_Event__replace index

### 5.3 Atomic Replacement

```pseudo
// Ensure atomicity when replacing events
function atomic_replace_event(event, db):
    db.begin_transaction()
    try:
        // Lock the row (if using row-level locking DB)
        existing = db.query_one(
            "SELECT * FROM events WHERE pubkey = ? AND kind = ? FOR UPDATE",
            event.pubkey, event.kind
        )

        if existing AND should_keep_existing(existing, event):
            db.rollback()
            return {stored: false}

        if existing:
            // Delete existing within transaction
            db.delete("DELETE FROM events WHERE id = ?", existing.id)

        // Insert new event
        db.insert("events", event)
        db.insert("event_tags", ...)

        db.commit()
        return {stored: true}

    catch error:
        db.rollback()
        return {stored: false, reason: "error: " + error.message}
```

#### Implementation Notes

> **SQLite:** Single-writer model, so transactions are inherently serialized. No explicit locking needed.

> **PostgreSQL:** Use `FOR UPDATE` or advisory locks to prevent race conditions.

> **Source reference:** `strfry` uses LMDB write transactions for atomicity

---

## 6. Performance Optimization

### 6.1 Connection Pooling

```pseudo
ConnectionPoolConfig {
    // Separate pools for different workloads
    read_pool: {
        min_connections: 4,
        max_connections: 32,
        idle_timeout: 300,      // 5 minutes
        max_lifetime: 3600      // 1 hour
    },

    write_pool: {
        min_connections: 1,
        max_connections: 2,     // SQLite: only 1 writer
        idle_timeout: 300
    },

    maintenance_pool: {
        min_connections: 0,
        max_connections: 2,     // For VACUUM, checkpoints
        idle_timeout: 60
    }
}
```

#### Implementation Notes

> **SQLite limitation:** SQLite allows only one writer at a time. Write pool should have max 1-2 connections.

> **PostgreSQL:** Can have multiple writers. Size pool based on CPU cores and expected concurrent queries.

> **Source reference:** `nostr-rs-relay` uses r2d2 with separate read/write/maint pools

### 6.2 SQLite Pragmas

```pseudo
// Essential SQLite performance settings
SQLitePragmas = {
    // WAL mode for better concurrency
    "journal_mode": "WAL",

    // Sync less often (faster, still safe with WAL)
    "synchronous": "NORMAL",

    // Enable foreign keys
    "foreign_keys": "ON",

    // Memory for temp operations
    "temp_store": "MEMORY",

    // Cache size per connection (negative = KB)
    "cache_size": -80000,       // 80 MB

    // WAL file size limit
    "journal_size_limit": 32768,

    // Reclaim space automatically
    "auto_vacuum": "FULL",

    // UTF-8 encoding
    "encoding": "UTF-8"
}
```

#### Implementation Notes

> **WAL mode:** Write-Ahead Logging allows concurrent reads during writes. Essential for relay performance.

> **cache_size:** Larger cache reduces disk reads. Set based on available memory. 80MB per connection is reasonable.

> **Source reference:** `nostr-rs-relay:src/repo/sqlite.rs` - Pragma configuration

### 6.3 WAL Checkpointing

```pseudo
// Background checkpointing to prevent WAL growth
function setup_wal_checkpointing(db):
    every 60 seconds:
        // Check WAL size
        wal_pages = db.query("PRAGMA wal_checkpoint(PASSIVE)")[0]

        if wal_pages > 10000:  // ~40MB
            // Aggressive checkpoint (blocks writers briefly)
            db.query("PRAGMA wal_checkpoint(TRUNCATE)")

function manual_checkpoint(db):
    // Called during low activity
    // TRUNCATE: checkpoint and reset WAL to beginning
    db.query("PRAGMA wal_checkpoint(TRUNCATE)")
```

#### Implementation Notes

> **PASSIVE vs TRUNCATE:** PASSIVE checkpoints without blocking. TRUNCATE is more aggressive but briefly blocks writers.

> **WAL growth:** Without checkpointing, WAL file grows indefinitely. Regular checkpoints keep it bounded.

> **Source reference:** `nostr-rs-relay:src/repo/sqlite.rs:1233-1280` - Checkpoint strategy

### 6.4 Query Time Budgeting

```pseudo
// strfry pattern: limit time spent on each query
function query_with_time_budget(filter, budget_microseconds):
    start_time = current_time_microseconds()
    results = []
    resume_key = null

    while true:
        // Execute query batch
        batch = db.query(filter, resume_from: resume_key, limit: 100)

        for event in batch:
            results.append(event)

        if len(batch) < 100:
            // No more results
            break

        // Check time budget
        elapsed = current_time_microseconds() - start_time
        if elapsed > budget_microseconds:
            // Save resume point for later
            resume_key = batch[-1].created_at
            return {
                results: results,
                complete: false,
                resume_key: resume_key
            }

    return {results: results, complete: true}
```

#### Implementation Notes

> **Prevent starvation:** Long queries shouldn't block other clients. Time budgeting ensures fair scheduling.

> **Resume capability:** Save cursor position to continue later. strfry uses 10ms budget slices.

> **Source reference:** `strfry:src/QueryScheduler.h` - Time-budgeted queries

---

## Quick Reference Tables

### Essential Indexes

| Index Name | Columns | Use Case |
|------------|---------|----------|
| idx_event_id | event_id (unique) | Duplicate detection |
| idx_pubkey | pubkey | Author queries |
| idx_kind_created | kind, created_at DESC | Kind filtering |
| idx_pubkey_kind | pubkey, kind | Profile lookups |
| idx_tag_covering | tag_name, tag_value, kind, created_at DESC, event_id | Tag queries |

### Event Storage Decision Tree

```
Is ephemeral (20000-29999)?
  ├─ Yes → Don't store, broadcast only
  └─ No → Continue

Is replaceable (0, 3, 10000-19999)?
  ├─ Yes → Check for newer existing
  │         └─ Replace if newer or lower ID
  └─ No → Continue

Is addressable (30000-39999)?
  ├─ Yes → Check for newer existing with same d-tag
  │         └─ Replace if newer or lower ID
  └─ No → Continue

Store event
```

### SQLite vs PostgreSQL

| Aspect | SQLite | PostgreSQL |
|--------|--------|------------|
| Write concurrency | Single writer | Multiple writers |
| Scaling | Vertical only | Horizontal (replicas) |
| JSON | JSON1 extension | Native JSONB |
| Deployment | File-based | Server process |
| Best for | Single relay | Large deployments |

---

## Next Steps

- [05-WEBSOCKET.md](./05-WEBSOCKET.md) - WebSocket server implementation
- [06-EVENT-PIPELINE.md](./06-EVENT-PIPELINE.md) - Event validation pipeline
- [03-FILTERS.md](./03-FILTERS.md) - Filter matching logic
