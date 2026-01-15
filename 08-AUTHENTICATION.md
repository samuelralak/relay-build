# Authentication (NIP-42)

This document covers the NIP-42 authentication protocol, including challenge-response flow, event validation, and authorization policies.

**Related Documents:**
- [01-PROTOCOL.md](./01-PROTOCOL.md) - Event structure and signature verification
- [02-MESSAGES.md](./02-MESSAGES.md) - AUTH message format
- [06-EVENT-PIPELINE.md](./06-EVENT-PIPELINE.md) - Policy enforcement

---

## Table of Contents

1. [Authentication Overview](#authentication-overview)
2. [Challenge Generation](#challenge-generation)
3. [AUTH Event Validation](#auth-event-validation)
4. [Authentication State Machine](#authentication-state-machine)
5. [Authorization Policies](#authorization-policies)
6. [Protected Content Access](#protected-content-access)
7. [Implementation Patterns](#implementation-patterns)
8. [Security Considerations](#security-considerations)

---

## Authentication Overview

### What NIP-42 Provides

NIP-42 authentication allows relays to:
1. **Identify users:** Know which pubkey a connection belongs to
2. **Control access:** Restrict read/write operations to authenticated users
3. **Enforce policies:** Apply different rules for authenticated vs anonymous users

### Authentication Flow

```
┌─────────┐                                    ┌─────────┐
│  Client │                                    │  Relay  │
└────┬────┘                                    └────┬────┘
     │                                              │
     │ ────── WebSocket Connection ──────────────▶ │
     │                                              │
     │ ◀─────────── AUTH Challenge ─────────────── │
     │         ["AUTH", "challenge_string"]        │
     │                                              │
     │ ──────── AUTH Event Response ─────────────▶ │
     │         ["AUTH", signed_event]              │
     │                                              │
     │ ◀───────────── OK Response ──────────────── │
     │         ["OK", event_id, true, ""]          │
     │                                              │
     │         (Now authenticated)                 │
     │                                              │
```

#### Implementation Notes

> **Why challenge-response:** Proving ownership of a private key requires signing a challenge. Without a unique challenge, authentication could be replayed across connections.

> **Source reference:** NIP-42 defines the protocol. nostr-rs-relay implements in `nip42.rs`. strfry handles in `relay/RelayConnection.cpp`.

---

## Challenge Generation

### Challenge Requirements

```pseudo
// Challenge must be:
// 1. Unique per connection
// 2. Unpredictable (random)
// 3. Time-limited (prevent replay)
// 4. Tied to this relay

function generate_auth_challenge(connection):
    // Generate random bytes
    random_bytes = generate_secure_random(32)

    // Encode as hex string
    challenge = bytes_to_hex(random_bytes)

    // Store challenge for this connection
    connection.auth_challenge = challenge
    connection.auth_challenge_time = get_timestamp()

    return challenge
```

#### Implementation Notes

> **Why 32 bytes:** 256 bits of entropy is more than sufficient. Shorter challenges work but provide less security margin against brute force.

> **Why store challenge time:** Challenges should expire. A challenge issued hours ago shouldn't be valid.

### Sending AUTH Challenge

```pseudo
function send_auth_challenge(connection):
    challenge = generate_auth_challenge(connection)

    // Send AUTH message with challenge
    message = ["AUTH", challenge]
    connection.send(serialize_json(message))

    connection.auth_state = AuthState.CHALLENGE_SENT

    log_debug("Auth challenge sent", {
        "connection_id": connection.id,
        "challenge": challenge
    })
```

### When to Send Challenge

```pseudo
// Option 1: Send challenge on connection
function on_connection_established(connection):
    if config.require_auth_on_connect:
        send_auth_challenge(connection)

// Option 2: Send challenge when needed
function check_auth_required(connection, operation, event = null):
    if connection.is_authenticated:
        return success()

    // Check if operation requires auth
    requires_auth = false

    if operation == "write":
        if config.require_auth_for_write:
            requires_auth = true
        if event is not null and has_tag(event.tags, "-"):
            requires_auth = true  // Protected event

    if operation == "read":
        if config.require_auth_for_read:
            requires_auth = true

    if requires_auth:
        // Send challenge if not already sent
        if connection.auth_state == AuthState.NONE:
            send_auth_challenge(connection)

        return error("auth-required: authentication required")

    return success()
```

#### Implementation Notes

> **Why lazy challenge:** Sending challenges only when needed reduces overhead for public relays. Private relays may prefer immediate challenge.

> **Source reference:** strfry sends challenge lazily. nostr-rs-relay can be configured either way.

---

## AUTH Event Validation

### AUTH Event Structure

```pseudo
// Kind 22242 event structure
{
    "id": "<event_id>",
    "pubkey": "<client_pubkey>",
    "created_at": <unix_timestamp>,
    "kind": 22242,
    "tags": [
        ["relay", "wss://relay.example.com/"],
        ["challenge", "<challenge_string>"]
    ],
    "content": "",
    "sig": "<signature>"
}
```

### Validation Steps

```pseudo
function validate_auth_event(auth_event, connection):
    // Step 1: Validate basic event structure
    result = validate_event_structure(auth_event)
    if result.is_error:
        return error("invalid: " + result.error)

    // Step 2: Verify kind
    if auth_event.kind != 22242:
        return error("invalid: auth event must be kind 22242")

    // Step 3: Verify event ID and signature
    result = validate_event_id(auth_event)
    if result.is_error:
        return error("invalid: " + result.error)

    result = validate_signature(auth_event)
    if result.is_error:
        return error("invalid: " + result.error)

    // Step 4: Verify challenge tag
    challenge_tag = find_tag(auth_event.tags, "challenge")
    if challenge_tag is null or length(challenge_tag) < 2:
        return error("invalid: missing challenge tag")

    challenge_value = challenge_tag[1]

    // Step 5: Verify challenge matches what we sent
    if challenge_value != connection.auth_challenge:
        return error("invalid: challenge mismatch")

    // Step 6: Verify challenge is not expired
    challenge_age = get_timestamp() - connection.auth_challenge_time
    if challenge_age > config.auth_challenge_timeout_seconds:
        return error("invalid: challenge expired")

    // Step 7: Verify relay tag
    relay_tag = find_tag(auth_event.tags, "relay")
    if relay_tag is null or length(relay_tag) < 2:
        return error("invalid: missing relay tag")

    relay_url = relay_tag[1]

    // Relay URL must match this relay
    if not relay_url_matches(relay_url, config.relay_url):
        return error("invalid: relay URL mismatch")

    // Step 8: Verify timestamp is recent
    event_age = abs(get_timestamp() - auth_event.created_at)
    if event_age > config.auth_timestamp_tolerance_seconds:
        return error("invalid: auth event timestamp too far from current time")

    return success(auth_event.pubkey)

function relay_url_matches(provided_url, relay_url):
    // Normalize URLs for comparison
    provided = normalize_url(provided_url)
    expected = normalize_url(relay_url)

    // Exact match
    if provided == expected:
        return true

    // Allow with or without trailing slash
    if provided.rstrip("/") == expected.rstrip("/"):
        return true

    return false

function normalize_url(url):
    // Convert to lowercase
    url = url.lower()

    // Ensure wss:// prefix
    if url.startswith("ws://"):
        url = "wss://" + url[5:]

    return url
```

#### Implementation Notes

> **Why verify relay URL:** Prevents replay attacks across relays. An AUTH event for relay A shouldn't work on relay B.

> **Why timestamp tolerance:** Allows for reasonable clock skew (typically ±10 minutes). Too strict and legitimate users fail; too loose and old auth events can be replayed.

> **Source reference:** NIP-42 specifies validation rules. nostr-rs-relay uses 10-minute tolerance. strfry configurable.

### Handling AUTH Message

```pseudo
function handle_auth_message(message, connection):
    // message = ["AUTH", signed_event]

    if length(message) < 2:
        send_ok(connection, "unknown", false, "invalid: AUTH requires signed event")
        return

    auth_event_data = message[1]

    // Parse event
    if not is_object(auth_event_data):
        send_ok(connection, "unknown", false, "invalid: AUTH event must be an object")
        return

    // Convert to event
    result = parse_event(auth_event_data)
    if result.is_error:
        send_ok(connection, auth_event_data.id or "unknown", false, result.error)
        return

    auth_event = result.value

    // Validate auth event
    result = validate_auth_event(auth_event, connection)
    if result.is_error:
        send_ok(connection, auth_event.id, false, result.error)

        // Optionally send new challenge
        if config.resend_challenge_on_failure:
            send_auth_challenge(connection)

        return

    // Authentication successful
    authenticated_pubkey = result.value
    connection.is_authenticated = true
    connection.authenticated_pubkey = authenticated_pubkey
    connection.auth_state = AuthState.AUTHENTICATED

    send_ok(connection, auth_event.id, true, "")

    log_info("Client authenticated", {
        "connection_id": connection.id,
        "pubkey": authenticated_pubkey
    })
```

---

## Authentication State Machine

### State Definition

```pseudo
enum AuthState:
    NONE = "none"                 // No authentication attempted
    CHALLENGE_SENT = "challenge_sent"  // Challenge sent, awaiting response
    AUTHENTICATED = "authenticated"     // Successfully authenticated
    FAILED = "failed"             // Authentication failed (can retry)

class ConnectionAuthState:
    state: AuthState
    challenge: string             // Current challenge (if any)
    challenge_time: timestamp     // When challenge was issued
    authenticated_pubkey: string  // Pubkey if authenticated
    auth_attempts: integer        // Number of failed attempts
```

### State Transitions

```
                    ┌──────────────────────────────────────┐
                    │                                      │
                    ▼                                      │
             ┌────────────┐                                │
             │    NONE    │                                │
             └──────┬─────┘                                │
                    │                                      │
           Send AUTH challenge                             │
                    │                                      │
                    ▼                                      │
          ┌─────────────────┐     Invalid AUTH event      │
          │ CHALLENGE_SENT  │ ────────────────────────────┘
          └────────┬────────┘           │
                   │                    │
          Valid AUTH event              │
                   │                    │ (retry allowed)
                   ▼                    │
          ┌─────────────────┐           │
          │  AUTHENTICATED  │           │
          └─────────────────┘           │
                                        │
                              ┌─────────▼─────────┐
                              │      FAILED       │
                              │  (max attempts)   │
                              └───────────────────┘
```

### State Management

```pseudo
function transition_auth_state(connection, new_state, data = null):
    old_state = connection.auth_state

    // Validate transition
    if not is_valid_transition(old_state, new_state):
        log_warning("Invalid auth state transition", {
            "from": old_state,
            "to": new_state
        })
        return false

    // Update state
    connection.auth_state = new_state

    // Handle state-specific data
    if new_state == AuthState.CHALLENGE_SENT:
        connection.auth_challenge = data.challenge
        connection.auth_challenge_time = get_timestamp()

    if new_state == AuthState.AUTHENTICATED:
        connection.authenticated_pubkey = data.pubkey

    if new_state == AuthState.FAILED:
        connection.auth_attempts += 1

    log_debug("Auth state transition", {
        "connection_id": connection.id,
        "from": old_state,
        "to": new_state
    })

    return true

function is_valid_transition(from_state, to_state):
    valid_transitions = {
        AuthState.NONE: [AuthState.CHALLENGE_SENT],
        AuthState.CHALLENGE_SENT: [
            AuthState.AUTHENTICATED,
            AuthState.FAILED,
            AuthState.CHALLENGE_SENT  // New challenge
        ],
        AuthState.FAILED: [AuthState.CHALLENGE_SENT],  // Retry
        AuthState.AUTHENTICATED: []  // Terminal state
    }

    return to_state in valid_transitions.get(from_state, [])
```

---

## Authorization Policies

### Read Authorization

```pseudo
function authorize_read(connection, filter):
    // Public relay - allow all reads
    if not config.require_auth_for_read:
        return success()

    // Check authentication
    if not connection.is_authenticated:
        return error("auth-required: authentication required for reading")

    // Check specific content restrictions

    // DMs (kind 4, 14): Only author or recipient can read
    if filter.kinds is not null:
        if 4 in filter.kinds or 14 in filter.kinds:
            return authorize_dm_read(connection, filter)

    // Private groups: Only members can read
    if config.private_groups_enabled:
        for tag_name, values in filter.tags:
            if tag_name == "h":  // Group ID tag
                return authorize_group_read(connection, values)

    return success()

function authorize_dm_read(connection, filter):
    pubkey = connection.authenticated_pubkey

    // Must be reading own DMs (sent or received)
    if filter.authors is not null:
        if pubkey in filter.authors:
            return success()

    // Or filtering by p-tag (recipient)
    if "p" in filter.tags:
        if pubkey in filter.tags["p"]:
            return success()

    return error("restricted: can only read your own DMs")
```

#### Implementation Notes

> **Why restrict DM reads:** DMs are encrypted (NIP-04, NIP-44), but the metadata (sender, recipient) is visible. Restricting reads protects this metadata.

> **Source reference:** nostr-rs-relay has `restrict_dm_reads` option. Many public relays don't restrict.

### Write Authorization

```pseudo
function authorize_write(connection, event):
    // Check authentication requirement
    if config.require_auth_for_write:
        if not connection.is_authenticated:
            return error("auth-required: authentication required for writing")

    // If authenticated, can only write own events
    if connection.is_authenticated:
        if event.pubkey != connection.authenticated_pubkey:
            return error("restricted: can only publish your own events")

    // Protected events (NIP-70): Require auth
    if has_tag(event.tags, "-"):
        if not connection.is_authenticated:
            return error("auth-required: protected events require authentication")

    // Whitelist check (private relay)
    if config.pubkey_whitelist is not null:
        if event.pubkey not in config.pubkey_whitelist:
            return error("restricted: pubkey not in whitelist")

    // Kind-specific authorization
    result = authorize_kind_specific(connection, event)
    if result.is_error:
        return result

    return success()

function authorize_kind_specific(connection, event):
    kind = event.kind

    // Kind 0 (metadata): May require auth
    if kind == 0 and config.require_auth_for_metadata:
        if not connection.is_authenticated:
            return error("auth-required: metadata requires authentication")

    // Kind 5 (deletion): Must be authenticated to delete
    if kind == 5 and config.require_auth_for_deletion:
        if not connection.is_authenticated:
            return error("auth-required: deletion requires authentication")

    // Kind 22242 (auth): Always allow (it's the auth mechanism)
    if kind == 22242:
        return success()

    return success()
```

### Role-Based Authorization

```pseudo
// For more complex relay configurations
class RoleBasedAuthorization:
    roles = {
        "admin": {
            "can_read": true,
            "can_write": true,
            "can_delete_any": true,
            "can_manage_users": true
        },
        "member": {
            "can_read": true,
            "can_write": true,
            "can_delete_any": false,
            "can_manage_users": false
        },
        "reader": {
            "can_read": true,
            "can_write": false,
            "can_delete_any": false,
            "can_manage_users": false
        }
    }

    user_roles = {}  // pubkey -> role

    function get_role(pubkey):
        return this.user_roles.get(pubkey, "reader")

    function has_permission(pubkey, permission):
        role = this.get_role(pubkey)
        role_permissions = this.roles.get(role, {})
        return role_permissions.get(permission, false)

function authorize_with_roles(connection, operation, event = null):
    if not connection.is_authenticated:
        return error("auth-required: authentication required")

    pubkey = connection.authenticated_pubkey

    if operation == "read":
        if not role_auth.has_permission(pubkey, "can_read"):
            return error("restricted: no read permission")

    if operation == "write":
        if not role_auth.has_permission(pubkey, "can_write"):
            return error("restricted: no write permission")

    if operation == "delete":
        // Check if deleting own event or has admin permission
        if event.pubkey != pubkey:
            if not role_auth.has_permission(pubkey, "can_delete_any"):
                return error("restricted: can only delete own events")

    return success()
```

---

## Protected Content Access

### NIP-70 Protected Events

```pseudo
// Protected events have a "-" tag
// They should only be visible to the author

function is_protected_event(event):
    return has_tag(event.tags, "-")

function can_access_protected_event(connection, event):
    if not is_protected_event(event):
        return true

    // Must be authenticated
    if not connection.is_authenticated:
        return false

    // Must be the author
    return connection.authenticated_pubkey == event.pubkey

// Apply to queries
function filter_protected_events(events, connection):
    if not connection.is_authenticated:
        // Remove all protected events
        return [e for e in events if not is_protected_event(e)]

    // Remove protected events not authored by this user
    pubkey = connection.authenticated_pubkey
    return [e for e in events
            if not is_protected_event(e) or e.pubkey == pubkey]
```

#### Implementation Notes

> **Why filter on read:** Protected events should not leak even through carefully crafted filters. Filtering results ensures protection.

> **Source reference:** NIP-70 defines protected events. nostr-rs-relay implements filtering.

### Private Group Access

```pseudo
// Private groups (NIP-29) have access control

function authorize_group_access(connection, group_id, operation):
    // Must be authenticated
    if not connection.is_authenticated:
        return error("auth-required: group access requires authentication")

    pubkey = connection.authenticated_pubkey

    // Check group membership
    if not is_group_member(pubkey, group_id):
        return error("restricted: not a member of this group")

    // Check operation-specific permissions
    if operation == "write":
        if is_group_muted(pubkey, group_id):
            return error("restricted: muted in this group")

    return success()

function is_group_member(pubkey, group_id):
    // Check kind 39000-39009 events for group membership
    // This is a simplification - real implementation needs to
    // track group state from admin events

    member_events = query_events({
        "kinds": [39002],  // Group members list
        "#d": [group_id]
    })

    if length(member_events) == 0:
        return false

    // Check if pubkey is in member list
    latest = member_events[0]  // Most recent
    for tag in latest.tags:
        if tag[0] == "p" and tag[1] == pubkey:
            return true

    return false
```

---

## Implementation Patterns

### Middleware Pattern

```pseudo
// Authentication as middleware in request processing

class AuthMiddleware:
    function process_request(connection, message, next):
        message_type = message[0]

        // AUTH messages don't need prior auth
        if message_type == "AUTH":
            return next(connection, message)

        // Check if auth is required for this message type
        if this.requires_auth(message_type, message):
            if not connection.is_authenticated:
                this.request_auth(connection, message)
                return  // Don't continue processing

        // Continue to next middleware/handler
        return next(connection, message)

    function requires_auth(message_type, message):
        if message_type == "EVENT":
            event = message[1]
            // Check event requirements
            if has_tag(event.tags, "-"):
                return true
            if config.require_auth_for_write:
                return true

        if message_type == "REQ":
            // Check filter requirements
            for filter in message[2:]:
                if this.filter_requires_auth(filter):
                    return true

        return false

    function request_auth(connection, message):
        // Send challenge if not already sent
        if connection.auth_state == AuthState.NONE:
            send_auth_challenge(connection)

        // Queue message for retry after auth
        connection.pending_messages.append(message)

        // Send appropriate error
        if message[0] == "EVENT":
            send_ok(connection, message[1].id, false,
                    "auth-required: authentication required")
        elif message[0] == "REQ":
            send_closed(connection, message[1],
                       "auth-required: authentication required")
```

### Retry After Authentication

```pseudo
// Process queued messages after successful auth

function on_authentication_success(connection):
    // Process any pending messages
    pending = connection.pending_messages
    connection.pending_messages = []

    for message in pending:
        handle_message(message, connection)

    log_debug("Processed pending messages after auth", {
        "count": length(pending)
    })
```

### Auth Token Caching

```pseudo
// For relays with many reconnections from same clients

class AuthTokenCache:
    // Maps pubkey -> list of valid tokens
    tokens = {}

    function create_token(pubkey, connection):
        token = {
            "pubkey": pubkey,
            "created_at": get_timestamp(),
            "expires_at": get_timestamp() + config.token_ttl_seconds,
            "connection_id": connection.id
        }

        token_id = generate_token_id()
        if pubkey not in this.tokens:
            this.tokens[pubkey] = {}
        this.tokens[pubkey][token_id] = token

        return token_id

    function validate_token(token_id, pubkey):
        if pubkey not in this.tokens:
            return null

        token = this.tokens[pubkey].get(token_id)
        if token is null:
            return null

        if get_timestamp() > token.expires_at:
            // Token expired, remove it
            delete this.tokens[pubkey][token_id]
            return null

        return token

    function cleanup_expired():
        now = get_timestamp()
        for pubkey, tokens in this.tokens.items():
            for token_id, token in tokens.items():
                if now > token.expires_at:
                    delete tokens[token_id]
```

---

## Security Considerations

### Replay Attack Prevention

```pseudo
// Challenges must be unique and time-limited

function is_challenge_valid(challenge, connection):
    // Challenge must match what we sent
    if challenge != connection.auth_challenge:
        return false

    // Challenge must not be expired
    age = get_timestamp() - connection.auth_challenge_time
    if age > config.auth_challenge_timeout_seconds:
        return false

    // Challenge must not be reused
    if challenge in used_challenges:
        return false

    return true

function mark_challenge_used(challenge):
    // Track used challenges to prevent replay
    used_challenges.add(challenge)

    // Clean old challenges periodically
    if length(used_challenges) > MAX_USED_CHALLENGES:
        clean_old_challenges()
```

### Timing Attack Mitigation

```pseudo
// Use constant-time comparison for challenge verification

function verify_challenge_constant_time(provided, expected):
    if length(provided) != length(expected):
        // Still do comparison to maintain constant time
        expected = pad_to_length(expected, length(provided))

    result = 0
    for i in range(length(provided)):
        result |= ord(provided[i]) ^ ord(expected[i])

    return result == 0
```

### Rate Limiting Authentication

```pseudo
// Prevent brute force authentication attempts

function check_auth_rate_limit(connection):
    // Track attempts by connection
    if connection.auth_attempts > config.max_auth_attempts:
        return error("rate-limited: too many authentication attempts")

    // Track attempts by IP
    ip = connection.ip_address
    if ip_auth_attempts[ip] > config.max_auth_attempts_per_ip:
        return error("rate-limited: too many authentication attempts from this IP")

    return success()

function on_auth_failure(connection):
    connection.auth_attempts += 1
    ip_auth_attempts[connection.ip_address] += 1

    // Exponential backoff
    delay = min(1000 * (2 ** connection.auth_attempts), 60000)
    connection.next_auth_allowed_at = get_timestamp_ms() + delay
```

### Secure Challenge Storage

```pseudo
// Don't expose challenge in logs or errors

function send_auth_challenge(connection):
    challenge = generate_auth_challenge(connection)

    // Store securely (not in easily accessible memory)
    connection.auth_challenge_hash = sha256(challenge)

    // Send to client
    message = ["AUTH", challenge]
    connection.send(serialize_json(message))

    // Clear original challenge from connection object
    // Only keep hash for verification

function verify_challenge_secure(provided_challenge, connection):
    provided_hash = sha256(provided_challenge)
    return constant_time_compare(provided_hash, connection.auth_challenge_hash)
```

---

## Configuration Options

```pseudo
// Authentication configuration
auth_config = {
    // Whether to require auth
    "require_auth_on_connect": false,
    "require_auth_for_read": false,
    "require_auth_for_write": false,
    "require_auth_for_metadata": false,
    "require_auth_for_deletion": true,

    // Challenge settings
    "challenge_timeout_seconds": 600,        // 10 minutes
    "auth_timestamp_tolerance_seconds": 600, // 10 minutes

    // Rate limiting
    "max_auth_attempts": 5,
    "max_auth_attempts_per_ip": 20,

    // Token caching
    "enable_token_cache": false,
    "token_ttl_seconds": 3600,               // 1 hour

    // Relay URL for validation
    "relay_url": "wss://relay.example.com",
    "relay_url_aliases": ["wss://relay.example.com/"]
}
```

---

## Summary

NIP-42 authentication provides identity verification for NOSTR connections. Key principles:

1. **Challenge uniqueness:** Every challenge must be unique and unpredictable
2. **Time limits:** Challenges expire to prevent replay attacks
3. **Relay binding:** AUTH events are bound to specific relays via the relay tag
4. **State management:** Track authentication state per connection
5. **Flexible authorization:** Separate authentication (who) from authorization (what)
6. **Rate limiting:** Prevent brute force attempts
7. **Secure comparison:** Use constant-time comparison for challenges

**Next:** [09-SEARCH.md](./09-SEARCH.md) - NIP-50 search implementation
