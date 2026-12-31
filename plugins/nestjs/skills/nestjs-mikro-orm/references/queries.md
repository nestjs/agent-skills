# Query and concurrency checks

These examples use an existing `Ticket` entity with a numeric primary key `id`, a numeric `teamId` and a string `state`. The service gets `teamId` from the caller's verified membership.

## Batch a page of IDs

For a bounded page, replace one lookup per ID with one scoped read. SQL does not promise to return rows in the order of the input. This version keeps duplicates and omits unavailable IDs.

```ts
const keys = [...new Set(ids)];
if (!keys.length) return [];
const rows = await em.find(Ticket, { teamId, id: { $in: keys } });
const byId = new Map(rows.map(row => [row.id, row]));
return ids.flatMap(id => byId.get(id) ?? []);
```

For a command that requires every ID, compare the number of returned rows with the number of distinct keys before writing. Include the scope in the write as well. For very large batches, use bounded chunks and choose explicitly whether partial success is acceptable.

Use the test database with synthetic fixtures. In a dedicated test ORM, set `debug: ['query']` with a counting logger. Start counting after fixture setup, run the service and stop before cleanup. Count statements without retaining SQL or parameters. Repeat with fresh contexts and 1 then 20 distinct IDs. The lookup above takes one SELECT in both cases. Also assert ordering, duplicate handling and absence of another team's rows. For a populated graph allow a fixed query per relation where appropriate.

## Claim a ticket exactly once

```ts
const changed = await em.nativeUpdate(
  Ticket,
  { id, teamId, state: 'ready' },
  { state: 'claimed' },
);
return changed === 1;
```

Seed one ready ticket. First check that a different team's claim returns false. Race two claims with independent managers and enough pool connections for both. Assert one success and one failure, then verify the stored state from a fresh manager. Also test a failure inside a transaction after a successful claim. The rollback must leave the ticket ready.

A ticket loaded before the [native update](https://mikro-orm.io/api/core/class/EntityManager#nativeupdate) can still say `ready`. For an unmodified managed instance use `await em.refresh(ticket)` before reading it again.

## Review a PostgreSQL plan

Capture the generated query shape, including tenant, filters, sort and limit. Start with plain `EXPLAIN`. [EXPLAIN ANALYZE executes the statement](https://www.postgresql.org/docs/current/sql-explain.html). Use it on a safe read with representative synthetic data in an isolated database.

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id FROM ticket
WHERE team_id = 1 AND id > 100
ORDER BY id LIMIT 20;
```

Compare estimated and actual rows, loops, buffers, sort spills and rows removed by filters. Test a small and a large team. For this shape, compare the existing indexes with a candidate on `(team_id, id)` before proposing a migration. A sequential scan can be cheaper on small tables. Recheck the same workload and write cost after the change. For a non-unique sort key, include a unique tie-breaker in both the cursor and the ordering.
