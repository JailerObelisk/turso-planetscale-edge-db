# Serverless & Edge Relational Databases with Turso libSQL and PlanetScale

Serverless & Edge Relational Databases with Turso libSQL and PlanetScale — production Agent Skills (turso, planetscale, sqlite, sql, drizzle-sql-pro) with zero-dependency Node.js workspace baseline diagnostics.

- **Repository**: `JailerObelisk/turso-planetscale-edge-db`
- **Skills**: 8 domain-native Agent Skills
- **Stacks**: JSON (Vitess VSchema) / Sharded Primary Vindexes, Sequence Tables & Non-Blocking DDL (1), PostgreSQL SQL / Keyset Seek Pagination, FOR UPDATE SKIP LOCKED & Window Analytics (1), Prisma 6 Schema / PostgreSQL Typed Client, Pooled Direct URLs & Optimistic Locking (1), SQLite 3 / WAL Mode, STRICT Tables, BEGIN IMMEDIATE & External-Content FTS5 (1), TypeScript / @libsql/client Embedded Replicas, Read-Your-Writes Sync & Atomic Batches (1), TypeScript / Cloudflare Workers Runtime (`ExportedHandler`, Web Crypto, Cache API & KV) (1), TypeScript / Drizzle ORM, PostgreSQL pgTable, Row Locking & Keyset Pagination (1), TypeScript / MongoDB Node Driver 6, ESR Compound Indexes & Multi-Document Transactions (1)
- **Diagnostic Runtime**: Node.js ESM built-ins only (`node:fs`, `node:path`) — zero external dependencies, zero network calls, zero subprocesses
- **License**: [MIT](./LICENSE)

## Quick Install

Install the full skill pack with the Agent Skills CLI:

```bash
npx skills add JailerObelisk/turso-planetscale-edge-db
```

List available skills or install specific skills selectively:

```bash
npx skills add JailerObelisk/turso-planetscale-edge-db --list
npx skills add JailerObelisk/turso-planetscale-edge-db --skill turso
npx skills add JailerObelisk/turso-planetscale-edge-db --skill turso --skill planetscale
```

## Skills Catalog

| # | Skill | Title | Category | Stack Profile | Diagnostic Script | Install Command |
| ---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [`turso`](./skills/turso/SKILL.md) | Turso | Edge And Serverless Databases | TypeScript / @libsql/client Embedded Replicas, Read-Your-Writes Sync & Atomic Batches | [`check-turso.mjs`](./skills/turso/scripts/check-turso.mjs) | `npx skills add JailerObelisk/turso-planetscale-edge-db --skill turso` |
| 2 | [`planetscale`](./skills/planetscale/SKILL.md) | PlanetScale | Edge And Serverless Databases | JSON (Vitess VSchema) / Sharded Primary Vindexes, Sequence Tables & Non-Blocking DDL | [`check-planetscale.mjs`](./skills/planetscale/scripts/check-planetscale.mjs) | `npx skills add JailerObelisk/turso-planetscale-edge-db --skill planetscale` |
| 3 | [`sqlite`](./skills/sqlite/SKILL.md) | SQLite | ORMs And Relational Databases | SQLite 3 / WAL Mode, STRICT Tables, BEGIN IMMEDIATE & External-Content FTS5 | [`check-sqlite.mjs`](./skills/sqlite/scripts/check-sqlite.mjs) | `npx skills add JailerObelisk/turso-planetscale-edge-db --skill sqlite` |
| 4 | [`sql`](./skills/sql/SKILL.md) | SQL | ORMs And Relational Databases | PostgreSQL SQL / Keyset Seek Pagination, FOR UPDATE SKIP LOCKED & Window Analytics | [`check-sql.mjs`](./skills/sql/scripts/check-sql.mjs) | `npx skills add JailerObelisk/turso-planetscale-edge-db --skill sql` |
| 5 | [`drizzle-sql-pro`](./skills/drizzle-sql-pro/SKILL.md) | Drizzle SQL Pro | Type-Safe SQL & ORM | TypeScript / Drizzle ORM, PostgreSQL pgTable, Row Locking & Keyset Pagination | [`check-drizzle-sql-pro.mjs`](./skills/drizzle-sql-pro/scripts/check-drizzle-sql-pro.mjs) | `npx skills add JailerObelisk/turso-planetscale-edge-db --skill drizzle-sql-pro` |
| 6 | [`cloudflare-workers`](./skills/cloudflare-workers/SKILL.md) | Cloudflare Workers | Edge & Serverless Cloud | TypeScript / Cloudflare Workers Runtime (`ExportedHandler`, Web Crypto, Cache API & KV) | [`check-cloudflare-workers.mjs`](./skills/cloudflare-workers/scripts/check-cloudflare-workers.mjs) | `npx skills add JailerObelisk/turso-planetscale-edge-db --skill cloudflare-workers` |
| 7 | [`prisma`](./skills/prisma/SKILL.md) | Prisma | ORMs And Relational Databases | Prisma 6 Schema / PostgreSQL Typed Client, Pooled Direct URLs & Optimistic Locking | [`check-prisma.mjs`](./skills/prisma/scripts/check-prisma.mjs) | `npx skills add JailerObelisk/turso-planetscale-edge-db --skill prisma` |
| 8 | [`mongodb`](./skills/mongodb/SKILL.md) | MongoDB | NoSQL And Caching Databases | TypeScript / MongoDB Node Driver 6, ESR Compound Indexes & Multi-Document Transactions | [`check-mongodb.mjs`](./skills/mongodb/scripts/check-mongodb.mjs) | `npx skills add JailerObelisk/turso-planetscale-edge-db --skill mongodb` |

## Skill Summaries & References

| Skill | Summary | References |
| :--- | :--- | :--- |
| [`turso`](./skills/turso/SKILL.md) | Production Turso and libSQL engineering covering local embedded replicas with microsecond reads, explicit `client.sync()` watermarks, parameterized queries, and atomic multi-statement write batches. | [Architecture](./skills/turso/references/architecture-rules.md) · [Checklist](./skills/turso/references/verification-checklist.md) |
| [`planetscale`](./skills/planetscale/SKILL.md) | Production PlanetScale and Vitess engineering covering sharded `vschema.json` primary vindex colocation, consistent unique lookup vindexes, sequence tables, database branches, and non-blocking deploy requests. | [Architecture](./skills/planetscale/references/architecture-rules.md) · [Checklist](./skills/planetscale/references/verification-checklist.md) |
| [`sqlite`](./skills/sqlite/SKILL.md) | Production SQLite 3 embedded database engineering covering WAL concurrency pragmas, `STRICT` typed tables, `BEGIN IMMEDIATE` write-lock hygiene, external-content FTS5 search triggers, and safe online backups. | [Architecture](./skills/sqlite/references/architecture-rules.md) · [Checklist](./skills/sqlite/references/verification-checklist.md) |
| [`sql`](./skills/sql/SKILL.md) | Production relational SQL engineering covering keyset seek pagination, concurrent transactional outbox claiming with `FOR UPDATE SKIP LOCKED`, sargable predicates, `CREATE INDEX CONCURRENTLY`, and window functions. | [Architecture](./skills/sql/references/architecture-rules.md) · [Checklist](./skills/sql/references/verification-checklist.md) |
| [`drizzle-sql-pro`](./skills/drizzle-sql-pro/SKILL.md) | Production Drizzle ORM and PostgreSQL engineering covering strongly typed `pgTable` schemas, atomic `FOR UPDATE` balance transactions, covering indexes, and cursor-based keyset pagination. | [Architecture](./skills/drizzle-sql-pro/references/architecture-rules.md) · [Checklist](./skills/drizzle-sql-pro/references/verification-checklist.md) |
| [`cloudflare-workers`](./skills/cloudflare-workers/SKILL.md) | Production Cloudflare Workers edge engineering using WinterCG Web Standards, Web Crypto HMAC verification, per-request Env bindings, normalized Cache API keys, bounded upstream timeouts, and `ctx.waitUntil` telemetry. | [Architecture](./skills/cloudflare-workers/references/architecture-rules.md) · [Checklist](./skills/cloudflare-workers/references/verification-checklist.md) |
| [`prisma`](./skills/prisma/SKILL.md) | Production Prisma ORM schema modeling and PostgreSQL query engineering covering pooled versus direct migration URLs, exact decimal precision, composite tenant indexes, and expand-contract migrations. | [Architecture](./skills/prisma/references/architecture-rules.md) · [Checklist](./skills/prisma/references/verification-checklist.md) |
| [`mongodb`](./skills/mongodb/SKILL.md) | Production MongoDB document modeling and driver engineering covering ESR compound index ordering, bounded embedded arrays, `Decimal128` accounting, and retryable multi-document replica-set transactions. | [Architecture](./skills/mongodb/references/architecture-rules.md) · [Checklist](./skills/mongodb/references/verification-checklist.md) |

## Repository Layout

Every skill lives under `skills/<slug>/` with five self-contained files:

```text
turso-planetscale-edge-db/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── turso/
        ├── SKILL.md
        ├── package.json
        ├── scripts/check-turso.mjs
        └── references/
            ├── architecture-rules.md
            └── verification-checklist.md
```

## Local Verification

Every diagnostic script runs directly with Node.js (zero `npm install` required) and supports `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node --check skills/turso/scripts/check-turso.mjs
node skills/turso/scripts/check-turso.mjs --json --cwd .
node skills/turso/scripts/check-turso.mjs --schema --cwd .
```

## License

MIT — Copyright (c) Jailer Obelisk. See [LICENSE](./LICENSE).
