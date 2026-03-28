---
name: database
description: "Use this skill when designing database schemas, writing queries, optimizing query performance, choosing between SQL and NoSQL, setting up migrations, or implementing caching with Redis. Trigger when the user mentions PostgreSQL, MySQL, MongoDB, Redis, indexing, N+1 queries, normalization, connection pooling, or data modeling."
---

## When to Use
- Designing or reviewing database schemas
- Writing or optimizing SQL/NoSQL queries
- Debugging slow queries or N+1 problems
- Choosing between SQL vs NoSQL for a use case
- Setting up migrations, connection pooling, or Redis caching
- Planning indexing strategies

## Core Concepts

### Normalization (When to Apply)
- **1NF**: No repeating groups, atomic values
- **2NF**: No partial dependencies (every non-key column depends on the full primary key)
- **3NF**: No transitive dependencies (non-key columns don't depend on other non-key columns)
- Denormalize intentionally for read-heavy workloads — add a comment explaining why

### SQL vs NoSQL Decision
| Use SQL (Postgres/MySQL) | Use NoSQL (MongoDB/DynamoDB) |
|---|---|
| Complex relationships/joins | Document-shaped data, few joins |
| ACID transactions required | High write throughput needed |
| Data integrity is critical | Schema evolves frequently |
| Reporting / analytics | Hierarchical or nested data |
| Most CRUD applications | Time-series, event logs, caching |

### Indexing Rules of Thumb
- Index columns used in WHERE, JOIN, ORDER BY
- Composite indexes: put equality columns first, range columns last
- Covering indexes avoid table lookups entirely
- Don't over-index — each index slows writes
- Partial indexes for filtered queries: `CREATE INDEX idx ON orders(status) WHERE status = 'pending'`

## Patterns & Examples

### PostgreSQL Schema Design

```sql
-- Use UUIDs for public-facing IDs, serial for internal
CREATE TABLE users (
  id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  public_id   UUID DEFAULT gen_random_uuid() UNIQUE NOT NULL,
  email       TEXT UNIQUE NOT NULL,
  name        TEXT NOT NULL,
  role        TEXT NOT NULL DEFAULT 'user' CHECK (role IN ('admin', 'user', 'editor')),
  created_at  TIMESTAMPTZ DEFAULT now(),
  updated_at  TIMESTAMPTZ DEFAULT now()
);

-- Junction table for many-to-many
CREATE TABLE user_teams (
  user_id  BIGINT REFERENCES users(id) ON DELETE CASCADE,
  team_id  BIGINT REFERENCES teams(id) ON DELETE CASCADE,
  role     TEXT NOT NULL DEFAULT 'member',
  PRIMARY KEY (user_id, team_id)
);

-- Composite index for common query pattern
CREATE INDEX idx_orders_user_status ON orders(user_id, status);
```

### N+1 Query Detection & Fix

```typescript
// BAD: N+1 — 1 query for posts + N queries for authors
const posts = await db.query("SELECT * FROM posts LIMIT 20");
for (const post of posts) {
  post.author = await db.query("SELECT * FROM users WHERE id = $1", [post.author_id]);
}

// GOOD: Single query with JOIN
const posts = await db.query(`
  SELECT p.*, u.name as author_name, u.email as author_email
  FROM posts p
  JOIN users u ON u.id = p.author_id
  LIMIT 20
`);

// GOOD: Batch load with IN clause
const authorIds = posts.map(p => p.author_id);
const authors = await db.query("SELECT * FROM users WHERE id = ANY($1)", [authorIds]);
```

### Query Optimization

```sql
-- Use EXPLAIN ANALYZE to diagnose
EXPLAIN ANALYZE SELECT * FROM orders WHERE user_id = 42 AND status = 'pending';

-- Avoid SELECT * in production queries
SELECT id, status, total, created_at FROM orders WHERE user_id = 42;

-- Paginate with cursor, not OFFSET (OFFSET scans skipped rows)
-- BAD:  SELECT * FROM orders ORDER BY id LIMIT 20 OFFSET 10000;
-- GOOD:
SELECT * FROM orders WHERE id > $last_seen_id ORDER BY id LIMIT 20;
```

### Migration Pattern (Knex.js)

```typescript
export async function up(knex: Knex) {
  await knex.schema.createTable("products", (t) => {
    t.bigIncrements("id").primary();
    t.text("name").notNullable();
    t.decimal("price", 10, 2).notNullable();
    t.bigInteger("category_id").references("id").inTable("categories");
    t.timestamps(true, true);
    t.index(["category_id"]);
  });
}

export async function down(knex: Knex) {
  await knex.schema.dropTable("products");
}
```

### Connection Pooling

```typescript
// PostgreSQL with pg-pool
import { Pool } from "pg";
const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
  max: 20,             // max connections
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 2000,
});

// Always release connections
const client = await pool.connect();
try {
  const result = await client.query("SELECT ...");
} finally {
  client.release();
}
```

### Redis Caching Patterns

```typescript
import Redis from "ioredis";
const redis = new Redis(process.env.REDIS_URL);

// Cache-aside pattern
async function getUser(id: string) {
  const cached = await redis.get(`user:${id}`);
  if (cached) return JSON.parse(cached);

  const user = await db.query("SELECT * FROM users WHERE id = $1", [id]);
  await redis.set(`user:${id}`, JSON.stringify(user), "EX", 3600); // 1hr TTL
  return user;
}

// Invalidate on write
async function updateUser(id: string, data: Partial<User>) {
  await db.query("UPDATE users SET ... WHERE id = $1", [id]);
  await redis.del(`user:${id}`);
}

// Rate limiting with Redis
async function isRateLimited(ip: string, limit = 100, windowSec = 60) {
  const key = `ratelimit:${ip}`;
  const count = await redis.incr(key);
  if (count === 1) await redis.expire(key, windowSec);
  return count > limit;
}
```

### MongoDB — When It Fits

```typescript
// Embed when data is read together and bounded
const orderSchema = {
  _id: ObjectId,
  userId: ObjectId,
  items: [                       // embedded — always read with order
    { productId: ObjectId, name: "Widget", qty: 2, price: 9.99 }
  ],
  shippingAddress: { ... },      // embedded — 1:1 with order
  status: "shipped",
};

// Reference when data is unbounded or shared
const commentSchema = {
  _id: ObjectId,
  postId: ObjectId,              // reference — unbounded comments per post
  authorId: ObjectId,
  text: "...",
};
```

## Common Mistakes
- Using OFFSET for pagination on large tables (use cursor-based)
- Missing indexes on foreign key columns
- Not using transactions for multi-table writes
- Storing money as floating point — use `DECIMAL(10,2)` or integer cents
- N+1 queries from ORMs (always check generated SQL)
- No connection pooling — opening new connections per request
- Redis without TTL — memory grows forever
- Running migrations without a rollback plan

## Quick Reference

```sql
-- Useful Postgres commands
\dt                              -- list tables
\d+ tablename                    -- describe table with details
\di                              -- list indexes
SELECT pg_size_pretty(pg_total_relation_size('tablename'));

-- Find slow queries
SELECT query, mean_exec_time, calls
FROM pg_stat_statements ORDER BY mean_exec_time DESC LIMIT 10;

-- Find missing indexes
SELECT relname, seq_scan, idx_scan
FROM pg_stat_user_tables WHERE seq_scan > 1000 AND idx_scan = 0;

-- Kill long-running queries
SELECT pg_terminate_backend(pid) FROM pg_stat_activity
WHERE state = 'active' AND query_start < now() - interval '5 minutes';
```

```bash
# Redis CLI
redis-cli MONITOR          # watch all commands in real-time
redis-cli INFO memory      # memory usage
redis-cli --bigkeys        # find large keys
```
