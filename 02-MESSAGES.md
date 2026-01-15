# 02 - WebSocket Message Protocol

This document covers all message types exchanged between clients and relays over WebSocket.

---

## Table of Contents

1. [Overview](#1-overview)
2. [Client to Relay Messages](#2-client-to-relay-messages)
3. [Relay to Client Messages](#3-relay-to-client-messages)
4. [Message Parsing](#4-message-parsing)
5. [Error Handling](#5-error-handling)

---

## 1. Overview

### 1.1 Communication Model

```
┌────────────────────────────────────────────────────────────┐
│                    WebSocket Connection                     │
├────────────────────────────────────────────────────────────┤
│                                                             │
│   CLIENT                                    RELAY           │
│                                                             │
│   ──────── EVENT ────────────────────────────►             │
│   ◄──────────────────────────────── OK ───────             │
│                                                             │
│   ──────── REQ ──────────────────────────────►             │
│   ◄──────────────────────────── EVENT(s) ─────             │
│   ◄──────────────────────────────── EOSE ─────             │
│   ◄──────────────────────────── EVENT(s) ─────  (live)     │
│                                                             │
│   ──────── CLOSE ────────────────────────────►             │
│                                                             │
│   ◄──────────────────────────────── AUTH ─────  (server)   │
│   ──────── AUTH ─────────────────────────────►  (client)   │
│   ◄──────────────────────────────── OK ───────             │
│                                                             │
└────────────────────────────────────────────────────────────┘
```

### 1.2 Message Format

All messages are JSON arrays with the first element being the message type:

```pseudo
Message = [MESSAGE_TYPE, ...parameters]

// Client to Relay:
["EVENT", <event>]
["REQ", <subscription_id>, <filter>, ...]
["CLOSE", <subscription_id>]
["AUTH", <event>]

// Relay to Client:
["EVENT", <subscription_id>, <event>]
["OK", <event_id>, <success>, <message>]
["EOSE", <subscription_id>]
["CLOSED", <subscription_id>, <message>]
["NOTICE", <message>]
["AUTH", <challenge>]
```

#### Implementation Notes

> **Text-only:** All messages are text frames (not binary). Some implementations reject binary WebSocket frames entirely.

> **Source reference:** `strfry:src/apps/relay/RelayWebsocket.cpp` - Binary rejection handling

---

## 2. Client to Relay Messages

### 2.1 EVENT Message

Clients send EVENT to publish new events.

```pseudo
Format: ["EVENT", <event_json>]

// Example:
["EVENT", {
    "id": "d7a894...",
    "pubkey": "abc123...",
    "created_at": 1704067200,
    "kind": 1,
    "tags": [],
    "content": "Hello!",
    "sig": "fedcba..."
}]
```

#### Pseudo-code

```pseudo
function handle_event_message(conn, message):
    // Validate message structure
    if len(message) != 2:
        send_notice(conn, "error: EVENT must have exactly 2 elements")
        return

    event_json = message[1]

    // Parse and validate event
    try:
        event = parse_event(event_json)
    catch parse_error:
        // Can't determine event ID, use "?" or first chars of message
        send_ok(conn, "?", false, "invalid: " + parse_error.message)
        return

    // Process through validation pipeline
    result = process_event(conn, event)

    // Always respond with OK
    send_ok(conn, event.id, result.success, result.message)

    // Broadcast if accepted and stored
    if result.success AND result.stored:
        broadcast_event(event)
```

#### Implementation Notes

> **Always respond:** Every EVENT message MUST receive an OK response, even for invalid events. This allows clients to know their submission was received.

> **Event ID in error:** When the event can't be parsed at all (invalid JSON, missing fields), use `"?"` or a partial ID in the OK response.

> **Source reference:** `nostr-rs-relay:src/server.rs:1286-1360` - EVENT handling

> **Source reference:** `strfry:src/apps/relay/RelayIngester.cpp:28-37` - EVENT routing

#### Edge Cases

| Case | Behavior | Response |
|------|----------|----------|
| Invalid JSON | Send OK with "?" | `["OK","?",false,"invalid: parse error"]` |
| Missing event.id | Send OK with "?" | `["OK","?",false,"invalid: missing id"]` |
| Extra array elements | Ignore extras | Process normally |
| Empty event | Send OK with "?" | `["OK","?",false,"invalid: empty event"]` |

### 2.2 REQ Message

Clients send REQ to subscribe to events.

```pseudo
Format: ["REQ", <subscription_id>, <filter1>, <filter2>, ...]

// Example - simple subscription:
["REQ", "my-sub-1", {"kinds": [1], "limit": 10}]

// Example - multiple filters (OR):
["REQ", "my-sub-2",
    {"authors": ["abc..."], "kinds": [1]},
    {"#p": ["abc..."], "kinds": [7]}
]
```

#### Pseudo-code

```pseudo
function handle_req_message(conn, message):
    // Validate structure
    if len(message) < 3:
        send_notice(conn, "error: REQ must have at least 3 elements")
        return

    sub_id = message[1]

    // Validate subscription ID
    if not is_string(sub_id):
        send_notice(conn, "error: subscription id must be string")
        return

    if len(sub_id) == 0:
        send_closed(conn, sub_id, "error: subscription id cannot be empty")
        return

    if len(sub_id) > 64:
        send_closed(conn, sub_id, "error: subscription id too long (max 64)")
        return

    // Parse filters
    filters = []
    for i in range(2, len(message)):
        try:
            filter = parse_filter(message[i])
            result = validate_filter(filter)
            if not result.valid:
                send_closed(conn, sub_id, result.message)
                return
            filters.append(filter)
        catch parse_error:
            send_closed(conn, sub_id, "error: invalid filter: " + parse_error)
            return

    // Check filter count limit
    if len(filters) > config.max_filters_per_req:
        send_closed(conn, sub_id, "error: too many filters")
        return

    // Check subscription limit
    if conn.subscription_count >= config.max_subscriptions AND
       sub_id not in conn.subscriptions:
        send_closed(conn, sub_id, "error: too many subscriptions")
        return

    // Handle duplicate subscription ID (replace existing)
    if sub_id in conn.subscriptions:
        cancel_existing_query(conn.subscriptions[sub_id])

    // Create subscription
    subscription = Subscription(sub_id, filters)
    conn.subscriptions[sub_id] = subscription

    // Query historical events
    query_and_send_events(conn, subscription)

    // Send EOSE
    send_eose(conn, sub_id)

    // Register for live updates
    register_for_broadcast(conn, subscription)
```

#### Implementation Notes

> **Duplicate subscription ID:** When a REQ uses an existing subscription ID, the new subscription REPLACES the old one. The old query should be cancelled if still running.

> **Per-connection scope:** Subscription IDs are scoped to each WebSocket connection. Different connections can use the same subscription ID without conflict.

> **Source reference:** `nips:01.md` - "When a REQ is issued by a client, a new subscription is created, replacing the old one"

> **Source reference:** `nostr-rs-relay:src/server.rs:1362-1399` - REQ handling with cancellation

> **Source reference:** `strfry:src/apps/relay/RelayIngester.cpp:125-138` - REQ validation

#### Edge Cases

| Case | Behavior | Response |
|------|----------|----------|
| Empty subscription ID | Reject | `["CLOSED","","error: subscription id cannot be empty"]` |
| Subscription ID > 64 chars | Reject | `["CLOSED","...",error: subscription id too long"]` |
| No filters | Reject | `["CLOSED","sub1","error: must have at least one filter"]` |
| Empty filter `{}` | May reject | `["CLOSED","sub1","error: filter too broad"]` |
| Duplicate sub ID | Replace | Cancel old, create new |
| Too many subscriptions | Reject | `["CLOSED","sub1","error: too many subscriptions"]` |

### 2.3 CLOSE Message

Clients send CLOSE to unsubscribe.

```pseudo
Format: ["CLOSE", <subscription_id>]

// Example:
["CLOSE", "my-sub-1"]
```

#### Pseudo-code

```pseudo
function handle_close_message(conn, message):
    // Validate structure
    if len(message) != 2:
        send_notice(conn, "error: CLOSE must have exactly 2 elements")
        return

    sub_id = message[1]

    if not is_string(sub_id):
        send_notice(conn, "error: subscription id must be string")
        return

    // Cancel any running query
    if sub_id in conn.running_queries:
        conn.running_queries[sub_id].cancel()
        delete conn.running_queries[sub_id]

    // Remove subscription
    if sub_id in conn.subscriptions:
        delete conn.subscriptions[sub_id]

    // Unregister from broadcast
    unregister_from_broadcast(conn, sub_id)

    // No response needed (per NIP-01)
```

#### Implementation Notes

> **No response:** CLOSE does not receive any response. The client assumes success.

> **Idempotent:** Closing a non-existent subscription is not an error. Just ignore it.

> **Source reference:** `nostr-rs-relay:src/server.rs:1401-1418` - CLOSE handling

### 2.4 AUTH Message (Client Response)

Clients send AUTH in response to a relay's AUTH challenge.

```pseudo
Format: ["AUTH", <auth_event>]

// Example:
["AUTH", {
    "id": "...",
    "pubkey": "...",
    "created_at": 1704067200,
    "kind": 22242,
    "tags": [
        ["relay", "wss://relay.example.com/"],
        ["challenge", "random-challenge-string"]
    ],
    "content": "",
    "sig": "..."
}]
```

#### Pseudo-code

```pseudo
function handle_auth_response(conn, message):
    if len(message) != 2:
        send_notice(conn, "error: AUTH must have exactly 2 elements")
        return

    auth_event = message[1]

    // Validate auth event
    result = validate_auth_event(auth_event, conn)

    if result.valid:
        conn.auth_pubkey = auth_event.pubkey
        conn.auth_state = AUTHENTICATED
        send_ok(conn, auth_event.id, true, "")
    else:
        send_ok(conn, auth_event.id, false, result.message)

function validate_auth_event(event, conn):
    // Must be kind 22242
    if event.kind != 22242:
        return {valid: false, message: "restricted: not an auth event"}

    // Verify signature
    if not verify_signature(event):
        return {valid: false, message: "invalid: signature verification failed"}

    // Check timestamp (within 10 minutes)
    now = current_timestamp()
    if abs(event.created_at - now) > 600:
        return {valid: false, message: "invalid: timestamp out of range"}

    // Verify challenge tag matches
    challenge_tag = find_tag(event.tags, "challenge")
    if not challenge_tag OR challenge_tag[1] != conn.auth_challenge:
        return {valid: false, message: "invalid: challenge mismatch"}

    // Verify relay tag matches
    relay_tag = find_tag(event.tags, "relay")
    if not relay_tag OR relay_tag[1] != config.relay_url:
        return {valid: false, message: "invalid: relay URL mismatch"}

    return {valid: true}
```

#### Implementation Notes

> **Kind 22242:** Auth events MUST be kind 22242. Any other kind should be rejected.

> **Timestamp tolerance:** The created_at must be within ±10 minutes of current time (600 seconds).

> **Challenge verification:** The challenge in the event must match the one sent by the relay.

> **Source reference:** `nostr-rs-relay:src/server.rs:1322-1353` - AUTH handling

> **Source reference:** `nips:42.md` - NIP-42 specification

---

## 3. Relay to Client Messages

### 3.1 EVENT Message (From Relay)

Relay sends EVENT to deliver events matching subscriptions.

```pseudo
Format: ["EVENT", <subscription_id>, <event>]

// Example:
["EVENT", "my-sub-1", {
    "id": "...",
    "pubkey": "...",
    "created_at": 1704067200,
    "kind": 1,
    "tags": [],
    "content": "Hello!",
    "sig": "..."
}]
```

#### Pseudo-code

```pseudo
function send_event(conn, sub_id, event):
    message = ["EVENT", sub_id, event.to_json()]
    conn.send(json_serialize(message))

// Batch optimization (strfry pattern)
function send_events_batch(recipients, event):
    // Pre-serialize the event once
    event_json = json_serialize(event.to_json())

    // Build message template
    // ["EVENT","<subid>",<event>]
    template = '["EVENT","'

    for recipient in recipients:
        // Construct full message with subscription ID
        message = template + recipient.sub_id + '",' + event_json + ']'
        recipient.conn.send(message)
```

#### Implementation Notes

> **Subscription ID required:** Every EVENT from relay MUST include the subscription ID that matched. Clients use this to route events to the correct handler.

> **Batch optimization:** strfry pre-serializes the event once and constructs messages by string concatenation to avoid repeated JSON serialization.

> **Source reference:** `strfry:src/apps/relay/RelayServer.h:286-299` - SendEventToBatch optimization

### 3.2 OK Message

Relay sends OK in response to EVENT (publish) or AUTH.

```pseudo
Format: ["OK", <event_id>, <success>, <message>]

// Success examples:
["OK", "d7a894...", true, ""]
["OK", "d7a894...", true, "duplicate: already have this event"]
["OK", "d7a894...", true, "pow: difficulty 25>=24"]

// Failure examples:
["OK", "d7a894...", false, "invalid: bad signature"]
["OK", "d7a894...", false, "blocked: you are banned"]
["OK", "d7a894...", false, "rate-limited: slow down"]
["OK", "d7a894...", false, "error: database error"]
```

#### Pseudo-code

```pseudo
function send_ok(conn, event_id, success, message):
    response = ["OK", event_id, success, message]
    conn.send(json_serialize(response))

// Standard OK messages
OKMessages = {
    // Success with duplicate
    duplicate: (id) => ["OK", id, true, "duplicate: already have this event"],

    // Success with note
    saved: (id) => ["OK", id, true, ""],

    // Failures
    invalid_sig: (id) => ["OK", id, false, "invalid: signature verification failed"],
    invalid_id: (id) => ["OK", id, false, "invalid: event id does not match"],
    blocked: (id, reason) => ["OK", id, false, "blocked: " + reason],
    rate_limited: (id) => ["OK", id, false, "rate-limited: slow down"],
    restricted: (id, reason) => ["OK", id, false, "restricted: " + reason],
    pow_required: (id, got, need) =>
        ["OK", id, false, "pow: difficulty " + got + " is less than " + need],
    error: (id, detail) => ["OK", id, false, "error: " + detail],
    expired: (id) => ["OK", id, false, "invalid: event has expired"]
}
```

#### Implementation Notes

> **Message format:** When `success` is `false`, the message MUST start with a machine-readable prefix followed by `:` and a human-readable explanation.

> **Empty message on success:** When `success` is `true`, the message MAY be an empty string.

> **Duplicate is success:** Receiving a duplicate event is considered success (`true`) because the event IS stored (just not again).

> **Source reference:** `nips:01.md` - "OK" message section with prefix list

### 3.3 OK Message Prefixes

| Prefix | When to Use | Example |
|--------|-------------|---------|
| `duplicate:` | Event already exists | `"duplicate: already have this event"` |
| `pow:` | Proof of work issue | `"pow: difficulty 26 is less than 30"` |
| `blocked:` | User/content blocked | `"blocked: you are banned from posting"` |
| `rate-limited:` | Rate limit exceeded | `"rate-limited: slow down"` |
| `invalid:` | Validation failure | `"invalid: bad signature"` |
| `restricted:` | Authorization failure | `"restricted: not allowed to write"` |
| `mute:` | Ephemeral event ignored | `"mute: no one was listening"` |
| `error:` | Server/database error | `"error: could not connect to database"` |

#### Implementation Notes

> **Use most specific prefix:** Choose the most specific prefix that applies. E.g., use `invalid:` for bad signatures, not `error:`.

> **error: is catch-all:** Use `error:` only when no other prefix fits, typically for internal server issues.

> **Source reference:** `nips:01.md` - Complete list of standard prefixes

### 3.4 EOSE Message

Relay sends EOSE after sending all stored events for a subscription.

```pseudo
Format: ["EOSE", <subscription_id>]

// Example:
["EOSE", "my-sub-1"]
```

#### Pseudo-code

```pseudo
function process_subscription(conn, subscription):
    // Query historical events
    events = query_events(subscription.filters)

    // Send each event
    for event in events:
        send_event(conn, subscription.id, event)

    // Signal end of stored events
    send_eose(conn, subscription.id)

    // After EOSE, new events will be streamed as they arrive

function send_eose(conn, sub_id):
    message = ["EOSE", sub_id]
    conn.send(json_serialize(message))
```

#### Implementation Notes

> **Transition marker:** EOSE marks the transition from "historical events from database" to "new events as they arrive". Clients can use this to update UI or merge results.

> **One per subscription:** Each subscription gets exactly one EOSE, sent after all matching stored events.

> **Source reference:** `nips:01.md` - EOSE section

### 3.5 CLOSED Message

Relay sends CLOSED when it terminates a subscription.

```pseudo
Format: ["CLOSED", <subscription_id>, <message>]

// Examples:
["CLOSED", "my-sub-1", "auth-required: please authenticate"]
["CLOSED", "my-sub-1", "error: subscription limit reached"]
["CLOSED", "my-sub-1", "unsupported: filter contains unknown elements"]
```

#### Pseudo-code

```pseudo
function send_closed(conn, sub_id, message):
    response = ["CLOSED", sub_id, message]
    conn.send(json_serialize(response))

    // Also clean up server-side
    if sub_id in conn.subscriptions:
        delete conn.subscriptions[sub_id]
```

#### Implementation Notes

> **Same prefix format as OK:** CLOSED uses the same machine-readable prefix format as OK messages.

> **Additional prefix:** CLOSED has one additional prefix: `unsupported:` for unknown filter elements.

> **Server-initiated:** CLOSED is sent by the relay, not the client. The client's equivalent is CLOSE.

> **Source reference:** `nips:01.md` - CLOSED message section

### 3.6 NOTICE Message

Relay sends NOTICE for human-readable informational messages.

```pseudo
Format: ["NOTICE", <message>]

// Examples:
["NOTICE", "binary messages are not accepted"]
["NOTICE", "error: invalid JSON"]
["NOTICE", "rate limit exceeded, please slow down"]
```

#### Pseudo-code

```pseudo
function send_notice(conn, message):
    response = ["NOTICE", message]
    conn.send(json_serialize(response))
```

#### Implementation Notes

> **No standard format:** Unlike OK and CLOSED, NOTICE messages have no required format. They are purely informational.

> **Don't overuse:** NOTICE should be used sparingly. Most errors should use OK or CLOSED with appropriate event/subscription context.

> **Source reference:** `nostr-rs-relay:src/server.rs` - NOTICE for connection-level errors

### 3.7 AUTH Message (Challenge)

Relay sends AUTH to request client authentication.

```pseudo
Format: ["AUTH", <challenge_string>]

// Example:
["AUTH", "a1b2c3d4e5f6g7h8i9j0"]
```

#### Pseudo-code

```pseudo
function send_auth_challenge(conn):
    // Generate random challenge
    challenge = generate_random_string(32)

    // Store challenge for verification
    conn.auth_challenge = challenge
    conn.auth_state = CHALLENGE_SENT

    // Send to client
    message = ["AUTH", challenge]
    conn.send(json_serialize(message))

function generate_random_string(length):
    // Use cryptographically secure random
    return base64_encode(random_bytes(length))
```

#### Implementation Notes

> **Challenge storage:** The relay must store the challenge per-connection to verify the client's response.

> **Timing:** AUTH challenge can be sent at any time - on connect, after a restricted operation, etc.

> **Source reference:** `nostr-rs-relay:src/server.rs:1163-1172` - AUTH challenge on connect

---

## 4. Message Parsing

### 4.1 Message Router

```pseudo
function parse_and_route_message(conn, raw_message):
    // Step 1: Parse JSON
    try:
        message = json_parse(raw_message)
    catch json_error:
        send_notice(conn, "error: invalid JSON")
        return

    // Step 2: Validate array structure
    if not is_array(message):
        send_notice(conn, "error: message must be an array")
        return

    if len(message) < 1:
        send_notice(conn, "error: empty message array")
        return

    // Step 3: Extract message type
    message_type = message[0]
    if not is_string(message_type):
        send_notice(conn, "error: first element must be string")
        return

    // Step 4: Route to handler
    switch message_type:
        case "EVENT":
            handle_event_message(conn, message)
        case "REQ":
            handle_req_message(conn, message)
        case "CLOSE":
            handle_close_message(conn, message)
        case "AUTH":
            handle_auth_response(conn, message)
        case "COUNT":
            handle_count_message(conn, message)  // NIP-45
        default:
            send_notice(conn, "error: unknown message type: " + message_type)
```

#### Implementation Notes

> **Case sensitive:** Message types are case-sensitive. "event" or "Event" should be rejected or handled explicitly.

> **Binary rejection:** Some implementations explicitly reject binary WebSocket frames.

> **Source reference:** `strfry:src/apps/relay/RelayIngester.cpp:4-86` - Complete message router

#### Edge Cases

| Case | Behavior | Note |
|------|----------|------|
| Binary WebSocket frame | Reject | `["NOTICE", "binary messages not accepted"]` |
| Empty string | Ignore or reject | Some allow for debugging |
| Just newline `\n` | Ignore | strfry allows for websocat debugging |
| Very large message | Reject before parsing | Check size limit first |
| Deeply nested JSON | May reject | Prevent DoS via recursion |

### 4.2 Size Limits

```pseudo
SizeLimits = {
    max_message_bytes: 131072,       // 128 KB typical
    max_event_bytes: 65536,          // 64 KB typical
    max_subscription_id_length: 64,  // Per NIP-01
    max_filters_per_req: 10,         // Configurable
    max_filter_values: 1000,         // Per field (authors, ids, etc.)
}

function check_message_size(raw_message):
    if len(raw_message) > SizeLimits.max_message_bytes:
        return {
            valid: false,
            error: "message too large"
        }
    return {valid: true}
```

#### Implementation Notes

> **Check size before parsing:** Reject oversized messages before attempting JSON parse to prevent memory exhaustion.

> **Source reference:** `strfry:strfry.conf` - `maxWebsocketPayloadSize: 131072`

> **Source reference:** `nostr-rs-relay:config.toml` - `max_ws_message_bytes`

---

## 5. Error Handling

### 5.1 Error Response Strategy

```pseudo
ErrorStrategy = {
    // Connection-level errors: Use NOTICE
    invalid_json: () => NOTICE("error: invalid JSON"),
    binary_message: () => NOTICE("binary messages not accepted"),
    unknown_type: (t) => NOTICE("error: unknown message type: " + t),

    // Event errors: Use OK
    event_invalid: (id, reason) => OK(id, false, "invalid: " + reason),
    event_blocked: (id, reason) => OK(id, false, "blocked: " + reason),
    event_rate_limited: (id) => OK(id, false, "rate-limited: slow down"),

    // Subscription errors: Use CLOSED
    sub_invalid: (id, reason) => CLOSED(id, "error: " + reason),
    sub_auth_required: (id) => CLOSED(id, "auth-required: please authenticate"),
    sub_restricted: (id, reason) => CLOSED(id, "restricted: " + reason),
}
```

#### Implementation Notes

> **Appropriate response type:**
> - NOTICE: Connection-level errors, no specific context
> - OK: Event-level errors, always includes event_id
> - CLOSED: Subscription-level errors, always includes sub_id

> **Source reference:** Analysis of nostr-rs-relay, strfry, pyramid error patterns

### 5.2 Graceful Degradation

```pseudo
function handle_message_with_fallback(conn, raw_message):
    try:
        parse_and_route_message(conn, raw_message)
    catch critical_error:
        // Log for debugging
        log_error(conn.id, critical_error)

        // Try to send a notice if possible
        try:
            send_notice(conn, "error: internal server error")
        catch:
            // Connection may be broken, just close
            conn.close()
```

#### Implementation Notes

> **Don't crash on bad input:** Malformed messages should never crash the relay. Log and continue.

> **Rate limit error messages:** Prevent error message floods by rate limiting NOTICE responses.

---

## Quick Reference Tables

### Client to Relay Messages

| Type | Format | Response |
|------|--------|----------|
| EVENT | `["EVENT", <event>]` | OK |
| REQ | `["REQ", <sub_id>, <filter>...]` | EVENT*, EOSE |
| CLOSE | `["CLOSE", <sub_id>]` | (none) |
| AUTH | `["AUTH", <auth_event>]` | OK |

### Relay to Client Messages

| Type | Format | Trigger |
|------|--------|---------|
| EVENT | `["EVENT", <sub_id>, <event>]` | Subscription match |
| OK | `["OK", <event_id>, <bool>, <msg>]` | EVENT or AUTH |
| EOSE | `["EOSE", <sub_id>]` | End of stored events |
| CLOSED | `["CLOSED", <sub_id>, <msg>]` | Subscription terminated |
| NOTICE | `["NOTICE", <msg>]` | Informational |
| AUTH | `["AUTH", <challenge>]` | Auth required |

### OK/CLOSED Prefixes

| Prefix | Meaning |
|--------|---------|
| `duplicate:` | Already have event |
| `pow:` | Proof of work issue |
| `blocked:` | Blocked user/content |
| `rate-limited:` | Too many requests |
| `invalid:` | Validation failed |
| `restricted:` | Not authorized |
| `mute:` | Ephemeral ignored |
| `error:` | Server error |
| `unsupported:` | Unknown filter (CLOSED only) |
| `auth-required:` | Need authentication |

---

## Next Steps

- [03-FILTERS.md](./03-FILTERS.md) - Learn filter matching logic
- [07-SUBSCRIPTIONS.md](./07-SUBSCRIPTIONS.md) - Subscription management details
- [08-AUTHENTICATION.md](./08-AUTHENTICATION.md) - NIP-42 authentication flow
