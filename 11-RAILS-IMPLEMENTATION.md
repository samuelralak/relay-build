# Ruby on Rails Implementation Guide

This document provides Ruby on Rails specific guidance for implementing a NOSTR relay, including WebSocket options, database strategies, cryptography libraries, and Rails-specific patterns.

**Related Documents:**
- All previous documents for protocol details
- [05-WEBSOCKET.md](./05-WEBSOCKET.md) - WebSocket concepts
- [04-DATABASE.md](./04-DATABASE.md) - Database design

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [WebSocket Options](#websocket-options)
3. [Database Strategy](#database-strategy)
4. [Cryptography Libraries](#cryptography-libraries)
5. [Application Structure](#application-structure)
6. [Background Processing](#background-processing)
7. [Real-time Broadcasting](#real-time-broadcasting)
8. [Performance Considerations](#performance-considerations)
9. [Testing Strategy](#testing-strategy)

---

## Architecture Overview

### High-Level Architecture

```
┌────────────────────────────────────────────────────────────────────────┐
│                           Ruby on Rails Relay                          │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  ┌─────────────┐     ┌─────────────────────────────────────────────┐  │
│  │   WebSocket │     │              Rails Application              │  │
│  │   Server    │     │  ┌─────────┐ ┌─────────┐ ┌──────────────┐  │  │
│  │             │────▶│  │ Message │ │ Event   │ │ Subscription │  │  │
│  │ AnyCable or │     │  │ Router  │ │Pipeline │ │   Manager    │  │  │
│  │ ActionCable │     │  └─────────┘ └─────────┘ └──────────────┘  │  │
│  └─────────────┘     │       │           │              │         │  │
│                      │       ▼           ▼              ▼         │  │
│                      │  ┌─────────────────────────────────────┐   │  │
│                      │  │           Service Layer             │   │  │
│                      │  │  EventValidator, EventStore,        │   │  │
│                      │  │  SubscriptionMatcher, Authenticator │   │  │
│                      │  └─────────────────────────────────────┘   │  │
│                      └─────────────────────────────────────────────┘  │
│                                         │                             │
│         ┌───────────────────────────────┼───────────────────────┐    │
│         │                               │                       │    │
│         ▼                               ▼                       ▼    │
│  ┌─────────────┐                ┌─────────────┐         ┌──────────┐│
│  │ PostgreSQL  │                │   Redis     │         │  Sidekiq ││
│  │             │                │ (pub/sub,   │         │  (jobs)  ││
│  │  - events   │                │  caching)   │         │          ││
│  │  - tags     │                │             │         │          ││
│  └─────────────┘                └─────────────┘         └──────────┘│
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

### Component Responsibilities

| Component | Responsibility |
|-----------|----------------|
| WebSocket Server | Connection handling, message framing |
| Message Router | Parse messages, route to handlers |
| Event Pipeline | Validation, policy enforcement, storage |
| Subscription Manager | Track subscriptions, match events |
| Service Layer | Business logic, reusable across contexts |
| PostgreSQL | Event storage, queries |
| Redis | Pub/sub, caching, rate limiting |
| Sidekiq | Background jobs (cleanup, sync) |

---

## WebSocket Options

### Option 1: ActionCable (Built-in)

ActionCable is Rails' built-in WebSocket solution.

**Pseudo-code structure:**

```pseudo
// app/channels/relay_channel.rb
class RelayChannel:
    function subscribed():
        // Connection established
        connection.id = generate_connection_id()
        connection.subscriptions = {}
        connection.auth_state = AuthState.NONE

        // Optionally send AUTH challenge
        if config.require_auth_on_connect:
            send_auth_challenge()

    function receive(data):
        // Parse incoming message
        message = parse_json(data)
        route_message(message)

    function unsubscribed():
        // Connection closed
        cleanup_subscriptions()

    function route_message(message):
        message_type = message[0]

        switch message_type:
            case "EVENT":
                handle_event(message)
            case "REQ":
                handle_req(message)
            case "CLOSE":
                handle_close(message)
            case "AUTH":
                handle_auth(message)
            default:
                send_notice("ERROR: unknown message type")
```

**Limitations:**
- Single Ruby process handles all WebSocket connections
- Limited scalability (thousands, not tens of thousands)
- CPU-bound operations block other connections
- Memory usage scales with connections

#### Implementation Notes

> **When to use ActionCable:** Good for small to medium relays (< 1000 concurrent connections), development, or when simplicity is preferred over performance.

### Option 2: AnyCable (High Performance)

AnyCable separates WebSocket handling (Go server) from business logic (Rails).

```
┌──────────────┐          ┌────────────────┐          ┌──────────────┐
│   Clients    │◀────────▶│  AnyCable-Go   │◀────────▶│    Rails     │
│              │  WebSocket│  (WS Server)   │   gRPC  │   (Logic)    │
└──────────────┘          └────────────────┘          └──────────────┘
```

**Pseudo-code structure:**

```pseudo
// app/channels/relay_channel.rb (same interface as ActionCable)
class RelayChannel:
    // Works with both ActionCable and AnyCable
    function subscribed():
        connection.state = initialize_state()

    function receive(data):
        message = parse_json(data)
        route_message(message)

    function unsubscribed():
        cleanup_subscriptions()

// config/anycable.yml
production:
    redis_url: redis://localhost:6379
    rpc_host: 0.0.0.0:50051
    broadcast_adapter: redis
```

**Benefits:**
- WebSocket handling in efficient Go server
- Rails handles only business logic
- Scales to tens of thousands of connections
- Lower memory per connection

#### Implementation Notes

> **When to use AnyCable:** Recommended for production relays expecting significant traffic. The Go server handles connection management efficiently while Rails focuses on NOSTR logic.

### Option 3: Faye-WebSocket (Low-Level)

Direct WebSocket handling without ActionCable abstraction.

```pseudo
// config/application.rb
config.middleware.use FayeWebSocketMiddleware

// lib/faye_websocket_middleware.rb
class FayeWebSocketMiddleware:
    function call(env):
        if is_websocket_request(env):
            return handle_websocket(env)
        return app.call(env)

    function handle_websocket(env):
        ws = FayeWebSocket(env)

        connection = Connection.new(ws)

        ws.on_open = lambda:
            connection.initialize()

        ws.on_message = lambda(event):
            message = parse_json(event.data)
            connection.handle_message(message)

        ws.on_close = lambda(event):
            connection.cleanup()

        return ws.rack_response
```

**Benefits:**
- Full control over WebSocket handling
- No ActionCable overhead
- Can implement custom framing/protocols

**Drawbacks:**
- More code to maintain
- No built-in broadcast mechanism
- Manual connection tracking

---

## Database Strategy

### PostgreSQL Schema

```pseudo
// db/migrate/create_nostr_tables.rb
create_table :events do |t|
    t.string :event_id, limit: 64, null: false      // hex event ID
    t.string :pubkey, limit: 64, null: false        // hex pubkey
    t.integer :created_at, null: false              // Unix timestamp
    t.integer :kind, null: false
    t.text :content
    t.string :sig, limit: 128, null: false          // hex signature
    t.jsonb :raw_event, null: false                 // Original JSON
    t.string :d_tag                                 // For addressable events
    t.integer :expires_at                           // NIP-40 expiration
    t.boolean :hidden, default: false               // Soft delete

    t.timestamps                                    // Rails timestamps
end

add_index :events, :event_id, unique: true
add_index :events, :pubkey
add_index :events, :kind
add_index :events, :created_at
add_index :events, [:pubkey, :kind]
add_index :events, [:pubkey, :kind, :d_tag]
add_index :events, :expires_at, where: "expires_at IS NOT NULL"
add_index :events, :hidden, where: "hidden = true"

create_table :event_tags do |t|
    t.references :event, null: false, foreign_key: true
    t.string :tag_name, limit: 1, null: false       // Single letter
    t.string :tag_value, limit: 255, null: false
    t.integer :created_at, null: false              // Denormalized
    t.integer :kind, null: false                    // Denormalized
end

// Covering index for tag queries
add_index :event_tags, [:tag_name, :tag_value, :created_at, :kind, :event_id],
          name: 'idx_event_tags_covering'
add_index :event_tags, [:event_id, :tag_name]
```

### PostgreSQL-Specific Features

```pseudo
// Using JSONB for flexible queries
class Event:
    // Query tags directly from JSONB (alternative to tags table)
    scope :with_e_tag, lambda(event_id):
        where("raw_event->'tags' @> ?", [["e", event_id]].to_json)

    scope :with_p_tag, lambda(pubkey):
        where("raw_event->'tags' @> ?", [["p", pubkey]].to_json)

// GIN index for JSONB queries
add_index :events, :raw_event, using: :gin

// Full-text search
add_column :events, :search_vector, :tsvector
add_index :events, :search_vector, using: :gin

// Update trigger for search vector
execute <<-SQL
    CREATE TRIGGER events_search_update
    BEFORE INSERT OR UPDATE ON events
    FOR EACH ROW EXECUTE FUNCTION
    tsvector_update_trigger(search_vector, 'pg_catalog.english', content);
SQL
```

### Query Building

```pseudo
// app/services/query_builder.rb
class QueryBuilder:
    function build(filter):
        query = Event.where(hidden: false)

        if filter.ids.present?:
            query = query.where(event_id: filter.ids)

        if filter.authors.present?:
            query = query.where(pubkey: filter.authors)

        if filter.kinds.present?:
            query = query.where(kind: filter.kinds)

        if filter.since.present?:
            query = query.where("created_at >= ?", filter.since)

        if filter.until.present?:
            query = query.where("created_at <= ?", filter.until)

        // Handle tag filters
        for tag_name, values in filter.tags:
            query = query.joins(:event_tags)
                        .where(event_tags: { tag_name: tag_name, tag_value: values })

        // Apply limit and order
        query = query.order(created_at: :desc)
        query = query.limit(filter.limit || 500)

        return query
```

---

## Cryptography Libraries

### Schnorr Signatures with rbsecp256k1

```pseudo
// Gemfile
gem 'rbsecp256k1', require: false  // Native bindings to libsecp256k1

// app/services/crypto_service.rb
require 'secp256k1'

class CryptoService:
    context = Secp256k1::Context.create

    function verify_signature(event):
        // Compute event ID
        computed_id = compute_event_id(event)

        if computed_id != event.id:
            return { valid: false, error: "event id mismatch" }

        // Parse public key (x-only)
        pubkey_bytes = hex_to_bytes(event.pubkey)
        pubkey = Secp256k1::XOnlyPublicKey.from_data(pubkey_bytes)

        // Parse signature
        sig_bytes = hex_to_bytes(event.sig)
        signature = Secp256k1::SchnorrSignature.from_data(sig_bytes)

        // Message is the event ID
        message = hex_to_bytes(event.id)

        // Verify
        valid = context.schnorr_verify(signature, message, pubkey)

        return { valid: valid, error: valid ? null : "invalid signature" }

    function compute_event_id(event):
        // Canonical JSON array
        canonical = [
            0,
            event.pubkey,
            event.created_at,
            event.kind,
            event.tags,
            event.content
        ]

        // Serialize with proper escaping
        json = canonical_json_serialize(canonical)

        // SHA256 hash
        hash = Digest::SHA256.digest(json)

        // Return as lowercase hex
        return hash.unpack1('H*')

    function canonical_json_serialize(data):
        // Ruby's JSON.generate doesn't escape forward slashes
        // and handles Unicode correctly for NOSTR
        JSON.generate(data, ascii_only: false)
```

#### Implementation Notes

> **Why rbsecp256k1:** Native bindings to libsecp256k1 provide the best performance and correct BIP-340 Schnorr signature support. Alternatives like bitcoin-ruby may not support Schnorr.

> **Installation note:** rbsecp256k1 requires libsecp256k1 to be installed with schnorrsig module enabled. Compile from source or use a package that includes it.

### Alternative: FFI to libsecp256k1

```pseudo
// If rbsecp256k1 unavailable, use FFI
require 'ffi'

module Secp256k1FFI:
    extend FFI::Library
    ffi_lib 'secp256k1'

    // Define FFI bindings
    attach_function :secp256k1_context_create, [:uint], :pointer
    attach_function :secp256k1_schnorrsig_verify,
                    [:pointer, :pointer, :pointer, :uint, :pointer], :int
    // ... more bindings

class CryptoServiceFFI:
    context = Secp256k1FFI.secp256k1_context_create(SECP256K1_CONTEXT_VERIFY)

    function verify_schnorr_signature(signature, message, pubkey):
        sig_ptr = FFI::MemoryPointer.from_string(signature)
        msg_ptr = FFI::MemoryPointer.from_string(message)
        pk_ptr = FFI::MemoryPointer.from_string(pubkey)

        result = Secp256k1FFI.secp256k1_schnorrsig_verify(
            context, sig_ptr, msg_ptr, 32, pk_ptr
        )

        return result == 1
```

---

## Application Structure

### Directory Structure

```
app/
├── channels/
│   └── relay_channel.rb           # WebSocket handling
├── models/
│   ├── event.rb                   # Event model
│   ├── event_tag.rb               # Tag model
│   └── connection_state.rb        # PORO for connection state
├── services/
│   ├── crypto_service.rb          # Signature verification
│   ├── event_validator.rb         # Event validation pipeline
│   ├── event_store.rb             # Storage operations
│   ├── query_builder.rb           # Filter to SQL
│   ├── subscription_manager.rb    # Subscription handling
│   ├── rate_limiter.rb            # Rate limiting
│   └── authenticator.rb           # NIP-42 auth
├── jobs/
│   ├── cleanup_expired_events_job.rb
│   └── broadcast_event_job.rb
└── serializers/
    └── event_serializer.rb        # JSON serialization
```

### Service Objects Pattern

```pseudo
// app/services/event_validator.rb
class EventValidator:
    function initialize(event_data, connection):
        this.event_data = event_data
        this.connection = connection
        this.errors = []

    function validate():
        // Run validation chain
        validate_structure() &&
        validate_event_id() &&
        validate_signature() &&
        validate_timestamp() &&
        validate_content() &&
        validate_policies()

        return this.errors.empty?

    function validate_structure():
        required_fields = ['id', 'pubkey', 'created_at', 'kind', 'tags', 'content', 'sig']

        for field in required_fields:
            if event_data[field].nil?:
                add_error("invalid: missing field '#{field}'")
                return false

        // Type checks
        unless event_data['id'].is_a?(String) && event_data['id'].length == 64:
            add_error("invalid: 'id' must be 64 hex characters")
            return false

        // ... more type checks

        return true

    function validate_signature():
        result = CryptoService.verify_signature(event_data)
        unless result.valid:
            add_error(result.error)
            return false
        return true

    function add_error(message):
        this.errors << message

// Usage
validator = EventValidator.new(event_data, connection)
if validator.validate():
    EventStore.new(event_data).save()
else:
    send_ok(event_data['id'], false, validator.errors.first)
```

### Connection State Management

```pseudo
// app/models/connection_state.rb
class ConnectionState:
    attr_accessor :id, :subscriptions, :auth_state, :authenticated_pubkey,
                  :auth_challenge, :auth_challenge_time, :ip_address

    function initialize(connection_id, ip_address):
        this.id = connection_id
        this.ip_address = ip_address
        this.subscriptions = {}
        this.auth_state = :none
        this.authenticated_pubkey = null
        this.auth_challenge = null
        this.auth_challenge_time = null

    function authenticated?():
        return auth_state == :authenticated

    function add_subscription(subscription_id, filters):
        // Remove existing if present (replacement)
        remove_subscription(subscription_id)

        this.subscriptions[subscription_id] = Subscription.new(
            id: subscription_id,
            filters: filters,
            created_at: Time.current
        )

    function remove_subscription(subscription_id):
        subscription = this.subscriptions.delete(subscription_id)
        if subscription:
            subscription.cleanup()

    function cleanup():
        for sub_id in subscriptions.keys():
            remove_subscription(sub_id)
```

---

## Background Processing

### Sidekiq for Background Jobs

```pseudo
// Gemfile
gem 'sidekiq'

// app/jobs/cleanup_expired_events_job.rb
class CleanupExpiredEventsJob:
    include Sidekiq::Job
    sidekiq_options queue: :maintenance, retry: 3

    function perform():
        batch_size = 1000
        total_deleted = 0

        loop:
            deleted = Event.where("expires_at IS NOT NULL AND expires_at <= ?", Time.current.to_i)
                          .limit(batch_size)
                          .delete_all

            total_deleted += deleted
            break if deleted < batch_size

        Rails.logger.info("Cleaned up #{total_deleted} expired events")

// config/initializers/sidekiq.rb
Sidekiq.configure_server do |config|
    config.on(:startup) do
        // Schedule recurring jobs
        Sidekiq::Cron::Job.create(
            name: 'Cleanup expired events - every hour',
            cron: '0 * * * *',
            class: 'CleanupExpiredEventsJob'
        )
    end
end
```

### Event Broadcasting Job

```pseudo
// app/jobs/broadcast_event_job.rb
class BroadcastEventJob:
    include Sidekiq::Job
    sidekiq_options queue: :broadcast, retry: 1

    function perform(event_id, exclude_connection_id = null):
        event = Event.find_by(event_id: event_id)
        return unless event

        // Find matching subscriptions
        subscriptions = SubscriptionMatcher.find_matching(event)

        // Group by connection and broadcast
        subscriptions.group_by(&:connection_id).each do |conn_id, subs|
            next if conn_id == exclude_connection_id

            for sub in subs:
                ActionCable.server.broadcast(
                    "relay_#{conn_id}",
                    type: 'EVENT',
                    subscription_id: sub.id,
                    event: EventSerializer.new(event).as_json
                )
            end
        end
```

---

## Real-time Broadcasting

### Using Redis Pub/Sub

```pseudo
// app/services/broadcaster.rb
class Broadcaster:
    REDIS = Redis.new(url: ENV['REDIS_URL'])
    CHANNEL = 'nostr:events'

    function broadcast_event(event, source_connection_id):
        message = {
            type: 'new_event',
            event_id: event.event_id,
            event_json: event.raw_event,
            source_connection_id: source_connection_id
        }

        REDIS.publish(CHANNEL, message.to_json)

    // Subscriber (runs in separate process/thread)
    function subscribe():
        REDIS.subscribe(CHANNEL) do |on|
            on.message do |channel, message|
                data = JSON.parse(message)
                handle_broadcast(data)
            end
        end

    function handle_broadcast(data):
        event_data = data['event_json']
        source_id = data['source_connection_id']

        // Find matching subscriptions across all connections
        ConnectionRegistry.each_connection do |connection|
            next if connection.id == source_id

            matching_subs = connection.state.subscriptions.values.select do |sub|
                FilterMatcher.matches?(event_data, sub.filters)
            end

            for sub in matching_subs:
                connection.send_event(sub.id, event_data)
            end
        end
```

### Connection Registry

```pseudo
// app/services/connection_registry.rb
class ConnectionRegistry:
    // Use Redis for distributed state (multi-process)
    REDIS = Redis.new(url: ENV['REDIS_URL'])

    function register(connection):
        REDIS.hset("connections", connection.id, connection.state.to_json)

    function unregister(connection_id):
        // Clean up subscriptions first
        state_json = REDIS.hget("connections", connection_id)
        if state_json:
            state = JSON.parse(state_json)
            for sub_id in state['subscriptions'].keys():
                unregister_subscription(connection_id, sub_id)

        REDIS.hdel("connections", connection_id)

    function register_subscription(connection_id, subscription):
        // Add to inverted indexes for efficient matching
        for filter in subscription.filters:
            if filter.authors:
                for author in filter.authors:
                    REDIS.sadd("subs:author:#{author}", "#{connection_id}:#{subscription.id}")

            if filter.kinds:
                for kind in filter.kinds:
                    REDIS.sadd("subs:kind:#{kind}", "#{connection_id}:#{subscription.id}")

    function find_matching_subscriptions(event):
        candidate_keys = []

        // Check author index
        candidate_keys << "subs:author:#{event['pubkey']}"

        // Check kind index
        candidate_keys << "subs:kind:#{event['kind']}"

        // Union all candidates
        candidates = REDIS.sunion(*candidate_keys)

        // Filter to actual matches
        matching = []
        for candidate in candidates:
            conn_id, sub_id = candidate.split(':')
            sub = get_subscription(conn_id, sub_id)
            if sub && FilterMatcher.matches?(event, sub.filters):
                matching << { connection_id: conn_id, subscription: sub }

        return matching
```

---

## Performance Considerations

### Connection Pooling

```pseudo
// config/database.yml
production:
    pool: <%= ENV.fetch("RAILS_MAX_THREADS") { 5 } + 10 %>  # Extra for background jobs
    checkout_timeout: 5
    connect_timeout: 2

// For high concurrency
// Consider PgBouncer for connection pooling at database level
```

### Caching Strategies

```pseudo
// app/services/event_cache.rb
class EventCache:
    REDIS = Redis.new(url: ENV['REDIS_URL'])
    TTL = 1.hour

    function get(event_id):
        cached = REDIS.get("event:#{event_id}")
        return JSON.parse(cached) if cached
        return null

    function set(event):
        REDIS.setex("event:#{event.event_id}", TTL, event.raw_event.to_json)

    function get_recent(kind, limit = 100):
        // Cache recent events by kind for common queries
        key = "recent:kind:#{kind}"
        cached = REDIS.lrange(key, 0, limit - 1)
        return cached.map { |e| JSON.parse(e) }

    function add_recent(event):
        key = "recent:kind:#{event.kind}"
        REDIS.lpush(key, event.raw_event.to_json)
        REDIS.ltrim(key, 0, 999)  // Keep last 1000
        REDIS.expire(key, 1.hour)
```

### Rate Limiting with Redis

```pseudo
// app/services/rate_limiter.rb
class RateLimiter:
    REDIS = Redis.new(url: ENV['REDIS_URL'])

    function allow?(identifier, limit, window_seconds):
        key = "ratelimit:#{identifier}"
        current_time = Time.current.to_i

        // Sliding window rate limiting
        REDIS.multi do |multi|
            // Remove old entries
            multi.zremrangebyscore(key, 0, current_time - window_seconds)
            // Add current request
            multi.zadd(key, current_time, "#{current_time}:#{SecureRandom.hex(4)}")
            // Count requests in window
            multi.zcard(key)
            // Set expiry
            multi.expire(key, window_seconds)
        end

        count = results[2]
        return count <= limit

    function events_per_second(connection_id):
        allow?(
            "events:#{connection_id}",
            limit: 10,               # 10 events per second
            window_seconds: 1
        )

    function subscriptions_per_minute(connection_id):
        allow?(
            "subs:#{connection_id}",
            limit: 60,               # 60 subscriptions per minute
            window_seconds: 60
        )
```

### Memory Management

```pseudo
// Monitor memory in long-running processes
class MemoryMonitor:
    MAX_MEMORY_MB = 1024

    function check():
        memory_mb = get_process_memory_mb()

        if memory_mb > MAX_MEMORY_MB:
            Rails.logger.warn("High memory usage: #{memory_mb}MB")
            trigger_gc()
            trim_caches()

    function trigger_gc():
        GC.start(full_mark: true, immediate_sweep: true)

    function trim_caches():
        // Clear Rails caches
        Rails.cache.cleanup

        // Trim connection-specific data
        ConnectionRegistry.each_connection do |conn|
            conn.trim_subscription_history()
        end
```

---

## Testing Strategy

### Unit Tests

```pseudo
// spec/services/event_validator_spec.rb
RSpec.describe EventValidator do
    describe '#validate' do
        let(:valid_event) do
            {
                'id' => 'a' * 64,
                'pubkey' => 'b' * 64,
                'created_at' => Time.current.to_i,
                'kind' => 1,
                'tags' => [],
                'content' => 'test',
                'sig' => 'c' * 128
            }
        end

        it 'returns true for valid event structure' do
            // Mock signature verification
            allow(CryptoService).to receive(:verify_signature).and_return(valid: true)

            validator = EventValidator.new(valid_event, mock_connection)
            expect(validator.validate).to be true
        end

        it 'returns false for missing required fields' do
            invalid = valid_event.except('id')
            validator = EventValidator.new(invalid, mock_connection)

            expect(validator.validate).to be false
            expect(validator.errors).to include(match(/missing field/))
        end

        it 'returns false for invalid signature' do
            allow(CryptoService).to receive(:verify_signature)
                .and_return(valid: false, error: 'invalid signature')

            validator = EventValidator.new(valid_event, mock_connection)
            expect(validator.validate).to be false
        end
    end
end
```

### Integration Tests

```pseudo
// spec/channels/relay_channel_spec.rb
RSpec.describe RelayChannel, type: :channel do
    before do
        stub_connection(current_user: nil)
    end

    describe 'EVENT message' do
        let(:valid_event) { build_valid_event() }

        it 'accepts valid events' do
            subscribe

            perform :receive, data: ['EVENT', valid_event].to_json

            expect(transmissions.last).to include(
                ['OK', valid_event['id'], true, anything]
            )
        end

        it 'rejects invalid events' do
            subscribe

            invalid_event = valid_event.merge('id' => 'invalid')
            perform :receive, data: ['EVENT', invalid_event].to_json

            expect(transmissions.last).to include(
                ['OK', 'invalid', false, match(/invalid/)]
            )
        end
    end

    describe 'REQ message' do
        it 'sends matching events and EOSE' do
            create(:event, kind: 1, pubkey: 'abc' * 21 + 'ab')
            subscribe

            perform :receive, data: ['REQ', 'sub1', { kinds: [1] }].to_json

            expect(transmissions).to include(
                match(['EVENT', 'sub1', anything]),
                ['EOSE', 'sub1']
            )
        end
    end
end
```

### Load Testing

```pseudo
// Use k6 or similar for WebSocket load testing

// k6 script example (JavaScript)
import ws from 'k6/ws';

export default function() {
    const url = 'wss://relay.example.com';

    const res = ws.connect(url, {}, function(socket) {
        socket.on('open', function() {
            // Subscribe
            socket.send(JSON.stringify([
                'REQ', 'test-sub',
                { kinds: [1], limit: 10 }
            ]));
        });

        socket.on('message', function(message) {
            const msg = JSON.parse(message);
            if (msg[0] === 'EOSE') {
                // Send test event
                socket.send(JSON.stringify([
                    'EVENT', generateTestEvent()
                ]));
            }
        });

        socket.setTimeout(function() {
            socket.close();
        }, 30000);
    });
}
```

---

## Summary

Implementing a NOSTR relay in Ruby on Rails requires careful consideration of:

1. **WebSocket choice:** ActionCable for simplicity, AnyCable for scale
2. **Database design:** PostgreSQL with proper indexes, JSONB for flexibility
3. **Cryptography:** rbsecp256k1 for Schnorr signatures
4. **Architecture:** Service objects for clean separation of concerns
5. **Background jobs:** Sidekiq for cleanup, broadcasting
6. **Real-time:** Redis pub/sub for cross-process communication
7. **Performance:** Connection pooling, caching, rate limiting
8. **Testing:** Unit, integration, and load testing

**Next:** [12-OPERATIONS.md](./12-OPERATIONS.md) - Configuration, monitoring, and deployment
