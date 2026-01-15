# Advanced Features

This document covers advanced relay features including event deletion (NIP-09), expiration (NIP-40), proof of work (NIP-13), counting (NIP-45), and other optional capabilities.

**Related Documents:**
- [01-PROTOCOL.md](./01-PROTOCOL.md) - Event structure and kinds
- [04-DATABASE.md](./04-DATABASE.md) - Storage operations
- [06-EVENT-PIPELINE.md](./06-EVENT-PIPELINE.md) - Validation pipeline

---

## Table of Contents

1. [Event Deletion (NIP-09)](#event-deletion-nip-09)
2. [Event Expiration (NIP-40)](#event-expiration-nip-40)
3. [Proof of Work (NIP-13)](#proof-of-work-nip-13)
4. [Event Counting (NIP-45)](#event-counting-nip-45)
5. [Relay Information (NIP-11)](#relay-information-nip-11)
6. [Negentropy Sync (NIP-77)](#negentropy-sync-nip-77)
7. [Feature Detection](#feature-detection)

> **Note:** Search (NIP-50) has its own dedicated document: [09-SEARCH.md](./09-SEARCH.md)

---

## Event Deletion (NIP-09)

### Deletion Event Structure

```pseudo
// Kind 5 deletion event
{
    "id": "<event_id>",
    "pubkey": "<author_pubkey>",
    "created_at": <unix_timestamp>,
    "kind": 5,
    "tags": [
        ["e", "<event_id_to_delete>"],
        ["e", "<another_event_id_to_delete>"],
        ["a", "<kind>:<pubkey>:<d_tag>"],  // For addressable events
        ["k", "<kind>"]  // Kind hint (optional but recommended)
    ],
    "content": "reason for deletion (optional)",
    "sig": "<signature>"
}
```

#### Implementation Notes

> **Why kind 5:** Kind 5 was chosen specifically for deletion events. The event references other events via e-tags (by ID) or a-tags (by coordinate).

> **Source reference:** NIP-09 defines deletion. nostr-rs-relay implements in `db/mod.rs`. strfry handles in `relay/ReqWorker.cpp`.

### Processing Deletion Events

```pseudo
function process_deletion_event(deletion_event):
    // Validate deletion event structure
    result = validate_deletion_event(deletion_event)
    if result.is_error:
        return error(result.error)

    // Process e-tag deletions (specific event IDs)
    e_tags = find_all_tags(deletion_event.tags, "e")
    deleted_by_id = []
    for tag in e_tags:
        event_id = tag[1]
        result = delete_event_by_id(event_id, deletion_event.pubkey)
        if result.success:
            deleted_by_id.append(event_id)

    // Process a-tag deletions (addressable events)
    a_tags = find_all_tags(deletion_event.tags, "a")
    deleted_by_address = []
    for tag in a_tags:
        coordinate = tag[1]
        result = delete_event_by_address(coordinate, deletion_event.pubkey)
        if result.success:
            deleted_by_address.append(coordinate)

    // Store the deletion event itself
    store_event(deletion_event)

    return success({
        "deleted_by_id": deleted_by_id,
        "deleted_by_address": deleted_by_address
    })

function validate_deletion_event(event):
    if event.kind != 5:
        return error("invalid: not a deletion event")

    e_tags = find_all_tags(event.tags, "e")
    a_tags = find_all_tags(event.tags, "a")

    if length(e_tags) == 0 and length(a_tags) == 0:
        return error("invalid: deletion event must reference events to delete")

    // Validate e-tag format
    for tag in e_tags:
        if length(tag) < 2:
            return error("invalid: e-tag missing event ID")
        if not is_hex_string(tag[1], 64):
            return error("invalid: e-tag event ID malformed")

    // Validate a-tag format
    for tag in a_tags:
        if length(tag) < 2:
            return error("invalid: a-tag missing coordinate")
        result = parse_event_coordinate(tag[1])
        if result.is_error:
            return error("invalid: a-tag coordinate malformed")

    return success()
```

### Ownership Verification

```pseudo
function delete_event_by_id(event_id, requester_pubkey):
    // Fetch target event
    target_event = database.query_one(
        "SELECT pubkey, kind FROM events WHERE id = ?",
        [event_id]
    )

    if target_event is null:
        // Event doesn't exist - not an error, just skip
        return success({"existed": false})

    // Verify ownership
    if target_event.pubkey != requester_pubkey:
        // Cannot delete someone else's event
        log_warning("Deletion rejected: ownership mismatch", {
            "event_id": event_id,
            "owner": target_event.pubkey,
            "requester": requester_pubkey
        })
        return success({"existed": true, "deleted": false, "reason": "ownership"})

    // Perform deletion
    perform_deletion(event_id)

    return success({"existed": true, "deleted": true})

function delete_event_by_address(coordinate, requester_pubkey):
    // Parse coordinate: kind:pubkey[:d_tag]
    parsed = parse_event_coordinate(coordinate)

    // Verify ownership via pubkey in coordinate
    if parsed.pubkey != requester_pubkey:
        return success({"deleted": false, "reason": "ownership"})

    // Find matching event
    if parsed.d_tag is not null:
        target_event = database.query_one(
            """
            SELECT id FROM events
            WHERE kind = ? AND pubkey = ? AND d_tag = ?
            """,
            [parsed.kind, parsed.pubkey, parsed.d_tag]
        )
    else:
        // No d_tag - matches events with empty d_tag
        target_event = database.query_one(
            """
            SELECT id FROM events
            WHERE kind = ? AND pubkey = ? AND (d_tag = '' OR d_tag IS NULL)
            """,
            [parsed.kind, parsed.pubkey]
        )

    if target_event is null:
        return success({"existed": false})

    perform_deletion(target_event.id)

    return success({"existed": true, "deleted": true})
```

### Deletion Implementation Strategies

```pseudo
// Strategy 1: Soft delete (hide)
function perform_deletion_soft(event_id):
    database.execute(
        "UPDATE events SET hidden = true WHERE id = ?",
        [event_id]
    )

    // Keep tags for reference but mark as hidden
    database.execute(
        "UPDATE event_tags SET hidden = true WHERE event_id = ?",
        [event_id]
    )

// Strategy 2: Hard delete
function perform_deletion_hard(event_id):
    database.execute(
        "DELETE FROM event_tags WHERE event_id = ?",
        [event_id]
    )
    database.execute(
        "DELETE FROM events WHERE id = ?",
        [event_id]
    )

// Strategy 3: Replace with tombstone
function perform_deletion_tombstone(event_id, deletion_event_id):
    database.execute(
        """
        UPDATE events
        SET content = '', tags = '[]', deleted_by = ?
        WHERE id = ?
        """,
        [deletion_event_id, event_id]
    )
```

#### Implementation Notes

> **Why soft delete:** Soft delete prevents re-acceptance of the same event ID. If hard deleted, a replay of the original event might succeed.

> **Why store deletion events:** Deletion events should be stored and propagated. Other relays need to know about deletions to honor them.

> **Source reference:** nostr-rs-relay uses `hidden` flag (soft delete). strfry performs hard deletes but tracks deleted IDs.

### Querying with Deletion Awareness

```pseudo
// Filter out deleted events in queries
function build_query_with_deletion_filter(filter):
    base_query = build_filter_query(filter)

    // Soft delete approach: exclude hidden
    return """
        SELECT * FROM ({base_query}) e
        WHERE e.hidden = false OR e.hidden IS NULL
    """

// Check if event was deleted before returning
function event_is_accessible(event):
    if event.hidden:
        return false

    // Check if a deletion event exists for this event
    deletion = database.query_one(
        """
        SELECT 1 FROM events e
        JOIN event_tags t ON e.id = t.event_id
        WHERE e.kind = 5 AND e.pubkey = ? AND t.tag_name = 'e' AND t.tag_value = ?
        """,
        [event.pubkey, event.id]
    )

    return deletion is null
```

---

## Event Expiration (NIP-40)

### Expiration Tag Structure

```pseudo
// Event with expiration
{
    "id": "...",
    "pubkey": "...",
    "created_at": 1700000000,
    "kind": 1,
    "tags": [
        ["expiration", "1700086400"]  // Unix timestamp
    ],
    "content": "This event expires in 24 hours",
    "sig": "..."
}
```

### Pre-Storage Expiration Check

```pseudo
function check_expiration_before_storage(event):
    expiration_tag = find_tag(event.tags, "expiration")

    if expiration_tag is null:
        return success()  // No expiration, continue

    if length(expiration_tag) < 2:
        // Malformed tag - decide policy
        if config.strict_expiration_validation:
            return error("invalid: malformed expiration tag")
        return success()  // Lenient: ignore malformed tag

    // Parse expiration timestamp
    try:
        expiration_time = parse_integer(expiration_tag[1])
    catch:
        if config.strict_expiration_validation:
            return error("invalid: expiration timestamp not a number")
        return success()

    // Check if already expired
    current_time = get_unix_timestamp()
    if current_time >= expiration_time:
        return error("invalid: event has already expired")

    // Optionally check minimum lifetime
    lifetime = expiration_time - current_time
    if lifetime < config.min_event_lifetime_seconds:
        return error("invalid: event lifetime too short")

    // Optionally check maximum lifetime
    if lifetime > config.max_event_lifetime_seconds:
        return error("invalid: event lifetime too long")

    return success()
```

#### Implementation Notes

> **Why check before storage:** No point storing an event that's already expired. This saves database space and prevents expired events from being broadcast.

> **Source reference:** nostr-rs-relay checks expiration in validation. strfry supports expiration via relay config.

### Storage with Expiration

```pseudo
function store_event_with_expiration(event):
    // Extract expiration time
    expiration_tag = find_tag(event.tags, "expiration")
    expires_at = null

    if expiration_tag is not null and length(expiration_tag) >= 2:
        try:
            expires_at = parse_integer(expiration_tag[1])
        catch:
            pass  // Store without expiration if malformed

    // Store with expires_at column for efficient cleanup
    database.execute(
        """
        INSERT INTO events (id, pubkey, created_at, kind, content, sig, raw, expires_at)
        VALUES (?, ?, ?, ?, ?, ?, ?, ?)
        """,
        [event.id, event.pubkey, event.created_at, event.kind,
         event.content, event.sig, serialize_json(event), expires_at]
    )
```

### Expiration Cleanup

```pseudo
// Background job to clean expired events
function cleanup_expired_events():
    current_time = get_unix_timestamp()

    // Find expired events
    expired_ids = database.query(
        """
        SELECT id FROM events
        WHERE expires_at IS NOT NULL AND expires_at <= ?
        LIMIT ?
        """,
        [current_time, config.expiration_batch_size]
    )

    if length(expired_ids) == 0:
        return

    // Delete expired events
    for event_id in expired_ids:
        database.execute(
            "DELETE FROM event_tags WHERE event_id = ?",
            [event_id]
        )
        database.execute(
            "DELETE FROM events WHERE id = ?",
            [event_id]
        )

    log_info("Cleaned up expired events", {
        "count": length(expired_ids)
    })

// Schedule cleanup
function start_expiration_cleanup_job():
    schedule_recurring(
        cleanup_expired_events,
        interval = config.expiration_cleanup_interval_seconds  // e.g., 60
    )
```

### Querying with Expiration Filter

```pseudo
// Exclude expired events from queries
function build_query_with_expiration_filter(filter):
    current_time = get_unix_timestamp()

    base_query = build_filter_query(filter)

    return """
        SELECT * FROM ({base_query}) e
        WHERE e.expires_at IS NULL OR e.expires_at > {current_time}
    """
```

---

## Proof of Work (NIP-13)

### PoW Validation

```pseudo
function validate_proof_of_work(event, required_difficulty):
    if required_difficulty == 0:
        return success()  // PoW not required

    // Calculate actual difficulty (leading zero bits in ID)
    actual_difficulty = calculate_difficulty(event.id)

    // Find nonce tag for commitment verification
    nonce_tag = find_tag(event.tags, "nonce")

    if nonce_tag is null:
        // No PoW commitment
        return error("pow: missing nonce tag")

    if length(nonce_tag) < 3:
        return error("pow: nonce tag must have target difficulty")

    // Verify commitment
    committed_difficulty = parse_integer(nonce_tag[2])
    if committed_difficulty < required_difficulty:
        return error("pow: committed difficulty " + committed_difficulty +
                     " is less than required " + required_difficulty)

    // Verify actual difficulty meets requirement
    if actual_difficulty < required_difficulty:
        return error("pow: difficulty " + actual_difficulty +
                     " is less than required " + required_difficulty)

    return success()
```

### Difficulty Calculation

```pseudo
function calculate_difficulty(event_id_hex):
    // Convert hex ID to bytes
    id_bytes = hex_to_bytes(event_id_hex)

    // Count leading zero bits
    leading_zeros = 0

    for byte in id_bytes:
        if byte == 0:
            // Full byte of zeros = 8 bits
            leading_zeros += 8
        else:
            // Count leading zero bits in this byte
            for bit_pos in range(7, -1, -1):
                if (byte >> bit_pos) & 1 == 0:
                    leading_zeros += 1
                else:
                    return leading_zeros  // Found first 1 bit
            break

    return leading_zeros
```

#### Implementation Notes

> **Why count bits:** PoW difficulty is measured in leading zero bits. Each additional bit doubles the work required.

> **Why verify commitment:** The nonce tag commits to a target difficulty. Without this, someone could mine at low difficulty and claim it for any requirement.

> **Source reference:** NIP-13 defines PoW. nostr-rs-relay validates in `nip13.rs`. strfry has configurable PoW requirements.

### Dynamic PoW Requirements

```pseudo
// Adjust PoW based on load
class DynamicPowRequirement:
    base_difficulty: integer
    load_threshold_events_per_second: float
    max_difficulty: integer

    function get_current_requirement():
        current_load = metrics.get_events_per_second()

        if current_load < this.load_threshold_events_per_second:
            return this.base_difficulty

        // Scale difficulty with load
        load_factor = current_load / this.load_threshold_events_per_second
        additional_bits = floor(log2(load_factor))

        return min(this.base_difficulty + additional_bits, this.max_difficulty)

// Configuration
pow_config = {
    "base_difficulty": 16,           // 16 bits normally
    "load_threshold": 100,           // Events per second
    "max_difficulty": 24,            // Never require more than 24 bits
    "authenticated_reduction": 4     // Reduce by 4 bits for authenticated users
}

function get_pow_requirement(connection):
    base = dynamic_pow.get_current_requirement()

    // Reduce for authenticated users
    if connection.is_authenticated:
        return max(0, base - pow_config.authenticated_reduction)

    return base
```

### PoW Mining Reference

```pseudo
// Reference implementation for mining (client-side)
function mine_event(event_template, target_difficulty):
    // Add nonce tag with target
    event_template.tags.append(["nonce", "0", str(target_difficulty)])
    nonce_tag_index = length(event_template.tags) - 1

    nonce = 0
    while true:
        // Update nonce value
        event_template.tags[nonce_tag_index][1] = str(nonce)

        // Compute event ID
        event_id = compute_event_id(event_template)

        // Check difficulty
        difficulty = calculate_difficulty(event_id)
        if difficulty >= target_difficulty:
            event_template.id = event_id
            return event_template

        nonce += 1

        // Occasional yield to prevent blocking
        if nonce % 10000 == 0:
            yield_execution()
```

---

## Event Counting (NIP-45)

### COUNT Request Format

```pseudo
// COUNT message
["COUNT", subscription_id, filter1, filter2, ...]

// COUNT response
["COUNT", subscription_id, {"count": 42, "approximate": false}]
```

### Processing COUNT Requests

```pseudo
function handle_count_message(message, connection):
    if length(message) < 3:
        send_notice(connection, "ERROR: COUNT requires subscription ID and filter")
        return

    subscription_id = message[1]
    filters = []

    for i in range(2, length(message)):
        result = parse_filter(message[i])
        if result.is_error:
            send_closed(connection, subscription_id, "error: " + result.error)
            return
        filters.append(result.value)

    // Check authorization
    result = authorize_count(connection, filters)
    if result.is_error:
        send_closed(connection, subscription_id, result.error)
        return

    // Execute count
    result = execute_count(filters)

    // Send response
    response = {
        "count": result.count
    }

    // Include approximate flag if estimation was used
    if result.is_approximate:
        response["approximate"] = true

    message = ["COUNT", subscription_id, response]
    connection.send(serialize_json(message))

function execute_count(filters):
    // Build count query
    if length(filters) == 1:
        return execute_single_count(filters[0])

    // Multiple filters - count each and sum (may have duplicates)
    // For exact count with multiple filters, use UNION
    total = 0
    is_approximate = false

    for filter in filters:
        result = execute_single_count(filter)
        total += result.count
        if result.is_approximate:
            is_approximate = true

    return {"count": total, "is_approximate": is_approximate or length(filters) > 1}
```

### Exact vs Approximate Counting

```pseudo
function execute_single_count(filter):
    // Check if we can use indexes effectively
    if can_use_covering_index(filter):
        // Exact count using index
        return exact_count(filter)

    // For expensive queries, use approximation
    if is_expensive_count(filter):
        return approximate_count(filter)

    return exact_count(filter)

function exact_count(filter):
    query = build_count_query(filter)
    result = database.query_one(query)
    return {"count": result.count, "is_approximate": false}

function build_count_query(filter):
    // Build WHERE clause from filter
    conditions = []
    params = []

    if filter.authors is not null:
        placeholders = join(["?" for _ in filter.authors], ", ")
        conditions.append("pubkey IN (" + placeholders + ")")
        params.extend(filter.authors)

    if filter.kinds is not null:
        placeholders = join(["?" for _ in filter.kinds], ", ")
        conditions.append("kind IN (" + placeholders + ")")
        params.extend(filter.kinds)

    // ... other conditions

    where_clause = join(conditions, " AND ")
    if where_clause == "":
        where_clause = "1=1"

    return {
        "sql": "SELECT COUNT(*) as count FROM events WHERE " + where_clause,
        "params": params
    }

function approximate_count(filter):
    // Use EXPLAIN or table statistics for estimation
    // Or sample-based counting

    // Method 1: Use database statistics
    estimated = database.estimate_row_count("events", filter_to_conditions(filter))

    // Method 2: Sample-based
    // sample_size = 1000
    // sample_count = count_sample(filter, sample_size)
    // estimated = sample_count * (total_rows / sample_size)

    return {"count": estimated, "is_approximate": true}
```

#### Implementation Notes

> **Why approximate:** Exact counts on large tables can be expensive. Approximation allows quick responses while being transparent about accuracy.

> **Source reference:** NIP-45 defines COUNT. strfry supports counting. nostr-rs-relay implements count queries.

---

## Relay Information (NIP-11)

### Information Document

```pseudo
// GET / (or /.well-known/nostr.json) returns relay info
function get_relay_information():
    return {
        "name": config.relay_name,
        "description": config.relay_description,
        "pubkey": config.relay_pubkey,
        "contact": config.relay_contact,
        "supported_nips": get_supported_nips(),
        "software": "my-relay",
        "version": "1.0.0",
        "limitation": {
            "max_message_length": config.max_message_size,
            "max_subscriptions": config.max_subscriptions_per_connection,
            "max_filters": config.max_filters_per_subscription,
            "max_limit": config.max_query_limit,
            "max_subid_length": 64,
            "min_pow_difficulty": config.min_pow_difficulty,
            "auth_required": config.require_auth_for_write,
            "payment_required": config.require_payment,
            "restricted_writes": config.pubkey_whitelist is not null
        },
        "retention": [
            {"kinds": [0, 1, 2, 3], "time": null},  // Keep forever
            {"kinds": [4], "time": 2592000},        // 30 days for DMs
            {"kinds": [20000, 29999], "time": 0}    // Ephemeral not stored
        ],
        "relay_countries": config.relay_countries,
        "language_tags": config.language_tags,
        "tags": config.relay_tags,
        "posting_policy": config.posting_policy_url,
        "payments_url": config.payments_url,
        "fees": config.fees
    }

function get_supported_nips():
    nips = [1]  // Core protocol always supported

    if config.search_enabled:
        nips.append(50)  // See 09-SEARCH.md for implementation

    if config.auth_enabled:
        nips.append(42)

    if config.deletion_enabled:
        nips.append(9)

    if config.expiration_enabled:
        nips.append(40)

    if config.pow_enabled:
        nips.append(13)

    if config.count_enabled:
        nips.append(45)

    return sorted(nips)
```

### HTTP Handler

```pseudo
function handle_http_request(request):
    // Check for WebSocket upgrade
    if is_websocket_upgrade(request):
        return upgrade_to_websocket(request)

    // Check Accept header for NIP-11
    accept = request.headers.get("Accept", "")
    if "application/nostr+json" in accept:
        return http_response(
            status = 200,
            headers = {"Content-Type": "application/nostr+json"},
            body = serialize_json(get_relay_information())
        )

    // Return simple HTML for browsers
    return http_response(
        status = 200,
        headers = {"Content-Type": "text/html"},
        body = generate_relay_info_html()
    )
```

---

## Negentropy Sync (NIP-77)

### Negentropy Overview

Negentropy enables efficient set reconciliation between relay and client, allowing clients to discover which events they're missing without downloading everything.

```pseudo
// NEG-OPEN: Start negentropy sync
["NEG-OPEN", subscription_id, filter, negentropy_message]

// NEG-MSG: Continue sync
["NEG-MSG", subscription_id, negentropy_message]

// NEG-CLOSE: End sync
["NEG-CLOSE", subscription_id]

// NEG-ERR: Error
["NEG-ERR", subscription_id, "error message"]
```

### Basic Negentropy Handling

```pseudo
class NegentropySyncSession:
    subscription_id: string
    filter: Filter
    negentropy_instance: Negentropy

function handle_neg_open(message, connection):
    subscription_id = message[1]
    filter = parse_filter(message[2])
    initial_message = message[3]

    // Create negentropy instance with our events
    our_events = query_events_for_negentropy(filter)
    negentropy = create_negentropy_instance(our_events)

    // Process initial message
    response_message = negentropy.reconcile(initial_message)

    // Store session
    session = NegentropySyncSession(
        subscription_id = subscription_id,
        filter = filter,
        negentropy_instance = negentropy
    )
    connection.negentropy_sessions[subscription_id] = session

    // Send response
    if response_message is not null:
        connection.send(serialize_json(["NEG-MSG", subscription_id, response_message]))

function handle_neg_msg(message, connection):
    subscription_id = message[1]
    neg_message = message[2]

    session = connection.negentropy_sessions.get(subscription_id)
    if session is null:
        connection.send(serialize_json(["NEG-ERR", subscription_id, "session not found"]))
        return

    // Continue reconciliation
    result = session.negentropy_instance.reconcile(neg_message)

    if result.have_ids is not null:
        // Send events we have that client needs
        for event_id in result.have_ids:
            event = get_event_by_id(event_id)
            if event:
                connection.send(serialize_json(["EVENT", subscription_id, event]))

    if result.need_ids is not null:
        // Request events from client (unusual for relay)
        pass

    if result.message is not null:
        connection.send(serialize_json(["NEG-MSG", subscription_id, result.message]))
```

#### Implementation Notes

> **Why Negentropy:** Traditional sync downloads all event IDs which is expensive. Negentropy uses set reconciliation to minimize data transfer.

> **Source reference:** strfry implements negentropy in `relay/negentropy`. Libraries exist for multiple languages.

---

## Feature Detection

### Client Feature Detection

```pseudo
function detect_client_features(connection, messages):
    features = {
        "supports_negentropy": false,
        "supports_count": false,
        "supports_auth": false
    }

    for message in messages:
        msg_type = message[0]

        if msg_type == "NEG-OPEN":
            features.supports_negentropy = true

        if msg_type == "COUNT":
            features.supports_count = true

        if msg_type == "AUTH":
            features.supports_auth = true

    return features
```

### Relay Feature Announcement

```pseudo
// Via NIP-11 supported_nips
function announce_features():
    return {
        "supported_nips": [1, 9, 11, 13, 40, 42, 45, 50, 77],
        "limitation": {
            // Feature-specific limits
        }
    }

// Via OK/CLOSED messages (implicit)
// When rejecting with specific prefix, client learns feature is checked
// e.g., "pow: difficulty 16 required" tells client PoW is enforced
```

---

## Summary

Advanced features extend basic relay functionality. Key principles:

1. **Deletion (NIP-09):** Honor ownership, store deletion events, choose soft vs hard delete
2. **Expiration (NIP-40):** Check before storage, clean up expired events
3. **Proof of Work (NIP-13):** Verify commitment, calculate difficulty correctly
4. **Counting (NIP-45):** Support exact and approximate counting
5. **Information (NIP-11):** Document relay capabilities
6. **Negentropy (NIP-77):** Efficient sync for large datasets

> **See also:** [09-SEARCH.md](./09-SEARCH.md) for NIP-50 search implementation

**Next:** [11-RAILS-IMPLEMENTATION.md](./11-RAILS-IMPLEMENTATION.md) - Ruby on Rails specific guidance
