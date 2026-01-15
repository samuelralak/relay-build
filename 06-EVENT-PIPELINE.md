# Event Processing Pipeline

This document details the complete event processing pipeline from receipt to storage, including validation stages, policy enforcement, and storage operations.

**Related Documents:**
- [01-PROTOCOL.md](./01-PROTOCOL.md) - Event structure and signatures
- [04-DATABASE.md](./04-DATABASE.md) - Storage operations
- [07-SUBSCRIPTIONS.md](./07-SUBSCRIPTIONS.md) - Broadcasting after storage

---

## Table of Contents

1. [Pipeline Overview](#pipeline-overview)
2. [Stage 1: Structural Validation](#stage-1-structural-validation)
3. [Stage 2: Cryptographic Validation](#stage-2-cryptographic-validation)
4. [Stage 3: Temporal Validation](#stage-3-temporal-validation)
5. [Stage 4: Policy Enforcement](#stage-4-policy-enforcement)
6. [Stage 5: Content Validation](#stage-5-content-validation)
7. [Stage 6: Storage Operations](#stage-6-storage-operations)
8. [Stage 7: Post-Storage Operations](#stage-7-post-storage-operations)
9. [Error Handling and Responses](#error-handling-and-responses)
10. [Pipeline Orchestration](#pipeline-orchestration)

---

## Pipeline Overview

### Complete Pipeline Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         EVENT PROCESSING PIPELINE                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐  │
│  │ RECEIVE  │ → │ PARSE    │ → │ STRUCT   │ → │ CRYPTO   │ → │ TEMPORAL │  │
│  │ Message  │   │ JSON     │   │ Validate │   │ Validate │   │ Validate │  │
│  └──────────┘   └──────────┘   └──────────┘   └──────────┘   └──────────┘  │
│                                                      │                       │
│                                                      ▼                       │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐  │
│  │ BROADCAST│ ← │ POST-    │ ← │ STORE    │ ← │ CONTENT  │ ← │ POLICY   │  │
│  │ Event    │   │ STORAGE  │   │ Event    │   │ Validate │   │ Enforce  │  │
│  └──────────┘   └──────────┘   └──────────┘   └──────────┘   └──────────┘  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

#### Implementation Notes

> **Why this order:** The pipeline is ordered from cheapest to most expensive operations. Structural validation (simple type checks) comes before cryptographic validation (CPU-intensive signature verification), which comes before database operations (I/O-bound).

> **Source References:**
> | Implementation | File | Lines | Function/Method |
> |----------------|------|-------|-----------------|
> | nostr-rs-relay | `src/event.rs` | 89-156 | `Event::validate()` |
> | nostr-rs-relay | `src/event.rs` | 336-371 | `Event::to_canonical()` (ID computation) |
> | nostr-rs-relay | `src/event.rs` | 89-134 | Signature verification |
> | strfry | `src/RelayIngester.cpp` | 45-134 | `ingesterProcessEvent()` |
> | strfry | `src/events.cpp` | 107-113 | `verifyEventSignature()` |
> | strfry | `src/events.cpp` | 47-73 | Canonical JSON serialization |
>
> nostr-rs-relay processes in this order: parse → validate_event → check_whitelist → check_blacklist → write_event. strfry uses: parseEventMessage → verifyEventTimestamp → verifySignature → acceptEvent.

#### Stage Execution Pseudo-code

```pseudo
function process_event(raw_message, connection):
    // Stage 0: Parse JSON
    result = parse_json(raw_message)
    if result.is_error:
        return error_response("invalid: malformed JSON")

    event_data = result.value

    // Stage 1: Structural validation
    result = validate_structure(event_data)
    if result.is_error:
        return error_response(result.error)

    event = result.value

    // Stage 2: Cryptographic validation (expensive - do after cheap checks)
    result = validate_cryptography(event)
    if result.is_error:
        return error_response(result.error)

    // Stage 3: Temporal validation
    result = validate_temporal(event)
    if result.is_error:
        return error_response(result.error)

    // Stage 4: Policy enforcement
    result = enforce_policies(event, connection)
    if result.is_error:
        return error_response(result.error)

    // Stage 5: Content validation
    result = validate_content(event)
    if result.is_error:
        return error_response(result.error)

    // Stage 6: Storage
    result = store_event(event)
    if result.is_error:
        return error_response(result.error)

    // Stage 7: Post-storage operations
    perform_post_storage(event, connection)

    return success_response(event.id, result.message)
```

#### Edge Cases

| Scenario | Behavior | Note |
|----------|----------|------|
| Pipeline interruption | Return immediately with error | Don't continue to next stage |
| Database unavailable | Return "error: internal error" | Don't expose internal details |
| Timeout during crypto | Return "error: timeout" | Protect against DoS |
| Concurrent same event | One succeeds, others get "duplicate:" | Race condition handling |

---

## Stage 1: Structural Validation

### 1.1 JSON Structure Validation

```pseudo
function validate_structure(event_data):
    // Check required fields exist
    required_fields = ["id", "pubkey", "created_at", "kind", "tags", "content", "sig"]

    for field in required_fields:
        if field not in event_data:
            return error("invalid: missing required field '" + field + "'")

    // Validate field types
    if not is_string(event_data.id):
        return error("invalid: 'id' must be a string")

    if not is_string(event_data.pubkey):
        return error("invalid: 'pubkey' must be a string")

    if not is_integer(event_data.created_at):
        return error("invalid: 'created_at' must be an integer")

    if not is_integer(event_data.kind):
        return error("invalid: 'kind' must be an integer")

    if not is_array(event_data.tags):
        return error("invalid: 'tags' must be an array")

    if not is_string(event_data.content):
        return error("invalid: 'content' must be a string")

    if not is_string(event_data.sig):
        return error("invalid: 'sig' must be a string")

    // Validate string formats
    if not is_hex_string(event_data.id, 64):
        return error("invalid: 'id' must be 64 hex characters")

    if not is_hex_string(event_data.pubkey, 64):
        return error("invalid: 'pubkey' must be 64 hex characters")

    if not is_hex_string(event_data.sig, 128):
        return error("invalid: 'sig' must be 128 hex characters")

    // Validate kind range
    if event_data.kind < 0 or event_data.kind > 65535:
        return error("invalid: 'kind' must be between 0 and 65535")

    // Validate timestamp range (basic sanity check)
    if event_data.created_at < 0:
        return error("invalid: 'created_at' must be non-negative")

    // Validate tags structure
    result = validate_tags_structure(event_data.tags)
    if result.is_error:
        return result

    return success(create_event(event_data))

function is_hex_string(value, expected_length):
    if length(value) != expected_length:
        return false

    for char in value:
        if char not in "0123456789abcdef":
            return false

    return true
```

#### Implementation Notes

> **Why lowercase hex only:** NIP-01 specifies that hex strings must be lowercase. While some implementations accept uppercase and convert, strict implementations reject uppercase to enforce consistency.

> **Source reference:** nostr-rs-relay validates hex in `event.rs:is_lower_hex()`. strfry validates in `golpe/PackedEvent.cpp` with strict lowercase checks.

### 1.2 Tags Structure Validation

```pseudo
function validate_tags_structure(tags):
    for i, tag in enumerate(tags):
        // Each tag must be an array
        if not is_array(tag):
            return error("invalid: tag at index " + i + " must be an array")

        // Tag must not be empty
        if length(tag) == 0:
            return error("invalid: tag at index " + i + " cannot be empty")

        // All elements must be strings
        for j, element in enumerate(tag):
            if not is_string(element):
                return error("invalid: tag element at [" + i + "][" + j + "] must be a string")

        // Tag name (first element) must not be empty
        if length(tag[0]) == 0:
            return error("invalid: tag name at index " + i + " cannot be empty")

    return success()
```

#### Implementation Notes

> **Why check tag name length:** Empty tag names would break filtering logic. The query `#=["value"]` has no semantic meaning.

> **Source reference:** nostr-rs-relay checks `!tag.is_empty()` in validation. strfry's PackedEvent validates tag structure during packing.

### 1.3 Size Limits Validation

```pseudo
// Configuration defaults (can be overridden)
const MAX_EVENT_SIZE = 128 * 1024        // 128 KB total
const MAX_CONTENT_SIZE = 64 * 1024       // 64 KB content
const MAX_TAG_COUNT = 2000               // Maximum number of tags
const MAX_TAG_VALUE_SIZE = 1024          // Maximum size per tag value

function validate_size_limits(event_data):
    // Check total serialized size
    serialized = serialize_json(event_data)
    if length(serialized) > MAX_EVENT_SIZE:
        return error("invalid: event too large")

    // Check content size separately
    if length(event_data.content) > MAX_CONTENT_SIZE:
        return error("invalid: content too large")

    // Check tag count
    if length(event_data.tags) > MAX_TAG_COUNT:
        return error("invalid: too many tags")

    // Check individual tag values
    for tag in event_data.tags:
        for value in tag:
            if length(value) > MAX_TAG_VALUE_SIZE:
                return error("invalid: tag value too large")

    return success()
```

#### Implementation Notes

> **Why separate content limit:** Large content is more dangerous than large tags because content is often displayed directly and can cause client-side issues.

> **Source reference:** strfry limits event size to 64KB by default (`relay/maxEventSize`). nostr-rs-relay uses configurable `max_event_bytes`. The 128KB limit is common across implementations.

#### Performance Considerations

- Size checks should happen before JSON parsing if possible (check raw message length)
- For very strict relays, check size at the WebSocket layer before any processing
- Consider streaming JSON parsing for very large events to fail fast

---

## Stage 2: Cryptographic Validation

### 2.1 Event ID Verification

```pseudo
function validate_event_id(event):
    // Compute expected ID from canonical form
    computed_id = compute_event_id(event)

    // Compare with provided ID
    if event.id != computed_id:
        return error("invalid: event id does not match")

    return success()

function compute_event_id(event):
    // Create canonical JSON array
    canonical = [
        0,                    // Reserved version field
        event.pubkey,
        event.created_at,
        event.kind,
        event.tags,
        event.content
    ]

    // Serialize with canonical escaping (see 01-PROTOCOL.md)
    json_string = serialize_canonical_json(canonical)

    // UTF-8 encode
    bytes = utf8_encode(json_string)

    // SHA256 hash
    hash = sha256(bytes)

    // Return as lowercase hex
    return bytes_to_lowercase_hex(hash)
```

#### Implementation Notes

> **Why verify ID before signature:** Computing the ID is cheaper than verifying the signature. If the ID is wrong, there's no point checking the signature. Also, the signature is over the ID, so we need the correct ID anyway.

> **Source reference:** nostr-rs-relay computes ID in `event.rs:to_canonical()`. strfry uses `golpe/sha256.cpp` for ID computation.

### 2.2 Signature Verification

```pseudo
function validate_signature(event):
    // Convert event ID (message hash) from hex to bytes
    message_hash = hex_to_bytes(event.id)

    // Convert pubkey from hex to bytes (x-only public key)
    pubkey_bytes = hex_to_bytes(event.pubkey)

    // Convert signature from hex to bytes (64 bytes: R || s)
    signature_bytes = hex_to_bytes(event.sig)

    // Verify Schnorr signature (BIP-340)
    if not schnorr_verify(message_hash, pubkey_bytes, signature_bytes):
        return error("invalid: signature verification failed")

    return success()

function schnorr_verify(message, pubkey, signature):
    // BIP-340 verification algorithm
    // Using secp256k1 library

    // Parse x-only public key
    P = secp256k1_xonly_pubkey_parse(pubkey)
    if P is null:
        return false

    // Verify signature
    return secp256k1_schnorrsig_verify(signature, message, P)
```

#### Implementation Notes

> **Why Schnorr over ECDSA:** Schnorr signatures are simpler, provide better security proofs, enable batch verification, and align with Bitcoin's Taproot upgrade (BIP-340).

> **Source reference:** nostr-rs-relay uses `secp256k1::schnorr::verify()`. strfry uses the secp256k1 C library directly. Both follow BIP-340 exactly.

#### Batch Verification Optimization

```pseudo
// Collect events for batch verification
function batch_verify_signatures(events):
    messages = []
    pubkeys = []
    signatures = []

    for event in events:
        messages.append(hex_to_bytes(event.id))
        pubkeys.append(hex_to_bytes(event.pubkey))
        signatures.append(hex_to_bytes(event.sig))

    // Batch verify (faster than individual verification)
    // Returns list of booleans
    results = secp256k1_schnorrsig_verify_batch(messages, pubkeys, signatures)

    return results
```

#### Implementation Notes

> **Why batch verification:** Schnorr signatures support batch verification where verifying N signatures together is faster than N individual verifications. This is useful when processing multiple events simultaneously (e.g., initial sync).

> **Caveat:** Batch verification returns pass/fail for the entire batch. If verification fails, you must fall back to individual verification to identify which signatures failed.

#### Performance Considerations

- Signature verification is the most CPU-intensive operation
- Consider using a thread pool for parallel verification
- Batch verification can provide 2-3x speedup for bulk operations
- Cache verification results for duplicate events

#### Common Mistakes

1. **Not validating ID first:** Verifying signature with wrong message hash
2. **Accepting uppercase hex:** Some secp256k1 wrappers are case-insensitive, but inputs should be normalized
3. **Not handling malformed pubkeys:** Invalid x-coordinates should return verification failure, not crash

---

## Stage 3: Temporal Validation

### 3.1 Timestamp Validation

```pseudo
// Configuration
const MAX_FUTURE_SECONDS = 15 * 60       // 15 minutes into future
const MAX_PAST_SECONDS = 3 * 365 * 24 * 60 * 60  // 3 years into past

function validate_timestamp(event):
    current_time = get_unix_timestamp()
    event_time = event.created_at

    // Check for future events
    if event_time > current_time + MAX_FUTURE_SECONDS:
        return error("invalid: event created_at too far in the future")

    // Check for ancient events (optional, relay policy)
    if event_time < current_time - MAX_PAST_SECONDS:
        return error("invalid: event created_at too old")

    return success()
```

#### Implementation Notes

> **Why allow 15 minutes future:** Client clocks may be slightly ahead. 15 minutes provides reasonable tolerance while preventing abuse (e.g., pre-dating events to win timestamp tie-breakers).

> **Why limit past events:** Very old events are likely replays or spam. Some relays limit to 1 year, others to 3 years. This is purely relay policy.

> **Source reference:** strfry uses `relay/info/maxEventTime` for future limit. nostr-rs-relay checks in `event.rs:validate_time()`.

### 3.2 Expiration Check (NIP-40)

```pseudo
function check_expiration(event):
    // Look for expiration tag
    expiration_tag = find_tag(event.tags, "expiration")

    if expiration_tag is not null and length(expiration_tag) >= 2:
        try:
            expiration_time = parse_integer(expiration_tag[1])
            current_time = get_unix_timestamp()

            // Check if already expired
            if current_time >= expiration_time:
                return error("invalid: event has expired")
        catch:
            // Malformed expiration tag - continue processing
            // Some relays reject, others ignore
            pass

    return success()
```

#### Implementation Notes

> **Why check expiration before storage:** There's no point storing an event that has already expired. This saves database space and prevents broadcasting stale events.

> **Source reference:** nostr-rs-relay checks expiration in `db/mod.rs`. The expiration tag is ["expiration", "unix_timestamp"].

#### Edge Cases

| Scenario | Behavior | Note |
|----------|----------|------|
| No expiration tag | Accept event | Normal event without expiration |
| Malformed expiration | Relay policy | Some reject, some accept |
| Expiration = 0 | Reject (already expired) | Edge case, treat as expired |
| Expiration in past | Reject | Event has already expired |

---

## Stage 4: Policy Enforcement

### 4.1 Rate Limiting

```pseudo
// Token bucket rate limiter
class RateLimiter:
    buckets = {}  // Map of identifier -> bucket

    function allow(identifier, cost = 1):
        bucket = get_or_create_bucket(identifier)
        return bucket.consume(cost)

    function get_or_create_bucket(identifier):
        if identifier not in buckets:
            buckets[identifier] = TokenBucket(
                capacity = config.rate_limit_capacity,      // e.g., 100
                refill_rate = config.rate_limit_refill,     // e.g., 10 per second
                refill_interval = 1.0                       // seconds
            )
        return buckets[identifier]

class TokenBucket:
    function __init__(capacity, refill_rate, refill_interval):
        this.capacity = capacity
        this.tokens = capacity
        this.refill_rate = refill_rate
        this.refill_interval = refill_interval
        this.last_refill = get_timestamp()

    function consume(cost):
        refill()

        if this.tokens >= cost:
            this.tokens -= cost
            return true

        return false

    function refill():
        now = get_timestamp()
        elapsed = now - this.last_refill

        // Add tokens based on elapsed time
        tokens_to_add = (elapsed / this.refill_interval) * this.refill_rate
        this.tokens = min(this.capacity, this.tokens + tokens_to_add)
        this.last_refill = now

function check_rate_limit(event, connection):
    // Rate limit by IP address
    ip_limiter = rate_limiters.get("ip")
    if not ip_limiter.allow(connection.ip_address):
        return error("rate-limited: too many requests")

    // Rate limit by pubkey (more lenient for authenticated users)
    pubkey_limiter = rate_limiters.get("pubkey")
    if not pubkey_limiter.allow(event.pubkey):
        return error("rate-limited: too many events from this pubkey")

    return success()
```

#### Implementation Notes

> **Why token bucket:** Token bucket allows bursts while maintaining long-term rate limits. This matches typical usage patterns (bursts during activity, quiet periods).

> **Source reference:** strfry uses token bucket in `relay/RateLimit.cpp`. nostr-rs-relay implements in `rate_limit.rs`.

#### Rate Limit Strategies

```pseudo
// Different rate limits for different event types
function get_rate_limit_cost(event):
    // Kind 0 (metadata) - expensive (large, frequent updates)
    if event.kind == 0:
        return 5

    // Kind 1 (text note) - normal
    if event.kind == 1:
        return 1

    // Kind 4 (encrypted DM) - slightly higher (privacy sensitive)
    if event.kind == 4:
        return 2

    // Kind 5 (deletion) - cheap (encourage cleanup)
    if event.kind == 5:
        return 0.5

    // Ephemeral events - cheap (not stored)
    if event.kind >= 20000 and event.kind < 30000:
        return 0.5

    // Default
    return 1
```

### 4.2 Proof of Work Validation (NIP-13)

```pseudo
function check_proof_of_work(event, connection):
    required_difficulty = config.min_pow_difficulty

    // Authenticated users might have lower requirements
    if connection.is_authenticated:
        required_difficulty = config.min_pow_difficulty_authenticated

    if required_difficulty == 0:
        return success()  // PoW not required

    // Calculate event difficulty
    event_difficulty = calculate_pow_difficulty(event)

    // Verify nonce tag commitment (NIP-13)
    if not verify_pow_commitment(event, required_difficulty):
        return error("pow: invalid nonce commitment")

    if event_difficulty < required_difficulty:
        return error("pow: difficulty " + event_difficulty +
                     " is less than required " + required_difficulty)

    return success()

function calculate_pow_difficulty(event):
    // Count leading zero bits in event ID
    id_bytes = hex_to_bytes(event.id)

    leading_zeros = 0
    for byte in id_bytes:
        if byte == 0:
            leading_zeros += 8
        else:
            // Count leading zero bits in this byte
            leading_zeros += count_leading_zero_bits(byte)
            break

    return leading_zeros

function count_leading_zero_bits(byte):
    // Count how many leading bits are zero
    count = 0
    for i in range(7, -1, -1):
        if (byte >> i) & 1 == 0:
            count += 1
        else:
            break
    return count

function verify_pow_commitment(event, target_difficulty):
    // Find nonce tag
    nonce_tag = find_tag(event.tags, "nonce")

    if nonce_tag is null:
        return false  // No PoW commitment

    if length(nonce_tag) < 3:
        return false  // Malformed nonce tag

    // nonce_tag = ["nonce", nonce_value, target_difficulty]
    committed_difficulty = parse_integer(nonce_tag[2])

    // The committed difficulty must be >= required difficulty
    // This prevents reusing low-difficulty PoW for high-difficulty requirements
    return committed_difficulty >= target_difficulty
```

#### Implementation Notes

> **Why verify nonce commitment:** The nonce tag commits to a target difficulty. Without this, someone could mine for low difficulty and claim it meets any requirement. The commitment ensures the miner intended to meet the specific difficulty.

> **Source reference:** strfry validates PoW in `relay/filterCheck.cpp`. nostr-rs-relay checks in `nip13.rs`.

### 4.3 Kind Restrictions

```pseudo
function check_kind_restrictions(event, connection):
    kind = event.kind

    // Check whitelist (if configured)
    if config.kind_whitelist is not null:
        if kind not in config.kind_whitelist:
            return error("blocked: event kind " + kind + " not allowed")

    // Check blacklist
    if kind in config.kind_blacklist:
        return error("blocked: event kind " + kind + " is blocked")

    // Special handling for certain kinds

    // Kind 0 (metadata) - may require authentication
    if kind == 0 and config.require_auth_for_metadata:
        if not connection.is_authenticated:
            return error("auth-required: kind 0 requires authentication")

    // Kind 4 (DM) - may have restrictions
    if kind == 4 and config.dm_restrictions:
        return check_dm_restrictions(event, connection)

    // Protected events (NIP-70)
    if has_tag(event.tags, "-"):
        if not connection.is_authenticated:
            return error("auth-required: protected event")
        if connection.authenticated_pubkey != event.pubkey:
            return error("restricted: cannot publish protected events for others")

    return success()
```

#### Implementation Notes

> **Why kind restrictions:** Different relays serve different purposes. A DM relay might only accept kinds 4 and 14. A long-form content relay might focus on kind 30023. Restrictions help relays maintain their focus.

> **Source reference:** nostr-rs-relay has `event_kind_whitelist` and `event_kind_blacklist` in config. strfry uses `writePolicy` scripts.

### 4.4 Pubkey Restrictions

```pseudo
function check_pubkey_restrictions(event, connection):
    pubkey = event.pubkey

    // Check whitelist (if relay is private/closed)
    if config.pubkey_whitelist is not null:
        if pubkey not in config.pubkey_whitelist:
            return error("restricted: pubkey not in whitelist")

    // Check blacklist (banned users)
    if pubkey in config.pubkey_blacklist:
        return error("blocked: pubkey is blocked")

    // Web of Trust filtering (if enabled)
    if config.wot_enabled:
        if not check_wot_distance(pubkey, config.wot_max_distance):
            return error("restricted: pubkey not in web of trust")

    return success()

function check_wot_distance(pubkey, max_distance):
    // BFS from relay's anchor pubkey
    if pubkey == config.wot_anchor_pubkey:
        return true

    visited = set()
    queue = [(config.wot_anchor_pubkey, 0)]

    while queue is not empty:
        current, distance = queue.pop_front()

        if distance > max_distance:
            continue

        if current in visited:
            continue

        visited.add(current)

        // Get follows for current pubkey (kind 3 contact list)
        follows = get_follows(current)

        for follow in follows:
            if follow == pubkey:
                return true

            if distance + 1 <= max_distance:
                queue.append((follow, distance + 1))

    return false
```

#### Implementation Notes

> **Why Web of Trust:** WoT filtering is an effective spam prevention mechanism. By only accepting events from pubkeys within N hops of trusted anchors, relays can maintain quality without manual moderation.

> **Source reference:** wot-relay implements WoT filtering as its core feature. The distance check uses follow relationships from kind 3 events.

---

## Stage 5: Content Validation

### 5.1 Content Sanitization Checks

```pseudo
function validate_content(event):
    content = event.content

    // Check for null bytes (can cause issues in some systems)
    if contains_null_bytes(content):
        return error("invalid: content contains null bytes")

    // Validate UTF-8 encoding
    if not is_valid_utf8(content):
        return error("invalid: content is not valid UTF-8")

    // Check for control characters (optional, strict mode)
    if config.strict_content_validation:
        if contains_dangerous_control_chars(content):
            return error("invalid: content contains invalid control characters")

    return success()

function contains_null_bytes(content):
    return "\x00" in content

function contains_dangerous_control_chars(content):
    // Allow newline, tab, carriage return
    allowed_control = ['\n', '\r', '\t']

    for char in content:
        code = ord(char)
        // Control characters are 0x00-0x1F and 0x7F
        if (code < 0x20 or code == 0x7F) and char not in allowed_control:
            return true

    return false
```

#### Implementation Notes

> **Why check null bytes:** Null bytes can cause truncation in C-based systems and database issues. While JSON technically allows them (escaped as \u0000), they're rarely intentional.

> **Source reference:** strfry's PackedEvent format doesn't support null bytes in content. Most implementations silently handle this.

### 5.2 Kind-Specific Validation

```pseudo
function validate_kind_specific(event):
    kind = event.kind

    // Kind 0: Metadata
    if kind == 0:
        return validate_metadata_event(event)

    // Kind 3: Contact List
    if kind == 3:
        return validate_contact_list_event(event)

    // Kind 5: Deletion
    if kind == 5:
        return validate_deletion_event(event)

    // Kind 7: Reaction
    if kind == 7:
        return validate_reaction_event(event)

    // Kind 1984: Report
    if kind == 1984:
        return validate_report_event(event)

    // Kind 22242: Auth
    if kind == 22242:
        return validate_auth_event(event)

    // Kind 30023: Long-form content
    if kind == 30023:
        return validate_long_form_event(event)

    return success()

function validate_metadata_event(event):
    // Content should be valid JSON
    try:
        metadata = parse_json(event.content)
    catch:
        return error("invalid: kind 0 content must be valid JSON")

    // Should be an object
    if not is_object(metadata):
        return error("invalid: kind 0 content must be a JSON object")

    // Check known fields are correct types (optional, lenient)
    if "name" in metadata and not is_string(metadata.name):
        return error("invalid: metadata 'name' must be a string")

    if "about" in metadata and not is_string(metadata.about):
        return error("invalid: metadata 'about' must be a string")

    if "picture" in metadata and not is_string(metadata.picture):
        return error("invalid: metadata 'picture' must be a string")

    return success()

function validate_deletion_event(event):
    // Must have at least one e tag or a tag to delete
    e_tags = find_all_tags(event.tags, "e")
    a_tags = find_all_tags(event.tags, "a")

    if length(e_tags) == 0 and length(a_tags) == 0:
        return error("invalid: deletion event must reference events to delete")

    // Validate e tag format
    for tag in e_tags:
        if length(tag) < 2:
            return error("invalid: e tag must have event ID")
        if not is_hex_string(tag[1], 64):
            return error("invalid: e tag event ID must be 64 hex characters")

    // Validate a tag format
    for tag in a_tags:
        if length(tag) < 2:
            return error("invalid: a tag must have event coordinate")
        // a tag format: kind:pubkey or kind:pubkey:d-tag
        if not is_valid_event_coordinate(tag[1]):
            return error("invalid: malformed a tag coordinate")

    return success()
```

#### Implementation Notes

> **Why kind-specific validation:** Different event kinds have different requirements. Validating kind-specific rules catches malformed events early and maintains data quality.

> **Source reference:** nostr-rs-relay validates deletion events in `event.rs`. strfry validates in policy scripts.

---

## Stage 6: Storage Operations

### 6.1 Duplicate Detection

```pseudo
function check_duplicate(event):
    // Check if event ID already exists
    existing = database.query_one(
        "SELECT id FROM events WHERE id = ?",
        [event.id]
    )

    if existing is not null:
        return duplicate_result(event.id)

    return success()

function store_event(event):
    // First check for duplicate
    dup_check = check_duplicate(event)
    if dup_check.is_duplicate:
        return success_with_message(event.id, "duplicate: already have this event")

    // Handle based on event kind
    kind_class = classify_kind(event.kind)

    if kind_class == "regular":
        return store_regular_event(event)

    if kind_class == "replaceable":
        return store_replaceable_event(event)

    if kind_class == "ephemeral":
        return handle_ephemeral_event(event)

    if kind_class == "addressable":
        return store_addressable_event(event)
```

#### Implementation Notes

> **Why check duplicate first:** Returning "duplicate:" for existing events is expected behavior per NIP-01. It's not an error - the event exists, which is what the client wanted.

> **Source reference:** All implementations check duplicates first. nostr-rs-relay returns early with "duplicate:". strfry uses `checkDuplicateSaveToRejectLog()`.

### 6.2 Regular Event Storage

```pseudo
function store_regular_event(event):
    // Simple insert
    try:
        database.execute(
            """
            INSERT INTO events (id, pubkey, created_at, kind, content, sig, raw)
            VALUES (?, ?, ?, ?, ?, ?, ?)
            """,
            [event.id, event.pubkey, event.created_at, event.kind,
             event.content, event.sig, serialize_json(event)]
        )

        // Insert tags
        store_event_tags(event)

        return success_with_message(event.id, "")

    catch DatabaseError as e:
        // Handle unique constraint violation (race condition duplicate)
        if is_unique_violation(e):
            return success_with_message(event.id, "duplicate: already have this event")

        log_error("Failed to store event", e)
        return error("error: could not store event")
```

### 6.3 Replaceable Event Storage

```pseudo
function store_replaceable_event(event):
    // Check for existing event with same pubkey + kind
    existing = database.query_one(
        """
        SELECT id, created_at FROM events
        WHERE pubkey = ? AND kind = ?
        """,
        [event.pubkey, event.kind]
    )

    if existing is not null:
        // Compare timestamps
        if event.created_at < existing.created_at:
            // New event is older - reject
            return success_with_message(event.id, "duplicate: have newer event")

        if event.created_at == existing.created_at:
            // Same timestamp - use lexical ID comparison
            if event.id >= existing.id:
                // New event loses tie-breaker
                return success_with_message(event.id, "duplicate: have same timestamp")

        // New event is newer - delete old, insert new
        database.execute(
            "DELETE FROM events WHERE id = ?",
            [existing.id]
        )
        database.execute(
            "DELETE FROM event_tags WHERE event_id = ?",
            [existing.id]
        )

    // Insert new event
    return store_regular_event(event)
```

#### Implementation Notes

> **Why lowest ID wins:** When timestamps are equal, the event with the lexicographically lowest ID wins. This provides deterministic tie-breaking without relying on insertion order.

> **Source reference:** NIP-01 specifies this behavior. nostr-rs-relay implements in `db/mod.rs:store_replaceable_event()`.

### 6.4 Addressable Event Storage

```pseudo
function store_addressable_event(event):
    // Extract d-tag value
    d_tag = find_tag(event.tags, "d")
    d_value = ""  // Empty string if no d-tag
    if d_tag is not null and length(d_tag) >= 2:
        d_value = d_tag[1]

    // Check for existing event with same pubkey + kind + d-value
    existing = database.query_one(
        """
        SELECT id, created_at FROM events e
        JOIN event_tags t ON e.id = t.event_id
        WHERE e.pubkey = ? AND e.kind = ?
        AND t.tag_name = 'd' AND t.tag_value = ?
        """,
        [event.pubkey, event.kind, d_value]
    )

    // Or if storing d_value in events table:
    existing = database.query_one(
        """
        SELECT id, created_at FROM events
        WHERE pubkey = ? AND kind = ? AND d_tag = ?
        """,
        [event.pubkey, event.kind, d_value]
    )

    if existing is not null:
        // Same tie-breaking logic as replaceable events
        if event.created_at < existing.created_at:
            return success_with_message(event.id, "duplicate: have newer event")

        if event.created_at == existing.created_at:
            if event.id >= existing.id:
                return success_with_message(event.id, "duplicate: have same timestamp")

        // Delete old event
        database.execute("DELETE FROM events WHERE id = ?", [existing.id])
        database.execute("DELETE FROM event_tags WHERE event_id = ?", [existing.id])

    // Insert new event (with d_tag value for faster lookups)
    database.execute(
        """
        INSERT INTO events (id, pubkey, created_at, kind, content, sig, raw, d_tag)
        VALUES (?, ?, ?, ?, ?, ?, ?, ?)
        """,
        [event.id, event.pubkey, event.created_at, event.kind,
         event.content, event.sig, serialize_json(event), d_value]
    )

    store_event_tags(event)

    return success_with_message(event.id, "")
```

#### Implementation Notes

> **Why store d_tag in events table:** Querying addressable events is common (kind:pubkey:d lookups). Storing d_tag directly in the events table enables efficient lookups without joining to tags.

> **Source reference:** nostr-rs-relay stores `d_tag` in the events table. strfry extracts d-tag during PackedEvent creation.

### 6.5 Ephemeral Event Handling

```pseudo
function handle_ephemeral_event(event):
    // Ephemeral events (kind 20000-29999) are NOT stored
    // They are only broadcast to connected clients

    // However, we still need to track them temporarily
    // to prevent replay attacks within a session

    if event.id in ephemeral_seen_cache:
        return success_with_message(event.id, "duplicate: already processed")

    // Add to short-term cache (expires in minutes)
    ephemeral_seen_cache.set(event.id, true, ttl=300)  // 5 minute TTL

    // Mark for broadcast without storage
    return success_with_message(event.id, "ephemeral: not stored")
```

#### Implementation Notes

> **Why cache ephemeral events:** Without caching, a client could replay the same ephemeral event repeatedly. The cache prevents this while not requiring permanent storage.

> **Source reference:** strfry tracks ephemeral events in memory. nostr-rs-relay handles them in the broadcast path only.

### 6.6 Tag Storage

```pseudo
function store_event_tags(event):
    for tag in event.tags:
        // Only index single-letter tags
        tag_name = tag[0]
        if length(tag_name) != 1:
            continue

        // Only index first value
        if length(tag) < 2:
            continue

        tag_value = tag[1]

        // Truncate very long values
        if length(tag_value) > MAX_TAG_VALUE_SIZE:
            tag_value = substring(tag_value, 0, MAX_TAG_VALUE_SIZE)

        database.execute(
            """
            INSERT INTO event_tags (event_id, tag_name, tag_value, created_at, kind)
            VALUES (?, ?, ?, ?, ?)
            """,
            [event.id, tag_name, tag_value, event.created_at, event.kind]
        )
```

---

## Stage 7: Post-Storage Operations

### 7.1 Deletion Processing

```pseudo
function process_deletion_event(event):
    // Only kind 5 events trigger deletion
    if event.kind != 5:
        return

    // Process e-tag deletions
    e_tags = find_all_tags(event.tags, "e")
    for tag in e_tags:
        event_id_to_delete = tag[1]
        delete_event_if_owned(event_id_to_delete, event.pubkey)

    // Process a-tag deletions (addressable events)
    a_tags = find_all_tags(event.tags, "a")
    for tag in a_tags:
        coordinate = parse_event_coordinate(tag[1])
        delete_addressable_if_owned(coordinate, event.pubkey)

function delete_event_if_owned(event_id, requester_pubkey):
    // Verify ownership before deleting
    existing = database.query_one(
        "SELECT pubkey FROM events WHERE id = ?",
        [event_id]
    )

    if existing is null:
        return  // Already deleted or never existed

    if existing.pubkey != requester_pubkey:
        return  // Can only delete own events

    // Soft delete (hide) or hard delete based on config
    if config.soft_delete:
        database.execute(
            "UPDATE events SET hidden = true WHERE id = ?",
            [event_id]
        )
    else:
        database.execute(
            "DELETE FROM events WHERE id = ?",
            [event_id]
        )
        database.execute(
            "DELETE FROM event_tags WHERE event_id = ?",
            [event_id]
        )
```

#### Implementation Notes

> **Why soft delete:** Soft delete (marking hidden) preserves the event for audit purposes and prevents re-acceptance of the same event ID. Hard delete is simpler but may allow replay.

> **Source reference:** nostr-rs-relay uses `hidden` flag. strfry performs hard deletes.

### 7.2 Event Broadcasting

```pseudo
function broadcast_event(event, source_connection):
    // Get all active subscriptions that match this event
    matching_subscriptions = subscription_manager.find_matching(event)

    // Group by connection for efficient sending
    connections_to_notify = {}
    for sub in matching_subscriptions:
        conn = sub.connection
        if conn.id not in connections_to_notify:
            connections_to_notify[conn.id] = {
                "connection": conn,
                "subscription_ids": []
            }
        connections_to_notify[conn.id].subscription_ids.append(sub.id)

    // Send to each connection
    for conn_data in connections_to_notify.values():
        conn = conn_data.connection

        // Skip source connection (they already know about this event)
        if conn.id == source_connection.id:
            continue

        // Send EVENT message for each matching subscription
        for sub_id in conn_data.subscription_ids:
            message = ["EVENT", sub_id, event.to_json()]
            conn.send(serialize_json(message))
```

#### Implementation Notes

> **Why skip source connection:** The client that submitted the event already knows about it. Sending it back would be wasteful and could confuse some clients.

> **Source reference:** strfry batches broadcasts in `SendEventToBatch`. nostr-rs-relay uses channels for broadcast distribution.

### 7.3 Metrics and Logging

```pseudo
function record_metrics(event, processing_time, result):
    // Increment event counter
    metrics.increment("events_processed_total", labels={
        "kind": event.kind,
        "result": result.status
    })

    // Record processing time
    metrics.observe("event_processing_seconds", processing_time, labels={
        "kind": event.kind
    })

    // Record event size
    metrics.observe("event_size_bytes", length(serialize_json(event)))

    // Log for debugging (at appropriate level)
    if result.is_error:
        log_warning("Event rejected", {
            "event_id": event.id,
            "kind": event.kind,
            "error": result.error
        })
    else if config.verbose_logging:
        log_debug("Event accepted", {
            "event_id": event.id,
            "kind": event.kind
        })
```

---

## Error Handling and Responses

### OK Message Response Formation

```pseudo
function create_ok_response(event_id, accepted, message = ""):
    // Format: ["OK", event_id, accepted, message]
    return ["OK", event_id, accepted, message]

// Standard message prefixes (per NIP-01)
PREFIXES = {
    "duplicate": "duplicate:",      // Event already exists
    "pow": "pow:",                  // Proof of work issue
    "blocked": "blocked:",          // Blocked by policy
    "rate_limited": "rate-limited:", // Rate limit exceeded
    "invalid": "invalid:",          // Validation failed
    "restricted": "restricted:",    // Requires authorization
    "error": "error:",              // Internal error
    "mute": "mute:"                 // Event muted/filtered
}

function error_response(message):
    // Extract prefix from message (e.g., "invalid: bad signature")
    // The message should already include the prefix
    return create_ok_response(event_id, false, message)

function success_response(event_id, message = ""):
    return create_ok_response(event_id, true, message)
```

#### Implementation Notes

> **Why standardized prefixes:** Clients can programmatically handle errors based on prefix. "rate-limited:" might trigger backoff, "pow:" might trigger mining, "auth-required:" might trigger authentication flow.

> **Source reference:** NIP-01 defines these prefixes. All major implementations use them consistently.

### Error Response Examples

| Scenario | Response |
|----------|----------|
| Event accepted | `["OK", "abc...", true, ""]` |
| Duplicate event | `["OK", "abc...", true, "duplicate: already have this event"]` |
| Invalid ID | `["OK", "abc...", false, "invalid: event id does not match"]` |
| Bad signature | `["OK", "abc...", false, "invalid: signature verification failed"]` |
| Rate limited | `["OK", "abc...", false, "rate-limited: slow down"]` |
| Not in whitelist | `["OK", "abc...", false, "restricted: pubkey not in whitelist"]` |
| Auth required | `["OK", "abc...", false, "auth-required: authentication required"]` |
| Internal error | `["OK", "abc...", false, "error: internal error"]` |

---

## Pipeline Orchestration

### Complete Pipeline Function

```pseudo
class EventPipeline:
    function __init__(config, database, subscription_manager, rate_limiter):
        this.config = config
        this.database = database
        this.subscription_manager = subscription_manager
        this.rate_limiter = rate_limiter

    function process(raw_event_data, connection):
        start_time = get_timestamp()
        event = null

        try:
            // Stage 1: Structural validation
            result = this.validate_structure(raw_event_data)
            if result.is_error:
                return this.respond(null, false, result.error, start_time)
            event = result.value

            // Stage 2: Cryptographic validation
            result = this.validate_cryptography(event)
            if result.is_error:
                return this.respond(event, false, result.error, start_time)

            // Stage 3: Temporal validation
            result = this.validate_temporal(event)
            if result.is_error:
                return this.respond(event, false, result.error, start_time)

            // Stage 4: Policy enforcement
            result = this.enforce_policies(event, connection)
            if result.is_error:
                return this.respond(event, false, result.error, start_time)

            // Stage 5: Content validation
            result = this.validate_content(event)
            if result.is_error:
                return this.respond(event, false, result.error, start_time)

            // Stage 6: Storage
            result = this.store(event)
            if result.is_error:
                return this.respond(event, false, result.error, start_time)

            // Stage 7: Post-storage (async, don't wait)
            this.post_storage_async(event, connection)

            return this.respond(event, true, result.message, start_time)

        catch Exception as e:
            log_error("Pipeline error", e)
            event_id = event.id if event else "unknown"
            return this.respond_error(event_id, "error: internal error", start_time)

    function respond(event, accepted, message, start_time):
        event_id = event.id if event else "unknown"

        // Record metrics
        processing_time = get_timestamp() - start_time
        record_metrics(event, processing_time, accepted, message)

        // Create response
        return create_ok_response(event_id, accepted, message)

    function respond_error(event_id, message, start_time):
        processing_time = get_timestamp() - start_time
        metrics.increment("pipeline_errors_total")
        return create_ok_response(event_id, false, message)
```

### Pipeline with Timeout Protection

```pseudo
function process_with_timeout(raw_event_data, connection, timeout_ms = 5000):
    // Wrap pipeline in timeout to prevent DoS
    try:
        result = execute_with_timeout(
            lambda: pipeline.process(raw_event_data, connection),
            timeout_ms
        )
        return result
    catch TimeoutError:
        // Extract event ID if possible for response
        try:
            parsed = parse_json(raw_event_data)
            event_id = parsed.id
        catch:
            event_id = "unknown"

        return create_ok_response(event_id, false, "error: processing timeout")
```

#### Implementation Notes

> **Why timeout protection:** A maliciously crafted event could cause CPU-intensive operations (signature verification with crafted data, complex JSON parsing). Timeouts prevent individual events from blocking the server.

> **Source reference:** strfry uses timeouts in various stages. nostr-rs-relay has configurable timeouts for database operations.

### Concurrent Pipeline Processing

```pseudo
// For high-throughput scenarios, process multiple events concurrently
class ConcurrentPipeline:
    function __init__(pipeline, max_concurrent = 100):
        this.pipeline = pipeline
        this.semaphore = Semaphore(max_concurrent)
        this.executor = ThreadPoolExecutor(max_workers = max_concurrent)

    async function process_batch(events, connection):
        futures = []

        for event in events:
            future = this.executor.submit(
                this.process_one, event, connection
            )
            futures.append(future)

        // Wait for all to complete
        results = []
        for future in futures:
            results.append(future.result())

        return results

    function process_one(event, connection):
        this.semaphore.acquire()
        try:
            return this.pipeline.process(event, connection)
        finally:
            this.semaphore.release()
```

---

## Summary

The event processing pipeline is the core of a NOSTR relay. Key principles:

1. **Order by cost:** Cheap checks first, expensive checks later
2. **Fail fast:** Return immediately on any error
3. **Standard responses:** Use NIP-01 OK message prefixes
4. **Protect resources:** Rate limiting, timeouts, size limits
5. **Handle duplicates gracefully:** Return success with "duplicate:" message
6. **Kind-aware storage:** Different handling for regular, replaceable, ephemeral, addressable
7. **Async post-processing:** Don't block response for broadcasting

**Next:** [07-SUBSCRIPTIONS.md](./07-SUBSCRIPTIONS.md) - Managing client subscriptions and event matching
