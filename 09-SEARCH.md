# NIP-50: Search Implementation Guide

## Overview

NIP-50 defines a general-purpose search capability for NOSTR relays. This document provides comprehensive implementation guidance for adding full-text search to your relay.

> **NIP-50 Status:** `draft` `optional` `relay`
>
> This NIP is optional - relays are not required to implement it. However, search is a valuable feature
> for user discovery and content exploration.

> **Implementation Status (January 2026)**
>
> None of the four major relay implementations currently support NIP-50:
> - **nostr-rs-relay**: Not implemented
> - **strfry**: Not implemented (supports NIPs: 1, 2, 4, 9, 11, 22, 28, 40, 70, 77)
> - **pyramid**: Not implemented
> - **wot-relay**: Not implemented
>
> Specialized search relays like [nostr.band](https://nostr.band) and [nostr-filter](https://github.com/atdixon/nostr-filter) provide NIP-50 support.

---

## NIP-50 Specification Summary

### Search Filter Field

A new `search` field is added to REQ filter objects:

```json
{
  "kinds": [1],
  "search": "bitcoin lightning",
  "limit": 50
}
```

### Key Requirements (from NIP-50)

| Requirement | Type | Description |
|-------------|------|-------------|
| Query interpretation | SHOULD | Interpret query to best of ability |
| Match against content | SHOULD | Primary matching against `content` field |
| Match against other fields | MAY | Match other fields when contextually appropriate |
| Result ordering | SHOULD | Order by relevance score, NOT by `created_at` |
| Limit application | SHOULD | Apply `limit` AFTER sorting by relevance |
| Extension handling | SHOULD | Ignore unsupported extensions (don't error) |
| Spam filtering | SHOULD | Exclude spam by default |

### Client Behavior (from NIP-50)

| Behavior | Type | Description |
|----------|------|-------------|
| Check NIP-11 | SHOULD | Use `supported_nips` to detect search support |
| Handle unsupported | MAY | Send search queries to any relay, filter responses |
| Query multiple relays | SHOULD | Compensate for implementation differences |
| Verify results | MAY | Client-side verification of relevance |
| Stop low-precision relays | MAY | Stop querying relays with poor results |

---

## Message Flow

### Client Request

```pseudo
// REQ with search filter
["REQ", "search_sub", {
    "search": "best nostr apps",
    "kinds": [1],
    "limit": 20
}]

// Multiple search filters (OR logic between filters)
["REQ", "multi_search",
    {"search": "orange", "kinds": [1]},
    {"search": "purple", "kinds": [1, 2]}
]

// Search with standard filter restrictions
["REQ", "restricted_search", {
    "search": "bitcoin",
    "kinds": [1, 30023],
    "authors": ["pubkey1", "pubkey2"],
    "since": 1704067200,
    "limit": 100
}]
```

### Relay Response

```pseudo
// Events returned in RELEVANCE order (not created_at order)
["EVENT", "search_sub", {event_with_highest_relevance}]
["EVENT", "search_sub", {event_with_second_highest_relevance}]
["EVENT", "search_sub", {event_with_third_highest_relevance}]
// ... more events up to limit
["EOSE", "search_sub"]
```

---

## Search Pipeline

### Complete Processing Flow

```pseudo
function handle_search_request(message, connection):
    // 1. Parse the REQ message
    [_, subscription_id, ...filters] = message

    // 2. Check if relay supports search
    if not config.search_enabled:
        send(connection, ["CLOSED", subscription_id, "error: search not supported"])
        return

    // 3. Process each filter
    all_results = []

    for filter in filters:
        if filter.search is not null:
            // This is a search filter
            results = process_search_filter(filter, connection)
            all_results.extend(results)
        else:
            // Standard filter - process normally
            results = process_standard_filter(filter)
            all_results.extend(results)

    // 4. Deduplicate results (same event may match multiple filters)
    unique_results = deduplicate_by_event_id(all_results)

    // 5. Sort by relevance score (highest first)
    sorted_results = sort_by_relevance_descending(unique_results)

    // 6. Apply global limit if specified
    final_limit = get_global_limit(filters)
    limited_results = sorted_results[:final_limit]

    // 7. Send results
    for result in limited_results:
        send(connection, ["EVENT", subscription_id, result.event])

    // 8. Send EOSE
    send(connection, ["EOSE", subscription_id])

    // 9. Register for live updates (if streaming search supported)
    if config.search_live_updates:
        register_search_subscription(connection, subscription_id, filters)
```

#### Implementation Notes

> **Relevance vs Created_at:** NIP-50 explicitly states results SHOULD be ordered by relevance score,
> not by `created_at`. This is a significant departure from standard filter behavior. Your search
> implementation must track and sort by relevance scores.

> **Multiple Filters:** When a REQ contains multiple search filters, events matching ANY filter should
> be returned (OR logic). Deduplication is essential to avoid sending the same event multiple times.

> **Live Updates:** NIP-50 doesn't specify whether search subscriptions should receive live updates.
> Most implementations only return historical results. If you implement live search, you'll need
> to match incoming events against search queries in real-time.

---

## Query Parsing

### Basic Query Parser

```pseudo
struct ParsedQuery:
    terms: List[String]           // Regular search terms
    phrases: List[String]         // Quoted phrases (exact match)
    excluded_terms: List[String]  // Terms prefixed with -
    extensions: Map[String, String]  // key:value pairs

function parse_search_query(query_string):
    result = ParsedQuery()
    result.terms = []
    result.phrases = []
    result.excluded_terms = []
    result.extensions = {}

    // State machine for parsing
    current_token = ""
    in_quote = false

    for i, char in enumerate(query_string):
        if char == '"':
            if in_quote:
                // End of quoted phrase
                if length(current_token) > 0:
                    result.phrases.append(current_token)
                current_token = ""
            in_quote = not in_quote
            continue

        if in_quote:
            current_token += char
            continue

        if char == ' ':
            if length(current_token) > 0:
                process_token(current_token, result)
                current_token = ""
            continue

        current_token += char

    // Process final token
    if length(current_token) > 0:
        process_token(current_token, result)

    return result

function process_token(token, result):
    // Check for exclusion
    if token.starts_with("-") and length(token) > 1:
        result.excluded_terms.append(token[1:].lower())
        return

    // Check for extension (key:value)
    if ":" in token:
        parts = token.split(":", 2)
        if length(parts) == 2 and length(parts[0]) > 0:
            key = parts[0].lower()
            value = parts[1]
            result.extensions[key] = value
            return

    // Regular term
    result.terms.append(token.lower())
```

### Query Examples

```pseudo
// Input: bitcoin lightning network
// Result:
//   terms: ["bitcoin", "lightning", "network"]
//   phrases: []
//   excluded_terms: []
//   extensions: {}

// Input: "nostr protocol" decentralized -spam
// Result:
//   terms: ["decentralized"]
//   phrases: ["nostr protocol"]
//   excluded_terms: ["spam"]
//   extensions: {}

// Input: bitcoin language:en domain:nostr.com
// Result:
//   terms: ["bitcoin"]
//   phrases: []
//   excluded_terms: []
//   extensions: {"language": "en", "domain": "nostr.com"}
```

#### Implementation Notes

> **Case Sensitivity:** Search terms should be case-insensitive. Normalize to lowercase during parsing
> and during indexing.

> **Minimum Term Length:** Consider requiring minimum term length (e.g., 2-3 characters) to avoid
> matching on common words or single characters.

> **Stop Words:** Consider removing common stop words ("the", "a", "an", "is", etc.) from search terms
> to improve relevance. However, keep them in quoted phrases for exact matching.

> **Unicode Handling:** Ensure proper Unicode normalization (NFC or NFKC) for consistent matching
> across different character representations.

---

## Search Backends

### Option 1: Database LIKE Search (Simple)

Best for: Small relays, simple deployments, low query volume.

```pseudo
function database_like_search(parsed_query, filter):
    // Build WHERE conditions
    conditions = []
    params = []

    // Add standard filter conditions first
    if filter.kinds is not null and length(filter.kinds) > 0:
        placeholders = join([? for _ in filter.kinds], ", ")
        conditions.append("kind IN (" + placeholders + ")")
        params.extend(filter.kinds)

    if filter.authors is not null and length(filter.authors) > 0:
        placeholders = join([? for _ in filter.authors], ", ")
        conditions.append("pubkey IN (" + placeholders + ")")
        params.extend(filter.authors)

    if filter.since is not null:
        conditions.append("created_at >= ?")
        params.append(filter.since)

    if filter.until is not null:
        conditions.append("created_at <= ?")
        params.append(filter.until)

    // Add search term conditions (AND - all terms must match)
    for term in parsed_query.terms:
        conditions.append("LOWER(content) LIKE ?")
        params.append("%" + term + "%")

    // Add phrase conditions (exact match)
    for phrase in parsed_query.phrases:
        conditions.append("LOWER(content) LIKE ?")
        params.append("%" + phrase.lower() + "%")

    // Add exclusion conditions
    for excluded in parsed_query.excluded_terms:
        conditions.append("LOWER(content) NOT LIKE ?")
        params.append("%" + excluded + "%")

    // Build query
    where_clause = join(conditions, " AND ")
    limit = filter.limit or 100

    query = """
        SELECT *,
               (LENGTH(content) - LENGTH(REPLACE(LOWER(content), ?, ''))) / LENGTH(?) as match_count
        FROM events
        WHERE {where_clause}
        ORDER BY match_count DESC, created_at DESC
        LIMIT ?
    """

    // For simple relevance, count occurrences of first search term
    first_term = parsed_query.terms[0] if length(parsed_query.terms) > 0 else ""
    params.insert(0, first_term)
    params.insert(1, first_term)
    params.append(limit)

    return database.query(query, params)
```

#### Limitations

> **Performance:** LIKE queries with leading wildcards (`%term%`) cannot use indexes and require
> full table scans. This is O(n) where n is the number of events. Acceptable for <100K events,
> problematic for larger datasets.

> **Relevance:** Simple occurrence counting provides basic relevance ranking but lacks sophistication
> of proper full-text search (no term frequency, inverse document frequency, etc.).

> **No Stemming:** "running" won't match "run". Users must search for exact word forms.

---

### Option 2: PostgreSQL Full-Text Search

Best for: Medium to large relays using PostgreSQL, need for advanced search features.

#### Schema Setup

```sql
-- Add full-text search column
ALTER TABLE events ADD COLUMN search_vector tsvector;

-- Create GIN index for fast full-text search
CREATE INDEX idx_events_search ON events USING GIN(search_vector);

-- Create function to update search vector
CREATE OR REPLACE FUNCTION events_search_update() RETURNS trigger AS $$
BEGIN
    NEW.search_vector :=
        setweight(to_tsvector('english', COALESCE(NEW.content, '')), 'A');
    RETURN NEW;
END
$$ LANGUAGE plpgsql;

-- Create trigger for automatic updates
CREATE TRIGGER events_search_trigger
    BEFORE INSERT OR UPDATE ON events
    FOR EACH ROW EXECUTE FUNCTION events_search_update();

-- Backfill existing events
UPDATE events SET search_vector =
    setweight(to_tsvector('english', COALESCE(content, '')), 'A')
WHERE search_vector IS NULL;
```

#### Search Implementation

```pseudo
function postgres_fulltext_search(parsed_query, filter):
    // Build tsquery from parsed query
    tsquery_parts = []

    // Add regular terms (AND logic)
    for term in parsed_query.terms:
        // Use :* for prefix matching
        tsquery_parts.append(term + ":*")

    // Add phrases (proximity search)
    for phrase in parsed_query.phrases:
        words = phrase.split()
        // <-> means words must be adjacent
        phrase_query = join(words, " <-> ")
        tsquery_parts.append("(" + phrase_query + ")")

    // Combine with AND
    tsquery_string = join(tsquery_parts, " & ")

    // Add exclusions
    for excluded in parsed_query.excluded_terms:
        tsquery_string += " & !" + excluded + ":*"

    // Build conditions
    conditions = ["search_vector @@ to_tsquery('english', ?)"]
    params = [tsquery_string]

    // Add standard filter conditions
    if filter.kinds is not null and length(filter.kinds) > 0:
        placeholders = join(["$" + str(i) for i in range(len(params)+1, len(params)+1+len(filter.kinds))], ", ")
        conditions.append("kind IN (" + placeholders + ")")
        params.extend(filter.kinds)

    if filter.authors is not null:
        // Similar pattern for authors
        pass

    if filter.since is not null:
        conditions.append("created_at >= $" + str(len(params)+1))
        params.append(filter.since)

    if filter.until is not null:
        conditions.append("created_at <= $" + str(len(params)+1))
        params.append(filter.until)

    // Build final query with relevance ranking
    where_clause = join(conditions, " AND ")
    limit = filter.limit or 100

    query = """
        SELECT *,
               ts_rank_cd(search_vector, to_tsquery('english', $1)) as relevance
        FROM events
        WHERE {where_clause}
        ORDER BY relevance DESC
        LIMIT ${}
    """.format(len(params)+1)

    params.append(limit)

    results = database.query(query, params)

    // Attach relevance scores to results
    return [(row, row.relevance) for row in results]
```

#### Implementation Notes

> **Text Search Configuration:** The 'english' configuration provides stemming (run/running/runs),
> stop word removal, and normalization. Use 'simple' for exact matching without stemming.
> Consider supporting multiple languages with language detection.

> **Ranking Functions:**
> - `ts_rank()`: Standard ranking based on term frequency
> - `ts_rank_cd()`: Cover density ranking - considers proximity of matching terms
> - `ts_rank_cd()` is generally better for content search as it rewards terms appearing close together

> **Prefix Matching:** The `:*` suffix enables prefix matching (e.g., "bitco:*" matches "bitcoin").
> This improves user experience for partial queries.

> **Index Size:** GIN indexes can be 2-3x the size of the indexed text. Plan storage accordingly.
> For a relay with 1GB of content, expect 2-3GB additional storage for search indexes.

---

### Option 3: SQLite FTS5

Best for: Relays using SQLite, embedded deployments, simpler infrastructure.

#### Schema Setup

```sql
-- Create FTS5 virtual table
CREATE VIRTUAL TABLE events_fts USING fts5(
    event_id,
    content,
    content='events',
    content_rowid='id',
    tokenize='porter unicode61'  -- Porter stemming with Unicode support
);

-- Create triggers to keep FTS in sync
CREATE TRIGGER events_ai AFTER INSERT ON events BEGIN
    INSERT INTO events_fts(rowid, event_id, content)
    VALUES (NEW.id, NEW.event_hash, NEW.content);
END;

CREATE TRIGGER events_ad AFTER DELETE ON events BEGIN
    INSERT INTO events_fts(events_fts, rowid, event_id, content)
    VALUES('delete', OLD.id, OLD.event_hash, OLD.content);
END;

CREATE TRIGGER events_au AFTER UPDATE ON events BEGIN
    INSERT INTO events_fts(events_fts, rowid, event_id, content)
    VALUES('delete', OLD.id, OLD.event_hash, OLD.content);
    INSERT INTO events_fts(rowid, event_id, content)
    VALUES (NEW.id, NEW.event_hash, NEW.content);
END;

-- Populate FTS table from existing data
INSERT INTO events_fts(rowid, event_id, content)
SELECT id, event_hash, content FROM events;
```

#### Search Implementation

```pseudo
function sqlite_fts5_search(parsed_query, filter):
    // Build FTS5 query
    fts_parts = []

    // Add regular terms
    for term in parsed_query.terms:
        // FTS5 supports prefix matching with *
        fts_parts.append(term + "*")

    // Add phrases (quoted for exact sequence)
    for phrase in parsed_query.phrases:
        fts_parts.append('"' + phrase + '"')

    // FTS5 uses implicit AND between terms
    fts_query = join(fts_parts, " ")

    // Add NOT for exclusions
    for excluded in parsed_query.excluded_terms:
        fts_query += " NOT " + excluded + "*"

    // Build conditions for standard filters
    conditions = []
    params = [fts_query]

    if filter.kinds is not null and length(filter.kinds) > 0:
        placeholders = join(["?" for _ in filter.kinds], ", ")
        conditions.append("e.kind IN (" + placeholders + ")")
        params.extend(filter.kinds)

    if filter.authors is not null:
        // Similar pattern
        pass

    if filter.since is not null:
        conditions.append("e.created_at >= ?")
        params.append(filter.since)

    if filter.until is not null:
        conditions.append("e.created_at <= ?")
        params.append(filter.until)

    // Build WHERE clause
    where_clause = ""
    if length(conditions) > 0:
        where_clause = "AND " + join(conditions, " AND ")

    limit = filter.limit or 100
    params.append(limit)

    // Query with BM25 ranking (FTS5's default relevance algorithm)
    query = """
        SELECT e.*, bm25(events_fts) as relevance
        FROM events e
        JOIN events_fts fts ON e.id = fts.rowid
        WHERE events_fts MATCH ?
        {where_clause}
        ORDER BY relevance
        LIMIT ?
    """

    return database.query(query, params)
```

#### Implementation Notes

> **BM25 Ranking:** FTS5 uses BM25 (Best Matching 25) algorithm by default, which is a sophisticated
> relevance ranking that considers term frequency, document length, and corpus statistics.
> Lower BM25 scores indicate better matches (it's a distance metric).

> **Tokenizers:**
> - `unicode61`: Basic Unicode tokenization, no stemming
> - `porter unicode61`: Porter stemming algorithm (English), with Unicode support
> - `trigram`: Character trigram tokenization for fuzzy matching

> **Content Sync:** The `content=` option creates a "contentless" FTS table that references the
> original table. This saves storage but requires careful trigger management.

> **Rebuild:** If FTS gets out of sync, rebuild with:
> `INSERT INTO events_fts(events_fts) VALUES('rebuild');`

---

### Option 4: External Search Service

Best for: Large-scale relays, advanced search requirements, existing search infrastructure.

#### Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         NOSTR Relay                             │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────────┐  │
│  │  WebSocket   │───▶│   Search     │───▶│  Event Storage   │  │
│  │   Handler    │    │   Handler    │    │    (SQLite/      │  │
│  └──────────────┘    └──────────────┘    │    PostgreSQL)   │  │
│                             │            └──────────────────┘  │
│                             │                     │            │
│                             ▼                     │            │
│                      ┌──────────────┐             │            │
│                      │   Search     │             │            │
│                      │   Client     │             │            │
│                      └──────────────┘             │            │
└─────────────────────────────┼─────────────────────┼────────────┘
                              │                     │
                              ▼                     ▼
                    ┌──────────────────┐   ┌──────────────────┐
                    │  Elasticsearch   │◀──│  Event Indexer   │
                    │   / Meilisearch  │   │  (Background)    │
                    │   / Typesense    │   └──────────────────┘
                    └──────────────────┘
```

#### Elasticsearch Implementation

```pseudo
// Configuration
struct SearchConfig:
    elasticsearch_url: String = "http://localhost:9200"
    index_name: String = "nostr_events"
    batch_size: int = 100
    refresh_interval: String = "1s"

// Index mapping
ELASTICSEARCH_MAPPING = {
    "mappings": {
        "properties": {
            "event_id": {"type": "keyword"},
            "pubkey": {"type": "keyword"},
            "kind": {"type": "integer"},
            "created_at": {"type": "date", "format": "epoch_second"},
            "content": {
                "type": "text",
                "analyzer": "standard",
                "fields": {
                    "exact": {"type": "keyword"}
                }
            },
            "tags": {
                "type": "nested",
                "properties": {
                    "name": {"type": "keyword"},
                    "values": {"type": "keyword"}
                }
            }
        }
    },
    "settings": {
        "number_of_shards": 1,
        "number_of_replicas": 0,
        "refresh_interval": "1s"
    }
}

// Indexing function (called when events are stored)
function index_event_for_search(event):
    doc = {
        "event_id": event.id,
        "pubkey": event.pubkey,
        "kind": event.kind,
        "created_at": event.created_at,
        "content": event.content,
        "tags": [{"name": t[0], "values": t[1:]} for t in event.tags]
    }

    elasticsearch.index(
        index=config.index_name,
        id=event.id,
        body=doc
    )

// Search function
function elasticsearch_search(parsed_query, filter):
    // Build Elasticsearch query
    must_clauses = []
    must_not_clauses = []
    filter_clauses = []

    // Full-text search on content
    if length(parsed_query.terms) > 0:
        must_clauses.append({
            "match": {
                "content": {
                    "query": join(parsed_query.terms, " "),
                    "operator": "and"
                }
            }
        })

    // Phrase matching
    for phrase in parsed_query.phrases:
        must_clauses.append({
            "match_phrase": {
                "content": phrase
            }
        })

    // Exclusions
    for excluded in parsed_query.excluded_terms:
        must_not_clauses.append({
            "match": {
                "content": excluded
            }
        })

    // Standard filter conditions
    if filter.kinds is not null and length(filter.kinds) > 0:
        filter_clauses.append({
            "terms": {"kind": filter.kinds}
        })

    if filter.authors is not null and length(filter.authors) > 0:
        filter_clauses.append({
            "terms": {"pubkey": filter.authors}
        })

    if filter.since is not null:
        filter_clauses.append({
            "range": {"created_at": {"gte": filter.since}}
        })

    if filter.until is not null:
        filter_clauses.append({
            "range": {"created_at": {"lte": filter.until}}
        })

    // Build final query
    es_query = {
        "query": {
            "bool": {
                "must": must_clauses,
                "must_not": must_not_clauses,
                "filter": filter_clauses
            }
        },
        "size": filter.limit or 100,
        "sort": [
            {"_score": "desc"}  // Sort by relevance
        ]
    }

    // Execute search
    response = elasticsearch.search(
        index=config.index_name,
        body=es_query
    )

    // Extract event IDs and scores
    results = []
    for hit in response["hits"]["hits"]:
        results.append({
            "event_id": hit["_source"]["event_id"],
            "relevance": hit["_score"]
        })

    // Fetch full events from primary database
    event_ids = [r["event_id"] for r in results]
    events = database.query(
        "SELECT * FROM events WHERE event_hash IN (?)",
        [event_ids]
    )

    // Maintain relevance order
    event_map = {e.id: e for e in events}
    ordered_events = []
    for result in results:
        if result["event_id"] in event_map:
            ordered_events.append((event_map[result["event_id"]], result["relevance"]))

    return ordered_events
```

#### Implementation Notes

> **Index Consistency:** Keep Elasticsearch in sync with your primary database. Options:
> - Synchronous indexing (index on every write - adds latency)
> - Asynchronous indexing (background job - eventual consistency)
> - Change Data Capture (CDC) for production systems

> **Failure Handling:** If Elasticsearch is unavailable:
> - Return error: `["CLOSED", sub_id, "error: search temporarily unavailable"]`
> - Fall back to database search (degraded performance)
> - Queue search requests for retry

> **Alternatives to Elasticsearch:**
> - **Meilisearch**: Simpler setup, excellent relevance out-of-box, Rust-based
> - **Typesense**: Fast, typo-tolerant, easy to operate
> - **Sonic**: Lightweight, minimal resources, good for small deployments

---

## Extensions Support

### Standard Extensions (per NIP-50)

```pseudo
function apply_extensions(parsed_query, base_results):
    results = base_results

    // include:spam - disable spam filtering
    if "include" in parsed_query.extensions:
        if parsed_query.extensions["include"] == "spam":
            // Skip spam filtering
            pass
    else:
        // Default: filter spam
        results = filter_spam(results)

    // domain:<domain> - filter by NIP-05 domain
    if "domain" in parsed_query.extensions:
        target_domain = parsed_query.extensions["domain"]
        results = filter_by_nip05_domain(results, target_domain)

    // language:<code> - filter by language
    if "language" in parsed_query.extensions:
        lang_code = parsed_query.extensions["language"]
        results = filter_by_language(results, lang_code)

    // sentiment:<value> - filter by sentiment
    if "sentiment" in parsed_query.extensions:
        sentiment = parsed_query.extensions["sentiment"]
        if sentiment in ["negative", "neutral", "positive"]:
            results = filter_by_sentiment(results, sentiment)

    // nsfw:<bool> - filter NSFW content
    if "nsfw" in parsed_query.extensions:
        include_nsfw = parsed_query.extensions["nsfw"].lower() == "true"
        if not include_nsfw:
            results = filter_nsfw(results)

    return results

function filter_by_nip05_domain(events, domain):
    // Requires NIP-05 verification data
    // Filter events where author's verified NIP-05 domain matches
    filtered = []
    for event in events:
        author_nip05 = get_verified_nip05(event.pubkey)
        if author_nip05 is not null:
            _, author_domain = author_nip05.split("@")
            if author_domain == domain or author_domain.ends_with("." + domain):
                filtered.append(event)
    return filtered

function filter_by_language(events, lang_code):
    // Requires language detection
    // Options: fasttext, langdetect, or store language in event metadata
    filtered = []
    for event in events:
        detected_lang = detect_language(event.content)
        if detected_lang == lang_code:
            filtered.append(event)
    return filtered
```

#### Implementation Notes

> **Extension Discovery:** Advertise supported extensions in NIP-11 relay information document:
> ```json
> {
>   "supported_nips": [50],
>   "search_extensions": ["domain", "language", "nsfw"]
> }
> ```

> **Language Detection:** Consider using:
> - fasttext (Facebook's language detection, very accurate)
> - langdetect (Python library, good for most use cases)
> - Compact Language Detector (CLD3, used by Chrome)
> Pre-compute and store language during event ingestion for better query performance.

> **Sentiment Analysis:** Requires ML model. Options:
> - VADER (rule-based, fast, good for social media)
> - TextBlob (simple, Python-based)
> - Transformers (accurate but resource-intensive)
> Consider if this feature is worth the complexity.

---

## Spam Filtering

### Basic Spam Detection

```pseudo
struct SpamConfig:
    min_content_length: int = 10
    max_repeated_chars: int = 5
    blocked_patterns: List[Regex]
    trusted_pubkeys: Set[String]
    spam_score_threshold: float = 0.7

function calculate_spam_score(event):
    score = 0.0

    // Check content length
    if length(event.content) < config.min_content_length:
        score += 0.3

    // Check for repeated characters (e.g., "aaaaaa")
    if has_repeated_chars(event.content, config.max_repeated_chars):
        score += 0.2

    // Check for blocked patterns (URLs, phone numbers, etc.)
    for pattern in config.blocked_patterns:
        if pattern.matches(event.content):
            score += 0.3
            break

    // Check author reputation
    if event.pubkey not in config.trusted_pubkeys:
        author_event_count = get_author_event_count(event.pubkey)
        if author_event_count < 5:
            score += 0.1  // New authors slightly penalized

    // Check for excessive hashtags
    hashtag_count = count_hashtags(event.content)
    if hashtag_count > 10:
        score += 0.2

    // Check for excessive mentions
    mention_count = count_mentions(event.content)
    if mention_count > 20:
        score += 0.2

    return min(score, 1.0)

function filter_spam(events):
    return [e for e in events if calculate_spam_score(e) < config.spam_score_threshold]
```

#### Implementation Notes

> **Default Spam Filtering:** NIP-50 states relays SHOULD exclude spam by default. The `include:spam`
> extension allows clients to override this.

> **Performance:** Calculate spam scores during event ingestion and store them. Don't compute
> on every search query.

> **Web of Trust:** Consider integrating with relay's trust system (if any) to reduce spam
> from untrusted authors.

---

## Performance Considerations

### Indexing Strategy

```pseudo
// Index structure for search optimization
struct SearchIndex:
    // Inverted index: term -> list of (event_id, position, field)
    term_index: Map[String, List[TermOccurrence]]

    // Document statistics for TF-IDF
    doc_count: int
    term_doc_freq: Map[String, int]  // How many docs contain each term

    // Precomputed values
    avg_doc_length: float

struct TermOccurrence:
    event_id: String
    position: int      // Word position in content
    field: String      // "content", "tags", etc.
    term_freq: int     // How many times term appears in this doc

function build_inverted_index(event):
    terms = tokenize_and_normalize(event.content)
    term_freq = count_frequencies(terms)

    for i, term in enumerate(terms):
        occurrence = TermOccurrence(
            event_id=event.id,
            position=i,
            field="content",
            term_freq=term_freq[term]
        )

        if term not in index.term_index:
            index.term_index[term] = []
        index.term_index[term].append(occurrence)

    // Update document frequency
    unique_terms = set(terms)
    for term in unique_terms:
        index.term_doc_freq[term] = index.term_doc_freq.get(term, 0) + 1

    index.doc_count += 1
    // Update average document length
```

### Query Performance Tips

| Optimization | Impact | Implementation |
|--------------|--------|----------------|
| **Limit early** | High | Apply `limit` in database query, not after fetching all results |
| **Index usage** | High | Ensure search queries use appropriate indexes |
| **Caching** | Medium | Cache frequent search results with short TTL (1-5 minutes) |
| **Query timeout** | Medium | Set maximum query execution time to prevent slow queries |
| **Batch indexing** | Medium | Index events in batches rather than one at a time |
| **Async indexing** | Low | Index in background to not block event storage |

### Benchmarks to Track

```pseudo
// Key metrics to monitor
struct SearchMetrics:
    query_latency_p50: Duration
    query_latency_p99: Duration
    queries_per_second: float
    index_size_bytes: int
    indexing_latency: Duration
    cache_hit_rate: float

function log_search_metrics(query, results, duration):
    metrics.record_latency(duration)
    metrics.record_result_count(length(results))

    if duration > threshold_slow_query:
        log.warn("Slow search query", {
            "query": query,
            "duration_ms": duration.milliseconds(),
            "result_count": length(results)
        })
```

---

## NIP-11 Advertising

### Relay Information Document

```json
{
  "name": "My Relay",
  "description": "A relay with search support",
  "supported_nips": [1, 2, 9, 11, 50],
  "software": "https://github.com/example/relay",
  "version": "1.0.0",
  "limitation": {
    "max_message_length": 131072,
    "max_subscriptions": 20,
    "max_filters": 10,
    "max_limit": 500,
    "max_subid_length": 64,
    "search_max_results": 100,
    "search_min_query_length": 2
  },
  "search": {
    "supported_extensions": ["domain", "language", "nsfw"],
    "default_limit": 50,
    "max_limit": 100
  }
}
```

---

## Error Handling

### Search-Specific Errors

```pseudo
function handle_search_error(error, subscription_id, connection):
    if error.type == "SEARCH_NOT_SUPPORTED":
        send(connection, ["CLOSED", subscription_id, "error: search not supported"])

    else if error.type == "QUERY_TOO_SHORT":
        send(connection, ["CLOSED", subscription_id, "error: search query too short"])

    else if error.type == "QUERY_TOO_COMPLEX":
        send(connection, ["CLOSED", subscription_id, "error: search query too complex"])

    else if error.type == "SEARCH_TIMEOUT":
        send(connection, ["CLOSED", subscription_id, "error: search timeout"])

    else if error.type == "SEARCH_SERVICE_UNAVAILABLE":
        send(connection, ["CLOSED", subscription_id, "error: search temporarily unavailable"])

    else:
        send(connection, ["CLOSED", subscription_id, "error: internal search error"])
```

---

## Testing Checklist

### Functional Tests

- [ ] Basic single-term search returns relevant results
- [ ] Multi-term search (AND logic) works correctly
- [ ] Quoted phrase search matches exact sequences
- [ ] Exclusion terms (-term) filter results properly
- [ ] Extensions are parsed and applied correctly
- [ ] Unknown extensions are ignored (not errors)
- [ ] Results are ordered by relevance, not created_at
- [ ] Limit is applied after relevance sorting
- [ ] Standard filter conditions (kinds, authors, since, until) work with search
- [ ] Multiple search filters in one REQ work correctly
- [ ] EOSE is sent after all results
- [ ] Empty results return EOSE (not error)

### Performance Tests

- [ ] Search queries complete within acceptable time (<500ms for p95)
- [ ] Concurrent search queries don't degrade performance
- [ ] Large result sets are handled efficiently
- [ ] Index size grows predictably with event count
- [ ] Memory usage during search is bounded

### Edge Cases

- [ ] Empty search query handled gracefully
- [ ] Very long search query handled (truncate or error)
- [ ] Special characters in search query don't break parsing
- [ ] Unicode search terms work correctly
- [ ] Search with no matching results returns empty + EOSE

---

## References

- **NIP-50 Specification**: https://github.com/nostr-protocol/nips/blob/master/50.md
- **PostgreSQL Full-Text Search**: https://www.postgresql.org/docs/current/textsearch.html
- **SQLite FTS5**: https://www.sqlite.org/fts5.html
- **Elasticsearch**: https://www.elastic.co/guide/en/elasticsearch/reference/current/full-text-queries.html
- **Meilisearch**: https://www.meilisearch.com/docs
- **BM25 Algorithm**: https://en.wikipedia.org/wiki/Okapi_BM25

---

**Next:** [10-ADVANCED-FEATURES.md](./10-ADVANCED-FEATURES.md) - Deletion, expiration, proof of work, and more
