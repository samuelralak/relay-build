# Operations Guide

This document covers relay configuration, monitoring, deployment, and operational best practices.

**Related Documents:**
- All previous documents for implementation details
- [11-RAILS-IMPLEMENTATION.md](./11-RAILS-IMPLEMENTATION.md) - Rails-specific guidance

---

## Table of Contents

1. [Configuration Management](#configuration-management)
2. [Monitoring and Metrics](#monitoring-and-metrics)
3. [Logging](#logging)
4. [Health Checks](#health-checks)
5. [Deployment Strategies](#deployment-strategies)
6. [Scaling](#scaling)
7. [Backup and Recovery](#backup-and-recovery)
8. [Security Hardening](#security-hardening)
9. [Troubleshooting](#troubleshooting)

---

## Configuration Management

### Configuration Structure

```pseudo
// config/relay_config.yaml (or environment variables)
relay:
    name: "My NOSTR Relay"
    description: "A personal NOSTR relay"
    pubkey: "abc123..."                    // Relay operator pubkey
    contact: "admin@example.com"
    url: "wss://relay.example.com"

limits:
    // Connection limits
    max_connections: 10000
    max_connections_per_ip: 10
    max_subscriptions_per_connection: 20
    max_filters_per_subscription: 10

    // Query limits
    max_query_limit: 5000
    default_query_limit: 500
    query_timeout_seconds: 10

    // Event limits
    max_event_size_bytes: 131072           // 128 KB
    max_content_size_bytes: 65536          // 64 KB
    max_tag_count: 2000
    max_tag_value_size_bytes: 1024

    // Filter complexity limits
    max_ids_per_filter: 1000
    max_authors_per_filter: 1000
    max_tag_values_per_filter: 256

policies:
    // Authentication
    require_auth_on_connect: false
    require_auth_for_read: false
    require_auth_for_write: false
    auth_challenge_timeout_seconds: 600

    // Access control
    pubkey_whitelist: null                 // null = open, array = restricted
    pubkey_blacklist: []
    kind_whitelist: null
    kind_blacklist: []

    // Proof of work
    min_pow_difficulty: 0                  // 0 = disabled
    min_pow_difficulty_authenticated: 0

    // Rate limiting
    rate_limit_events_per_second: 10
    rate_limit_subscriptions_per_minute: 60

    // Timestamp validation
    max_future_seconds: 900                // 15 minutes
    max_past_seconds: 94608000             // 3 years

features:
    // NIP support
    enable_nip09_deletion: true
    enable_nip40_expiration: true
    enable_nip42_auth: true
    enable_nip45_count: true
    enable_nip50_search: false
    enable_nip77_negentropy: false

database:
    // Maintenance
    expiration_cleanup_interval_seconds: 3600
    vacuum_interval_hours: 24
    checkpoint_interval_minutes: 5

    // Storage
    soft_delete: true                      // vs hard delete
```

### Environment-Based Configuration

```pseudo
// Load configuration based on environment
class Config:
    function load():
        env = ENV['RAILS_ENV'] || 'development'
        base_config = load_yaml('config/relay_config.yaml')
        env_config = load_yaml("config/relay_config.#{env}.yaml")

        // Merge configs (environment overrides base)
        config = deep_merge(base_config, env_config)

        // Override with environment variables
        config = apply_env_overrides(config)

        return config

    function apply_env_overrides(config):
        // Environment variables take precedence
        if ENV['RELAY_NAME']:
            config.relay.name = ENV['RELAY_NAME']

        if ENV['MAX_CONNECTIONS']:
            config.limits.max_connections = ENV['MAX_CONNECTIONS'].to_i

        if ENV['REQUIRE_AUTH']:
            config.policies.require_auth_for_write = ENV['REQUIRE_AUTH'] == 'true'

        // ... more overrides

        return config
```

### Runtime Configuration Updates

```pseudo
// Support hot-reloading for some configurations
class ConfigManager:
    current_config = null
    config_version = 0
    watchers = []

    function reload():
        new_config = Config.load()

        // Validate new config
        if not validate_config(new_config):
            log_error("Invalid configuration, keeping current")
            return false

        // Apply changes that can be hot-reloaded
        hot_reloadable = [
            'limits.rate_limit_events_per_second',
            'policies.pubkey_blacklist',
            'policies.min_pow_difficulty'
        ]

        for path in hot_reloadable:
            old_value = get_nested(current_config, path)
            new_value = get_nested(new_config, path)

            if old_value != new_value:
                log_info("Config changed: #{path}: #{old_value} -> #{new_value}")

        current_config = new_config
        config_version += 1

        // Notify watchers
        for watcher in watchers:
            watcher.on_config_change(current_config)

        return true
```

---

## Monitoring and Metrics

### Key Metrics to Track

```pseudo
// Metrics categories
metrics = {
    // Connection metrics
    "connections_total": counter(),           // Total connections ever
    "connections_active": gauge(),            // Current active connections
    "connections_by_ip": histogram(),         // Distribution by IP

    // Message metrics
    "messages_received_total": counter(labels=["type"]),  // By message type
    "messages_sent_total": counter(labels=["type"]),
    "message_processing_seconds": histogram(labels=["type"]),

    // Event metrics
    "events_received_total": counter(labels=["kind", "result"]),
    "events_stored_total": counter(labels=["kind"]),
    "event_size_bytes": histogram(),
    "signature_verification_seconds": histogram(),

    // Subscription metrics
    "subscriptions_active": gauge(),
    "subscriptions_created_total": counter(),
    "subscription_query_seconds": histogram(),
    "subscription_events_sent": histogram(),

    // Database metrics
    "db_query_seconds": histogram(labels=["operation"]),
    "db_connections_active": gauge(),
    "db_events_count": gauge(),
    "db_size_bytes": gauge(),

    // Error metrics
    "errors_total": counter(labels=["type", "message"]),
    "rate_limit_rejections_total": counter(),
    "auth_failures_total": counter()
}
```

### Prometheus Integration

```pseudo
// Expose metrics endpoint
// GET /metrics

function metrics_endpoint():
    output = []

    // Format as Prometheus text format
    output.append("# HELP nostr_connections_active Current active WebSocket connections")
    output.append("# TYPE nostr_connections_active gauge")
    output.append("nostr_connections_active #{ConnectionManager.count}")

    output.append("# HELP nostr_events_total Total events processed")
    output.append("# TYPE nostr_events_total counter")
    for kind, count in event_counters:
        output.append("nostr_events_total{kind=\"#{kind}\"} #{count}")

    output.append("# HELP nostr_message_duration_seconds Message processing duration")
    output.append("# TYPE nostr_message_duration_seconds histogram")
    for bucket, count in message_duration_buckets:
        output.append("nostr_message_duration_seconds_bucket{le=\"#{bucket}\"} #{count}")

    return output.join("\n")

// Example Prometheus config
// prometheus.yml
scrape_configs:
    - job_name: 'nostr-relay'
      static_configs:
          - targets: ['relay:9090']
      metrics_path: '/metrics'
      scrape_interval: 15s
```

### Grafana Dashboard Queries

```pseudo
// Key dashboard panels

// Connections over time
"rate(nostr_connections_total[5m])"

// Events per second by kind
"sum(rate(nostr_events_total[1m])) by (kind)"

// P99 message processing latency
"histogram_quantile(0.99, rate(nostr_message_duration_seconds_bucket[5m]))"

// Error rate
"rate(nostr_errors_total[5m])"

// Database query latency
"histogram_quantile(0.95, rate(nostr_db_query_seconds_bucket[5m]))"

// Active subscriptions per connection
"nostr_subscriptions_active / nostr_connections_active"
```

### Application Performance Monitoring

```pseudo
// Integration with APM tools (New Relic, Datadog, etc.)

class APMInstrumentation:
    function instrument_event_pipeline():
        return tracer.trace("event.pipeline") do |span|
            span.set_tag("event.kind", event.kind)
            span.set_tag("event.size", event.size)

            yield  // Execute pipeline

            span.set_tag("event.result", result.status)
        end

    function instrument_database_query(query_name):
        return tracer.trace("db.query", resource: query_name) do |span|
            span.set_tag("db.type", "postgresql")

            start = Time.now
            result = yield
            duration = Time.now - start

            span.set_tag("db.rows", result.count)
            span.set_metric("db.duration_ms", duration * 1000)

            return result
        end
```

---

## Logging

### Structured Logging

```pseudo
// Use JSON logging for easy parsing
class Logger:
    function log(level, message, context = {}):
        entry = {
            timestamp: Time.current.iso8601(3),
            level: level,
            message: message,
            service: "nostr-relay",
            environment: ENV['RAILS_ENV'],
            host: Socket.gethostname,
            pid: Process.pid,
            ...context
        }

        output_stream.puts(entry.to_json)

    function info(message, context = {}):
        log("info", message, context)

    function warn(message, context = {}):
        log("warn", message, context)

    function error(message, context = {}, exception = null):
        if exception:
            context.exception = {
                class: exception.class.name,
                message: exception.message,
                backtrace: exception.backtrace.first(10)
            }
        log("error", message, context)
```

### Log Levels and Content

```pseudo
// What to log at each level

// DEBUG: Detailed information for development
logger.debug("Event received", {
    event_id: event.id,
    kind: event.kind,
    pubkey: event.pubkey,
    size: event.raw.length
})

// INFO: Normal operational events
logger.info("Event stored", {
    event_id: event.id,
    kind: event.kind,
    processing_time_ms: elapsed_ms
})

logger.info("Connection established", {
    connection_id: conn.id,
    ip: conn.ip_address,
    user_agent: conn.user_agent
})

// WARN: Potentially problematic situations
logger.warn("Rate limit exceeded", {
    connection_id: conn.id,
    ip: conn.ip_address,
    limit_type: "events_per_second"
})

logger.warn("Query timeout", {
    subscription_id: sub.id,
    query_time_ms: elapsed_ms,
    events_sent: count
})

// ERROR: Errors that need attention
logger.error("Database error", {
    operation: "store_event",
    event_id: event.id
}, exception)

logger.error("Signature verification failed", {
    event_id: event.id,
    pubkey: event.pubkey
})
```

### Log Aggregation

```pseudo
// Ship logs to centralized system (ELK, Loki, etc.)

// Fluentd config example
<source>
    @type tail
    path /var/log/nostr-relay/*.log
    pos_file /var/log/td-agent/nostr-relay.pos
    tag nostr.relay
    <parse>
        @type json
        time_key timestamp
        time_format %Y-%m-%dT%H:%M:%S.%L%z
    </parse>
</source>

<match nostr.**>
    @type elasticsearch
    host elasticsearch
    port 9200
    logstash_format true
    logstash_prefix nostr-relay
</match>
```

---

## Health Checks

### Health Check Endpoints

```pseudo
// GET /health - Basic health check
function health_check():
    return {
        status: "ok",
        timestamp: Time.current.iso8601
    }

// GET /health/ready - Readiness check (for k8s)
function readiness_check():
    checks = {
        database: check_database(),
        redis: check_redis(),
        websocket: check_websocket_server()
    }

    all_healthy = checks.values.all? { |c| c.healthy }

    return {
        status: all_healthy ? "ready" : "not_ready",
        checks: checks
    }

// GET /health/live - Liveness check (for k8s)
function liveness_check():
    // Basic check that process is responding
    return {
        status: "alive",
        uptime_seconds: Process.clock_gettime(Process::CLOCK_MONOTONIC) - START_TIME,
        memory_mb: get_memory_usage_mb()
    }

function check_database():
    try:
        start = Time.now
        ActiveRecord::Base.connection.execute("SELECT 1")
        latency = Time.now - start

        return {
            healthy: true,
            latency_ms: latency * 1000
        }
    catch Exception as e:
        return {
            healthy: false,
            error: e.message
        }

function check_redis():
    try:
        start = Time.now
        Redis.current.ping
        latency = Time.now - start

        return {
            healthy: true,
            latency_ms: latency * 1000
        }
    catch Exception as e:
        return {
            healthy: false,
            error: e.message
        }
```

### Self-Healing Patterns

```pseudo
// Automatic recovery from common issues

class HealthMonitor:
    function start():
        schedule_recurring(this.check_and_heal, interval: 30.seconds)

    function check_and_heal():
        // Check database connections
        if database_connections_exhausted():
            log_warn("Database connections exhausted, clearing pool")
            ActiveRecord::Base.clear_active_connections!

        // Check memory usage
        if memory_usage_mb() > MAX_MEMORY_MB:
            log_warn("High memory usage, triggering GC")
            GC.start(full_mark: true, immediate_sweep: true)

        // Check for stuck connections
        stuck_connections = find_stuck_connections(threshold: 5.minutes)
        for conn in stuck_connections:
            log_warn("Closing stuck connection", { connection_id: conn.id })
            conn.close()

        // Check for expired subscriptions
        cleanup_stale_subscriptions()
```

---

## Deployment Strategies

### Container Deployment

```pseudo
// Dockerfile
FROM ruby:3.2-slim

// Install dependencies
RUN apt-get update && apt-get install -y \
    build-essential \
    libpq-dev \
    libsecp256k1-dev \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

// Install gems
COPY Gemfile Gemfile.lock ./
RUN bundle install --deployment --without development test

// Copy application
COPY . .

// Precompile assets (if any)
RUN bundle exec rails assets:precompile

// Health check
HEALTHCHECK --interval=30s --timeout=3s \
    CMD curl -f http://localhost:3000/health || exit 1

// Run
EXPOSE 3000
CMD ["bundle", "exec", "puma", "-C", "config/puma.rb"]
```

### Kubernetes Deployment

```pseudo
// kubernetes/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
    name: nostr-relay
spec:
    replicas: 3
    selector:
        matchLabels:
            app: nostr-relay
    template:
        metadata:
            labels:
                app: nostr-relay
        spec:
            containers:
                - name: relay
                  image: nostr-relay:latest
                  ports:
                      - containerPort: 3000
                  env:
                      - name: RAILS_ENV
                        value: production
                      - name: DATABASE_URL
                        valueFrom:
                            secretKeyRef:
                                name: nostr-secrets
                                key: database-url
                  resources:
                      requests:
                          memory: "256Mi"
                          cpu: "250m"
                      limits:
                          memory: "1Gi"
                          cpu: "1000m"
                  readinessProbe:
                      httpGet:
                          path: /health/ready
                          port: 3000
                      initialDelaySeconds: 5
                      periodSeconds: 10
                  livenessProbe:
                      httpGet:
                          path: /health/live
                          port: 3000
                      initialDelaySeconds: 15
                      periodSeconds: 20

// kubernetes/service.yaml
apiVersion: v1
kind: Service
metadata:
    name: nostr-relay
spec:
    selector:
        app: nostr-relay
    ports:
        - port: 80
          targetPort: 3000
    type: LoadBalancer

// kubernetes/ingress.yaml (for WebSocket support)
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
    name: nostr-relay
    annotations:
        nginx.ingress.kubernetes.io/proxy-read-timeout: "3600"
        nginx.ingress.kubernetes.io/proxy-send-timeout: "3600"
        nginx.ingress.kubernetes.io/websocket-services: "nostr-relay"
spec:
    rules:
        - host: relay.example.com
          http:
              paths:
                  - path: /
                    pathType: Prefix
                    backend:
                        service:
                            name: nostr-relay
                            port:
                                number: 80
    tls:
        - hosts:
              - relay.example.com
          secretName: relay-tls
```

### Reverse Proxy Configuration

```pseudo
// nginx.conf (for WebSocket support)
upstream relay_backend {
    server 127.0.0.1:3000;
    keepalive 64;
}

server {
    listen 443 ssl http2;
    server_name relay.example.com;

    ssl_certificate /etc/letsencrypt/live/relay.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/relay.example.com/privkey.pem;

    // WebSocket specific settings
    location / {
        proxy_pass http://relay_backend;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        // Timeout settings for long-lived connections
        proxy_read_timeout 86400s;
        proxy_send_timeout 86400s;

        // Buffer settings
        proxy_buffering off;
        proxy_buffer_size 8k;
    }
}
```

---

## Scaling

### Horizontal Scaling Considerations

```pseudo
// Challenges with horizontal scaling

1. WebSocket sessions are stateful
   - Sticky sessions needed (IP hash or cookie)
   - Or use shared state (Redis)

2. Subscriptions need cross-instance broadcast
   - Redis pub/sub for event distribution
   - Each instance subscribes to broadcast channel

3. Database connections multiply
   - Use connection pooler (PgBouncer)
   - Optimize pool sizes

// Solution: Shared state architecture
┌─────────┐     ┌─────────┐     ┌─────────┐
│ Client  │     │ Client  │     │ Client  │
└────┬────┘     └────┬────┘     └────┬────┘
     │               │               │
     ▼               ▼               ▼
┌─────────────────────────────────────────┐
│           Load Balancer (Sticky)        │
└─────────────────────────────────────────┘
     │               │               │
     ▼               ▼               ▼
┌─────────┐     ┌─────────┐     ┌─────────┐
│ Relay 1 │     │ Relay 2 │     │ Relay 3 │
└────┬────┘     └────┬────┘     └────┬────┘
     │               │               │
     └───────────────┼───────────────┘
                     │
              ┌──────▼──────┐
              │    Redis    │
              │  (pub/sub)  │
              └──────┬──────┘
                     │
              ┌──────▼──────┐
              │  PostgreSQL │
              │ (PgBouncer) │
              └─────────────┘
```

### Cross-Instance Event Broadcasting

```pseudo
class DistributedBroadcaster:
    CHANNEL = "nostr:events:broadcast"

    // Publisher side
    function broadcast_event(event, source_instance):
        message = {
            event_id: event.id,
            event_json: event.raw_event,
            source_instance: source_instance,
            timestamp: Time.current.to_f
        }

        Redis.publish(CHANNEL, message.to_json)

    // Subscriber side (each instance runs this)
    function subscribe_to_broadcasts():
        Redis.subscribe(CHANNEL) do |on|
            on.message do |channel, message|
                data = JSON.parse(message)

                // Skip if from this instance
                next if data['source_instance'] == INSTANCE_ID

                // Broadcast to local connections
                local_broadcast(data['event_json'])
            end
        end

    function local_broadcast(event_json):
        event = JSON.parse(event_json)

        // Find matching local subscriptions
        ConnectionManager.each_local_connection do |conn|
            matching_subs = conn.state.subscriptions.values.select do |sub|
                FilterMatcher.matches?(event, sub.filters)
            end

            for sub in matching_subs:
                conn.send_event(sub.id, event)
            end
        end
```

### Database Scaling

```pseudo
// Read replicas for query load
database_config:
    primary:
        host: primary.db.example.com
        database: nostr_relay
    replica:
        host: replica.db.example.com
        database: nostr_relay
        replica: true

// In application
class Event:
    // Write to primary
    function save():
        connected_to(:primary) do
            super
        end

    // Read from replica
    scope :search do
        connected_to(:replica) do
            // Query logic
        end

// PgBouncer config
[databases]
nostr_relay = host=localhost dbname=nostr_relay pool_size=20

[pgbouncer]
pool_mode = transaction
max_client_conn = 1000
default_pool_size = 20
```

---

## Backup and Recovery

### Database Backup Strategy

```pseudo
// Automated backup script
function backup_database():
    timestamp = Time.current.strftime("%Y%m%d_%H%M%S")
    backup_file = "nostr_relay_#{timestamp}.sql.gz"

    // Create backup
    command = """
        pg_dump -h #{db_host} -U #{db_user} -d nostr_relay \
            --format=custom \
            --compress=9 \
            | gzip > /backups/#{backup_file}
    """
    execute(command)

    // Upload to object storage
    upload_to_s3(backup_file, "s3://backups/nostr-relay/")

    // Clean old local backups
    cleanup_old_backups(keep_days: 7)

    log_info("Backup completed", { file: backup_file })

// Schedule
// crontab entry
0 */6 * * * /app/bin/backup_database
```

### Point-in-Time Recovery

```pseudo
// Enable WAL archiving for PostgreSQL
// postgresql.conf
archive_mode = on
archive_command = 'aws s3 cp %p s3://backups/wal/%f'

// Recovery
function restore_to_point_in_time(target_time):
    // Stop relay
    stop_relay()

    // Restore base backup
    restore_base_backup(latest_before(target_time))

    // Configure recovery
    write_recovery_conf("""
        restore_command = 'aws s3 cp s3://backups/wal/%f %p'
        recovery_target_time = '#{target_time}'
        recovery_target_action = 'promote'
    """)

    // Start PostgreSQL (will replay WAL)
    start_postgresql()

    // Wait for recovery
    wait_for_recovery_complete()

    // Start relay
    start_relay()
```

### Event Export/Import

```pseudo
// Export events for backup or migration
function export_events(output_path, filters = {}):
    File.open(output_path, 'w') do |file|
        Event.where(filters).find_each(batch_size: 1000) do |event|
            file.puts(event.raw_event.to_json)
        end
    end

// Import events
function import_events(input_path):
    imported = 0
    errors = 0

    File.foreach(input_path) do |line|
        event_data = JSON.parse(line)

        validator = EventValidator.new(event_data, nil)
        if validator.validate():
            EventStore.new(event_data).save()
            imported += 1
        else:
            log_warn("Import error", { error: validator.errors.first })
            errors += 1
        end
    end

    log_info("Import complete", { imported: imported, errors: errors })
```

---

## Security Hardening

### Network Security

```pseudo
// Firewall rules (iptables/ufw)
// Allow only necessary ports

// SSH (restricted)
-A INPUT -p tcp --dport 22 -s admin_ip/32 -j ACCEPT

// HTTPS (public)
-A INPUT -p tcp --dport 443 -j ACCEPT

// HTTP (redirect to HTTPS)
-A INPUT -p tcp --dport 80 -j ACCEPT

// PostgreSQL (internal only)
-A INPUT -p tcp --dport 5432 -s 10.0.0.0/8 -j ACCEPT

// Redis (internal only)
-A INPUT -p tcp --dport 6379 -s 10.0.0.0/8 -j ACCEPT

// Drop everything else
-A INPUT -j DROP
```

### Application Security

```pseudo
// Security headers
class SecurityMiddleware:
    function call(env):
        status, headers, body = app.call(env)

        // Add security headers
        headers['X-Frame-Options'] = 'DENY'
        headers['X-Content-Type-Options'] = 'nosniff'
        headers['X-XSS-Protection'] = '1; mode=block'
        headers['Strict-Transport-Security'] = 'max-age=31536000; includeSubDomains'
        headers['Content-Security-Policy'] = "default-src 'self'"

        return [status, headers, body]

// Input validation
function sanitize_input(data):
    // Reject null bytes
    if data.include?("\x00"):
        raise InvalidInputError("null bytes not allowed")

    // Validate UTF-8
    unless data.valid_encoding?:
        raise InvalidInputError("invalid encoding")

    // Size limits checked elsewhere

    return data
```

### Secret Management

```pseudo
// Use environment variables for secrets
// Never commit secrets to source control

// .env (gitignored)
DATABASE_URL=postgres://user:pass@host/db
REDIS_URL=redis://host:6379
SECRET_KEY_BASE=long_random_string
RELAY_PRIVKEY=hex_private_key

// In production, use secret management service
// AWS Secrets Manager, HashiCorp Vault, etc.

class Secrets:
    function get(key):
        if Rails.env.production?:
            return fetch_from_vault(key)
        else:
            return ENV[key]
```

---

## Troubleshooting

### Common Issues

```pseudo
// Issue: High memory usage
diagnosis:
    - Check for memory leaks in long-running connections
    - Monitor subscription count per connection
    - Look for large events being held in memory

solutions:
    - Implement connection idle timeout
    - Limit subscriptions per connection
    - Stream large query results instead of loading all at once

// Issue: Slow queries
diagnosis:
    - Enable query logging (log queries > 100ms)
    - Check EXPLAIN ANALYZE for slow queries
    - Monitor index usage

solutions:
    - Add missing indexes
    - Optimize query patterns
    - Implement query timeout

// Issue: Connection drops
diagnosis:
    - Check nginx/proxy timeout settings
    - Monitor server resource usage
    - Look for network issues

solutions:
    - Increase proxy timeouts
    - Implement keepalive/ping-pong
    - Add connection health monitoring

// Issue: Events not broadcasting
diagnosis:
    - Check Redis pub/sub connectivity
    - Verify subscription matching logic
    - Monitor broadcast queue size

solutions:
    - Ensure Redis is healthy
    - Check subscription filters are correct
    - Implement broadcast monitoring
```

### Debug Mode

```pseudo
// Enable debug mode for troubleshooting
config.debug_mode = ENV['DEBUG_MODE'] == 'true'

if config.debug_mode:
    // Log all messages
    logger.level = :debug

    // Log all SQL queries
    ActiveRecord::Base.logger = Logger.new(STDOUT)

    // Log subscription matching
    SubscriptionMatcher.debug = true

    // Add timing to all operations
    enable_timing_instrumentation()

// Debug endpoint (protected)
// GET /debug/subscriptions
function debug_subscriptions():
    require_admin_auth()

    return {
        total_subscriptions: SubscriptionManager.count,
        subscriptions_by_connection: SubscriptionManager.group_by_connection,
        index_sizes: SubscriptionMatcher.index_sizes
    }
```

### Performance Profiling

```pseudo
// Profile specific operations
function profile_event_processing(event):
    profile = {}

    profile['parse'] = time_block { parse_event(event) }
    profile['validate_structure'] = time_block { validate_structure(event) }
    profile['verify_signature'] = time_block { verify_signature(event) }
    profile['check_policies'] = time_block { check_policies(event) }
    profile['store'] = time_block { store_event(event) }
    profile['broadcast'] = time_block { broadcast_event(event) }

    profile['total'] = profile.values.sum

    if profile['total'] > 100:  // ms
        log_warn("Slow event processing", profile)

    return profile

function time_block():
    start = Process.clock_gettime(Process::CLOCK_MONOTONIC)
    yield
    finish = Process.clock_gettime(Process::CLOCK_MONOTONIC)
    return (finish - start) * 1000  // ms
```

---

## Summary

Operating a NOSTR relay requires attention to:

1. **Configuration:** Flexible, environment-aware settings with hot-reload support
2. **Monitoring:** Comprehensive metrics, alerting, and dashboards
3. **Logging:** Structured logs for debugging and analysis
4. **Health checks:** Readiness and liveness probes for orchestration
5. **Deployment:** Containerized, with proper reverse proxy configuration
6. **Scaling:** Shared state architecture for horizontal scaling
7. **Backup:** Regular backups with point-in-time recovery capability
8. **Security:** Network isolation, security headers, secret management
9. **Troubleshooting:** Debug tools and profiling capabilities

---

## Appendix: Quick Reference

### Essential Commands

```bash
# Check relay health
curl -s https://relay.example.com/health | jq

# View recent logs
tail -f /var/log/nostr-relay/production.log | jq

# Database connections
psql -c "SELECT count(*) FROM pg_stat_activity WHERE datname='nostr_relay'"

# Redis pub/sub status
redis-cli pubsub numsub nostr:events:broadcast

# Event count
psql -c "SELECT kind, count(*) FROM events GROUP BY kind ORDER BY count DESC"
```

### Useful Queries

```sql
-- Events by kind (last 24h)
SELECT kind, count(*)
FROM events
WHERE created_at > extract(epoch from now() - interval '24 hours')
GROUP BY kind
ORDER BY count DESC;

-- Top event publishers
SELECT pubkey, count(*) as event_count
FROM events
GROUP BY pubkey
ORDER BY event_count DESC
LIMIT 20;

-- Database size
SELECT pg_size_pretty(pg_database_size('nostr_relay'));

-- Index usage
SELECT indexrelname, idx_scan, idx_tup_read
FROM pg_stat_user_indexes
ORDER BY idx_scan DESC;
```

---

**End of Guide**

This completes the NOSTR relay implementation guide. For questions or updates, refer to the NIP specifications at https://github.com/nostr-protocol/nips.
