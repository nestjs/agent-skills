---
name: nestjs-mikro-orm
description: Use when building, reviewing or tuning a NestJS service or worker that uses MikroORM. Covers EntityManager lifetime, stale reads after native writes, transactions, scoped queries, N+1 detection and PostgreSQL query plans.
license: MIT
---

# MikroORM in NestJS

Examples tested with NestJS 12, MikroORM 7 and PostgreSQL 17. Check the installed versions of `@mikro-orm/core`, the driver and `@mikro-orm/nestjs`. Keep the project's existing entity definitions, connection names and migration workflow. For another major version, check the matching MikroORM docs before using a recipe.

## Follow the entity manager

- Start at the HTTP handler or job entry point. The Nest integration normally creates a [request context](https://mikro-orm.io/docs/usage-with-nestjs) for HTTP requests. Check the middleware and connection before adding another context. A singleton service can use a context-aware injected manager.
- Queues and scheduled jobs run outside HTTP middleware. Give each **independent job** its own [identity map](https://mikro-orm.io/docs/identity-map) with `RequestContext.create(orm.em, callback)` or pass one `orm.em.fork()` through the job. Map a batch of independent jobs to separate contexts. A global manager with `allowGlobalContext` can mix pending changes between jobs.
- Inside `em.transactional(async tx => …)`, pass `tx` to helpers that participate in the transaction. A fresh, independent fork can commit even if the outer work rolls back. Check rollback from a fresh manager.
- `nativeUpdate` and `nativeDelete` execute directly and leave managed instances untouched. If a loaded entity is needed after an update, refresh it before using its fields, taking care to preserve pending edits. After a delete, discard the old reference.

## Keep reads and writes scoped

- Derive the owner or tenant from the authenticated context. Include it in reads, counts, relation loads, bulk changes and raw SQL. For a batch, test a mixture of allowed and unrelated IDs. Preserve any existing soft-delete predicates and filters.
- For a single-row transition, put the expected state in the update predicate and check the affected count. For a multi-row invariant, use a constraint, suitable isolation or a lock on a shared row inside a [transaction](https://mikro-orm.io/docs/transactions). Two concurrent readers can both pass a check under PostgreSQL's default isolation.
- Bound the number of rows managed per batch. Flush related entity changes together. Keep network waits outside database locks and use an outbox when a message must survive a commit. Compare peak overlapping jobs and requests with the pool budget across replicas before increasing pool sizes.

## Check the cost of a query

Compare actual SQL counts for one parent and a full page in separate contexts. Check implicit flushes and lazy loads too. For mapped relations, inspect the [loading strategy](https://mikro-orm.io/docs/loading-strategies). SQL drivers in v7 default to balanced loading. Joining several collections can multiply rows. For scalar foreign keys, batch the keys and regroup the results.

See [Query and concurrency checks](references/queries.md) for a scoped batch, a concurrent claim test and a PostgreSQL plan review. When auditing, identify the call site, data volume, observed evidence and a regression test. Distinguish measured results from suspected bottlenecks.
