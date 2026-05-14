# Nolxy

API gateway and management platform I built from scratch over the past year.

🌐 [nolxy.com](https://nolxy.com)

---

## What it is

Nolxy sits between your consumers and your backend. Requests hit the gateway first: it authenticates, rate-limits, caches, and proxies them to your upstream service.

```
Consumer -> Nolxy -> Your Backend
```

The idea started from a real need: I wanted something self-serve, with real-time analytics and a developer portal, without having to wire up a dozen separate tools.

---

## What it does

**Routing and proxying**: map a public path to any upstream URL. Parametric routes, per-route timeouts, allowed methods, optional backend secret header.

**Caching**: two-tier: in-process LRU plus Redis. Cache HITs skip most of the pipeline. TTL, cacheable status codes, and cache key headers are all configurable per route.

**Rate limiting and quotas**: per-key RPS limits enforced with Redis Lua scripts for atomic counters. Monthly quota tracked separately. Proper 429 with Retry-After on RPS breach.

**Circuit breaker**: opens after N failures in a time window, returns 503 immediately instead of hammering a dead upstream. Current state exposed via X-Circuit-State header.

**Retries**: configurable count and base delay, exponential backoff, retry on specific status codes.

**Security**: API keys hashed at rest, per-key IP allowlist/blocklist with CIDR support, key scoping to specific routes, CSRF protection, path sanitization, hardened headers, body size limits. DDoS protection at iptables, TCP, and application level.

**CORS**: handled at the gateway per route so backends don't need to touch it.

**Request validation**: JSON Schema validation per route and method. Invalid requests are rejected before reaching the upstream, with structured 400 errors listing each failing field.

**Request transformations**: simple pipeline to trim, rename, add, or remove fields on request and response bodies.

**Observability**: real-time analytics dashboard with request counts, latency breakdown (gateway vs upstream), success rate, cache hit rate, bandwidth. Per-request logs with 30+ fields. Country-level geo map. Webhook notifications for quota warnings and circuit breaker events. Log streaming to Datadog or any HTTP endpoint.

**Gateway as Code**: define routes in a JSON config file, sync with the CLI. Dry-run support. Service Accounts for CI/CD pipelines. Route identity is by name so changing a path preserves the analytics history.

**Developer portal**: auto-generated per user. Includes an OpenAPI 3.0 spec, route listing with descriptions, and self-serve API key generation for consumers.

**Custom domains**: point your own domain to the gateway with DNS verification and full Cloudflare support.

---

## Stack

Node.js, TypeScript, Fastify, PostgreSQL, Redis, ClickHouse, Next.js, Docker, Cloudflare Tunnel, GitHub Actions.

Deployed on a Netcup VPS behind Cloudflare. Frontend on Cloudflare Pages.

---

## Status

Live at [nolxy.com](https://nolxy.com). Free tier available, no credit card required.
