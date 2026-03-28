---
name: infrastructure
description: "Use this skill when designing or debugging system infrastructure — load balancing, caching strategies, CDN setup, monitoring, logging, or observability. Trigger when the user mentions scaling, caching layers, health checks, structured logging, alerting, metrics, traces, Nginx, HAProxy, Prometheus, Grafana, or distributed system reliability."
---

## When to Use
- Designing caching strategies (browser, CDN, application, database)
- Setting up or configuring load balancers
- Implementing health checks and readiness probes
- Building monitoring, logging, or alerting pipelines
- Planning observability (metrics, logs, traces)
- Scaling a service or diagnosing performance issues

## Core Concepts

### Caching Layers (Top to Bottom)

| Layer | Tool | TTL | Invalidation |
|---|---|---|---|
| Browser | Cache-Control headers | 1hr–1yr (static assets) | Versioned filenames (`app.a1b2c3.js`) |
| CDN | CloudFront / Cloudflare | 5min–24hr | Purge API or versioned URLs |
| Application | Redis / Memcached | 1min–1hr | Write-through or cache-aside |
| Database | Query cache / materialized views | Varies | Refresh on write or schedule |

### Load Balancer Types
- **L4 (TCP)**: Fast, protocol-agnostic, no request inspection. Use for databases, gRPC.
- **L7 (HTTP)**: Path/header-based routing, SSL termination, sticky sessions. Use for web APIs.
- **Algorithms**: Round-robin (default), least connections (uneven workloads), IP hash (session affinity).

### Three Pillars of Observability
- **Metrics**: Numeric time-series (request rate, latency p50/p95/p99, error rate, CPU/memory)
- **Logs**: Structured events with context (JSON, not plaintext)
- **Traces**: Request flow across services (distributed tracing with trace IDs)

## Patterns & Examples

### Cache-Control Headers

```typescript
// Static assets — immutable, long cache, versioned filenames
app.use("/static", express.static("public", {
  maxAge: "1y",
  immutable: true,
}));

// API responses — short cache, must revalidate
app.get("/api/products", (req, res) => {
  res.set("Cache-Control", "public, max-age=60, stale-while-revalidate=300");
  res.json(products);
});

// Private/user-specific — no shared cache
app.get("/api/me", authenticate, (req, res) => {
  res.set("Cache-Control", "private, max-age=0, must-revalidate");
  res.json(req.user);
});
```

### Nginx as Reverse Proxy + Load Balancer

```nginx
upstream api {
    least_conn;
    server app1:3000;
    server app2:3000;
    server app3:3000;
}

server {
    listen 80;
    server_name api.example.com;

    location / {
        proxy_pass http://api;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_connect_timeout 5s;
        proxy_read_timeout 30s;
        proxy_send_timeout 10s;
    }

    location /health {
        access_log off;
        return 200 "ok";
    }
}
```

### Health Checks & Readiness Probes

```typescript
// Liveness — is the process alive?
app.get("/health/live", (req, res) => res.status(200).json({ status: "ok" }));

// Readiness — can it serve traffic?
app.get("/health/ready", async (req, res) => {
  try {
    await db.query("SELECT 1");
    await redis.ping();
    res.status(200).json({ status: "ready" });
  } catch (err) {
    res.status(503).json({ status: "not ready", error: err.message });
  }
});
```

```yaml
# Kubernetes probes
livenessProbe:
  httpGet: { path: /health/live, port: 3000 }
  initialDelaySeconds: 5
  periodSeconds: 10
readinessProbe:
  httpGet: { path: /health/ready, port: 3000 }
  initialDelaySeconds: 10
  periodSeconds: 5
  failureThreshold: 3
```

### Structured Logging

```typescript
import pino from "pino";

const logger = pino({
  level: process.env.LOG_LEVEL || "info",
  formatters: {
    level: (label) => ({ level: label }),
  },
  redact: ["req.headers.authorization", "body.password"],
});

// Attach request context via middleware
app.use((req, res, next) => {
  req.log = logger.child({
    requestId: req.headers["x-request-id"] || crypto.randomUUID(),
    method: req.method,
    path: req.path,
  });
  next();
});

// Usage in handlers
req.log.info({ userId: user.id }, "User logged in");
req.log.error({ err, orderId }, "Payment processing failed");
```

### Prometheus Metrics

```typescript
import { Registry, Counter, Histogram, collectDefaultMetrics } from "prom-client";

const register = new Registry();
collectDefaultMetrics({ register });

const httpRequestDuration = new Histogram({
  name: "http_request_duration_seconds",
  help: "Duration of HTTP requests",
  labelNames: ["method", "route", "status"],
  buckets: [0.01, 0.05, 0.1, 0.5, 1, 5],
  registers: [register],
});

const httpRequestTotal = new Counter({
  name: "http_requests_total",
  help: "Total HTTP requests",
  labelNames: ["method", "route", "status"],
  registers: [register],
});

// Middleware
app.use((req, res, next) => {
  const end = httpRequestDuration.startTimer();
  res.on("finish", () => {
    const labels = { method: req.method, route: req.route?.path || req.path, status: res.statusCode };
    end(labels);
    httpRequestTotal.inc(labels);
  });
  next();
});

app.get("/metrics", async (req, res) => {
  res.set("Content-Type", register.contentType);
  res.end(await register.metrics());
});
```

### Alerting Thresholds (Starting Points)

| Metric | Warning | Critical |
|---|---|---|
| Error rate (5xx) | > 1% | > 5% |
| p95 latency | > 500ms | > 2s |
| p99 latency | > 1s | > 5s |
| CPU utilization | > 70% | > 90% |
| Memory utilization | > 75% | > 90% |
| Disk usage | > 80% | > 95% |
| Queue depth | > 1000 | > 10000 |

## Common Mistakes
- Caching without invalidation strategy — stale data in production
- No health checks — load balancer sends traffic to dead instances
- Unstructured logs — impossible to search or aggregate
- High-cardinality labels in metrics (user IDs as labels → memory explosion)
- Alerting on raw values instead of rates/percentages
- No request IDs — can't correlate logs across services
- Ignoring p99 latency — averages hide tail latency problems
- CDN caching authenticated responses — data leaks

## Quick Reference

```bash
# Nginx
nginx -t                          # test config
nginx -s reload                   # reload without downtime

# Prometheus queries (PromQL)
rate(http_requests_total[5m])                    # request rate
histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))  # p95
sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))  # error rate

# Curl for testing
curl -I https://example.com       # check cache headers
curl -w "time_total: %{time_total}\n" -o /dev/null -s https://example.com  # latency

# Cache-Control cheat sheet
# public, max-age=3600           → CDN + browser cache 1hr
# private, no-cache              → browser only, always revalidate
# no-store                       → never cache
# immutable                      → never revalidate (use with versioned URLs)
# stale-while-revalidate=300     → serve stale for 5min while fetching fresh
```
