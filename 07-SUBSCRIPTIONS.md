# Subscription Management

This document covers the complete subscription lifecycle: creation, historical event retrieval, live event matching, EOSE signaling, and subscription termination.

**Related Documents:**
- [02-MESSAGES.md](./02-MESSAGES.md) - REQ, CLOSE, EVENT, EOSE message formats
- [03-FILTERS.md](./03-FILTERS.md) - Filter matching logic
- [04-DATABASE.md](./04-DATABASE.md) - Query execution for historical events

---

## Table of Contents

1. [Subscription Lifecycle](#subscription-lifecycle)
2. [Subscription Data Structures](#subscription-data-structures)
3. [Subscription Creation](#subscription-creation)
4. [Historical Event Retrieval](#historical-event-retrieval)
5. [EOSE Signaling](#eose-signaling)
6. [Live Event Matching](#live-event-matching)
7. [Subscription Replacement](#subscription-replacement)
8. [Subscription Cancellation](#subscription-cancellation)
9. [Connection Cleanup](#connection-cleanup)
10. [Performance Optimization](#performance-optimization)

---

## Subscription Lifecycle

### State Machine

```
                 REQ received
                      │
                      ▼
            ┌─────────────────┐
            │    CREATED      │
            │  (parsing REQ)  │
            └────────┬────────┘
                     │
                     ▼
            ┌─────────────────┐
            │   QUERYING      │◄─────────────────┐
            │(historical scan)│                  │
            └────────┬────────┘                  │
                     │                           │
                     ▼                   New REQ with
            ┌─────────────────┐          same sub_id
            │   EOSE_SENT     │                  │
            │                 │──────────────────┘
            └────────┬────────┘
                     │
                     ▼
            ┌─────────────────┐
            │     LIVE        │──── EVENT broadcasts
            │                 │
            └────────┬────────┘
                     │
            CLOSE received or
            connection closed
                     │
                     ▼
            ┌─────────────────┐
            │    CLOSED       │
            │                 │
            └─────────────────┘
```

#### Implementation Notes

> **Why track state:** State tracking prevents issues like sending EOSE twice, continuing queries after CLOSE, or matching events before historical scan completes.

> **Source reference:** strfry tracks subscription state in `ActiveSubscription`. nostr-rs-relay uses subscription structs with lifecycle flags.

---

## Subscription Data Structures

### Core Subscription Structure

```pseudo
class Subscription:
    id: string              // Client-provided subscription ID
    connection_id: string   // Connection this subscription belongs to
    filters: Filter[]       // Array of filters (OR logic between them)
    created_at: timestamp   // When subscription was created
    state: SubscriptionState  // Current lifecycle state

    // Query state (for historical retrieval)
    query_cursor: Cursor    // Position in historical query
    query_complete: boolean // Whether historical scan finished
    events_sent: integer    // Count of historical events sent

    // Configuration (from relay config, per-subscription limits)
    max_events: integer     // Maximum events to return (limit)
    timeout_at: timestamp   // Query timeout timestamp

class Filter:
    ids: string[]           // Event IDs or prefixes
    authors: string[]       // Pubkey hex or prefixes
    kinds: integer[]        // Event kinds
    tags: Map<string, string[]>  // Tag filters (#e, #p, etc.)
    since: integer          // Minimum created_at
    until: integer          // Maximum created_at
    limit: integer          // Max events for this filter

class SubscriptionState:
    CREATED = "created"
    QUERYING = "querying"
    EOSE_SENT = "eose_sent"
    LIVE = "live"
    CLOSED = "closed"
```

### Connection Subscription Manager

```pseudo
class ConnectionSubscriptionManager:
    subscriptions: Map<string, Subscription>  // subscription_id -> Subscription
    connection: Connection

    function add(subscription):
        // Check subscription limit
        if length(this.subscriptions) >= config.max_subscriptions_per_connection:
            return error("too many subscriptions")

        // Replace existing subscription with same ID
        if subscription.id in this.subscriptions:
            this.remove(subscription.id)

        this.subscriptions[subscription.id] = subscription
        return success()

    function get(subscription_id):
        return this.subscriptions.get(subscription_id)

    function remove(subscription_id):
        subscription = this.subscriptions.get(subscription_id)
        if subscription is not null:
            subscription.state = SubscriptionState.CLOSED
            // Cancel any pending queries
            cancel_pending_query(subscription)
            delete this.subscriptions[subscription_id]

    function remove_all():
        for sub_id in this.subscriptions.keys():
            this.remove(sub_id)
```

#### Implementation Notes

> **Why per-connection manager:** Subscriptions are scoped to connections. When a connection closes, all its subscriptions must be cleaned up. Per-connection organization makes this straightforward.

> **Source reference:** nostr-rs-relay stores subscriptions in `ClientConn`. strfry uses per-connection `ActiveSubscription` maps.

---

## Subscription Creation

### REQ Message Processing

```pseudo
function handle_req_message(message, connection):
    // message = ["REQ", subscription_id, filter1, filter2, ...]

    // Validate message structure
    if length(message) < 3:
        send_notice(connection, "ERROR: REQ requires subscription ID and at least one filter")
        return

    subscription_id = message[1]

    // Validate subscription ID
    if not is_string(subscription_id):
        send_notice(connection, "ERROR: subscription ID must be a string")
        return

    if length(subscription_id) == 0:
        send_notice(connection, "ERROR: subscription ID cannot be empty")
        return

    if length(subscription_id) > 64:
        send_notice(connection, "ERROR: subscription ID too long")
        return

    // Parse filters
    filters = []
    for i in range(2, length(message)):
        filter_data = message[i]

        result = parse_filter(filter_data)
        if result.is_error:
            send_closed(connection, subscription_id,
                        "error: invalid filter at position " + (i - 2) + ": " + result.error)
            return

        filters.append(result.value)

    if length(filters) == 0:
        send_closed(connection, subscription_id, "error: at least one filter required")
        return

    // Check filter limits
    if length(filters) > config.max_filters_per_subscription:
        send_closed(connection, subscription_id, "error: too many filters")
        return

    // Validate filters don't exceed complexity limits
    for filter in filters:
        result = validate_filter_complexity(filter)
        if result.is_error:
            send_closed(connection, subscription_id, result.error)
            return

    // Create subscription
    subscription = Subscription(
        id = subscription_id,
        connection_id = connection.id,
        filters = filters,
        created_at = get_timestamp(),
        state = SubscriptionState.CREATED,
        max_events = calculate_max_events(filters),
        timeout_at = get_timestamp() + config.query_timeout_seconds
    )

    // Add to connection's subscription manager
    result = connection.subscription_manager.add(subscription)
    if result.is_error:
        send_closed(connection, subscription_id, "error: " + result.error)
        return

    // Start historical query
    start_historical_query(subscription, connection)

function calculate_max_events(filters):
    // Use the smallest limit from all filters, or relay default
    min_limit = config.default_query_limit  // e.g., 1000

    for filter in filters:
        if filter.limit is not null and filter.limit > 0:
            min_limit = min(min_limit, filter.limit)

    return min(min_limit, config.max_query_limit)  // Cap at relay max
```

#### Implementation Notes

> **Why validate subscription ID length:** Very long subscription IDs waste memory and bandwidth. 64 characters is generous - most clients use UUIDs (36 chars) or shorter.

> **Source reference:** nostr-rs-relay validates subscription IDs. strfry limits in `relay/maxSubscriptionIdLength`.

### Filter Complexity Validation

```pseudo
function validate_filter_complexity(filter):
    // Check array sizes
    if filter.ids is not null and length(filter.ids) > config.max_ids_per_filter:
        return error("too many IDs in filter")

    if filter.authors is not null and length(filter.authors) > config.max_authors_per_filter:
        return error("too many authors in filter")

    if filter.kinds is not null and length(filter.kinds) > config.max_kinds_per_filter:
        return error("too many kinds in filter")

    // Check tag filter complexity
    for tag_name, values in filter.tags:
        if length(values) > config.max_tag_values_per_filter:
            return error("too many values for tag #" + tag_name)

    // Detect overly broad filters (potential scraper)
    if is_overly_broad(filter):
        return error("error: filter too broad")

    return success()

function is_overly_broad(filter):
    // Filter with no constraints at all
    has_constraint = (
        filter.ids is not null or
        filter.authors is not null or
        filter.kinds is not null or
        length(filter.tags) > 0 or
        filter.since is not null or
        filter.until is not null
    )

    if not has_constraint:
        return true  // "Give me everything" filter

    // Time range too wide without other constraints
    if filter.since is not null and filter.until is not null:
        time_range = filter.until - filter.since
        has_selective_constraint = (
            filter.ids is not null or
            filter.authors is not null or
            length(filter.tags) > 0
        )
        // More than 30 days without selective constraint
        if time_range > 30 * 24 * 60 * 60 and not has_selective_constraint:
            return true

    return false
```

#### Implementation Notes

> **Why detect broad filters:** Scrapers use very broad filters to download entire relay databases. Detecting and blocking these protects relay resources.

> **Source reference:** strfry detects scrapers by analyzing filter "precision". nostr-rs-relay has rate limiting per subscription.

---

## Historical Event Retrieval

### Query Execution Strategy

```pseudo
function start_historical_query(subscription, connection):
    subscription.state = SubscriptionState.QUERYING

    // Build unified query from all filters
    query = build_subscription_query(subscription.filters)

    // Execute query with limits
    execute_query_async(subscription, query, connection)

function build_subscription_query(filters):
    // Each filter becomes a subquery, combined with UNION
    // See 04-DATABASE.md for detailed query building

    subqueries = []
    for filter in filters:
        subquery = build_filter_query(filter)
        subqueries.append(subquery)

    // Combine with UNION (removes duplicates)
    // Order by created_at DESC for newest-first delivery
    return union_queries(subqueries, order_by="created_at DESC")
```

### Async Query Execution

```pseudo
function execute_query_async(subscription, query, connection):
    // Run query in background to not block WebSocket
    spawn_task(execute_query_worker, subscription, query, connection)

async function execute_query_worker(subscription, query, connection):
    events_sent = 0
    batch_size = 100  // Send events in batches

    try:
        cursor = database.execute_query(query)

        while true:
            // Check if subscription was cancelled
            if subscription.state == SubscriptionState.CLOSED:
                return

            // Check timeout
            if get_timestamp() > subscription.timeout_at:
                send_closed(connection, subscription.id, "error: query timeout")
                connection.subscription_manager.remove(subscription.id)
                return

            // Fetch next batch
            batch = cursor.fetch_batch(batch_size)

            if length(batch) == 0:
                break  // Query complete

            // Send events
            for event in batch:
                // Double-check match (defensive)
                if not matches_any_filter(event, subscription.filters):
                    continue

                send_event(connection, subscription.id, event)
                events_sent += 1

                // Check limit
                if events_sent >= subscription.max_events:
                    break

            if events_sent >= subscription.max_events:
                break

            // Yield to allow other work (prevent blocking)
            yield_execution()

        // Historical query complete
        subscription.events_sent = events_sent
        subscription.query_complete = true

        // Send EOSE
        send_eose(subscription, connection)

    catch Exception as e:
        log_error("Query execution error", e)
        send_closed(connection, subscription.id, "error: query failed")
        connection.subscription_manager.remove(subscription.id)
```

#### Implementation Notes

> **Why batch fetching:** Streaming results in batches prevents memory issues with large result sets and allows periodic cancellation checks.

> **Why yield execution:** Long-running queries can starve other connections. Yielding periodically ensures fairness.

> **Source reference:** strfry uses time-sliced query execution. nostr-rs-relay uses async streams.

### Query Timeout Handling

```pseudo
function handle_query_timeout(subscription):
    // Options for handling timeout:

    // Option 1: Send what we have and EOSE
    send_eose(subscription, connection)
    subscription.state = SubscriptionState.LIVE
    log_warning("Query timed out, sent partial results", {
        "subscription_id": subscription.id,
        "events_sent": subscription.events_sent
    })

    // Option 2: Send CLOSED with error (stricter)
    // send_closed(connection, subscription.id, "error: query timeout")
    // connection.subscription_manager.remove(subscription.id)

    // Option 3: Continue in live mode without full history
    // This is often preferred - client gets real-time events
    // even if historical query was incomplete
```

---

## EOSE Signaling

### EOSE Message

```pseudo
function send_eose(subscription, connection):
    // Transition to EOSE_SENT state
    subscription.state = SubscriptionState.EOSE_SENT

    // Send EOSE message
    message = ["EOSE", subscription.id]
    connection.send(serialize_json(message))

    // Transition to LIVE state for streaming
    subscription.state = SubscriptionState.LIVE

    // Register for live event matching
    register_for_live_events(subscription)

    log_debug("EOSE sent", {
        "subscription_id": subscription.id,
        "events_sent": subscription.events_sent
    })
```

#### Implementation Notes

> **Why EOSE matters:** EOSE tells the client that all stored events matching the filter have been sent. After EOSE, any EVENT messages are newly received by the relay (real-time).

> **Client behavior:** Clients typically show a loading state until EOSE, then switch to showing new events as they arrive.

> **Source reference:** NIP-01 defines EOSE. All implementations send it after historical query completes.

### EOSE Timing Considerations

> **⚠️ CRITICAL: EOSE Must ALWAYS Be Sent**
>
> You MUST send EOSE after the historical query completes, regardless of:
> - **Zero results** - Send EOSE even if no events matched
> - **Empty filters** - Send EOSE even for `limit: 0` (count-only) queries
> - **Query errors** - Send EOSE even if the query failed (after error handling)
> - **Quick queries** - Send EOSE even if query completed instantly
>
> Clients depend on EOSE to know when to switch from "loading" to "live" state.
> Missing EOSE will cause clients to hang indefinitely waiting for historical data.

```pseudo
// EOSE should be sent even if:
// - Zero events matched (empty result)
// - Query was limited before completion
// - Subscription has only `limit: 0` filters (counting)
// - Query encountered an error (send EOSE after error response)

function should_send_eose(subscription):
    // Always send EOSE unless subscription is closed
    return subscription.state != SubscriptionState.CLOSED

// For limit: 0 (count-only) filters, send EOSE immediately
function handle_count_only_subscription(subscription, connection):
    // Execute count query
    count = execute_count_query(subscription.filters)

    // Send COUNT response (NIP-45)
    send_count(connection, subscription.id, count)

    // Send EOSE immediately (no events to send)
    send_eose(subscription, connection)
```

---

## Live Event Matching

### Event Broadcast to Subscriptions

```pseudo
// Global subscription index for efficient matching
class SubscriptionMatcher:
    // Inverted indexes for fast matching
    pubkey_index: Map<string, Set<Subscription>>   // pubkey -> subscriptions
    kind_index: Map<integer, Set<Subscription>>    // kind -> subscriptions
    tag_index: Map<string, Set<Subscription>>      // "tag:value" -> subscriptions
    all_subscriptions: Set<Subscription>           // Subscriptions with no constraints

    function register(subscription):
        // Analyze filters and add to appropriate indexes
        for filter in subscription.filters:
            if filter.authors is not null:
                for author in filter.authors:
                    add_to_index(pubkey_index, author, subscription)
            if filter.kinds is not null:
                for kind in filter.kinds:
                    add_to_index(kind_index, kind, subscription)
            for tag_name, values in filter.tags:
                for value in values:
                    key = tag_name + ":" + value
                    add_to_index(tag_index, key, subscription)

            // If filter has no indexed fields, must check all events
            if is_unindexed_filter(filter):
                all_subscriptions.add(subscription)

    function unregister(subscription):
        // Remove from all indexes
        // ... inverse of register

    function find_candidate_subscriptions(event):
        // Find subscriptions that MIGHT match this event
        candidates = Set()

        // Check pubkey index
        if event.pubkey in pubkey_index:
            candidates.union(pubkey_index[event.pubkey])

        // Check kind index
        if event.kind in kind_index:
            candidates.union(kind_index[event.kind])

        // Check tag indexes
        for tag in event.tags:
            if length(tag) >= 2 and length(tag[0]) == 1:
                key = tag[0] + ":" + tag[1]
                if key in tag_index:
                    candidates.union(tag_index[key])

        // Always include unindexed subscriptions
        candidates.union(all_subscriptions)

        return candidates

function match_event_to_subscriptions(event):
    // Get candidate subscriptions (fast index lookup)
    candidates = subscription_matcher.find_candidate_subscriptions(event)

    // Full filter match on candidates
    matching = []
    for subscription in candidates:
        if subscription.state != SubscriptionState.LIVE:
            continue  // Not ready for live events

        if matches_any_filter(event, subscription.filters):
            matching.append(subscription)

    return matching
```

#### Implementation Notes

> **Why inverted indexes:** Checking every subscription for every event is O(N*M) where N=events, M=subscriptions. Inverted indexes reduce this dramatically by only checking relevant subscriptions.

> **Source reference:** strfry's `ActiveMonitors` implements sophisticated inverted indexing. nostr-rs-relay uses simpler per-connection matching.

### Broadcasting Events

```pseudo
function broadcast_to_subscribers(event, source_connection):
    // Find all matching subscriptions
    matching_subscriptions = match_event_to_subscriptions(event)

    // Group by connection for efficient sending
    by_connection = {}
    for subscription in matching_subscriptions:
        conn_id = subscription.connection_id
        if conn_id not in by_connection:
            by_connection[conn_id] = []
        by_connection[conn_id].append(subscription)

    // Send to each connection
    for conn_id, subscriptions in by_connection.items():
        connection = get_connection(conn_id)
        if connection is null:
            continue  // Connection closed

        // Skip source connection
        if source_connection is not null and conn_id == source_connection.id:
            continue

        // Send event for each matching subscription
        for subscription in subscriptions:
            message = ["EVENT", subscription.id, event.to_json_object()]
            connection.send(serialize_json(message))
```

#### Implementation Notes

> **Why group by connection:** Sending multiple messages to the same connection in quick succession can be batched or pipelined. Grouping enables this optimization.

> **Why skip source:** The connection that submitted the event already knows about it. Not skipping would waste bandwidth and potentially cause duplicate handling in clients.

---

## Subscription Replacement

### REQ with Existing Subscription ID

```pseudo
function handle_req_message(message, connection):
    subscription_id = message[1]

    // Check if subscription exists
    existing = connection.subscription_manager.get(subscription_id)

    if existing is not null:
        // This is a replacement, not a new subscription
        handle_subscription_replacement(existing, message, connection)
        return

    // New subscription - proceed normally
    create_new_subscription(message, connection)

function handle_subscription_replacement(existing, message, connection):
    // Cancel current query if running
    if existing.state == SubscriptionState.QUERYING:
        cancel_pending_query(existing)

    // Unregister from live matching
    if existing.state == SubscriptionState.LIVE:
        subscription_matcher.unregister(existing)

    // Parse new filters
    filters = []
    for i in range(2, length(message)):
        result = parse_filter(message[i])
        if result.is_error:
            send_closed(connection, existing.id, "error: " + result.error)
            return
        filters.append(result.value)

    // Update subscription with new filters
    existing.filters = filters
    existing.created_at = get_timestamp()
    existing.state = SubscriptionState.CREATED
    existing.events_sent = 0
    existing.timeout_at = get_timestamp() + config.query_timeout_seconds

    // Start new historical query
    start_historical_query(existing, connection)
```

#### Implementation Notes

> **Why replacement behavior:** Per NIP-01, sending REQ with an existing subscription ID replaces that subscription. This allows clients to refine queries without managing multiple subscriptions.

> **Source reference:** NIP-01 specifies replacement. nostr-rs-relay calls it "subscription update". strfry handles in `handleReq()`.

### Query Cancellation

```pseudo
function cancel_pending_query(subscription):
    // Mark for cancellation (query worker checks this)
    subscription.state = SubscriptionState.CLOSED

    // If using query handles, abort the query
    if subscription.query_handle is not null:
        subscription.query_handle.cancel()
        subscription.query_handle = null

    log_debug("Query cancelled", {
        "subscription_id": subscription.id
    })
```

---

## Subscription Cancellation

### CLOSE Message Processing

```pseudo
function handle_close_message(message, connection):
    // message = ["CLOSE", subscription_id]

    if length(message) < 2:
        send_notice(connection, "ERROR: CLOSE requires subscription ID")
        return

    subscription_id = message[1]

    if not is_string(subscription_id):
        send_notice(connection, "ERROR: subscription ID must be a string")
        return

    // Find and remove subscription
    subscription = connection.subscription_manager.get(subscription_id)

    if subscription is null:
        // Subscription doesn't exist - this is OK, just ignore
        // (client might send CLOSE for already-closed subscription)
        return

    // Cancel query if running
    if subscription.state == SubscriptionState.QUERYING:
        cancel_pending_query(subscription)

    // Unregister from live matching
    if subscription.state == SubscriptionState.LIVE:
        subscription_matcher.unregister(subscription)

    // Remove from manager
    connection.subscription_manager.remove(subscription_id)

    // Send CLOSED acknowledgment
    send_closed(connection, subscription_id, "")

    log_debug("Subscription closed", {
        "subscription_id": subscription_id
    })
```

#### Implementation Notes

> **Why send CLOSED:** While NIP-01 doesn't strictly require CLOSED after client CLOSE, it's good practice. It confirms the subscription is terminated and no more events will be sent.

> **Why ignore missing:** Clients may send CLOSE for subscriptions that don't exist (race conditions, already closed). Treating this as an error would be unnecessarily strict.

---

## Connection Cleanup

### Connection Closure Handling

```pseudo
function handle_connection_closed(connection):
    // Clean up all subscriptions for this connection

    subscriptions = connection.subscription_manager.subscriptions.values()

    for subscription in subscriptions:
        // Cancel any pending queries
        if subscription.state == SubscriptionState.QUERYING:
            cancel_pending_query(subscription)

        // Unregister from live matching
        if subscription.state == SubscriptionState.LIVE:
            subscription_matcher.unregister(subscription)

    // Clear all subscriptions
    connection.subscription_manager.remove_all()

    log_debug("Connection cleanup complete", {
        "connection_id": connection.id,
        "subscriptions_cleaned": length(subscriptions)
    })
```

### Graceful Shutdown

```pseudo
function handle_server_shutdown():
    // Close all subscriptions gracefully
    for connection in all_connections:
        // Send CLOSED for each active subscription
        for subscription in connection.subscription_manager.subscriptions.values():
            send_closed(connection, subscription.id, "error: relay shutting down")

        // Close WebSocket
        connection.close(code=1001, reason="Server shutdown")

    // Wait for query workers to finish
    wait_for_pending_queries(timeout=5000)  // 5 second timeout
```

---

## Performance Optimization

### Subscription Limits

```pseudo
// Configuration
const MAX_SUBSCRIPTIONS_PER_CONNECTION = 20
const MAX_FILTERS_PER_SUBSCRIPTION = 10
const MAX_AUTHORS_PER_FILTER = 1000
const MAX_IDS_PER_FILTER = 1000
const MAX_TAG_VALUES_PER_FILTER = 256
const DEFAULT_QUERY_LIMIT = 500
const MAX_QUERY_LIMIT = 5000
const QUERY_TIMEOUT_SECONDS = 10
```

#### Implementation Notes

> **Why limits matter:** Without limits, a single client could create thousands of subscriptions with millions of filter values, exhausting server memory.

> **Source reference:** strfry uses `relay/maxSubscriptions`, `relay/maxFilters`. nostr-rs-relay has similar limits.

### Query Deduplication

```pseudo
// Avoid duplicate work for identical subscriptions
class QueryDeduplicator:
    pending_queries: Map<hash, QueryState>

    function get_or_create_query(filters):
        // Hash the filter set
        filter_hash = hash_filters(filters)

        if filter_hash in pending_queries:
            // Return existing query to share results
            return pending_queries[filter_hash]

        // Create new query
        query_state = QueryState(filters)
        pending_queries[filter_hash] = query_state
        return query_state

function hash_filters(filters):
    // Canonical hash of filter set
    canonical = []
    for filter in sorted(filters, key=canonical_filter_key):
        canonical.append(filter.to_canonical())
    return sha256(serialize_json(canonical))
```

### Efficient Event Delivery

```pseudo
// Batch event sends for efficiency
class EventBatcher:
    pending: Map<connection_id, List<Message>>
    flush_interval_ms: 10  // Flush every 10ms

    function queue_event(connection, subscription_id, event):
        message = ["EVENT", subscription_id, event]

        if connection.id not in pending:
            pending[connection.id] = []

        pending[connection.id].append(message)

        // Schedule flush if not already scheduled
        if not flush_scheduled:
            schedule_flush()

    function flush():
        for conn_id, messages in pending.items():
            connection = get_connection(conn_id)
            if connection is null:
                continue

            // Option 1: Send as individual messages
            for message in messages:
                connection.send(serialize_json(message))

            // Option 2: Batch into single WebSocket frame (if supported)
            // combined = messages.map(m => serialize_json(m)).join("\n")
            // connection.send(combined)

        pending.clear()
```

### Memory Management

```pseudo
// Prevent memory exhaustion from too many subscriptions
class SubscriptionMemoryManager:
    total_memory_bytes: integer
    max_memory_bytes: integer

    function can_add_subscription(subscription):
        estimated_size = estimate_subscription_size(subscription)
        return (total_memory_bytes + estimated_size) <= max_memory_bytes

    function estimate_subscription_size(subscription):
        size = 0

        // Base subscription overhead
        size += 200  // Struct overhead

        // Filters
        for filter in subscription.filters:
            size += estimate_filter_size(filter)

        return size

    function estimate_filter_size(filter):
        size = 100  // Base filter overhead

        if filter.ids:
            size += length(filter.ids) * 64  // 64 chars per ID
        if filter.authors:
            size += length(filter.authors) * 64
        if filter.kinds:
            size += length(filter.kinds) * 8

        for values in filter.tags.values():
            size += length(values) * 100  // Average tag value size

        return size
```

### Subscription Statistics

```pseudo
function get_subscription_stats():
    return {
        "total_subscriptions": count_all_subscriptions(),
        "subscriptions_by_state": {
            "querying": count_by_state(SubscriptionState.QUERYING),
            "live": count_by_state(SubscriptionState.LIVE),
            "eose_sent": count_by_state(SubscriptionState.EOSE_SENT)
        },
        "average_filters_per_subscription": calculate_average_filters(),
        "subscriptions_per_connection": calculate_distribution(),
        "live_matcher_index_sizes": {
            "pubkey": subscription_matcher.pubkey_index.size(),
            "kind": subscription_matcher.kind_index.size(),
            "tag": subscription_matcher.tag_index.size()
        }
    }
```

---

## Common Issues and Solutions

### Issue: Subscription ID Collisions

```pseudo
// Different connections can use same subscription ID
// This is OK - subscriptions are connection-scoped

// WRONG: Global subscription map
global_subscriptions["sub_1"] = subscription  // Collision!

// RIGHT: Per-connection subscription map
connection.subscriptions["sub_1"] = subscription  // No collision
```

### Issue: Missing EOSE

```pseudo
// Always send EOSE, even on error or empty results

function start_historical_query(subscription, connection):
    try:
        // ... query execution ...
    catch Exception:
        // Still send EOSE on error
        send_eose(subscription, connection)
        // Then optionally send CLOSED
        send_closed(connection, subscription.id, "error: query failed")
```

### Issue: Event Storms

```pseudo
// One popular event can match thousands of subscriptions
// This can cause broadcast storms

function broadcast_with_throttling(event, source_connection):
    matching = match_event_to_subscriptions(event)

    if length(matching) > BROADCAST_THROTTLE_THRESHOLD:
        // Batch sends with delays
        for chunk in chunks(matching, BROADCAST_CHUNK_SIZE):
            for subscription in chunk:
                send_event_to_subscription(subscription, event)
            sleep_ms(BROADCAST_THROTTLE_DELAY_MS)
    else:
        // Normal broadcast
        for subscription in matching:
            send_event_to_subscription(subscription, event)
```

---

## Summary

Subscription management is central to relay operation. Key principles:

1. **State tracking:** Track subscription lifecycle (created → querying → eose_sent → live → closed)
2. **Limits enforcement:** Prevent resource exhaustion with configurable limits
3. **EOSE semantics:** Always send EOSE after historical query (even if empty)
4. **Replacement handling:** REQ with existing ID replaces the subscription
5. **Efficient matching:** Use inverted indexes for live event matching
6. **Clean cancellation:** Cancel pending queries and unregister from matchers
7. **Connection cleanup:** Remove all subscriptions when connection closes

**Next:** [08-AUTHENTICATION.md](./08-AUTHENTICATION.md) - NIP-42 authentication flow
