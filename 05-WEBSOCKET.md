# 05 - WebSocket Server Implementation

This document covers WebSocket server architecture, connection management, threading models, and performance considerations.

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Connection Lifecycle](#2-connection-lifecycle)
3. [Threading Models](#3-threading-models)
4. [Message Processing](#4-message-processing)
5. [Backpressure Handling](#5-backpressure-handling)
6. [Keep-Alive and Timeouts](#6-keep-alive-and-timeouts)

---

## 1. Architecture Overview

### 1.1 High-Level Architecture

```pseudo
┌─────────────────────────────────────────────────────────────────┐
│                        WebSocket Server                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │                    Accept Loop                              │ │
│  │  - Listen on port (7777, 8080, etc.)                       │ │
│  │  - Accept TCP connections                                   │ │
│  │  - HTTP upgrade handshake                                   │ │
│  │  - Create WebSocket connection                              │ │
│  └─────────────────────────┬──────────────────────────────────┘ │
│                            │                                     │
│  ┌─────────────────────────▼──────────────────────────────────┐ │
│  │                Connection Manager                           │ │
│  │  - Track active connections                                 │ │
│  │  - Assign connection IDs                                    │ │
│  │  - Handle disconnections                                    │ │
│  │  - Connection state (auth, subscriptions)                   │ │
│  └─────────────────────────┬──────────────────────────────────┘ │
│                            │                                     │
│  ┌─────────────────────────▼──────────────────────────────────┐ │
│  │                Message Handler                              │ │
│  │  - Parse incoming messages                                  │ │
│  │  - Route to appropriate handler                             │ │
│  │  - Rate limiting                                            │ │
│  │  - Send responses                                           │ │
│  └────────────────────────────────────────────────────────────┘ │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 Server Initialization

```pseudo
function start_websocket_server(config):
    // Create server socket
    server = create_tcp_listener(config.bind_address, config.port)

    // Set socket options
    server.set_option(SO_REUSEADDR, true)
    server.set_option(SO_REUSEPORT, true)  // For graceful restart

    // Initialize connection manager
    connection_manager = ConnectionManager()

    // Initialize message processors
    message_handler = MessageHandler(config)
    event_broadcaster = EventBroadcaster()

    // Start accept loop
    log("Starting NOSTR relay on " + config.bind_address + ":" + config.port)

    while server.is_running:
        client_socket = server.accept()
        spawn handle_new_connection(client_socket, connection_manager)

function handle_new_connection(socket, connection_manager):
    // Perform HTTP upgrade
    try:
        ws_connection = perform_websocket_handshake(socket)
    catch error:
        log("Handshake failed: " + error)
        socket.close()
        return

    // Register connection
    conn_id = connection_manager.register(ws_connection)

    // Start message loop
    handle_connection(conn_id, ws_connection)
```

#### Implementation Notes

> **SO_REUSEPORT:** Enables graceful restarts by allowing new process to bind while old one drains connections.

> **Source reference:** `strfry:src/apps/relay/RelayWebsocket.cpp:193-227` - Connection setup

---

## 2. Connection Lifecycle

### 2.1 Connection State

```pseudo
class Connection {
    id:               String              // Unique connection ID (UUID)
    websocket:        WebSocket           // Underlying WebSocket
    ip_address:       String              // Client IP (may be from proxy header)
    connected_at:     Timestamp           // Connection time
    last_activity:    Timestamp           // Last message time

    // Authentication state
    auth_state:       AuthState           // NoAuth | Challenge | Authenticated
    auth_challenge:   String?             // Challenge sent to client
    auth_pubkey:      String?             // Authenticated pubkey

    // Subscriptions
    subscriptions:    Map<String, Subscription>
    max_subscriptions: Integer

    // Rate limiting
    rate_limiter:     RateLimiter

    // Statistics
    stats: {
        bytes_in:          Integer
        bytes_out:         Integer
        messages_in:       Integer
        messages_out:      Integer
        events_received:   Integer
        events_sent:       Integer
    }
}

enum AuthState {
    NoAuth,           // Not authenticated
    Challenge,        // Challenge sent, awaiting response
    Authenticated     // Successfully authenticated
}
```

#### Implementation Notes

> **Connection ID:** Use UUID or monotonically increasing counter. Must be unique per relay instance.

> **Source reference:** `nostr-rs-relay:src/conn.rs` - ClientConn structure

### 2.2 HTTP Handshake

```pseudo
function perform_websocket_handshake(socket):
    // Read HTTP request
    request = read_http_request(socket)

    // Validate upgrade request
    if request.method != "GET":
        send_http_response(socket, 405, "Method Not Allowed")
        return null

    if request.headers["Upgrade"] != "websocket":
        // Not a WebSocket upgrade - serve HTTP content
        return handle_http_request(socket, request)

    // Extract WebSocket key
    ws_key = request.headers["Sec-WebSocket-Key"]
    if not ws_key:
        send_http_response(socket, 400, "Missing Sec-WebSocket-Key")
        return null

    // Compute accept key
    magic_string = "258EAFA5-E914-47DA-95CA-C5AB0DC85B11"
    accept_key = base64_encode(sha1(ws_key + magic_string))

    // Check for compression
    extensions = ""
    if "permessage-deflate" in request.headers["Sec-WebSocket-Extensions"]:
        if config.compression_enabled:
            extensions = "permessage-deflate"

    // Send upgrade response
    response = "HTTP/1.1 101 Switching Protocols\r\n"
    response += "Upgrade: websocket\r\n"
    response += "Connection: Upgrade\r\n"
    response += "Sec-WebSocket-Accept: " + accept_key + "\r\n"
    if extensions:
        response += "Sec-WebSocket-Extensions: " + extensions + "\r\n"
    response += "\r\n"

    socket.send(response)

    // Return WebSocket wrapper
    return WebSocket(socket, compression: extensions != "")
```

#### Implementation Notes

> **HTTP fallback:** If not a WebSocket upgrade, serve relay info page (NIP-11) or landing page.

> **Compression:** permessage-deflate reduces bandwidth but increases CPU usage. Make it configurable.

> **Source reference:** `strfry:src/apps/relay/RelayWebsocket.cpp:172-191` - HTTP/WS handling

### 2.3 Client IP Detection

```pseudo
function get_client_ip(socket, request, config):
    // Check for reverse proxy header
    if config.real_ip_header:
        header_name = config.real_ip_header.lower()  // e.g., "x-real-ip"

        if header_name in request.headers:
            ip = request.headers[header_name]

            // Handle X-Forwarded-For format (comma-separated list)
            if "," in ip:
                ip = ip.split(",")[0].trim()  // First IP is original client

            // Validate IP format
            if is_valid_ip(ip):
                return ip
            else:
                log_warning("Invalid IP in header: " + ip)

    // Fall back to socket address
    return socket.remote_address

function is_valid_ip(ip_string):
    // Check IPv4
    if matches_pattern(ip_string, "^\d+\.\d+\.\d+\.\d+$"):
        return true

    // Check IPv6 (including compressed forms)
    if ":" in ip_string:
        return true  // Basic check, proper validation is complex

    return false
```

#### Implementation Notes

> **IP Header Priority Order:** When behind a proxy, check headers in this order:
> | Priority | Header | Set By | Notes |
> |----------|--------|--------|-------|
> | 1 | `CF-Connecting-IP` | Cloudflare | Most reliable if using Cloudflare |
> | 2 | `X-Real-IP` | nginx | Single IP, commonly used |
> | 3 | `X-Forwarded-For` | Various proxies | Comma-separated list, use first IP |
> | 4 | Socket address | Direct connection | Fallback if no headers |

> **Trust proxy headers carefully:** Only trust these headers if your relay is behind a trusted proxy. Otherwise clients could spoof IPs.

> **strfry IPv6 hack:** uWebSockets strips leading colons from IPv6. strfry checks for this and re-adds them.

> **Source reference:** `strfry:src/apps/relay/RelayWebsocket.cpp:123-145` - IP extraction with header priority

### 2.4 Connection Cleanup

```pseudo
function handle_disconnection(conn):
    log("Disconnect: " + conn.id + " from " + conn.ip_address)

    // Cancel all running queries
    for sub_id, subscription in conn.subscriptions:
        if subscription.has_running_query:
            subscription.cancel_query()

    // Unregister from broadcast
    event_broadcaster.unregister(conn.id)

    // Remove from connection manager
    connection_manager.remove(conn.id)

    // Log statistics
    log("Stats for " + conn.id + ": " +
        "in=" + conn.stats.bytes_in + " " +
        "out=" + conn.stats.bytes_out + " " +
        "events_sent=" + conn.stats.events_sent)

    // Check for graceful shutdown
    if config.graceful_shutdown:
        remaining = connection_manager.active_count()
        log("Graceful shutdown: " + remaining + " connections remaining")
        if remaining == 0:
            exit(0)
```

#### Implementation Notes

> **Query cancellation:** Important to stop database queries when client disconnects. Otherwise wasted resources.

> **Graceful shutdown:** strfry uses SIGUSR1 to trigger graceful shutdown, draining connections before exit.

> **Source reference:** `strfry:src/apps/relay/RelayWebsocket.cpp:229-254` - Disconnect handling

---

## 3. Threading Models

### 3.1 Model A: Async/Event Loop (Tokio)

```pseudo
// Used by nostr-rs-relay
// Single event loop handles all I/O, work offloaded to thread pool

AsyncModel {
    // Main event loop (single thread)
    websocket_runtime: TokioRuntime {
        - Handles all WebSocket I/O
        - Non-blocking with epoll/kqueue
        - Spawns tasks for each connection
    }

    // Thread pool for CPU work
    blocking_pool: ThreadPool {
        - Database queries
        - Signature verification
        - JSON parsing (for large messages)
    }

    // Channels for communication
    event_channel:    mpsc::channel       // New events for broadcast
    write_channel:    mpsc::channel       // Events to persist
    query_channel:    mpsc::channel       // Query results

    // Flow:
    // 1. WebSocket receives message
    // 2. Parse message (inline for small, offload for large)
    // 3. Submit to appropriate channel
    // 4. Background task processes
    // 5. Send response via channel back to WebSocket task
}
```

#### Implementation Notes

> **Pros:** Simple to reason about, good for I/O-bound workloads, scales well with connections.

> **Cons:** CPU-bound work must be offloaded to avoid blocking event loop.

> **Source reference:** `nostr-rs-relay:src/server.rs` - Tokio-based architecture

### 3.2 Model B: Multi-Threaded (strfry)

```pseudo
// Used by strfry
// Dedicated threads for each task type, message passing between them

ThreadedModel {
    // Thread pools
    websocket_thread:    1 thread   // Event loop for WebSocket I/O
    ingester_threads:    3 threads  // Parse and validate messages
    req_worker_threads:  3 threads  // Handle REQ queries
    req_monitor_threads: 3 threads  // Live subscription matching
    writer_thread:       1 thread   // Database writes (serialized)
    negentropy_threads:  2 threads  // Sync protocol

    // Message queues (protected_queue)
    // Each thread has an inbox for receiving work
    // No shared memory - all communication via queues

    // Flow:
    // 1. websocket_thread receives raw message
    // 2. Dispatches to ingester by connection ID (sticky routing)
    // 3. Ingester parses, validates signature
    // 4. For EVENT: dispatch to writer_thread
    // 5. For REQ: dispatch to req_worker_thread
    // 6. Results dispatched back to websocket_thread for sending
}
```

#### Implementation Notes

> **Shared-nothing:** No locks because threads don't share data. Only queues for communication.

> **Sticky routing:** Messages from same connection go to same ingester thread for ordering.

> **Source reference:** `strfry:src/apps/relay/RelayServer.h` - Thread pool structure

### 3.3 Model C: Framework-Based (Khatru)

```pseudo
// Used by pyramid and wot-relay
// Framework handles connection management, app provides hooks

FrameworkModel {
    // Khatru framework provides:
    khatru.Relay {
        - WebSocket server
        - Message parsing
        - Subscription management
        - Event store interface
    }

    // Application provides hooks:
    relay.OnConnect = function(ctx):
        // Called when client connects
        // Return error to reject connection

    relay.OnDisconnect = function(ctx):
        // Called when client disconnects
        // Cleanup resources

    relay.RejectEvent = [
        // Array of functions to check if event should be rejected
        function(ctx, event) => (reject: bool, msg: string)
    ]

    relay.RejectFilter = [
        // Array of functions to check if filter should be rejected
        function(ctx, filter) => (reject: bool, msg: string)
    ]

    relay.StoreEvent = function(ctx, event):
        // Store event in database

    relay.QueryEvents = function(ctx, filter):
        // Return events matching filter
}
```

#### Implementation Notes

> **Pros:** Fast development, handles protocol details. Focus on business logic.

> **Cons:** Less control over internals, may have performance limitations.

> **Source reference:** `pyramid:main.go` - Khatru hook implementation

---

## 4. Message Processing

### 4.1 Receive Loop

```pseudo
function handle_connection(conn_id, websocket):
    conn = connection_manager.get(conn_id)

    // Optional: Send AUTH challenge on connect
    if config.auth_required:
        send_auth_challenge(conn)

    // Message loop
    while websocket.is_open:
        try:
            // Receive with timeout
            message = websocket.receive(timeout: config.read_timeout)

            if message is null:
                // Timeout - check if connection is still alive
                continue

            // Update activity timestamp
            conn.last_activity = now()
            conn.stats.bytes_in += len(message)
            conn.stats.messages_in += 1

            // Process message
            process_message(conn, message)

        catch WebSocketError as error:
            if error.is_close_frame:
                log("Client closed connection: " + conn_id)
                break
            else:
                log("WebSocket error: " + error)
                break

        catch Exception as error:
            log("Error processing message: " + error)
            // Don't break - continue processing

    // Cleanup
    handle_disconnection(conn)
```

#### Implementation Notes

> **Error resilience:** Don't disconnect on message processing errors. Log and continue.

> **Timeout handling:** Use read timeout to periodically check for shutdown signals or ping needs.

> **Message Size Limits:**
> | Implementation | Default Limit | Notes |
> |----------------|---------------|-------|
> | nostr-rs-relay | 65,536 bytes (64KB) | Configurable via `messages.max_size` |
> | strfry | 131,072 bytes (128KB) | Configurable via `relay.maxMessageLength` |
> | Typical | 64KB - 128KB | Balance between flexibility and DoS protection |
>
> **NIP-01 Note:** No explicit limit specified, but relays SHOULD enforce reasonable limits to prevent DoS attacks.

```pseudo
function validate_message_size(message, config):
    if len(message) > config.max_message_size:
        return error("error: message too large (max " + config.max_message_size + " bytes)")
    return success()
```

> **Source reference:** `strfry:strfry.conf` - `relay.maxMessageLength: 131072`

> **Source reference:** `nostr-rs-relay:config.toml` - `messages.max_bytes = 65536`

### 4.2 Send Queue

```pseudo
class SendQueue {
    queue:         BoundedQueue<Message>
    max_size:      Integer
    drop_oldest:   Boolean

    function enqueue(message):
        if queue.is_full():
            if drop_oldest:
                // Drop oldest message (backpressure)
                dropped = queue.dequeue()
                log_warning("Send queue full, dropped message")
            else:
                // Block or error
                return {success: false, reason: "queue full"}

        queue.enqueue(message)
        return {success: true}

    function flush(websocket):
        while not queue.is_empty():
            message = queue.dequeue()
            try:
                websocket.send(message)
            catch error:
                // Re-queue for retry? Or drop?
                log("Send failed: " + error)
}

function send_to_client(conn, message):
    json = serialize_json(message)
    conn.stats.bytes_out += len(json)
    conn.stats.messages_out += 1

    result = conn.send_queue.enqueue(json)
    if not result.success:
        // Queue full - client is too slow
        log("Slow client, queue full: " + conn.id)
        // Option: disconnect slow client
```

#### Implementation Notes

> **Bounded queue:** Prevent memory exhaustion from slow clients. Choose strategy: drop messages or disconnect.

> **Source reference:** `strfry:src/apps/relay/RelayWebsocket.cpp:266-306` - Send queue handling

### 4.3 Batch Sending

```pseudo
// strfry optimization: batch events for multiple recipients
function broadcast_event_batched(event, recipients):
    // Group recipients by subscription ID length for efficient formatting
    // This is a micro-optimization but helps at scale

    // Serialize event once
    event_json = serialize_json(event.to_json())

    // Pre-allocate buffer
    buffer = allocate(13 + MAX_SUBID_SIZE + len(event_json))

    for recipient in recipients:
        sub_id = recipient.subscription_id

        // Build message: ["EVENT","<subid>",<event>]
        // Using buffer manipulation instead of JSON serialization
        message = '["EVENT","' + sub_id + '",' + event_json + ']'

        send_to_client(recipient.connection, message)
```

#### Implementation Notes

> **Avoid re-serialization:** Event JSON is the same for all recipients. Serialize once, concatenate with subscription ID.

> **Source reference:** `strfry:src/apps/relay/RelayWebsocket.cpp:286-299` - Batch send optimization

---

## 5. Backpressure Handling

### 5.1 Client Backpressure

```pseudo
// Handle slow clients that can't keep up with events

BackpressureStrategy {
    // Option 1: Drop messages
    drop_policy {
        max_queue_size: 1024
        action: drop_oldest_on_full
        // Fast, but client may miss events
    }

    // Option 2: Disconnect slow clients
    disconnect_policy {
        max_queue_size: 1024
        action: close_connection_on_full
        close_message: "error: you are too slow"
        // Harsh, but protects server
    }

    // Option 3: Pause subscriptions
    pause_policy {
        max_queue_size: 1024
        action: pause_subscription_on_threshold
        resume_at: 256  // Resume when queue drains to this
        // Graceful, but complex
    }
}

function check_client_backpressure(conn):
    if conn.send_queue.size() > config.backpressure_threshold:
        match config.backpressure_strategy:
            case "drop":
                // Already handled by bounded queue
                pass
            case "disconnect":
                send_notice(conn, "error: send queue full, disconnecting")
                conn.websocket.close()
            case "pause":
                for sub in conn.subscriptions:
                    sub.paused = true
                // Will resume in check_client_resume()
```

#### Implementation Notes

> **nostr-rs-relay approach:** Uses broadcast channel with buffer. Slow clients fall behind and miss messages.

> **strfry approach:** Tracks compressed and uncompressed bytes. Can handle temporary slowness.

> **Source reference:** `nostr-rs-relay` - `broadcast_buffer` config option

### 5.2 Database Backpressure

```pseudo
// Handle database write queue filling up

function submit_event_for_storage(event, conn):
    if write_queue.is_full():
        // Database can't keep up
        return {
            success: false,
            message: "error: relay is overloaded, try again later"
        }

    result = write_queue.enqueue({
        event: event,
        conn_id: conn.id,
        timestamp: now()
    })

    return {success: true}

// Writer thread
function database_writer_loop():
    while running:
        item = write_queue.dequeue(timeout: 1000)
        if item is null:
            continue

        result = store_event(item.event)

        // Send OK back to connection
        send_to_connection(item.conn_id, ["OK", item.event.id, result.success, result.message])

        // Broadcast if stored
        if result.success AND result.stored:
            broadcast_event(item.event)
```

#### Implementation Notes

> **Bounded write queue:** Prevents memory exhaustion during traffic spikes. Return error to clients when full.

> **Source reference:** `nostr-rs-relay` - `event_persist_buffer` config option

---

## 6. Keep-Alive and Timeouts

### 6.1 WebSocket Ping/Pong

```pseudo
// Keep connections alive and detect dead clients

function setup_keepalive(conn, config):
    // Ping interval timer
    every config.ping_interval_seconds:
        if conn.websocket.is_open:
            // Send ping frame
            conn.websocket.ping()

            // Set pong deadline
            conn.pong_deadline = now() + config.pong_timeout_seconds

    // Pong handler
    conn.websocket.on_pong = function():
        conn.pong_deadline = null

// Check for pong timeout
function check_connection_health(conn):
    if conn.pong_deadline AND now() > conn.pong_deadline:
        log("Connection timeout (no pong): " + conn.id)
        conn.websocket.close()
        return false

    return true
```

#### Implementation Notes

> **Ping interval:** strfry uses 55 seconds. Too frequent wastes bandwidth, too infrequent delays dead client detection.

> **Pong timeout:** If no pong received within timeout, assume connection is dead.

> **Source reference:** `strfry:strfry.conf` - `autoPingSeconds: 55`

### 6.2 Idle Timeout

```pseudo
// Disconnect clients that haven't sent anything for too long

function check_idle_timeout(conn, config):
    idle_duration = now() - conn.last_activity

    if idle_duration > config.idle_timeout_seconds:
        log("Idle timeout: " + conn.id + " (idle for " + idle_duration + "s)")
        send_notice(conn, "error: connection idle too long")
        conn.websocket.close()
        return false

    return true

// Run periodically
function idle_check_loop(connection_manager, config):
    every 60 seconds:
        for conn in connection_manager.all_connections():
            check_idle_timeout(conn, config)
```

#### Implementation Notes

> **Activity includes pongs:** Receiving a pong should update last_activity to prevent disconnecting idle-but-alive connections.

> **Source reference:** `nostr-rs-relay:src/server.rs` - 20 minute max quiet time

### 6.3 TCP Keep-Alive

```pseudo
// OS-level keep-alive for detecting dead connections

function configure_tcp_keepalive(socket, config):
    if config.enable_tcp_keepalive:
        // Enable keep-alive
        socket.set_option(SO_KEEPALIVE, true)

        // Time before first probe (seconds)
        socket.set_option(TCP_KEEPIDLE, 60)

        // Interval between probes (seconds)
        socket.set_option(TCP_KEEPINTVL, 10)

        // Number of probes before giving up
        socket.set_option(TCP_KEEPCNT, 6)
```

#### Implementation Notes

> **Why both WebSocket and TCP keep-alive:** WebSocket ping/pong is application-level. TCP keep-alive detects network-level issues like half-open connections.

> **Source reference:** `strfry:src/apps/relay/RelayWebsocket.cpp:221-226` - TCP keepalive setup

---

## Quick Reference Tables

### Connection States

| State | Description | Next States |
|-------|-------------|-------------|
| CONNECTING | HTTP handshake in progress | OPEN, CLOSED |
| OPEN | WebSocket connection active | CLOSING, CLOSED |
| CLOSING | Close handshake in progress | CLOSED |
| CLOSED | Connection terminated | - |

### Threading Models Comparison

| Aspect | Async (Tokio) | Multi-Thread (strfry) | Framework (Khatru) |
|--------|---------------|----------------------|-------------------|
| Complexity | Medium | High | Low |
| Performance | High | Very High | Good |
| Control | Full | Full | Limited |
| Scaling | Good | Excellent | Good |
| Best for | General use | High throughput | Rapid development |

### Timeout Defaults

| Timeout | Default | Purpose |
|---------|---------|---------|
| Read timeout | 30s | Detect hung connections |
| Ping interval | 55s | Keep-alive |
| Pong timeout | 20s | Detect dead connections |
| Idle timeout | 20min | Free resources |
| TCP keepalive | 60s | Detect network issues |

---

## Next Steps

- [06-EVENT-PIPELINE.md](./06-EVENT-PIPELINE.md) - Event validation pipeline
- [07-SUBSCRIPTIONS.md](./07-SUBSCRIPTIONS.md) - Subscription management
- [04-DATABASE.md](./04-DATABASE.md) - Database queries
