# 03 - Filter Implementation

This document covers filter structure, matching logic, tag indexing, and efficient subscription matching.

---

## Table of Contents

1. [Filter Structure](#1-filter-structure)
2. [Filter Matching Logic](#2-filter-matching-logic)
3. [Tag Filtering](#3-tag-filtering)
4. [Prefix Matching](#4-prefix-matching)
5. [Efficient Matching](#5-efficient-matching)
6. [Filter Validation](#6-filter-validation)

---

## 1. Filter Structure

### 1.1 Filter Fields

```pseudo
Filter {
    ids:      Array[String]?     // Event IDs to match
    authors:  Array[String]?     // Author pubkeys to match
    kinds:    Array[Integer]?    // Event kinds to match
    since:    Integer?           // created_at >= since
    until:    Integer?           // created_at <= until
    limit:    Integer?           // Maximum events to return
    #<tag>:   Array[String]?     // Tag filters (e.g., #e, #p, #t)
}
```

#### Implementation Notes

> **All fields optional:** A filter can have any combination of fields. An empty filter `{}` technically matches everything (but most relays reject it).

> **Tag filters:** Fields starting with `#` are tag filters. `#e` filters by e-tags, `#p` by p-tags, etc.

> **Source reference:** `nips:01.md` - Filter structure definition

### 1.2 Filter Examples

```pseudo
// Filter by author and kind
{
    "authors": ["abc123..."],
    "kinds": [1]
}

// Filter by event reference (replies to specific event)
{
    "#e": ["def456..."],
    "kinds": [1]
}

// Filter by time range
{
    "since": 1704067200,
    "until": 1704153600,
    "limit": 100
}

// Filter by multiple conditions
{
    "authors": ["abc123...", "def456..."],
    "kinds": [1, 6, 7],
    "#p": ["ghi789..."],
    "since": 1704067200,
    "limit": 50
}
```

---

## 2. Filter Matching Logic

### 2.1 Core Matching Rules

**Within a single filter: AND logic**
- ALL specified conditions must match
- Unspecified conditions are ignored (match everything)

**Within array conditions: OR logic**
- At least ONE value must match
- Empty arrays match NOTHING

**Multiple filters in REQ: OR logic**
- Event matches if ANY filter matches

```pseudo
function filter_matches_event(filter, event):
    // Rule: ALL conditions must be true (AND)

    // IDs condition (if specified)
    if filter.ids is not null:
        if not any_prefix_matches(event.id, filter.ids):
            return false

    // Authors condition (if specified)
    if filter.authors is not null:
        if not any_prefix_matches(event.pubkey, filter.authors):
            return false

    // Kinds condition (if specified)
    if filter.kinds is not null:
        if event.kind not in filter.kinds:
            return false

    // Time range conditions
    if filter.since is not null:
        if event.created_at < filter.since:
            return false

    if filter.until is not null:
        if event.created_at > filter.until:
            return false

    // Tag conditions (for each #tag filter)
    for tag_name, values in filter.tag_filters:
        if not event_has_matching_tag(event, tag_name, values):
            return false

    // All conditions passed
    return true
```

#### Implementation Notes

> **Unspecified = match all:** If `kinds` is not specified, any kind matches. If `authors` is not specified, any author matches. Only specified fields constrain results.

> **Empty array = match none:** `{"kinds": []}` matches NO events because there's no kind in the empty list that could match.

> **Source reference:** `nips:01.md` - "a filter matches if all the specified conditions are met"

> **Source reference:** `strfry:src/filters.h:NostrFilter::doesMatch()` - C++ implementation

### 2.2 Multiple Filters (OR Logic)

```pseudo
function subscription_matches_event(subscription, event):
    // Rule: ANY filter can match (OR)
    for filter in subscription.filters:
        if filter_matches_event(filter, event):
            return true
    return false

// Example: Two filters (OR)
// Filter 1: Posts by Alice
// Filter 2: Reactions to Alice's posts
[
    {"authors": ["alice_pk"], "kinds": [1]},
    {"#p": ["alice_pk"], "kinds": [7]}
]
// Matches: Alice's posts OR reactions mentioning Alice
```

#### Implementation Notes

> **Filter order doesn't matter:** Since it's OR logic, the order of filters doesn't affect which events match, only potentially performance.

> **Source reference:** `nostr-rs-relay:src/subscription.rs:Subscription::interested_in_event()`

### 2.3 Empty Arrays and Null

> **⚠️ CRITICAL: Empty Array vs Null Behavior**
>
> This is one of the most common implementation mistakes:
> - `"kinds": null` (or omitted) → **Matches ANY kind** (no constraint)
> - `"kinds": []` (empty array) → **Matches NOTHING** (impossible condition)
>
> An empty array `[]` creates an impossible filter that will never match any event.
> This is NOT the same as omitting the field entirely!

```pseudo
EmptyVsNull = {
    // null/undefined: Match everything
    "kinds": null      => matches any kind
    "authors": null    => matches any author

    // Empty array: Match nothing (COMMON GOTCHA!)
    "kinds": []        => matches NO kinds (filter always fails)
    "authors": []      => matches NO authors (filter always fails)
}

function validate_array_condition(field_name, values):
    if values is null:
        return {match_all: true}

    if len(values) == 0:
        // Empty array - this filter will never match
        return {match_none: true, warning: "empty " + field_name + " array"}

    return {values: values}
```

#### Implementation Notes

> **Force no match:** Some implementations set a `force_no_match` flag when they detect an empty array, short-circuiting all further matching.

> **Source reference:** `strfry:src/filters.h:NostrFilter::neverMatch` - Force no match flag

#### Edge Cases

| Condition | Behavior | Note |
|-----------|----------|------|
| `"kinds": null` | Match any kind | Field not specified |
| `"kinds": []` | Match nothing | Empty array |
| `"kinds": [1]` | Match kind 1 only | Normal filter |
| `"authors": [""]` | Match empty pubkey | Probably invalid, reject |

---

## 3. Tag Filtering

### 3.1 Tag Filter Structure

```pseudo
// Tag filters use # prefix
{
    "#e": ["event_id_1", "event_id_2"],  // e-tag filter
    "#p": ["pubkey_1"],                   // p-tag filter
    "#t": ["bitcoin", "nostr"],           // t-tag (hashtag) filter
    "#d": ["article-slug"],               // d-tag filter
    "#a": ["30023:pk:slug"]              // a-tag filter
}

// Matches events that have ANY of the specified values
// in the corresponding tag type
```

### 3.2 Tag Matching Logic

```pseudo
function event_has_matching_tag(event, tag_name, required_values):
    // Find all tags with the given name in the event
    event_tag_values = []
    for tag in event.tags:
        if len(tag) >= 2 AND tag[0] == tag_name:
            event_tag_values.append(tag[1])  // Only first value is indexed

    // Check if ANY event tag value matches ANY required value (intersection)
    for event_value in event_tag_values:
        for required_value in required_values:
            if event_value == required_value:
                return true

    return false
```

#### Implementation Notes

> **First value only:** Only `tag[1]` (the first value after the tag name) is matched. Additional values like relay URLs are NOT indexed or filtered.

> **Case sensitive:** Tag values are matched exactly, case-sensitively. "Bitcoin" != "bitcoin".

> **Source reference:** `nips:01.md` - "the first value of a tag is indexed"

> **Source reference:** `nostr-rs-relay:src/event.rs:generic_tag_val_intersect()`

### 3.3 Indexable Tag Names

```pseudo
// Only single-letter tags are indexed (a-zA-Z)
function is_indexable_tag_name(name):
    if len(name) != 1:
        return false
    char = name[0]
    return (char >= 'a' AND char <= 'z') OR
           (char >= 'A' AND char <= 'Z')

// Valid tag filter names:
#a, #b, #c, ..., #z
#A, #B, #C, ..., #Z
#e, #p, #t, #d, #r, #g  // Common ones

// Invalid (multi-character):
#client, #subject, #expiration
```

#### Implementation Notes

> **Reject multi-char tag filters:** Some implementations reject filters with multi-character tag names since they can't be efficiently queried.

> **strfry behavior:** strfry sets `force_no_match = true` for multi-character tag filters, making the filter always fail.

> **strfry tag filter limit:** strfry limits filters to a maximum of **3 tag filters** per filter object due to O(N^2) matching concerns. Filters with more than 3 tag filters may be rejected or perform poorly. This is a reasonable limit to recommend.

> **Source reference:** `strfry:src/filters.h:45-52` - Tag filter limit and validation

#### Edge Cases

| Tag Filter | Behavior | Note |
|------------|----------|------|
| `#e` | Valid | Single letter |
| `#p` | Valid | Single letter |
| `#client` | Invalid | Multi-character |
| `#1` | Invalid | Not a letter |
| `#E` | Valid | Uppercase letter |

---

## 4. Prefix Matching

> **⚠️ NIP-01 COMPLIANCE WARNING**
>
> NIP-01 explicitly states (line 139):
> > "The `ids`, `authors`, `#e` and `#p` filter lists **MUST** contain exact 64-character lowercase hex values."
>
> This means prefix matching is technically **non-compliant** with strict NIP-01. However, it is widely
> implemented as a practical extension by major relays (nostr-rs-relay, strfry). If you implement prefix
> matching, be aware that:
> 1. Strictly compliant clients should only send 64-character values
> 2. Your relay is extending beyond the NIP-01 specification
> 3. Some relays may reject non-64-character filter values

### 4.1 ID and Author Prefix Matching

```pseudo
// IDs and authors support prefix matching (IMPLEMENTATION EXTENSION)
// This allows efficient lookups without knowing full ID
// NOTE: This is NOT part of NIP-01 spec, but widely implemented

function any_prefix_matches(full_value, prefixes):
    for prefix in prefixes:
        if full_value.starts_with(prefix):
            return true
    return false

// Examples:
// Event ID: "abc123def456..."
// Filter: {"ids": ["abc1"]}  => MATCHES (prefix) [extension]
// Filter: {"ids": ["xyz"]}   => NO MATCH
// Filter: {"ids": ["abc123def456..."]}  => MATCHES (full) [NIP-01 compliant]
```

#### Implementation Notes

> **Implementation Extension:** Prefix matching is NOT part of NIP-01. The spec requires exact 64-character hex values. However, prefix matching is so widely implemented (nostr-rs-relay, strfry, khatru) that it's considered de facto standard practice. Implementers should support it for compatibility.

> **Minimum prefix length:** Most implementations require a minimum prefix length (e.g., 4 characters) to prevent overly broad queries that could be used for scraping or DoS.

> **Source reference:** `nostr-rs-relay:src/subscription.rs:286-294` - Prefix matching (checks if `len(id) == 64` for exact vs prefix match)

> **Source reference:** `strfry:src/filters.h:FilterSetBytes::doesMatch()` - Binary search prefix matching

### 4.2 Prefix Matching Implementation

```pseudo
function prefix_matches(full_value, prefix):
    if len(prefix) == 0:
        return false  // Empty prefix matches nothing (or everything - policy decision)

    if len(prefix) > len(full_value):
        return false  // Prefix longer than value

    // Compare character by character
    for i in range(len(prefix)):
        if full_value[i] != prefix[i]:
            return false

    return true

// Optimized for sorted prefixes (strfry approach)
function binary_search_prefix_match(value, sorted_prefixes):
    // Binary search to find potential match range
    low = 0
    high = len(sorted_prefixes) - 1

    while low <= high:
        mid = (low + high) / 2
        prefix = sorted_prefixes[mid]

        if value.starts_with(prefix):
            return true

        if value < prefix:
            high = mid - 1
        else:
            low = mid + 1

    return false
```

#### Implementation Notes

> **Sort prefixes:** strfry sorts filter prefixes for binary search, enabling O(log n) matching instead of O(n).

> **Source reference:** `strfry:src/filters.h:FilterSetBytes` - Sorted prefix storage

---

## 5. Efficient Matching

### 5.1 Inverted Index for Subscriptions

For high-throughput relays, use inverted indexes to quickly find relevant subscriptions.

```pseudo
class ActiveSubscriptions {
    // Inverted indexes: field value -> set of subscriptions
    by_id:      Map<String, Set<Subscription>>
    by_author:  Map<String, Set<Subscription>>
    by_kind:    Map<Integer, Set<Subscription>>
    by_tag:     Map<String, Map<String, Set<Subscription>>>  // tag_name -> value -> subs
    generic:    Set<Subscription>  // Subscriptions with only time/limit constraints

    function add_subscription(sub):
        for filter in sub.filters:
            if filter.ids:
                for id_prefix in filter.ids:
                    by_id[id_prefix].add(sub)

            if filter.authors:
                for author_prefix in filter.authors:
                    by_author[author_prefix].add(sub)

            if filter.kinds:
                for kind in filter.kinds:
                    by_kind[kind].add(sub)

            for tag_name, values in filter.tag_filters:
                for value in values:
                    by_tag[tag_name][value].add(sub)

            if filter.is_generic():  // Only time constraints
                generic.add(sub)

    function find_candidates(event):
        candidates = Set()

        // Add by ID (including prefixes)
        for prefix_len in range(1, len(event.id) + 1):
            prefix = event.id.substring(0, prefix_len)
            if prefix in by_id:
                candidates.add_all(by_id[prefix])

        // Add by author (including prefixes)
        for prefix_len in range(1, len(event.pubkey) + 1):
            prefix = event.pubkey.substring(0, prefix_len)
            if prefix in by_author:
                candidates.add_all(by_author[prefix])

        // Add by kind
        if event.kind in by_kind:
            candidates.add_all(by_kind[event.kind])

        // Add by tags
        for tag in event.tags:
            if len(tag) >= 2:
                tag_name = tag[0]
                tag_value = tag[1]
                if tag_name in by_tag AND tag_value in by_tag[tag_name]:
                    candidates.add_all(by_tag[tag_name][tag_value])

        // Add generic subscriptions
        candidates.add_all(generic)

        return candidates

    function match_event(event):
        // Get candidate subscriptions using inverted index
        candidates = find_candidates(event)

        // Full filter check on candidates only
        matches = []
        for sub in candidates:
            if subscription_matches_event(sub, event):
                matches.append(sub)

        return matches
}
```

#### Implementation Notes

> **Two-phase matching:** First use inverted index to find candidates (fast), then do full filter match on candidates only (slower but fewer).

> **Prefix index overhead:** Indexing all prefixes has O(n*m) space overhead where n=subscriptions and m=avg prefix length. In practice, only index full values or first few characters.

> **Source reference:** `strfry:src/ActiveMonitors.h` - Complete inverted index implementation

### 5.2 Subscription Candidate Selection

```pseudo
// strfry's ActiveMonitors pattern
function get_matching_subscriptions(event, active_monitors):
    // Start with candidates from inverted indexes
    candidate_subs = Set()

    // Look up by each event attribute
    if event.id in active_monitors.by_id:
        candidate_subs.union(active_monitors.by_id[event.id])

    if event.pubkey in active_monitors.by_author:
        candidate_subs.union(active_monitors.by_author[event.pubkey])

    if event.kind in active_monitors.by_kind:
        candidate_subs.union(active_monitors.by_kind[event.kind])

    // Look up by tags
    for tag in event.tags:
        if len(tag) >= 2 AND is_indexable_tag_name(tag[0]):
            tag_index = active_monitors.by_tag[tag[0]]
            if tag[1] in tag_index:
                candidate_subs.union(tag_index[tag[1]])

    // Add subscriptions with no specific field constraints
    candidate_subs.union(active_monitors.generic)

    // Full verification on candidates
    matches = []
    for sub in candidate_subs:
        if full_filter_match(sub.filters, event):
            matches.append(sub)

    return matches
```

#### Implementation Notes

> **False positives:** The inverted index lookup may return subscriptions that don't actually match (false positives). The full filter check eliminates these.

> **No false negatives:** The inverted index must NOT miss any matching subscription. Every matching subscription must be in at least one of the indexed sets.

### 5.3 Query Index Selection

```pseudo
// For database queries, select the best index based on filter
function select_query_index(filter):
    // Priority order (most selective first)

    // 1. IDs are most selective (usually unique)
    if filter.ids AND len(filter.ids) > 0:
        return {index: "event_id_index", columns: filter.ids}

    // 2. Tag + time is often selective
    if filter.tag_filters AND len(filter.tag_filters) > 0:
        // Choose tag with fewest values
        best_tag = min(filter.tag_filters.items(), key=lambda x: len(x[1]))
        return {index: "tag_index", tag: best_tag[0], values: best_tag[1]}

    // 3. Authors (especially with kind)
    if filter.authors AND len(filter.authors) > 0:
        if filter.kinds AND len(filter.kinds) > 0:
            return {index: "author_kind_index", authors: filter.authors, kinds: filter.kinds}
        return {index: "author_index", authors: filter.authors}

    // 4. Kinds alone
    if filter.kinds AND len(filter.kinds) > 0:
        return {index: "kind_created_index", kinds: filter.kinds}

    // 5. Fall back to time scan
    return {index: "created_at_index"}
```

#### Implementation Notes

> **Index selection heuristics:** The optimal index depends on selectivity. IDs are usually unique (most selective), while kinds might match millions of events (least selective).

> **Source reference:** `strfry:src/DBQuery.h:DBScan` - Adaptive index selection

> **Source reference:** `nostr-rs-relay:src/repo/sqlite.rs` - Explicit `INDEXED BY` hints

---

## 6. Filter Validation

### 6.1 Filter Validation Rules

```pseudo
function validate_filter(filter):
    // Check for empty filter (matches everything - usually reject)
    if is_empty_filter(filter):
        return {valid: false, message: "error: filter too broad"}

    // Check array sizes
    if filter.ids AND len(filter.ids) > MAX_FILTER_VALUES:
        return {valid: false, message: "error: too many ids in filter"}

    if filter.authors AND len(filter.authors) > MAX_FILTER_VALUES:
        return {valid: false, message: "error: too many authors in filter"}

    if filter.kinds AND len(filter.kinds) > MAX_FILTER_VALUES:
        return {valid: false, message: "error: too many kinds in filter"}

    // Validate hex strings in ids and authors
    if filter.ids:
        for id in filter.ids:
            if not is_valid_hex(id) OR len(id) < MIN_PREFIX_LENGTH:
                return {valid: false, message: "error: invalid id format"}

    if filter.authors:
        for author in filter.authors:
            if not is_valid_hex(author) OR len(author) < MIN_PREFIX_LENGTH:
                return {valid: false, message: "error: invalid author format"}

    // Validate kinds are positive integers
    if filter.kinds:
        for kind in filter.kinds:
            if not is_integer(kind) OR kind < 0 OR kind > 65535:
                return {valid: false, message: "error: invalid kind"}

    // Validate time range
    if filter.since AND filter.until:
        if filter.since > filter.until:
            return {valid: false, message: "error: since > until"}

    // Validate limit
    if filter.limit:
        if filter.limit <= 0:
            return {valid: false, message: "error: invalid limit"}
        filter.limit = min(filter.limit, MAX_LIMIT)  // Cap to max

    // Validate tag filters
    for tag_name, values in filter.tag_filters:
        if not is_indexable_tag_name(tag_name):
            return {valid: false, message: "error: invalid tag filter name"}

        if len(values) > MAX_FILTER_VALUES:
            return {valid: false, message: "error: too many values in tag filter"}

    return {valid: true, filter: filter}

function is_empty_filter(filter):
    return filter.ids is null AND
           filter.authors is null AND
           filter.kinds is null AND
           len(filter.tag_filters) == 0 AND
           filter.since is null AND
           filter.until is null
```

#### Implementation Notes

> **Empty filter policy:** Most relays reject empty filters to prevent "return everything" queries. Some allow with strict rate limiting.

> **MAX_FILTER_VALUES:** Common limits are 100-1000 values per array. Higher limits allow more flexibility but increase query cost.

> **MIN_PREFIX_LENGTH:** Common minimum is 4-8 characters for prefixes. Shorter prefixes match too many events.

> **Source reference:** `strfry:strfry.conf` - `maxFilterLimit: 500`

> **Source reference:** `nostr-rs-relay:src/subscription.rs:is_scraper()` - Scraper detection

### 6.2 Scraper Detection

```pseudo
// Detect overly broad "scraper" queries
function is_scraper_query(filter):
    precision = 0

    // IDs are very precise (2 points)
    if filter.ids AND len(filter.ids) > 0:
        precision += 2

    // Authors are somewhat precise (1 point)
    if filter.authors AND len(filter.authors) > 0:
        precision += 1

    // Kinds are somewhat precise (1 point)
    if filter.kinds AND len(filter.kinds) > 0:
        precision += 1

    // Tags are somewhat precise (1 point)
    if len(filter.tag_filters) > 0:
        precision += 1

    // Low precision = scraper
    return precision < 2

// Usage
if is_scraper_query(filter) AND config.limit_scrapers:
    // Either reject or rate limit heavily
    return {valid: false, message: "error: filter too broad"}
```

#### Implementation Notes

> **Precision scoring:** The idea is that "real" queries have specific targets (IDs, authors, tags). Queries with only time constraints are likely scraping.

> **Source reference:** `nostr-rs-relay:src/subscription.rs:is_scraper()` - Precision-based scraper detection

### 6.3 Complexity Limits

```pseudo
ComplexityLimits = {
    max_filters_per_req: 10,
    max_values_per_field: 1000,
    max_subscriptions_per_connection: 20,
    max_limit: 500,
    min_prefix_length: 4,
}

function check_complexity(filters):
    total_values = 0

    for filter in filters:
        if filter.ids:
            total_values += len(filter.ids)
        if filter.authors:
            total_values += len(filter.authors)
        if filter.kinds:
            total_values += len(filter.kinds)
        for _, values in filter.tag_filters:
            total_values += len(values)

    if total_values > MAX_TOTAL_VALUES:
        return {valid: false, message: "error: query too complex"}

    return {valid: true}
```

#### Implementation Notes

> **Cross-product explosion:** A filter with 100 authors and 10 kinds could require checking 1000 combinations. Limit total complexity.

> **Source reference:** `strfry:src/apps/relay/RelayIngester.cpp:125-138` - Size validation

---

## Quick Reference Tables

### Filter Field Summary

| Field | Type | Matching | Notes |
|-------|------|----------|-------|
| `ids` | Array[String] | Prefix OR | Event ID prefixes |
| `authors` | Array[String] | Prefix OR | Author pubkey prefixes |
| `kinds` | Array[Integer] | Exact OR | Event kind numbers |
| `since` | Integer | >= | Unix timestamp |
| `until` | Integer | <= | Unix timestamp |
| `limit` | Integer | - | Max events (initial query only) |
| `#<tag>` | Array[String] | Exact OR | Tag value filter |

### Matching Logic Summary

| Context | Logic | Example |
|---------|-------|---------|
| Within filter fields | AND | kinds AND authors must both match |
| Within array values | OR | kinds [1,2,3] matches if ANY matches |
| Multiple filters | OR | Filter1 OR Filter2 |
| Tag values | Intersection | Event tags ∩ filter values ≠ ∅ |

### Validation Limits

| Parameter | Typical Value | Notes |
|-----------|---------------|-------|
| Max filters per REQ | 10 | Configurable |
| Max values per field | 1000 | ids, authors, etc. |
| Max subscriptions | 20-32 | Per connection |
| Max limit | 500 | Per filter |
| Min prefix length | 4-8 | For ids/authors |

---

## Next Steps

- [04-DATABASE.md](./04-DATABASE.md) - Database queries for filters
- [07-SUBSCRIPTIONS.md](./07-SUBSCRIPTIONS.md) - Subscription lifecycle
- [05-WEBSOCKET.md](./05-WEBSOCKET.md) - Broadcasting to subscribers
