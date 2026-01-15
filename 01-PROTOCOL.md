# 01 - Core Protocol

This document covers the fundamental building blocks of the NOSTR protocol: events, signatures, kinds, and tags.

---

## Table of Contents

1. [Event Structure](#1-event-structure)
2. [Event ID Calculation](#2-event-id-calculation)
3. [Signature Verification](#3-signature-verification)
4. [Event Kinds](#4-event-kinds)
5. [Tags](#5-tags)
6. [Complete Event Validation](#6-complete-event-validation)

---

## 1. Event Structure

An event is the fundamental data unit in NOSTR. Every piece of content - posts, profiles, reactions, follows - is an event.

### 1.1 Event Fields

```pseudo
Event {
    id:         String[64]      // 32-byte SHA256 hash, lowercase hex
    pubkey:     String[64]      // 32-byte public key, lowercase hex
    created_at: Integer         // Unix timestamp in seconds
    kind:       Integer         // Event type (0-65535)
    tags:       Array[Array]    // Array of tag arrays
    content:    String          // Event payload
    sig:        String[128]     // 64-byte Schnorr signature, lowercase hex
}
```

#### Implementation Notes

> **Why these specific sizes:**
> - `id` and `pubkey` are 32 bytes = 64 hex characters (SHA256 output and secp256k1 x-coordinate)
> - `sig` is 64 bytes = 128 hex characters (Schnorr signature format per BIP-340)
> - All hex strings MUST be lowercase (per NIP-01)

> **Source reference:** `nips:01.md` - "Events are the only object type" section

#### Edge Cases

| Case | Behavior | Note |
|------|----------|------|
| Uppercase hex in id/pubkey/sig | Reject | Must be lowercase |
| id length != 64 | Reject | "invalid: bad event id" |
| pubkey length != 64 | Reject | "invalid: bad pubkey" |
| sig length != 128 | Reject | "invalid: bad signature" |
| created_at negative | Reject | Must be positive integer |
| created_at as float | Reject | Must be integer, not float |
| kind > 65535 | Reject | Kind must fit in u16 |
| tags not array | Reject | "invalid: tags must be array" |
| content not string | Reject | "invalid: content must be string" |

#### Common Mistakes

1. **Accepting uppercase hex** - Some clients may send uppercase; always normalize or reject
2. **Using float for created_at** - JavaScript `Date.now()` returns milliseconds; divide by 1000
3. **Not validating tag structure** - Each tag must be an array of strings (not mixed types)

---

## 2. Event ID Calculation

The event ID is a SHA256 hash of the canonical JSON serialization. This is the most critical function to implement correctly.

### 2.1 Canonical Serialization

```pseudo
function serialize_event_canonical(event):
    // Step 1: Create the canonical array structure
    // The leading 0 is reserved for future versioning
    canonical_array = [
        0,                      // Constant, reserved for future use
        event.pubkey,           // 64-char lowercase hex string
        event.created_at,       // Integer (not string, not float)
        event.kind,             // Integer
        event.tags,             // Array of arrays of strings
        event.content           // String
    ]

    // Step 2: Serialize to JSON with specific rules
    json_string = json_serialize(canonical_array, {
        whitespace: false,      // No spaces, no newlines
        encoding: "UTF-8",      // UTF-8 without BOM
        escape_required: true   // Must escape specific characters
    })

    return json_string
```

#### Implementation Notes

> **Why the leading zero:** The `0` at position 0 is reserved for potential future protocol versioning. If the protocol changes how events are serialized, this number could change to `1`, etc. Currently always `0`.

> **Source reference:** `nips:01.md` - "To obtain the event.id, we sha256 the serialized event"

> **Source reference:** `nostr-rs-relay:src/event.rs:to_canonical()` - Rust implementation

### 2.2 JSON Escape Sequences

**Required escape sequences (7 total):**

| Character | Hex Code | Escape To | Notes |
|-----------|----------|-----------|-------|
| Line feed | `0x0A` | `\n` | Newline |
| Double quote | `0x22` | `\"` | Quote inside string |
| Backslash | `0x5C` | `\\` | Literal backslash |
| Carriage return | `0x0D` | `\r` | Windows line ending |
| Tab | `0x09` | `\t` | Tab character |
| Backspace | `0x08` | `\b` | Backspace |
| Form feed | `0x0C` | `\f` | Form feed |

```pseudo
function escape_json_string(str):
    result = ""
    for char in str:
        switch char:
            case '\n' (0x0A): result += "\\n"
            case '"'  (0x22): result += "\\\""
            case '\\' (0x5C): result += "\\\\"
            case '\r' (0x0D): result += "\\r"
            case '\t' (0x09): result += "\\t"
            case '\b' (0x08): result += "\\b"
            case '\f' (0x0C): result += "\\f"
            default:          result += char
    return result
```

#### Implementation Notes

> **NIP-01 Exact Quote:** "The following characters MUST be escaped in the content field, and only those: [line break → \n, double quote → \", backslash → \\, carriage return → \r, tab → \t, backspace → \b, form feed → \f]"

> **CRITICAL - Only `content` field:** Only the `content` field requires escape processing. Other string fields (`id`, `pubkey`, `sig`) are hex-encoded and contain only `[0-9a-f]`. Tag values may contain arbitrary strings and need the same escaping as `content`.

> **Why these specific escapes:** JSON specification requires certain characters be escaped. However, Unicode escapes like `\u0000` are NOT required - you can include raw UTF-8 characters directly. Only the 7 characters above MUST be escaped.

> **Critical detail:** Do NOT escape characters that don't require escaping. Adding extra escapes (like `\/` for forward slash) will produce a different hash and break signature verification.

> **Source reference:** `nips:01.md` - "The serialization is done over the UTF-8 JSON-serialized string"

> **Source reference:** `nostr-rs-relay:src/event.rs:336-371` - canonical serialization implementation

#### Edge Cases

| Case | Behavior | Note |
|------|----------|------|
| Unicode characters (emoji, CJK) | Include as-is | Do NOT escape to `\uXXXX` |
| Forward slash `/` | Include as-is | Do NOT escape to `\/` |
| Control characters 0x00-0x1F | Escape to `\uXXXX` | Only if not in the 7 above |
| Null byte 0x00 | Reject or escape | Consider rejecting events with null bytes |

### 2.3 Computing the Event ID

```pseudo
function compute_event_id(event):
    // Step 1: Serialize to canonical JSON
    canonical_json = serialize_event_canonical(event)

    // Step 2: Encode to UTF-8 bytes
    utf8_bytes = encode_utf8(canonical_json)

    // Step 3: Compute SHA256 hash
    hash_bytes = sha256(utf8_bytes)  // Returns 32 bytes

    // Step 4: Convert to lowercase hex string
    event_id = bytes_to_lowercase_hex(hash_bytes)  // Returns 64 chars

    return event_id
```

#### Implementation Notes

> **UTF-8 encoding:** Ensure your JSON serializer outputs UTF-8 without a BOM (Byte Order Mark). Some serializers add a BOM by default, which will break the hash.

> **Lowercase hex:** The output MUST be lowercase hex. Using uppercase will produce a valid-looking ID that won't match.

#### Common Mistakes

1. **Adding whitespace** - `[0, "pubkey", ...]` not `[ 0, "pubkey", ... ]`
2. **Sorting object keys** - Tags are arrays, not objects; don't sort them
3. **Float timestamps** - `1704067200` not `1704067200.0`
4. **Unicode normalization** - Do NOT normalize Unicode; preserve original bytes
5. **BOM in output** - Ensure no `\xEF\xBB\xBF` prefix

### 2.4 Verification Example

```pseudo
// Test vector from NIP-01
test_event = {
    pubkey: "...",
    created_at: 1234567890,
    kind: 1,
    tags: [],
    content: "hello"
}

// Expected canonical form (no whitespace):
// [0,"<pubkey>",1234567890,1,[],"hello"]

// SHA256 of this string = event.id
```

#### Performance Considerations

- **Caching:** The canonical JSON can be cached alongside the event for re-verification
- **Batch hashing:** Some crypto libraries support batch SHA256 for multiple events
- **Avoid re-serialization:** If you receive raw JSON, extract the canonical form directly rather than parsing and re-serializing

---

## 3. Signature Verification

NOSTR uses Schnorr signatures over the secp256k1 curve, as specified in BIP-340.

### 3.1 Signature Verification Flow

```pseudo
function verify_event_signature(event):
    // Step 1: Compute expected event ID
    computed_id = compute_event_id(event)

    // Step 2: Compare with provided ID
    if computed_id != event.id:
        return {
            valid: false,
            error: "invalid: event id does not match"
        }

    // Step 3: Decode hex values to bytes
    message = hex_to_bytes(event.id)       // 32 bytes
    signature = hex_to_bytes(event.sig)    // 64 bytes
    pubkey = hex_to_bytes(event.pubkey)    // 32 bytes

    // Step 4: Verify Schnorr signature (BIP-340)
    is_valid = schnorr_verify(
        public_key: pubkey,
        message: message,
        signature: signature
    )

    if not is_valid:
        return {
            valid: false,
            error: "invalid: bad signature"
        }

    return {valid: true}
```

#### Implementation Notes

> **BIP-340 specifics:**
> - Public keys are 32 bytes (x-coordinate only, y is implicitly even)
> - Signatures are 64 bytes (r: 32 bytes, s: 32 bytes)
> - Message is the 32-byte event ID (already a SHA256 hash)
> - No additional hashing is done - the event ID IS the message

> **Source reference:** `nostr-rs-relay:src/event.rs:verify_signature()` - Uses secp256k1 crate

> **Source reference:** `strfry:src/events.cpp:parseAndVerifyEvent()` - Uses libsecp256k1

### 3.2 Error Handling

```pseudo
function verify_with_detailed_errors(event):
    // Distinguish between ID mismatch and signature failure
    // This helps clients debug issues

    computed_id = compute_event_id(event)

    if computed_id != event.id:
        // ID doesn't match - likely serialization issue
        return {
            valid: false,
            error: "invalid: event id does not match",
            details: {
                provided_id: event.id,
                computed_id: computed_id
            }
        }

    try:
        is_valid = schnorr_verify(pubkey, message, signature)
        if not is_valid:
            return {
                valid: false,
                error: "invalid: signature verification failed"
            }
    catch crypto_error:
        return {
            valid: false,
            error: "invalid: malformed cryptographic data"
        }

    return {valid: true}
```

#### Implementation Notes

> **Why distinguish errors:** "event id does not match" usually indicates a serialization bug in the client. "signature verification failed" indicates the event was tampered with or signed incorrectly. Different errors help developers debug.

> **Source reference:** `nostr-rs-relay:src/event.rs` - Returns different error types for ID vs signature failures

#### Edge Cases

| Case | Behavior | Note |
|------|----------|------|
| Invalid hex in pubkey | Return error | "invalid: malformed pubkey" |
| Invalid hex in sig | Return error | "invalid: malformed signature" |
| Pubkey not on curve | Return error | "invalid: pubkey not valid" |
| Signature (r,s) out of range | Return error | "invalid: signature not valid" |

#### Performance Considerations

- **Batch verification:** libsecp256k1 supports batch verification for ~2x speedup
- **Early rejection:** Check ID match before expensive signature verification
- **Caching:** Consider caching verified event IDs to skip re-verification
- **Hardware acceleration:** Some CPUs have SHA256 instructions (SHA-NI)

---

## 4. Event Kinds

Event kinds classify events and determine their storage behavior.

### 4.1 Kind Classification

```pseudo
function classify_kind(kind):
    // Regular events: stored indefinitely, all versions kept
    if is_regular_kind(kind):
        return "regular"

    // Replaceable events: only latest per (pubkey, kind) kept
    if is_replaceable_kind(kind):
        return "replaceable"

    // Ephemeral events: never stored, only broadcast
    if is_ephemeral_kind(kind):
        return "ephemeral"

    // Addressable events: only latest per (pubkey, kind, d-tag) kept
    if is_addressable_kind(kind):
        return "addressable"

    return "unknown"

function is_regular_kind(kind):
    return (kind >= 1000 AND kind < 10000) OR
           (kind >= 4 AND kind < 45) OR
           kind == 1 OR
           kind == 2

function is_replaceable_kind(kind):
    // Per NIP-01: replaceable = 10000-19999, 0, or 3
    return (kind >= 10000 AND kind < 20000) OR
           kind == 0 OR
           kind == 3

function is_ephemeral_kind(kind):
    return kind >= 20000 AND kind < 30000

function is_addressable_kind(kind):
    return kind >= 30000 AND kind < 40000
```

#### Implementation Notes

> **Why these ranges:** The ranges were chosen to provide clear boundaries:
> - Low numbers (0-9999) for original event types
> - 10000-19999 for replaceable (10K = "replaceable marker")
> - 20000-29999 for ephemeral (20K = "ephemeral marker")
> - 30000-39999 for addressable (30K = "addressable marker")

> **Source reference:** `nips:01.md` - "Event Kinds" section

> **Source reference:** `strfry:src/events.h:isReplaceableKind()` - C++ implementation

### 4.2 Replaceable Event Logic

```pseudo
function handle_replaceable_event(event, db):
    // For kinds 0, 3, or 10000-19999
    // Keep only the latest event per (pubkey, kind)

    existing = db.query_one({
        pubkey: event.pubkey,
        kind: event.kind
    })

    if existing:
        if existing.created_at > event.created_at:
            // Existing is newer, reject incoming
            return {
                stored: false,
                reason: "duplicate: have newer version"
            }

        if existing.created_at == event.created_at:
            // Same timestamp - use event ID as tiebreaker
            // Keep the one with LOWER (lexically first) ID
            if existing.id < event.id:
                return {
                    stored: false,
                    reason: "duplicate: have event with lower id"
                }

        // Incoming is newer, delete existing
        db.delete(existing)

    // Store the new event
    db.insert(event)
    return {stored: true}
```

#### Implementation Notes

> **Timestamp tie-breaking:** When two replaceable events have the same `created_at`, the one with the lexicographically LOWER event ID wins. This ensures deterministic behavior across relays.

> **Source reference:** `nips:01.md` - "in case of replaceable events with the same timestamp, the event with the lowest id (first in lexical order) should be retained"

> **Source reference:** `nostr-rs-relay:src/repo/sqlite.rs` - Check-before-insert pattern

#### Edge Cases

| Case | Behavior | Note |
|------|----------|------|
| Same timestamp, different IDs | Keep lower ID | Lexical comparison |
| Future timestamp | May reject | Depending on policy |
| Very old timestamp | May reject | Depending on policy |
| Concurrent inserts | Use transaction | Prevent race conditions |

### 4.3 Addressable Event Logic

```pseudo
function handle_addressable_event(event, db):
    // For kinds 30000-39999
    // Keep only the latest event per (pubkey, kind, d-tag)

    // Extract d-tag value (empty string if no d-tag)
    d_tag_value = ""
    for tag in event.tags:
        if tag[0] == "d" AND len(tag) >= 2:
            d_tag_value = tag[1]
            break

    existing = db.query_one({
        pubkey: event.pubkey,
        kind: event.kind,
        d_tag: d_tag_value
    })

    if existing:
        if existing.created_at > event.created_at:
            return {
                stored: false,
                reason: "duplicate: have newer version"
            }

        if existing.created_at == event.created_at:
            if existing.id < event.id:
                return {
                    stored: false,
                    reason: "duplicate: have event with lower id"
                }

        db.delete(existing)

    db.insert(event)
    return {stored: true}
```

#### Implementation Notes

> **Empty d-tag:** If an addressable event has no `d` tag, treat it as having an empty string `""` for the d-tag value. This is still a valid addressable event.

> **d-tag with empty value:** `["d", ""]` is valid and matches no d-tag at all (both are empty string).

> **Source reference:** `strfry:src/events.cpp` - Uses virtual d-tag prepending for replaceable kinds

#### Edge Cases

| Case | Behavior | Note |
|------|----------|------|
| No d-tag | Use empty string "" | Still addressable |
| Multiple d-tags | Use first one | Per NIP spec |
| d-tag with empty value | Use empty string | `["d", ""]` = `""` |
| d-tag as first tag element | Extract tag[1] | tag[0] is always "d" |

### 4.4 Ephemeral Event Handling

```pseudo
function handle_ephemeral_event(event):
    // For kinds 20000-29999
    // NEVER store in database
    // Only broadcast to active subscribers

    // Optionally validate event (signature, etc.)
    if not validate_event(event):
        return {error: "invalid event"}

    // Broadcast to matching subscriptions
    broadcast_to_subscribers(event)

    // Return success but indicate not stored
    return {
        stored: false,
        broadcast: true,
        reason: "ephemeral event broadcast only"
    }
```

#### Implementation Notes

> **Temporary storage:** Some relays (like strfry) temporarily store ephemeral events for a short period (e.g., 5 minutes) to enable sync protocols like Negentropy. The events are then deleted by a background cleanup process.

> **Source reference:** `strfry:strfry.conf` - `ephemeralEventsLifetimeSeconds: 300`

> **Source reference:** `nostr-rs-relay:src/event.rs:is_ephemeral()` - Check function

#### Edge Cases

| Case | Behavior | Note |
|------|----------|------|
| Ephemeral with no subscribers | Silently discard | Still return OK |
| Old ephemeral event | May reject | Some relays reject >60s old |
| Querying ephemeral events | Return nothing | Not in database |

### 4.5 Common Event Kinds Reference

```pseudo
CommonKinds = {
    // Replaceable
    0:     "user_metadata",       // Profile (JSON content)
    3:     "follow_list",         // Contacts
    10002: "relay_list_metadata", // User's relays (NIP-65)

    // Regular
    1:     "short_text_note",     // Twitter-like post
    4:     "encrypted_dm",        // DM (deprecated, use NIP-17)
    40:    "channel_create",      // NIP-28 channel creation
    41:    "channel_metadata",    // NIP-28 channel metadata (regular, but see NIP-28 for replacement rules)
    42:    "channel_message",     // NIP-28 channel message
    5:     "deletion",            // Delete request (NIP-09)
    6:     "repost",              // Repost kind:1
    7:     "reaction",            // Like/emoji (NIP-25)
    16:    "generic_repost",      // Repost any kind
    1984:  "report",              // Report abuse (NIP-56)
    9735:  "zap",                 // Lightning zap receipt

    // Ephemeral
    22242: "auth",                // NIP-42 authentication

    // Addressable
    30023: "article",             // Long-form content
    30024: "draft_article",       // Draft article
}
```

#### Implementation Notes

> **Kind 4 deprecation:** NIP-04 encrypted DMs (kind 4) are deprecated due to metadata leakage. NIP-17 (gift-wrapped DMs using kind 14, 1059) is the recommended replacement.

> **Source reference:** `nips:01.md` - Kind list in README

---

## 5. Tags

Tags attach metadata to events and enable filtering/querying.

### 5.1 Tag Structure

```pseudo
// A tag is an array of strings
Tag = [tag_name, value1, value2, ...]

// Examples:
["e", "event_id_hex", "relay_url", "marker"]       // Event reference
["p", "pubkey_hex", "relay_url"]                    // Pubkey reference
["a", "30023:pubkey:d-value", "relay_url"]         // Addressable reference
["d", "identifier"]                                 // Addressable event ID
["t", "hashtag"]                                    // Hashtag
["nonce", "12345", "20"]                           // Proof of work
["expiration", "1704067200"]                       // Event expiration
["client", "my-app"]                               // Client identification
```

#### Implementation Notes

> **Tag structure:**
> - `tag[0]` is always the tag name (single letter for indexable tags)
> - `tag[1]` is the primary value (indexed by relays)
> - `tag[2+]` are additional values (NOT indexed)

> **Source reference:** `nips:01.md` - "Tags" section

### 5.2 Indexable Tags

```pseudo
// Only single-letter tags (a-zA-Z) are indexed by relays
function is_indexable_tag(tag_name):
    return len(tag_name) == 1 AND
           ((tag_name >= 'a' AND tag_name <= 'z') OR
            (tag_name >= 'A' AND tag_name <= 'Z'))

// Examples of indexable tags:
"e" - event reference
"p" - pubkey reference
"a" - addressable event reference
"d" - addressable event identifier
"t" - hashtag
"r" - relay reference
"g" - geohash

// Non-indexable tags (multi-character):
"client"     - client name
"subject"    - message subject
"nonce"      - proof of work (wait, this IS indexed... only "nonce"?)
"expiration" - not indexed, just for filtering
```

#### Implementation Notes

> **Index limitation:** Only the FIRST value (`tag[1]`) of an indexable tag is indexed. Multi-value tags still work, but only the first value is queryable via filters.

> **Source reference:** `nips:01.md` - "single-letter (or legacy) tag names" section

> **Source reference:** `strfry:src/PackedEvent.h` - Tag indexing with 255-byte limit

### 5.3 Tag Extraction

```pseudo
function extract_indexed_tags(event):
    indexed_tags = []

    for tag in event.tags:
        // Must have at least 2 elements
        if len(tag) < 2:
            continue

        tag_name = tag[0]
        tag_value = tag[1]

        // Only index single-letter tags
        if not is_indexable_tag(tag_name):
            continue

        // Some implementations limit tag value size
        // strfry: 255 bytes max
        if len(tag_value) > MAX_TAG_VALUE_SIZE:
            continue

        indexed_tags.append({
            name: tag_name,
            value: tag_value,
            // Denormalize for efficient querying
            created_at: event.created_at,
            kind: event.kind
        })

    return indexed_tags
```

#### Implementation Notes

> **Tag value limits:** strfry limits indexed tag values to 255 bytes due to its PackedEvent format. Other implementations may have different limits or none at all.

> **Denormalization:** Storing `created_at` and `kind` with each tag enables covering indexes that don't need to join back to the events table.

> **Source reference:** `nostr-rs-relay:src/repo/sqlite.rs` - Tag table with denormalized fields

### 5.4 Standard Tag Types

```pseudo
StandardTags = {
    // Event references (NIP-10)
    "e": {
        format: ["e", event_id, relay_url?, marker?, pubkey?],
        markers: ["root", "reply", "mention"],
        indexed: true,
        notes: "First value is 64-char hex event ID"
    },

    // Pubkey references
    "p": {
        format: ["p", pubkey, relay_url?, petname?],
        indexed: true,
        notes: "First value is 64-char hex pubkey"
    },

    // Addressable event references
    "a": {
        format: ["a", "kind:pubkey:d-tag", relay_url?],
        indexed: true,
        notes: "Format is 'kind:pubkey:identifier'"
    },

    // Identifier for addressable events
    "d": {
        format: ["d", identifier],
        indexed: true,
        notes: "Used with kinds 30000-39999"
    },

    // Hashtags
    "t": {
        format: ["t", hashtag],
        indexed: true,
        notes: "Lowercase hashtag without #"
    },

    // Proof of work (NIP-13)
    "nonce": {
        format: ["nonce", nonce_value, target_difficulty],
        indexed: false,
        notes: "Multi-char tag, not indexed"
    },

    // Expiration (NIP-40)
    "expiration": {
        format: ["expiration", unix_timestamp],
        indexed: false,
        notes: "Event should be deleted after this time"
    }
}
```

#### Implementation Notes

> **"a" tag format:** The value is `kind:pubkey:d-tag`, e.g., `30023:abc123...:my-article`. For replaceable events without d-tag, it's `kind:pubkey:` (trailing colon, empty d-tag).

> **Source reference:** `nips:01.md` - Tag definitions

---

## 6. Complete Event Validation

Putting it all together: the complete validation flow for an incoming event.

### 6.1 Validation Pipeline

```pseudo
function validate_event(event):
    // Stage 1: Structural validation
    result = validate_structure(event)
    if not result.valid:
        return result

    // Stage 2: ID verification
    result = verify_event_id(event)
    if not result.valid:
        return result

    // Stage 3: Signature verification
    result = verify_signature(event)
    if not result.valid:
        return result

    // Stage 4: Content validation (optional policies)
    result = validate_content(event)
    if not result.valid:
        return result

    return {valid: true}

function validate_structure(event):
    // Check all required fields exist and have correct types

    if not is_string(event.id) OR len(event.id) != 64:
        return {valid: false, error: "invalid: bad event id"}

    if not is_valid_hex(event.id):
        return {valid: false, error: "invalid: event id must be lowercase hex"}

    if not is_string(event.pubkey) OR len(event.pubkey) != 64:
        return {valid: false, error: "invalid: bad pubkey"}

    if not is_valid_hex(event.pubkey):
        return {valid: false, error: "invalid: pubkey must be lowercase hex"}

    if not is_integer(event.created_at) OR event.created_at < 0:
        return {valid: false, error: "invalid: bad created_at"}

    if not is_integer(event.kind) OR event.kind < 0 OR event.kind > 65535:
        return {valid: false, error: "invalid: bad kind"}

    if not is_array(event.tags):
        return {valid: false, error: "invalid: tags must be array"}

    for tag in event.tags:
        if not is_array(tag):
            return {valid: false, error: "invalid: each tag must be array"}
        for element in tag:
            if not is_string(element):
                return {valid: false, error: "invalid: tag elements must be strings"}

    if not is_string(event.content):
        return {valid: false, error: "invalid: content must be string"}

    if not is_string(event.sig) OR len(event.sig) != 128:
        return {valid: false, error: "invalid: bad signature"}

    if not is_valid_hex(event.sig):
        return {valid: false, error: "invalid: signature must be lowercase hex"}

    return {valid: true}

function is_valid_hex(str):
    // Check string contains only lowercase hex characters
    for char in str:
        if not ((char >= '0' AND char <= '9') OR
                (char >= 'a' AND char <= 'f')):
            return false
    return true
```

#### Implementation Notes

> **Validation order:** Structure → ID → Signature. This order is optimal because:
> 1. Structure check is cheapest (no crypto)
> 2. ID check is medium cost (SHA256)
> 3. Signature check is most expensive (elliptic curve)

> **Source reference:** `nostr-rs-relay:src/event.rs:validate()` - Validation implementation

> **Source reference:** `strfry:src/events.cpp:parseAndVerifyEvent()` - C++ validation

#### Common Mistakes

1. **Checking signature before ID** - Wastes CPU if ID is wrong
2. **Not validating tag structure** - Tags must be arrays of strings
3. **Accepting null in tags** - NIP-01 requires "non-null strings"
4. **Not checking hex validity** - "0xabc" or "ABC" should fail
5. **Float timestamps** - `1704067200.0` is invalid (must be integer)

### 6.2 Complete Validation Example

```pseudo
// Example: Validate an incoming event
incoming_event = {
    id: "d7a894...",
    pubkey: "abc123...",
    created_at: 1704067200,
    kind: 1,
    tags: [["p", "def456..."]],
    content: "Hello, NOSTR!",
    sig: "fedcba..."
}

result = validate_event(incoming_event)

if result.valid:
    // Proceed to store/broadcast
    store_event(incoming_event)
else:
    // Return error to client
    send_ok(incoming_event.id, false, result.error)
```

---

## Quick Reference Tables

### Event Fields

| Field | Type | Size | Notes |
|-------|------|------|-------|
| id | hex string | 64 chars | SHA256 of canonical JSON |
| pubkey | hex string | 64 chars | secp256k1 x-coordinate |
| created_at | integer | - | Unix timestamp seconds |
| kind | integer | 0-65535 | Event type |
| tags | array | - | Array of string arrays |
| content | string | - | Event payload |
| sig | hex string | 128 chars | Schnorr signature |

### Kind Ranges

| Range | Type | Behavior |
|-------|------|----------|
| 0, 3, 10000-19999 | Replaceable | Latest per (pubkey, kind) |
| 20000-29999 | Ephemeral | Never stored |
| 30000-39999 | Addressable | Latest per (pubkey, kind, d-tag) |
| 1, 2, 4-44, 1000-9999, others | Regular | All versions stored |

> **Note:** Kind 41 (channel metadata) is technically regular per NIP-01, but NIP-28 specifies that "only the most recent kind 41 per `e` tag value MAY be available" - this is NIP-28-specific behavior, not NIP-01 replaceable semantics.

### Escape Sequences

| Char | Hex | Escape |
|------|-----|--------|
| LF | 0x0A | `\n` |
| Quote | 0x22 | `\"` |
| Backslash | 0x5C | `\\` |
| CR | 0x0D | `\r` |
| Tab | 0x09 | `\t` |
| BS | 0x08 | `\b` |
| FF | 0x0C | `\f` |

---

## Next Steps

- [02-MESSAGES.md](./02-MESSAGES.md) - Learn the WebSocket message protocol
- [03-FILTERS.md](./03-FILTERS.md) - Understand filter matching
- [04-DATABASE.md](./04-DATABASE.md) - Design your storage schema
