# Turso Planetscale Edge Db

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-JailerObelisk%2Fturso-planetscale-edge-db-0A66C2?logo=github)](https://skills.sh/JailerObelisk/turso-planetscale-edge-db)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/JailerObelisk/turso-planetscale-edge-db)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/JailerObelisk/turso-planetscale-edge-db)

Production-ready AI coding agent skills for **Turso Planetscale Edge Db** (`turso`, `planetscale`, `sqlite`, `sql`, `drizzle-sql-pro`, `cloudflare-workers`, `prisma`, `mongodb`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install

Install any individual skill with the [`skills`](https://www.npmjs.com/package/skills) CLI:

```bash
npx skills add JailerObelisk/turso-planetscale-edge-db@turso
```

Or install the complete repository pack:

```bash
npx skills add JailerObelisk/turso-planetscale-edge-db
npx skills add JailerObelisk/turso-planetscale-edge-db --skill turso --skill planetscale
```

## Included Skills (8)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`turso`](./skills/turso/SKILL.md)** | Edge And Serverless Databases | [`check-turso.mjs`](./skills/turso/scripts/check-turso.mjs) | `npx skills add JailerObelisk/turso-planetscale-edge-db@turso` | Production Turso and libSQL engineering covering local embedded replicas with microsecond reads, explicit `client.s... |
| 2 | **[`planetscale`](./skills/planetscale/SKILL.md)** | Edge And Serverless Databases | [`check-planetscale.mjs`](./skills/planetscale/scripts/check-planetscale.mjs) | `npx skills add JailerObelisk/turso-planetscale-edge-db@planetscale` | Production PlanetScale and Vitess engineering covering sharded `vschema.json` primary vindex colocation, consistent... |
| 3 | **[`sqlite`](./skills/sqlite/SKILL.md)** | ORMs And Relational Databases | [`check-sqlite.mjs`](./skills/sqlite/scripts/check-sqlite.mjs) | `npx skills add JailerObelisk/turso-planetscale-edge-db@sqlite` | Production SQLite 3 embedded database engineering covering WAL concurrency pragmas, `STRICT` typed tables, `BEGIN I... |
| 4 | **[`sql`](./skills/sql/SKILL.md)** | ORMs And Relational Databases | [`check-sql.mjs`](./skills/sql/scripts/check-sql.mjs) | `npx skills add JailerObelisk/turso-planetscale-edge-db@sql` | Production relational SQL engineering covering keyset seek pagination, concurrent transactional outbox claiming wit... |
| 5 | **[`drizzle-sql-pro`](./skills/drizzle-sql-pro/SKILL.md)** | Type-Safe SQL & ORM | [`check-drizzle-sql-pro.mjs`](./skills/drizzle-sql-pro/scripts/check-drizzle-sql-pro.mjs) | `npx skills add JailerObelisk/turso-planetscale-edge-db@drizzle-sql-pro` | Production Drizzle ORM and PostgreSQL engineering covering strongly typed `pgTable` schemas, atomic `FOR UPDATE` ba... |
| 6 | **[`cloudflare-workers`](./skills/cloudflare-workers/SKILL.md)** | Edge & Serverless Cloud | [`check-cloudflare-workers.mjs`](./skills/cloudflare-workers/scripts/check-cloudflare-workers.mjs) | `npx skills add JailerObelisk/turso-planetscale-edge-db@cloudflare-workers` | Production Cloudflare Workers edge engineering using WinterCG Web Standards, Web Crypto HMAC verification, per-requ... |
| 7 | **[`prisma`](./skills/prisma/SKILL.md)** | ORMs And Relational Databases | [`check-prisma.mjs`](./skills/prisma/scripts/check-prisma.mjs) | `npx skills add JailerObelisk/turso-planetscale-edge-db@prisma` | Production Prisma ORM schema modeling and PostgreSQL query engineering covering pooled versus direct migration URLs... |
| 8 | **[`mongodb`](./skills/mongodb/SKILL.md)** | NoSQL And Caching Databases | [`check-mongodb.mjs`](./skills/mongodb/scripts/check-mongodb.mjs) | `npx skills add JailerObelisk/turso-planetscale-edge-db@mongodb` | Production MongoDB document modeling and driver engineering covering ESR compound index ordering, bounded embedded ... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/turso/scripts/check-turso.mjs --json
node skills/turso/scripts/check-turso.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
