# Notes - Topic 8, indexes and EXPLAIN

Working notes: what was found in the repository, what was checked against a live
database, what is still open.

Data for every task is read directly from the Supabase project
`construction-supply` (id `vqwzldlsasunjmltsgpj`). No changes to the live database were
made in this topic so far. Target: PostgreSQL 17 (the server reports 17.11).

---

## 1. Repository and database state at the start of the topic

**1.1 Migrations and `seed.sql`.** The student attached `seed.sql` (2026-12-13). Its
row counts per table equal the live counts (values of rows not compared). The student
did not say that migrations changed since 2026-12-13, so they are taken as unchanged.
The tutor did not compare the files with GitHub.

**1.2 Row counts in the live database, 2026-12-13.**

| table | rows |
|---|---|
| `units` | 8 |
| `suppliers` | 8 |
| `sites` | 6 |
| `materials` | 12 |
| `supplier_materials` | 13 |
| `estimates` | 8 |
| `estimate_items` | 12 |
| `deliveries` | 9 |
| `delivery_items` | 11 |
| `unit_conversions` | 2 |
| `material_unit_conversions` | 4 |

The sum of `delivery_items.total` is 18390.00. All counts equal `context_08.md`.

**1.3 Existing indexes, 2026-12-13.** 19 indexes in schema `public`, all btree, all
created by `PRIMARY KEY` and `UNIQUE` constraints (names end in `_pk` or `_uq`). No index
exists only for a foreign key column.

**1.4 Planner statistics were never gathered (2026-12-13, query on `pg_class` and
`pg_stat_user_tables`).** For all 11 tables `reltuples` is -1, `relpages` is 0, and
`last_analyze` and `last_autoanalyze` are NULL. Assessment, not verified: this is why the
estimated `rows` in plans differs from the actual row count (tasks 1 and 2); the topic
returns to it in item 9.

**1.5 Live database connection.** No timeout in this topic so far (2026-12-13, 2026-12-20,
2026-12-27).

**1.6 Decision of the student, 2026-12-13:** the revision of an estimate in force is the
latest approved one (for EST-2025-014 that is revision 2, `estimates.id` 7). Not encoded
in the schema.

**1.7 Changes made to the live database in this topic (announced beforehand, run by the
student in the SQL Editor on 2026-12-27).**

- `CREATE TABLE training_orders (id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  customer_id integer NOT NULL, status text NOT NULL)`, then 100000 rows by
  `generate_series` (`customer_id` 1 to 100000, `status` open or closed, 50000 each), then
  `ANALYZE training_orders`.
- `CREATE INDEX training_orders_customer_idx ON training_orders (customer_id)` (task 8).
- `CREATE INDEX training_orders_status_idx ON training_orders (status)` and
  `ANALYZE training_orders` (task 9).
- `CREATE TABLE training_pairs (id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY, a
  integer NOT NULL, b integer NOT NULL)`, then 100000 rows (`a` = `g % 100`, `b` =
  `g % 1000` for `g` from 1 to 100000), `CREATE INDEX training_pairs_a_b_idx ON
  training_pairs (a, b)` and `ANALYZE training_pairs` (task 11).
- `CREATE INDEX training_pairs_b_a_idx ON training_pairs (b, a)` and `ANALYZE
  training_pairs` (task 12).
- Before announcing the table of task 11 the tutor ran its creation, the load and the
  index on a TEMP table inside a transaction that was rolled back, to see the plans; the
  rows of the transaction were not kept.
- Earlier results that changed: the query of task 6 now returns 13 rows and 25 indexes in
  total (the 19 of the project, 3 of `training_orders`, 3 of `training_pairs`). The tables
  of the project are untouched.
- The two training tables are for this topic only and are dropped after it; the drop is
  announced separately. Not yet dropped.

---

## 2. Plan of the topic

The student has no list of items for topic 8. The tutor proposed the list below; the
student accepted it (answer yes, 2026-12-13).

| # | Item | Tasks |
|---|---|---|
| 1 | `EXPLAIN`: how to read a plan (node, `Seq Scan`, `cost`, `rows`, `width`, `Filter`) | 2 |
| 2 | `EXPLAIN ANALYZE`: actual time, actual rows, `loops` | 2 |
| 3 | Which indexes exist (`pg_indexes`); `PRIMARY KEY` and `UNIQUE` create indexes | 2 |
| 4 | When an index is used: `Seq Scan` against `Index Scan`, selectivity | 4 (3 planned) |
| 5 | Multicolumn indexes: column order, the leading column | 2 |
| 6 | Index, `ORDER BY` and `LIMIT` | 2 |
| 7 | Partial indexes and indexes on expressions | 2 |
| 8 | Foreign keys without an index; join plans (`Nested Loop`, `Hash Join`, `Merge Join`) | 2 |
| 9 | Planner statistics and `ANALYZE` | 2 |

Nineteen tasks, the tutor's estimate. Not in the plan: GIN, GiST, BRIN and other index
types except btree, `INCLUDE` and index-only scans, `CREATE INDEX CONCURRENTLY`,
`REINDEX`, `pg_stat_statements`, partitioning.

Creating a training table on `generate_series` changes the live database. It is announced
before it is made and before it is dropped.

**Section numbers of the documentation (version 17).** Confirmed against search excerpts
of the version 17 pages on 2026-12-13 and 2026-12-27: 14.1 Using EXPLAIN, 14.1.1 EXPLAIN
Basics, 14.1.2 EXPLAIN ANALYZE (page `using-explain.html`), the EXPLAIN command
(`sql-explain.html`), 68.1 Row Estimation Examples (`row-estimation-examples.html`),
52.11 pg_indexes (`view-pg-indexes.html`), 5.5 Constraints with 5.5.3 and 5.5.4
(`ddl-constraints.html`). The pages were not read to the end; anchors are
not given. Not confirmed for 17: 11.2, 11.5, 11.6, 11.7, 11.9 and the page
`sql-createindex.html`.

---

## 3. Step 1: reading a plan with EXPLAIN

Tasks 1 and 2. Documentation: PostgreSQL 17, 14.1.1 EXPLAIN Basics,
https://www.postgresql.org/docs/17/using-explain.html (excerpts only). By the excerpts:
the structure of a plan is a tree of plan nodes; nodes at the bottom level are scan nodes
that return raw rows from a table; the `rows` value is the number of rows emitted by the
node, not the number scanned or processed, and is often less than the number scanned
because of `WHERE` conditions applied at the node; `Filter` means the plan node checks
the condition for each row it scans and outputs only the rows that pass it; `COSTS`
(page `sql-explain.html`) includes the estimated startup and total cost, the estimated
number of rows and the estimated width of each row.

**3.1 `Seq Scan` and `Filter` (task 1).**

```sql
EXPLAIN
SELECT di.id AS id, di.total AS total
FROM delivery_items AS di
WHERE di.site_id = 1;
```

Plan from the live database (2026-12-13):

```
Seq Scan on delivery_items di  (cost=0.00..16.12 rows=2 width=26)
  Filter: (site_id = 1)
```

The plan for `WHERE di.site_id = 2` is the same (cost 0.00..16.12, rows=2, width 26).
Actual rows with `site_id = 1`: 6 (rows 1 to 6); with `site_id = 2`: 2.

Items:

1. Rows of `delivery_items` read by the `Seq Scan` node: 11. The first answer was 6
   (E1), the number of rows that pass the condition. One question, for how many rows of
   the table the node checks the condition `site_id = 1`, gave 11.
2. Rows emitted by the node by the data: 6, right. The plan estimate is 2, the actual
   count is 6.

- `Seq Scan` reads every row of the table and the `Filter` condition is checked for
  each; only the rows that pass are emitted.
- The estimate `rows=2` is the same for `site_id = 1` and `site_id = 2`, while the actual
  counts are 6 and 2. Assessment: the planner had no statistics (1.4).

**3.2 A node above a scan, and `Filter` in the right node (task 2).**

```sql
EXPLAIN
SELECT m.id AS id, m.name AS name
FROM materials AS m
WHERE m.category = 'cement'
ORDER BY m.name;
```

Plan from the live database (2026-12-27):

```
Sort  (cost=15.63..15.64 rows=2 width=40)
  Sort Key: name
  ->  Seq Scan on materials m  (cost=0.00..15.62 rows=2 width=40)
        Filter: (category = 'cement'::text)
```

Actual rows: 3 (`materials.id` 1, 2 and 12, category cement). Rows with NULL in
`materials.category` (ids 10 and 11) do not pass `category = 'cement'`.

Items, all three right on the first send:

1. The node that reads the rows of `materials`: `Seq Scan on materials m`.
2. The node that the `Filter` line belongs to: `Seq Scan on materials m` (the line is
   indented under it).
3. Rows emitted by `Seq Scan on materials m` by the data: 3, the estimate is 2.

- The `Sort` node stands above the `Seq Scan` node: the child node is written under it
  with `->`. The `Filter` belongs to the node whose line it is indented under.

---

## 4. Step 2: EXPLAIN ANALYZE

Tasks 3 and 4. Documentation: PostgreSQL 17, 14.1.2 EXPLAIN ANALYZE,
https://www.postgresql.org/docs/17/using-explain.html (excerpt only). By the excerpt: with
the `ANALYZE` option, `EXPLAIN` actually executes the query and then displays the true row
counts and the true run time accumulated within each plan node, along with the same
estimates that a plain `EXPLAIN` shows. Not seen in a version 17 excerpt (given in the
tasks as unchecked): the two numbers of `actual time`, the meaning of `loops`, the line
`Rows Removed by Filter` (seen only in an excerpt of the version 12 page).

**4.1 Actual rows and rows removed (task 3).**

```sql
EXPLAIN ANALYZE
SELECT di.id AS id, di.total AS total
FROM delivery_items AS di
WHERE di.site_id = 1;
```

Plan from the live database (2026-12-27):

```
Seq Scan on delivery_items di  (cost=0.00..16.12 rows=2 width=26) (actual time=0.849..0.851 rows=6 loops=1)
  Filter: (site_id = 1)
  Rows Removed by Filter: 5
Planning Time: 2.936 ms
Execution Time: 0.930 ms
```

Items, both right on the first send:

1. The `rows=` after `actual` in the `Seq Scan` line: 6.
2. The 6 emitted rows plus the 5 removed rows (11) must match the row count of
   `delivery_items`.

- Times differ between runs; the student predicts rows and node types, not milliseconds.

**4.2 Estimate against actual in a plan with several nodes (task 4).**

```sql
EXPLAIN ANALYZE
SELECT s.code AS code, e.number AS number
FROM sites AS s
INNER JOIN estimates AS e ON e.site_id = s.id;
```

Plan from the live database (2026-12-27):

```
Hash Join  (cost=19.90..35.21 rows=420 width=64) (actual time=1.501..1.506 rows=8 loops=1)
  Hash Cond: (e.site_id = s.id)
  ->  Seq Scan on estimates e  (cost=0.00..14.20 rows=420 width=40) (actual time=0.605..0.606 rows=8 loops=1)
  ->  Hash  (cost=14.40..14.40 rows=440 width=40) (actual time=0.870..0.871 rows=6 loops=1)
        Buckets: 1024  Batches: 1  Memory Usage: 9kB
        ->  Seq Scan on sites s  (cost=0.00..14.40 rows=440 width=40) (actual time=0.857..0.858 rows=6 loops=1)
Planning Time: 6.182 ms
Execution Time: 1.587 ms
```

Items, all three right on the first send:

1. Actual rows of `Seq Scan on estimates e`: 8.
2. The estimate `rows=420` of that node is compared with the row count of `estimates`.
3. Lines with `actual` where `loops` is above 1: 0 (all four have `loops=1`).

- The estimates 420 and 440 against the real 8 and 6 rows match the missing statistics
  (1.4); assessment, not verified. `Hash Join` and `Hash` are covered in item 8.
- `loops` above 1 did not occur on the live tables; it comes in item 8 on a training
  table (assessment: a `Nested Loop` plan is not chosen on 6 and 8 rows).

---

## 5. Step 3: indexes of the project, pg_indexes

Tasks 5 and 6. Documentation: PostgreSQL 17, 52.11 pg_indexes,
https://www.postgresql.org/docs/17/view-pg-indexes.html, and 5.5 Constraints (5.5.3 Unique
Constraints, 5.5.4 Primary Keys), https://www.postgresql.org/docs/17/ddl-constraints.html
(excerpts only). By the excerpts: `pg_indexes` gives information about each index of the
database, with `schemaname`, `tablename`, `indexname`, `tablespace` and `indexdef` (a
reconstructed `CREATE INDEX` command); adding a unique constraint creates a unique B-tree
index on its columns, adding a primary key creates a unique B-tree index on its columns
and marks them `NOT NULL`.

**5.1 Reading the indexes of two tables (task 5).**

```sql
SELECT i.tablename AS tablename, i.indexname AS indexname, i.indexdef AS indexdef
FROM pg_indexes AS i
WHERE i.schemaname = 'public'
  AND i.tablename IN ('deliveries', 'delivery_items')
ORDER BY i.indexname;
```

Result from the live database (2026-12-27): 4 rows.

| `tablename` | `indexname` | columns in `indexdef` |
|---|---|---|
| deliveries | deliveries_pk | (id) |
| deliveries | deliveries_supplier_id_delivery_note_number_year_no_uq | (supplier_id, delivery_note_number, year_no) |
| delivery_items | delivery_items_delivery_id_line_no_uq | (delivery_id, line_no) |
| delivery_items | delivery_items_pk | (id) |

Items, all three right on the first send:

1. Indexes of `delivery_items`: 2.
2. The first column of `delivery_items_delivery_id_line_no_uq`: `delivery_id`.
3. An index with `delivery_items.site_id` among its columns: no.

- `delivery_items.site_id` is not in any index of its table (no index for the foreign key
  column; the planned item 8 uses this).

**5.2 Count of indexes per table (task 6), query written by the student.**

```sql
SELECT i.tablename AS tablename, count(i.indexname) AS index_count
FROM pg_indexes AS i
WHERE i.schemaname = 'public'
GROUP BY i.tablename
ORDER BY i.tablename;
```

Right on the first send. Result from the live database (2026-12-27): 11 rows, 19 indexes
in total.

| `tablename` | `index_count` |
|---|---|
| deliveries | 2 |
| delivery_items | 2 |
| estimate_items | 2 |
| estimates | 2 |
| material_unit_conversions | 1 |
| materials | 2 |
| sites | 2 |
| supplier_materials | 1 |
| suppliers | 2 |
| unit_conversions | 1 |
| units | 2 |

Items:

1. The query: right.
2. `materials.article_no` is NULL for materials 3 and 7, and the index
   `materials_article_no_uq` is unique: does `materials` hold both rows? The first answer
   was no (E2). One question: how many of the 12 rows of `materials` have NULL in
   `article_no` (2). Then yes.

- A unique index does not treat two NULLs as equal, so both rows are stored. Source: the
  data of the table and the comment in `seed.sql`; the version 17 page was not opened for
  this.

---

## 6. Step 4: when an index is used

Tasks 7 to 10. Documentation: PostgreSQL 17, 11.1 Introduction,
https://www.postgresql.org/docs/17/indexes-intro.html, 14.1.1 EXPLAIN Basics,
https://www.postgresql.org/docs/17/using-explain.html, 52.27 pg_stats,
https://www.postgresql.org/docs/17/view-pg-stats.html (excerpts only). By the excerpts of
version 17: without an index the system scans the whole table row by row, which is
inefficient when few rows are returned; with an index it can use a more efficient method;
`CREATE INDEX name ON table (column)` creates one; `correlation` in `pg_stats` is the
statistical correlation between the physical row order and the logical order of the column
values, from -1 to +1. Not seen in a version 17 excerpt (seen in excerpts of version 8.3
and 19): the planner may switch to a simple index scan if the condition is selective
enough; a correlation near -1 or +1 makes an index scan estimated cheaper than near zero.

**6.1 Tables of the project, two conditions (task 7).** Plans from the live database:

```
EXPLAIN SELECT di.id AS id, di.total AS total FROM delivery_items AS di WHERE di.id = 5;
Index Scan using delivery_items_pk on delivery_items di  (cost=0.15..2.37 rows=1 width=26)
  Index Cond: (id = 5)

EXPLAIN SELECT di.id AS id, di.total AS total FROM delivery_items AS di WHERE di.site_id = 1;
Seq Scan on delivery_items di  (cost=0.00..16.12 rows=2 width=26)
  Filter: (site_id = 1)
```

Items, both right on the first send:

1. The index named in the first plan: `delivery_items_pk`.
2. The column of the second condition that is in no index of the table: `delivery_items.site_id`.

- A condition on a primary key column uses `Index Scan` even on a table of 11 rows
  (`materials.article_no = 'REBAR-12'` also gave `Index Scan using materials_article_no_uq`).
  `context_08.md` expected `Seq Scan` on such tables (an assessment of the previous chat);
  it did not hold (T4).

**6.2 High selectivity (task 8).** Training table of 1.7. The student predicted before the
index existed.

```
EXPLAIN ANALYZE SELECT t.id AS id FROM training_orders AS t WHERE t.customer_id = 777;
```

Without an index on `customer_id`: `Seq Scan`, cost 0.00..1791.00, actual rows 1, rows
removed by filter 99999, execution 6.732 ms. After `training_orders_customer_idx`:
`Index Scan using training_orders_customer_idx`, cost 0.29..2.51, actual rows 1, actual
time 0.037 ms (the student's plan line).

Items, both right on the first send:

1. The node after creating the index: `Index Scan` (predicted).
2. The first line of the plan after creating the index, sent by the student: `Index Scan
   using training_orders_customer_idx`.

**6.3 Low selectivity (task 9).**

```
EXPLAIN ANALYZE SELECT t.id AS id FROM training_orders AS t WHERE t.status = 'open';
```

Without an index on `status`: `Seq Scan`, cost 0.00..1791.00, estimate rows 49847, actual
rows 50000. After `training_orders_status_idx` and `ANALYZE`: `Index Scan using
training_orders_status_idx`, cost 0.29..1438.54, estimate rows 49937, actual rows 50000,
actual time 12.321 ms (the student's plan line). With `enable_indexscan` and
`enable_bitmapscan` off in one transaction the same query gave `Seq Scan` 0.00..1791.00.

Items, all three right on the first send:

1. The node predicted after creating the index: `Index Scan` (the tutor expected `Seq
   Scan`, T4).
2. The first line of the plan after creating the index, sent by the student.
3. The plan with the smaller total cost: the one with the index (1438.54 against 1791.00).

- Why the index plan is cheaper for half of the table: `pg_stats` for the table gives
  `correlation` 0.49427 for `status` and 1 for `customer_id` and `id`; `n_distinct` of
  `status` is 2, with frequencies 0.500633 and 0.499367. The rule that a correlation
  near -1 or +1 makes an index scan estimated cheaper is from the excerpt of the version 19
  page, not of 17. The formula of the cost 1438.54 was not checked.

**6.4 No selectivity (task 10).**

```
EXPLAIN ANALYZE SELECT t.id AS id FROM training_orders AS t WHERE t.id > 0;
```

Run by the tutor: `Seq Scan on training_orders t  (cost=0.00..1791.00 rows=100000 width=4)
(actual time=0.013..11.355 rows=100000 loops=1)`, `Filter: (id > 0)`, no `Rows Removed by
Filter` line (every row passes). The condition `id > 99000` (1000 rows) gave an `Index Only
Scan using training_orders_pkey` (index-only scans are not in the plan of the topic).

Item 1, right on the first send: the node for `id > 0`: `Seq Scan` (predicted).

The student asked why the plans came out so (after task 10); answered on the costs of the
plans and the check above.

---

## 7. Step 5: multicolumn indexes

Tasks 11 and 12. Documentation: PostgreSQL 17, 11.3 Multicolumn Indexes,
https://www.postgresql.org/docs/17/indexes-multicolumn.html (excerpt only). By the excerpt:
a multicolumn B-tree index can be used with query conditions on any subset of its columns,
but it is most efficient when there are conditions on the leading (leftmost) columns;
equality conditions on the leading columns, plus any inequality condition on the first
column without an equality condition, limit the part of the index that is scanned;
conditions on columns to the right are checked in the index, so they save visits to the
table, but they do not reduce the part of the index that has to be scanned.

**7.1 Leading column (task 11).** Table `training_pairs` (1.7): 100000 rows, `a` from 0 to
99 (1000 rows for each value), `b` from 0 to 999 (100 rows for each value), indexes
`training_pairs_pkey (id)` and `training_pairs_a_b_idx (a, b)`. Plans from the live
database (2026-12-27):

```
EXPLAIN SELECT p.id AS id FROM training_pairs AS p WHERE p.a = 5;
Bitmap Heap Scan on training_pairs p  (cost=8.83..531.36 rows=960 width=4)
  Recheck Cond: (a = 5)
  ->  Bitmap Index Scan on training_pairs_a_b_idx  (cost=0.00..8.59 rows=960 width=0)
        Index Cond: (a = 5)

EXPLAIN SELECT p.id AS id FROM training_pairs AS p WHERE p.b = 5;
Index Scan using training_pairs_a_b_idx on training_pairs p  (cost=0.29..947.09 rows=100 width=4)
  Index Cond: (b = 5)
```

Items, all three right on the first send:

1. The query whose condition is on the leading column of `training_pairs_a_b_idx`: E
   (`a = 5`).
2. The plan with the larger total cost: F (947.09 against 531.36), though F returns fewer
   rows (estimate 100 against 960).
3. Does `b = 5` reduce the part of the index `(a, b)` that has to be scanned: no.

- The index `(a, b)` is used for `b = 5` (it can be used with any subset of the columns),
  but at a higher cost.
- `WHERE a = 5 AND b = 5` gave `Index Scan using training_pairs_a_b_idx`, cost 0.29..2.51,
  estimate `rows=1`; the actual count is 100 (the live check: `b` determines `a`, because
  `a` is the remainder of `b` divided by 100). The estimate differs from the actual by a
  factor of 100. Kept for item 9; not asked in the tasks.

**7.2 Column order (task 12).** Query F after `training_pairs_b_a_idx (b, a)` is created
(the student predicted before the index existed):

```
Bitmap Heap Scan on training_pairs p  (cost=2.17..100.82 rows=100 width=4)
```

The first line is the student's; the line `Bitmap Index Scan on training_pairs_b_a_idx` below
it was named by the student.

Items, all three right on the first send:

1. The total cost of F after the new index: smaller (predicted), 100.82 against 947.09.
2. The first line of the plan, sent by the student: `Bitmap Heap Scan on training_pairs p
   (cost=2.17..100.82 rows=100 width=4)`.
3. The index named in the `Bitmap Index Scan` line: `training_pairs_b_a_idx`.

- With `b` as the leading column the condition `b = 5` limits the part of the index that
  is scanned; the plan uses the new index and the cost falls roughly ninefold.

---

## 8. Practice

- Twelve tasks, twenty-nine items, steps 1 to 5 (task 1: 2 items, task 2: 3, task 3: 2, task
  4: 3, task 5: 3, task 6: 2, task 7: 2, task 8: 2, task 9: 3, task 10: 1, task 11: 3, task 12: 3).
- The student wrote the query of task 6, right on the first send.
- The tutor read the plans and the index lists on the live database before each task.
- Question of the student: why the planner chose `Index Scan` for half of the table
  (after task 10); checked against the live database, see 6.3.
- Pauses between messages: 2026-12-13 to 2026-12-20 to 2026-12-27.

---

## 9. Open questions

1. **No migration history in the remote project** (`list_migrations` is empty; tables were
   created through the SQL Editor). Assessment, not fact: `supabase db push` into this
   project would try to apply every migration from the start and fail on the first
   `CREATE TABLE`. Matters for this topic: an index reaches the project by a migration, and
   the way to deliver a migration to the cloud is not decided. Carried from topic 5.
2. **Query for the latest approved revision** (decision 1.6) was not written. The query of
   task 17 of topic 7 returns the latest revision; the approved one needs
   `WHERE e.status = 'approved'` inside the subquery (assessment, not run). Can be a
   repetition task in this topic or later.
3. **Plan against catalogue price** needs the unit conversion tables. Carried.
4. **`INSERT ... SELECT` with a NULL natural key in the source** is not tested. Carried.
5. **Functional dependence in `GROUP BY`** (7.2.3) is not tested. Carried.
6. **`ANY` and `ALL` with NULL on a table** is tested only on constants. Carried.
7. **Debts from topic 4, untouched:** no `CHECK` on the dates of `sites`; delivery line 7
   is dated before the start of its site; no `from_unit_id <> materials.unit_id` rule in
   `material_unit_conversions`.
8. **`schema-design.md`, doubled marker** in the "Deferred to Block 2" list
   (`- - **Estimate versioning, remainder**`), and the indented paragraph below it. Not
   corrected; the student decides.
9. **Section 7.2.5 Window Function Processing** of the version 17 documentation was never
   opened; anchors are not confirmed; pages were not read to the end.
10. **`CASE WHEN ... THEN ... ELSE ... END`** did not occur in the files of topics 4 to 7;
    PGExercises Aggregates 21 needs it. If the student says it was not covered, take it as
    a separate task on `construction-supply` data.
11. **`lag` and `lead` with an explicit frame** were not run; the frame modes `RANGE`,
    `GROUPS`, `EXCLUDE` and the default `frame_end` are not covered.
12. **Connection timeouts to the live database:** three in a row on 2026-12-08, cause
    unknown, not repeated since.
13. **Planner statistics never gathered** (1.4): `reltuples` is -1 and there is no
    `last_analyze` for any table. To be checked again in item 9.
14. **Training tables `training_orders` and `training_pairs` with their indexes** are to be
    dropped after the topic (announced separately). The drop of a table drops its indexes.
15. **Cost of an index scan for half of the table** (6.3): the formula of 1438.54 and the
    effect of `correlation` are not checked in version 17.
16. **PGExercises:** Joins done. Aggregates 1 to 10 done; 11 to 22 postponed again by the
    student on 2026-12-13. Those with window functions (15 to 20, part of 22) are
    available since topic 7. The student decides when to return.

---

## 10. How the tutoring should run

Carried from topic 4:

- One question at a time. The question itself is one or two lines, and the data
  needed to answer it is in the same message.
- Every value in the data is named `table.column`. Each column header says what it
  holds: a value, a reference to another table's column, or a count.
- One documentation link plus two or three lines summarising it - no more. The
  summary repeats what the section says and contains no inferences; inferences are
  the student's job.
- Only terms that appear in the official documentation. Anything else is flagged as
  such.
- Tasks name the file, table and line explicitly. No "as above", "in the same
  style".
- Nothing outside the current topic, and nothing about constructions the query does
  not contain.
- Wrong answer: do not give the right one, do not explain - ask a narrowing
  question against the student's own data, until he answers or asks for the answer.
- Right answer: one word plus one sentence of why, then the next question.
- Seed formatting and comment wording are the tutor's job; the student supplies the
  content - why the data is what it is, in his own words.
- The mistakes log is kept silently and shown only in the topic summary.

Added in topic 5:

- Repository files are written by the tutor, only when asked. At the end of each
  major step the tutor asks whether to record it.
- No ranges or abbreviations in data: every value written out. Nothing that can be
  read two ways - `1-4` was read as either "1, 2, 3, 4" or "1 and 4".
- Tasks use a fixed format, sections in this order: where to read; short, by the
  text of the documentation; what is needed; what to output; relation; data;
  requirements; what to send, numbered.
- Every aggregate in a given query carries an `AS` label.
- No wording that can be read two ways. "Before" and "after" always name both
  points: "after `ON`, before `WHERE`". "Join" says whether it means the whole
  `LEFT OUTER JOIN` or one pair of rows. No "it" or "this" for a table, a column or
  a step. A question the student calls ambiguous is rewritten, not defended.
- An item asks for what the task text says, nothing added afterwards.
- One item of "what to send" at a time. A task is first shown with its first
  item only; the next item comes after a correct answer to the current one.
- The data needed for an item is repeated in the same message on request, so the
  student does not scroll the chat.
- The student answers in his own words. Matching the wording of the documentation
  is not required; the answer has to address the question asked.
- No item that tests only arithmetic. Sums of a few numbers are given by the
  tutor. A check from the other side is asked as "with the row count of which table
  must it match".
- A statement that comes from neither the documentation nor a query result is
  marked as an assessment. A table number or a section name taken from memory is
  checked against the page of the version in use, or marked as unchecked.
- A change to the data in the live database is announced before it is made,
  together with the earlier results it will change.
- Changes to a file the student edits by hand, and explanations of a list of
  changes, are given one point at a time: where to look, the text now, the text it
  becomes. The next point comes after the student writes that it is done.
- A phrase that names a kind of answer - "what the number is made up of",
  "check from the other side" - is defined in the same message: what is counted and
  into how many summands, or the row count of which table the number must match.
  Without it the student cannot tell what to write.
- One item holds one question. A number and a reason, two factors, or values and a
  comparison are separate items.

Added in topic 6:

- One tutor question, one student answer. Several questions are allowed only in the
  first message of a chat.
- As few messages as possible: no long openings, no repeated conditions, no
  "shall we continue" where the answer is clear. After a right answer, the next
  question at once.
- The data needed for an answer includes the constraints (`NOT NULL`, `PRIMARY KEY`,
  `CHECK`) when the answer depends on them.
- Every task has one documentation link with an address and two or three lines of
  summary. An anchor inside a page is not given until it is confirmed. A section
  number or a page the tutor did not open is marked unchecked.
- A term the student may not know is defined in the message where it first appears.
- An item must not state half of its own answer. If there are two variants, the
  question is "a number or the word error".
- If the student calls a question ambiguous, it is rewritten, and the case is
  recorded as a tutor error (T), not a student error (E, U).
- Traps (NULL, equal values, the default frame) are put into tasks and not named in
  advance. If the student asks why a task was given, explain on other examples, not
  on the data of the task.
- A reference to a rule of an earlier sheet names every rule needed for the case, not
  only one of them.

Added in topic 7:

- Order of work after a wrong answer, set by the student on 2026-11-15: narrowing
  questions on his own data, one at a time, until he answers right or asks for an
  explanation; an explanation only when he asks, and then on his data. The rule of
  showing the documentation rule after two wrong answers does not apply, even if it
  stands in `context_07.md`, `notes_06.md`, `notes_07.md` or `mistakes_NN.md`.
- Review tasks, one for each item already covered, on request of the student, on other
  data than the tasks of the item.
- When a call to the live database fails, the task says so and the values come from the
  earlier check and `seed.sql`; they are compared with the database when the connection
  returns.
- A question about a window names the function or says that all functions in the query
  share one window.

Added in this topic:

- A question about a plan names the node by its line in the output (for example
  `Seq Scan on materials m`), when the plan has more than one node.
- A documentation reference covers the whole case: if two places of the page are needed,
  both are named.
- The documentation is read from search excerpts only (the fetch tool refuses the pages);
  what the excerpt did not show is marked as unchecked or as an assessment.
- `EXPLAIN ANALYZE` runs the statement: only `SELECT` is used under it. `INSERT`,
  `UPDATE` and `DELETE` are not run under `EXPLAIN ANALYZE`.
- The student predicts the node type and the number of rows, not milliseconds: times on
  small tables differ between runs.
