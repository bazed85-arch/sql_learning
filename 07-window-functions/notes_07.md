# Notes - Topic 7, window functions

Working notes: what was found in the repository, what was checked against a live
database, what is still open.

Data for every task is read directly from the Supabase project
`construction-supply` (id `vqwzldlsasunjmltsgpj`). Numbers are for the state at the
start of the topic. No changes to the live database were made in this topic so far.

---

## 1. Repository and database state at the start of the topic

**1.1 Migrations and `seed.sql`.** The student attached `schema-design.md` and
`seed.sql` from the repository and said that every change is written in the
repository files, so nothing changed since 2026-11-11 outside the attached files. The
tutor did not compare them with GitHub.

**1.2 Row counts in the live database, 2026-11-11.**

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

All eleven counts equal the counts in `seed.sql`. The sum of `delivery_items.total` is
18390.00, as in topics 5 and 6.

**1.3 Data used for window functions (live database, 2026-11-11).** The date of a
delivery is `deliveries.delivery_date`; `deliveries` has no `site_id`;
`delivery_items.site_id` is `NOT NULL`.

| `delivery_items.id` | `delivery_id` | `site_id` | `material_id` | `total` | `deliveries.delivery_date` |
|---|---|---|---|---|---|
| 1 | 1 | 1 | 1 | 2584.00 | 2025-03-18 |
| 2 | 1 | 1 | 2 | 178.00 | 2025-03-18 |
| 3 | 2 | 1 | 5 | 6396.00 | 2025-04-02 |
| 4 | 3 | 1 | 8 | 2282.50 | 2025-04-05 |
| 5 | 3 | 1 | 7 | 384.00 | 2025-04-05 |
| 6 | 4 | 1 | 4 | 2580.00 | 2025-05-12 |
| 7 | 4 | 3 | 3 | 2840.00 | 2025-05-12 |
| 8 | 5 | 3 | 1 | 408.00 | 2026-01-20 |
| 9 | 6 | 3 | 7 | 256.00 | 2026-02-11 |
| 10 | 8 | 2 | 10 | 184.50 | 2024-10-03 |
| 11 | 9 | 2 | 11 | 297.00 | 2024-09-20 |

- Equal `delivery_date` values: rows 1 and 2, rows 4 and 5, rows 6 and 7 (rows 6 and 7
  belong to different sites). No two `delivery_items.total` are equal, so ranking
  uses `delivery_date`.
- Rows per `delivery_items.site_id`: site 1 has 6 (sum 14404.50), site 2 has 2 (sum
  481.50), site 3 has 3 (sum 3504.00). Sites 4, 5 and 6 have no rows.

**1.4 The live database has no migration history.** Carried from topic 6, 1.3.
Assessment, not fact: `supabase db push` into this project would try to apply every
migration from the start and fail on the first `CREATE TABLE`.

**1.5 Live database connection, 2026-12-08 and 2026-12-12.** On 2026-12-08 three queries
in a row failed with `Connection terminated due to connection timeout`, while
`get_project` reported the project `ACTIVE_HEALTHY` (PostgreSQL 17.11). The fourth
query, sent after the student asked to try again, ran and returned the expected rows.
Cause unknown (assessment: a connection that had gone cold after an idle period; not
verified). Row counts were not checked again after 2026-11-11; the rows of
`delivery_items` and `deliveries` read by the queries of steps 3 and 4 equal the table
of 1.3. The queries of task 9 (2026-12-12) ran at once.

---

## 2. Plan of the topic

The student has no list of items for topic 7. The tutor proposed the list below from
the PostgreSQL documentation; the student did not object (accepted by silence, on
2026-11-11).

| # | Item | Tasks |
|---|---|---|
| 1 | `OVER ()`: an aggregate without collapsing rows | 2 |
| 2 | `PARTITION BY`; comparison with `GROUP BY`; named window `WINDOW` | 2 |
| 3 | `ORDER BY` inside `OVER`: default frame, running total, equal values (peers) | 3 |
| 4 | `row_number`, `rank`, `dense_rank` | 2 |
| 5 | `lag`, `lead` | 2 |
| 6 | `first_value`, `last_value`: the default frame trap | 2 |
| 7 | Explicit frame: `ROWS BETWEEN ... AND ...` | 2 |
| 8 | A window function in a subquery or a CTE: filter by the window result, latest estimate revision through `row_number`, first N in a group | 2 |

Seventeen tasks, the tutor's estimate. Not in the plan: frame `GROUPS`, `EXCLUDE`,
`percent_rank`, `cume_dist`, `ntile`, user-defined window functions, `FILTER` on window
aggregates, `WITH RECURSIVE`, `LATERAL`.

**Section numbers of the documentation.** Plan from: tutorial 3.5 Window Functions
(page `tutorial-window.html`), 4.2.8 Window Function Calls (page
`sql-expressions.html`), 9.22 Window Functions (page `functions-window.html`), 7.2.5
Window Function Processing. The tutor cannot fetch the pages of version 17 (the
address is not allowed). On 2026-11-15 the numbers and titles 3.5, 4.2.8, 9.22 and 7.5
Sorting Rows (ORDER BY), page `queries-order.html`, were confirmed against search
excerpts of the version 17 pages; the pages were not read to the end. On 2026-12-08
the excerpt of the version 17 page `functions-window.html` (9.22, Table 9.65) gave the
descriptions of `row_number`, `rank` and `dense_rank` used in step 4, and on 2026-12-12
the descriptions of `lag` and `lead` used in step 5 and the text about `first_value`,
`last_value` and the window frame used in step 6. On 2026-12-12 an excerpt of the version 17
page `sql-expressions.html` (4.2.8) gave the frame forms `ROWS BETWEEN frame_start AND
frame_end` and the meaning of the offset in `ROWS` mode used in step 7. The excerpt of the version 17 page
`tutorial-window.html` (3.5) gave the sentence about filtering after the window calculations with a sub-select
used in step 8. 7.2.5 is still
unchecked. Anchors inside the pages are not given. The summaries of tasks 1 to 4 were
written from memory and agree with the excerpts seen later (3.5: the rows a window
sees, `PARTITION BY`, the default frame).

---

## 3. Step 1: OVER () and the rows a window sees

Tasks 1 and 2. Documentation: PostgreSQL 17, 3.5 Window Functions,
https://www.postgresql.org/docs/17/tutorial-window.html (page not opened).

**3.1 A window function does not collapse rows (task 1).**

```sql
SELECT di.id AS id,
       di.total AS total,
       sum(di.total) OVER () AS all_total
FROM delivery_items AS di
ORDER BY di.id;
```

Items:

1. Rows of the whole query: 11, right on the first send.
2. `all_total` in the row `id` = 5: 18390.00, right. With `OVER ()` empty, the window is
   every row of the query, so the value is the same in each row.
3. The same query with `OVER ()` removed (`sum(di.total) AS all_total`): an error,
   right.
4. Which columns of the select list cause the error: `di.id` and `di.total`.

Run on the live database (the tutor), the query without `OVER ()` fails with
`42803: column "di.id" must appear in the GROUP BY clause or be used in an aggregate
function`. The message names `di.id` only; `di.total` stands outside the aggregate in
the same way (the message names the first column found, assessment).

- Without `OVER`, `sum` is an ordinary aggregate. A query with an aggregate in the
  select list and no `GROUP BY` is one group (rules_05, 2.1), one result row. `di.id`
  and `di.total` have 11 different values in the group and are not in `GROUP BY` and
  not inside an aggregate (rules_05, 2.3), so the query is rejected.
- With `OVER ()` the rows are not grouped: the sum is computed and written next to
  each of the 11 rows.

**3.2 `WHERE` runs before the window (task 2).**

```sql
SELECT di.id AS id,
       di.total AS total,
       sum(di.total) OVER () AS all_total,
       count(*) OVER () AS cnt
FROM delivery_items AS di
WHERE di.site_id = 2
ORDER BY di.id;
```

Run on the live database: 2 rows, `delivery_items.id` 10 and 11, `all_total` 481.50 and
`cnt` 2 in both.

Items, all three right on the first send:

1. Rows of the whole query: 2.
2. `cnt` in the row `id` = 10: 2.
3. `all_total` in the row `id` = 10: 481.50, not 18390.00.

- The rows a window function sees are the rows left after `WHERE` (from the
  documentation, by memory; the page was not opened). The nine rows of other sites do
  not enter `sum` or `count`.

---

## 4. Step 2: PARTITION BY and the named window

Tasks 3 and 4. The student wrote the query in both.

**4.1 `PARTITION BY` against `GROUP BY` (task 3).** Written by the student, right on the
first send, run on the live database:

```sql
SELECT di.id AS id,
       di.site_id AS site_id,
       di.total AS total,
       sum(di.total) OVER (PARTITION BY di.site_id) AS site_total
FROM delivery_items AS di
ORDER BY di.id;
```

Result: 11 rows; `site_total` 14404.50 for rows 1 to 6 (site 1), 3504.00 for rows 7 to 9
(site 3), 481.50 for rows 10 and 11 (site 2).

Items:

1. The query itself, right.
2. Rows of `SELECT di.site_id AS site_id, sum(di.total) AS site_total FROM
   delivery_items AS di GROUP BY di.site_id ORDER BY di.site_id;`: 3, right.
3. The word that keeps the rows from collapsing in the student's query: `OVER`, right.

The two queries give the same three sums. `GROUP BY` keeps one row for each different
`delivery_items.site_id` (3 rows). `OVER (PARTITION BY di.site_id)` computes the same sum
and writes it next to each of the 11 rows.

**4.2 A named window (task 4).** Written by the student, right on the first send, run on
the live database:

```sql
SELECT di.id AS id,
       di.site_id AS site_id,
       di.total AS total,
       sum(di.total) OVER w AS site_total,
       count(*) OVER w AS site_rows
FROM delivery_items AS di
WINDOW w AS (PARTITION BY di.site_id)
ORDER BY di.id;
```

Result: 11 rows; `site_rows` 6 for site 1, 3 for site 3, 2 for site 2.

Items:

1. The query itself, right.
2. With `WHERE di.total > 1000` added between `FROM` and `WINDOW`: `site_rows` in the row
   `id` = 7 is 1, right. Run on the live database: 5 rows (`id` 1, 3, 4, 6, 7);
   `site_rows` 4 for site 1 (`site_total` 13842.50) and 1 for site 3 (`site_total`
   2840.00). The rows 8 and 9 of site 3 (408.00 and 256.00) are removed by `WHERE`
   before the window.

- The window is described once in `WINDOW w AS (...)` and called as `OVER w` by both
  functions. The clause stands after `HAVING`, before `ORDER BY` (by memory of the
  documentation, page not opened).

---

## 5. Step 3: ORDER BY inside OVER, the default frame, peers

Tasks 5, 6 and 7, and three repetition tasks (R1 to R3) of items 1 to 3 on the table
`estimates`. Documentation: PostgreSQL 17, 3.5 Window Functions,
https://www.postgresql.org/docs/17/tutorial-window.html, and 7.5 Sorting Rows (ORDER
BY), https://www.postgresql.org/docs/17/queries-order.html (excerpts only).

**5.1 The default frame with peers (task 5).**

```sql
SELECT di.id AS id,
       di.site_id AS site_id,
       d.delivery_date AS delivery_date,
       di.total AS total,
       sum(di.total) OVER (PARTITION BY di.site_id
                           ORDER BY d.delivery_date) AS run_total
FROM delivery_items AS di
INNER JOIN deliveries AS d ON d.id = di.delivery_id
ORDER BY di.id;
```

Run on the live database: 11 rows.

| `delivery_items.id` | `site_id` | `delivery_date` | `run_total` |
|---|---|---|---|
| 1 | 1 | 2025-03-18 | 2762.00 |
| 2 | 1 | 2025-03-18 | 2762.00 |
| 3 | 1 | 2025-04-02 | 9158.00 |
| 4 | 1 | 2025-04-05 | 11824.50 |
| 5 | 1 | 2025-04-05 | 11824.50 |
| 6 | 1 | 2025-05-12 | 14404.50 |
| 7 | 3 | 2025-05-12 | 2840.00 |
| 8 | 3 | 2026-01-20 | 3248.00 |
| 9 | 3 | 2026-02-11 | 3504.00 |
| 10 | 2 | 2024-10-03 | 481.50 |
| 11 | 2 | 2024-09-20 | 297.00 |

- With `ORDER BY` in `OVER`, the frame of a row runs from the start of its partition
  through the current row and through every following row equal to it by the `ORDER
  BY` columns (its peers). Rows 1 and 2 have one date, so both frames hold rows 1 and
  2 and both give 2762.00. Rows 4 and 5 are peers in the same way (11824.50 twice).
- The last row of site 1 by date is row 6: 14404.50 is the sum of the six rows of site
  1 (14404.50 in 3.1 of topic 5 and in task 3). The last row of site 3 gives 3504.00,
  the last of site 2 (row 10, the later date) gives 481.50.
- With `ORDER BY di.id` instead of the date (the primary key, no peers) the same
  query gives 2584.00 in row 1, 2762.00 in row 2 and 11440.50 in row 4 (run on the live
  database).

Items:

1. `run_total` in the row `id` = 1: 2762.00. The first answer was 2584 (the peer row 2
   left out, U2). A narrowing question, which rows are in the default frame of row 1,
   was answered 2, 3, 4, 5, 6 (the rows after the current row). After the student
   asked to have the rule explained, the frame was explained on his data (the four
   steps of dates of site 1) and the item was closed by the following items.
2. Rows in the frame of the row `id` = 4: 1, 2, 3, 4, 5. The first answer was 1, 2, 4, 5
   (row 3 left out, E2). Closed with one question: is the date of row 3 earlier or
   later than that of row 4 (earlier).
3. `run_total` in rows 4 and 5 equal: yes, right.
4. With `ORDER BY di.id` in `OVER`, `run_total` in the row `id` = 1: 2584, right.

**5.2 `ORDER BY` inside `OVER` without `PARTITION BY` (task 6).**

```sql
SELECT di.id AS id,
       d.delivery_date AS delivery_date,
       di.total AS total,
       sum(di.total) OVER (ORDER BY d.delivery_date) AS run_total
FROM delivery_items AS di
INNER JOIN deliveries AS d ON d.id = di.delivery_id
ORDER BY di.id;
```

Run on the live database. Without `PARTITION BY` all 11 rows are one partition, ordered
by `deliveries.delivery_date` over all sites.

| `delivery_items.id` | `delivery_date` | `run_total` |
|---|---|---|
| 1 | 2025-03-18 | 3243.50 |
| 2 | 2025-03-18 | 3243.50 |
| 3 | 2025-04-02 | 9639.50 |
| 4 | 2025-04-05 | 12306.00 |
| 5 | 2025-04-05 | 12306.00 |
| 6 | 2025-05-12 | 17726.00 |
| 7 | 2025-05-12 | 17726.00 |
| 8 | 2026-01-20 | 18134.00 |
| 9 | 2026-02-11 | 18390.00 |
| 10 | 2024-10-03 | 481.50 |
| 11 | 2024-09-20 | 297.00 |

- The window `ORDER BY` does not have to match the order of the output rows: the
  output is by `di.id`, the running sum by date.
- Rows 6 and 7 belong to two different sites and have one date, 2025-05-12. Without
  `PARTITION BY` they are peers, so both give 17726.00.
- The row with the latest date (row 9) gives 18390.00, the sum of all 11 rows. The row
  with the earliest date (row 11) has no peers and gives its own 297.00.

Items:

1. `run_total` in the row `id` = 11: 297, right.
2. `run_total` in rows 6 and 7 equal: yes, right (typed with the Russian layout
   active, E3).
3. `run_total` in the row `id` = 9: the student answered with the reason (the latest
   date, so the sum of all `delivery_items.total`) and no number. Accepted (E4); the
   value is 18390.00.

**5.3 NULL in the window `ORDER BY` (task 7).**

```sql
SELECT s.id AS id,
       s.start_date AS start_date,
       count(*) OVER (ORDER BY s.start_date) AS cnt
FROM sites AS s
ORDER BY s.id;
```

Run on the live database: `cnt` is 3, 2, 5, 4, 6, 1 for `sites.id` 1 to 6. The start
dates in order are 2024-02-19 (site 6), 2024-09-02 (2), 2025-03-10 (1), 2025-11-04
(4), 2026-01-15 (3), then NULL (site 5).

- By the page 7.5 (version 17, excerpt), NULL sorts as if larger than any value that
  is not NULL: `NULLS LAST` is the default for ascending order, `NULLS FIRST` for
  `DESC`. The same order is used by the `ORDER BY` inside `OVER` (the query above
  shows it: site 5 is last, its frame holds all 6 rows).
- Item 1: `cnt` in the row `sites.id` = 5: 6, right on the first send.

**5.4 Repetition tasks on `estimates`.** One task for each of items 1 to 3. All right
on the first send. Run on the live database.

- R1 (item 1): `count(*) OVER ()` with `WHERE e.status = 'approved'`: `cnt` in the row
  `estimates.id` = 7 is 4. Estimates 1, 3, 6 and 7 are the approved ones; the other
  four are removed by `WHERE` before the window.
- R2 (item 2, query written by the student): `count(*) OVER (PARTITION BY e.site_id)
  AS site_estimates` over the 8 rows of `estimates`: 4 for `estimates.site_id` 1 (ids
  1, 2, 7, 8), 2 for site 3 (ids 3, 5), 1 for site 4 (id 4), 1 for site 2 (id 6).
- R3 (item 3): `count(*) OVER (ORDER BY e.status)`: `cnt` in the row `estimates.id` = 3
  is 4. Statuses in ascending text order (an assessment, run on the database): approved
  (ids 1, 3, 6, 7) give 4, draft (5, 8) give 6, rejected (4) gives 7, sent (2) gives 8.
  The four approved rows are peers.

---

## 6. Step 4: row_number, rank, dense_rank

Tasks 8 and 9, both with a query written by the student. Documentation: PostgreSQL 17,
9.22 Window Functions, Table 9.65 (page
https://www.postgresql.org/docs/17/functions-window.html, excerpt only), and 7.5 Sorting
Rows (ORDER BY) for `DESC`.

**6.1 The three numbering functions side by side (task 8).** The definitions in the
excerpt of Table 9.65: `row_number()` is the number of the current row within its
partition, counting from 1; `rank()` is the rank of the current row with gaps, the
`row_number` of the first row of its peer group; `dense_rank()` is the rank without gaps,
it counts peer groups. All three depend on the `ORDER BY` of the window.

Query written by the student (the third send; see the items):

```sql
SELECT di.id AS id,
       di.site_id AS site_id,
       d.delivery_date AS delivery_date,
       row_number() OVER (PARTITION BY di.site_id ORDER BY d.delivery_date) AS rn,
       rank() OVER (PARTITION BY di.site_id ORDER BY d.delivery_date) AS rk,
       dense_rank() OVER (PARTITION BY di.site_id ORDER BY d.delivery_date) AS dr
FROM delivery_items AS di
INNER JOIN deliveries AS d ON d.id = di.delivery_id
ORDER BY di.id;
```

Run on the live database (2026-12-08): 11 rows.

| `delivery_items.id` | `site_id` | `delivery_date` | `rn` | `rk` | `dr` |
|---|---|---|---|---|---|
| 1 | 1 | 2025-03-18 | 1 | 1 | 1 |
| 2 | 1 | 2025-03-18 | 2 | 1 | 1 |
| 3 | 1 | 2025-04-02 | 3 | 3 | 2 |
| 4 | 1 | 2025-04-05 | 4 | 4 | 3 |
| 5 | 1 | 2025-04-05 | 5 | 4 | 3 |
| 6 | 1 | 2025-05-12 | 6 | 6 | 4 |
| 7 | 3 | 2025-05-12 | 1 | 1 | 1 |
| 8 | 3 | 2026-01-20 | 2 | 2 | 2 |
| 9 | 3 | 2026-02-11 | 3 | 3 | 3 |
| 10 | 2 | 2024-10-03 | 2 | 2 | 2 |
| 11 | 2 | 2024-09-20 | 1 | 1 | 1 |

- Peers give one `rank` and one `dense_rank` (rows 1 and 2, rows 4 and 5) but two
  different `row_number` values. Which of two peers gets the smaller number is not set
  by the window `ORDER BY` (assessment; the run gave the smaller `delivery_items.id` the
  smaller number).
- `rank` jumps after a group of peers (1, 1, 3 and 4, 4, 6), `dense_rank` does not (1, 1,
  2, 3, 3, 4). `rank` in a row is the number of rows before it plus one, `dense_rank` is
  the number of different dates up to its own.
- Without `PARTITION BY` the three functions number all 11 rows as one partition. The
  window of the row `id` = 7 then holds every row with a date up to 2025-05-12, rows 1 to
  7, 10 and 11 (nine rows, site_id 1, 2 and 3), not only the rows with the same date.

Items:

1. The query. The first send had no `PARTITION BY` (the three windows over all rows). A
   narrowing question on the window of the row `id` = 7 gave: rows 6 and 7 (the peers
   only, U3); then row 11 not in the window; after the question whether the date of
   row 11 is earlier than that of row 7 (earlier) the answer became: yes, in. The rows
   in the window were then given as a screenshot of rows 1 to 7, 10 and 11 (right). The
   second send replaced the ordering with `ORDER BY di.site_id` and no `PARTITION BY`
   (U4). A question to compare the `OVER (...)` with the student's own query of task
   3 (and `site_total`) led to the right query, the third send.
2. `rk` in the row `id` = 6: 6, right.
3. `dr` in the row `id` = 6: 4, right.
4. `rn` in rows 1 and 2 equal: no, right.

A question of the student during the item: which function the question about the window
meant (T5); all three had the same window.

**6.2 Numbering in descending order (task 9).**

```sql
SELECT di.id AS id,
       di.site_id AS site_id,
       di.total AS total,
       row_number() OVER (PARTITION BY di.site_id ORDER BY di.total DESC) AS rn
FROM delivery_items AS di
ORDER BY di.id;
```

Run on the live database (2026-12-12): 11 rows.

| `delivery_items.id` | `site_id` | `total` | `rn` |
|---|---|---|---|
| 1 | 1 | 2584.00 | 2 |
| 2 | 1 | 178.00 | 6 |
| 3 | 1 | 6396.00 | 1 |
| 4 | 1 | 2282.50 | 4 |
| 5 | 1 | 384.00 | 5 |
| 6 | 1 | 2580.00 | 3 |
| 7 | 3 | 2840.00 | 1 |
| 8 | 3 | 408.00 | 2 |
| 9 | 3 | 256.00 | 3 |
| 10 | 2 | 184.50 | 2 |
| 11 | 2 | 297.00 | 1 |

- `ORDER BY ... DESC` inside `OVER` numbers the largest value first, by the page 7.5
  (descending order is determined with the operator `>`, by the excerpt). The values of
  `delivery_items.total` are all different, so there are no peers and `rank` would equal
  `row_number`.
- The window `ORDER BY` and the output `ORDER BY di.id` are separate: the output is by
  `id`, the numbers are by `total` inside each site.

Items:

1. The query. The first send was `row_number() OVER (ORDER BY di.site_id ASC)`: no
   `PARTITION BY`, and the ordering column was the one that was meant for the partition
   (U4). One question, which part of the `OVER` of his task 8 query is missing, gave the
   right query.
2. `rn` in the row `id` = 6: 3. The first answer was 4 (E5). Closed with one question:
   how many rows of site 1 have a `delivery_items.total` above 2580.00 (2); then 3.

---

## 7. Step 5: lag and lead

Tasks 10 and 11, both a prediction of a given query. Documentation: PostgreSQL 17, 9.22
Window Functions, Table 9.65 (page
https://www.postgresql.org/docs/17/functions-window.html, excerpt only). By the
excerpt: `lag(value, offset, default)` returns `value` evaluated at the row `offset`
rows before the current row within the partition, and `default` if there is no such
row; `lead` is the same for rows after the current row; if omitted, `offset` is 1 and
`default` is NULL.

**7.1 lag (task 10).**

```sql
SELECT di.id AS id,
       di.site_id AS site_id,
       d.delivery_date AS delivery_date,
       di.total AS total,
       lag(di.total) OVER (PARTITION BY di.site_id
                           ORDER BY d.delivery_date, di.id) AS prev_total
FROM delivery_items AS di
INNER JOIN deliveries AS d ON d.id = di.delivery_id
ORDER BY di.id;
```

Run on the live database (2026-12-12): 11 rows.

| `delivery_items.id` | `site_id` | `delivery_date` | `total` | `prev_total` |
|---|---|---|---|---|
| 1 | 1 | 2025-03-18 | 2584.00 | NULL |
| 2 | 1 | 2025-03-18 | 178.00 | 2584.00 |
| 3 | 1 | 2025-04-02 | 6396.00 | 178.00 |
| 4 | 1 | 2025-04-05 | 2282.50 | 6396.00 |
| 5 | 1 | 2025-04-05 | 384.00 | 2282.50 |
| 6 | 1 | 2025-05-12 | 2580.00 | 384.00 |
| 7 | 3 | 2025-05-12 | 2840.00 | NULL |
| 8 | 3 | 2026-01-20 | 408.00 | 2840.00 |
| 9 | 3 | 2026-02-11 | 256.00 | 408.00 |
| 10 | 2 | 2024-10-03 | 184.50 | 297.00 |
| 11 | 2 | 2024-09-20 | 297.00 | NULL |

- The first row of every partition has no row before it, so `lag` returns the default,
  NULL here (rows 1, 7 and 11). The partition is by `delivery_items.site_id`, so the
  last row of site 1 (row 6) is not the row before row 7.
- The order inside the partition is by `deliveries.delivery_date`, not by `id`: in site
  2 the row 11 (2024-09-20) comes before the row 10 (2024-10-03), so row 10 gets 297.00.
- The window `ORDER BY` has a second expression, `di.id`. Rows 1 and 2 have one date;
  the later expression puts row 1 before row 2, so the previous row of row 2 is row 1
  (the rule of 7.5: later expressions order the rows equal by the earlier ones). Without
  `di.id` the order of two peers is not set by the `ORDER BY` (assessment); the task
  avoids that case.

Items:

1. `prev_total` in the row `id` = 1: NULL, right.
2. `prev_total` in the row `id` = 10: the first answer was NULL (the order by date in
   site 2 was not checked, E6). Closed with one question: which of rows 10 and 11 is
   earlier by `deliveries.delivery_date` (11). Then 297. The student said he had not
   noticed.
3. `prev_total` in the row `id` = 2: 2584, right.
4. `prev_total` in the row `id` = 3: 178, right.

**7.2 lead, offset and default (task 11).**

```sql
SELECT di.id AS id,
       di.site_id AS site_id,
       di.total AS total,
       lead(di.total, 1, 0) OVER w AS next_total,
       lead(di.total, 2) OVER w AS next2_total
FROM delivery_items AS di
INNER JOIN deliveries AS d ON d.id = di.delivery_id
WINDOW w AS (PARTITION BY di.site_id ORDER BY d.delivery_date, di.id)
ORDER BY di.id;
```

Run on the live database (2026-12-12): 11 rows.

| `delivery_items.id` | `site_id` | `total` | `next_total` | `next2_total` |
|---|---|---|---|---|
| 1 | 1 | 2584.00 | 178.00 | 6396.00 |
| 2 | 1 | 178.00 | 6396.00 | 2282.50 |
| 3 | 1 | 6396.00 | 2282.50 | 384.00 |
| 4 | 1 | 2282.50 | 384.00 | 2580.00 |
| 5 | 1 | 384.00 | 2580.00 | NULL |
| 6 | 1 | 2580.00 | 0 | NULL |
| 7 | 3 | 2840.00 | 408.00 | 256.00 |
| 8 | 3 | 408.00 | 256.00 | NULL |
| 9 | 3 | 256.00 | 0 | NULL |
| 10 | 2 | 184.50 | 0 | NULL |
| 11 | 2 | 297.00 | 184.50 | NULL |

- The order in each partition: site 1 rows 1, 2, 3, 4, 5, 6; site 3 rows 7, 8, 9; site 2
  rows 11, 10. `lead(di.total, 1, 0)` takes the next row in that order and gives the
  third argument, 0, for the last row of a partition (rows 6, 9 and 10). The run shows
  it as 0.
- `lead(di.total, 2)` looks two rows ahead and has no third argument, so the default is
  NULL for the last two rows of every partition (rows 5 and 6, rows 8 and 9, row 10, and
  row 11, which is the first of two rows).
- One `WINDOW w AS (...)` serves both calls.

Items, all three right on the first send:

1. `next_total` in the row `id` = 9: 0.
2. `next2_total` in the row `id` = 5: NULL.
3. `next2_total` in the row `id` = 1: 6396.

---

## 8. Step 6: first_value, last_value and the frame

Tasks 12 and 13, both a prediction of a given query. Documentation: PostgreSQL 17, 9.22
Window Functions, Table 9.65 and the paragraph under it (page
https://www.postgresql.org/docs/17/functions-window.html, excerpt only). By the excerpt:
`first_value(value)` is `value` at the first row of the window frame, `last_value(value)`
at the last row of the frame; they consider only the rows of the frame, which by default
runs from the start of the partition through the last peer of the current row; this is
likely to give unhelpful results for `last_value`, and the frame can be redefined with a
frame specification (`RANGE`, `ROWS` or `GROUPS`) in `OVER`. The form for the whole
partition, `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`, was read in an
excerpt of the version 18 page, not of version 17 (unchecked for 17).

**8.1 The default frame (task 12).**

```sql
SELECT di.id AS id,
       di.site_id AS site_id,
       di.total AS total,
       first_value(di.total) OVER w AS first_total,
       last_value(di.total) OVER w AS last_total
FROM delivery_items AS di
INNER JOIN deliveries AS d ON d.id = di.delivery_id
WINDOW w AS (PARTITION BY di.site_id ORDER BY d.delivery_date, di.id)
ORDER BY di.id;
```

Run on the live database (2026-12-12): 11 rows.

| `delivery_items.id` | `site_id` | `total` | `first_total` | `last_total` |
|---|---|---|---|---|
| 1 | 1 | 2584.00 | 2584.00 | 2584.00 |
| 2 | 1 | 178.00 | 2584.00 | 178.00 |
| 3 | 1 | 6396.00 | 2584.00 | 6396.00 |
| 4 | 1 | 2282.50 | 2584.00 | 2282.50 |
| 5 | 1 | 384.00 | 2584.00 | 384.00 |
| 6 | 1 | 2580.00 | 2584.00 | 2580.00 |
| 7 | 3 | 2840.00 | 2840.00 | 2840.00 |
| 8 | 3 | 408.00 | 2840.00 | 408.00 |
| 9 | 3 | 256.00 | 2840.00 | 256.00 |
| 10 | 2 | 184.50 | 297.00 | 184.50 |
| 11 | 2 | 297.00 | 297.00 | 297.00 |

- The window `ORDER BY` ends with `di.id`, so no two rows are peers. The default frame
  ends on the current row itself, and `last_value` returns the current row's own value:
  `last_total` equals `total` in every row. This is the trap of the default frame, not
  the last row of the partition.
- `first_value` starts from the first row of the partition, so `first_total` is the same
  in every row of a site (2584.00, 2840.00, 297.00).
- With peers in the window `ORDER BY` the frame would end on the last peer; the task
  avoids that case, because the order of two peers is not set by the `ORDER BY`
  (assessment).

Items, all three right on the first send:

1. `first_total` in the row `id` = 5: 2584.
2. `last_total` in the row `id` = 2: 178.
3. `last_total` in the row `id` = 1: 2584 (typed as 2584 followed by two brackets,
   accepted, E7).

**8.2 The whole partition as the frame (task 13).**

```sql
SELECT di.id AS id,
       di.site_id AS site_id,
       di.total AS total,
       first_value(di.total) OVER w AS first_total,
       last_value(di.total) OVER w AS last_total
FROM delivery_items AS di
INNER JOIN deliveries AS d ON d.id = di.delivery_id
WINDOW w AS (PARTITION BY di.site_id
             ORDER BY d.delivery_date, di.id
             ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING)
ORDER BY di.id;
```

Run on the live database (2026-12-12): `first_total` as in 8.1; `last_total` is 2580.00 in rows 1
to 6 (the last row of site 1 is row 6), 256.00 in rows 7 to 9 (row 9), 184.50 in rows 10
and 11 (row 10, the later date of site 2).

- `UNBOUNDED PRECEDING` is the first row of the partition, `UNBOUNDED FOLLOWING` the last
  row of the partition, `ROWS` counts rows and not peers. The frame is the whole
  partition for every row, so `last_value` gives the same value for every row of a
  site.
- In both queries the frame starts at the start of the partition, so `first_value` is
  the same. If the start of the frame is moved (for example two rows back or the current
  row), the first row of the frame differs from row to row (step 7). The student asked
  whether `first_total` is the first row of each frame; the answer was yes for both
  queries.

Items, all three right on the first send:

1. `last_total` in the row `id` = 1: 2580.
2. `last_total` in the row `id` = 8: 256.
3. `last_total` in the row `id` = 11: 184,50 (a decimal comma, accepted as 184.50, E7).

---

## 9. Step 7: explicit frame ROWS BETWEEN ... AND ...

Tasks 14 and 15, both a prediction of a given query on the data table of section 1.3.
Documentation: PostgreSQL 17, 4.2.8 Window Function Calls (page
https://www.postgresql.org/docs/17/sql-expressions.html, excerpt only). By the excerpt:
`ROWS BETWEEN frame_start AND frame_end`, where each bound is one of `UNBOUNDED
PRECEDING`, `offset PRECEDING`, `CURRENT ROW`, `offset FOLLOWING`, `UNBOUNDED
FOLLOWING`; in `ROWS` mode the offset is a non-null, non-negative integer and the bound
lies that many rows before or after the current row. The frame is a part of the
partition (3.5). What happens when `frame_end` is omitted was not read from the version
17 page (not used in the tasks).

Both queries: `sum(di.total)` as `frame_sum` and `count(*)` as `frame_cnt` over the
named window `w` (`PARTITION BY di.site_id ORDER BY d.delivery_date, di.id`), joined to
`deliveries`; only the frame differs.

**9.1 Frame of the previous row and the current row (task 14).**

```sql
SELECT di.id AS id,
       di.site_id AS site_id,
       di.total AS total,
       sum(di.total) OVER w AS frame_sum,
       count(*) OVER w AS frame_cnt
FROM delivery_items AS di
INNER JOIN deliveries AS d ON d.id = di.delivery_id
WINDOW w AS (PARTITION BY di.site_id
             ORDER BY d.delivery_date, di.id
             ROWS BETWEEN 1 PRECEDING AND CURRENT ROW)
ORDER BY di.id;
```

Run on the live database (2026-12-12): 11 rows.

| `delivery_items.id` | `site_id` | `total` | `frame_sum` | `frame_cnt` |
|---|---|---|---|---|
| 1 | 1 | 2584.00 | 2584.00 | 1 |
| 2 | 1 | 178.00 | 2762.00 | 2 |
| 3 | 1 | 6396.00 | 6574.00 | 2 |
| 4 | 1 | 2282.50 | 8678.50 | 2 |
| 5 | 1 | 384.00 | 2666.50 | 2 |
| 6 | 1 | 2580.00 | 2964.00 | 2 |
| 7 | 3 | 2840.00 | 2840.00 | 1 |
| 8 | 3 | 408.00 | 3248.00 | 2 |
| 9 | 3 | 256.00 | 664.00 | 2 |
| 10 | 2 | 184.50 | 481.50 | 2 |
| 11 | 2 | 297.00 | 297.00 | 1 |

- The first row of every partition has no row before it, so its frame is the row itself
  (`frame_cnt` 1). Seen in the data; the page excerpt does not say it in words.
- `ROWS` counts rows, not peers. Rows 4 and 5 have the same date, and each still sees
  exactly one row before it.
- Site 2 is ordered by date, not by `id`: row 11 (2024-09-20) comes before row 10
  (2024-10-03), so the frame of row 10 is rows 11 and 10.

Items, all three right on the first send:

1. `frame_sum` in the row `id` = 3: 178+6396 (the sum 6574.00 was given by the tutor).
2. `frame_sum` in the row `id` = 10: 184.5+297 (the sum 481.50 was given by the tutor).
3. `frame_cnt` in the row `id` = 5: 2.

**9.2 Frame of one row before and one row after (task 15).**

The same query as 9.1 with `ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING` in the window `w`.

Run on the live database (2026-12-12): 11 rows.

| `delivery_items.id` | `site_id` | `total` | `frame_sum` | `frame_cnt` |
|---|---|---|---|---|
| 1 | 1 | 2584.00 | 2762.00 | 2 |
| 2 | 1 | 178.00 | 9158.00 | 3 |
| 3 | 1 | 6396.00 | 8856.50 | 3 |
| 4 | 1 | 2282.50 | 9062.50 | 3 |
| 5 | 1 | 384.00 | 5246.50 | 3 |
| 6 | 1 | 2580.00 | 2964.00 | 2 |
| 7 | 3 | 2840.00 | 3248.00 | 2 |
| 8 | 3 | 408.00 | 3504.00 | 3 |
| 9 | 3 | 256.00 | 664.00 | 2 |
| 10 | 2 | 184.50 | 481.50 | 2 |
| 11 | 2 | 297.00 | 481.50 | 2 |

- Inside a partition the frame has three rows (one before, the row, one after); at the
  first and the last row of a partition it has two, because the frame stays inside the
  partition.
- Site 2 has two rows, so both frames hold both rows and `frame_sum` is 481.50 in both.

Items:

1. `frame_cnt` in the row `id` = 6: 2 (right on the first send).
2. `frame_cnt` in the row `id` = 9: 2 (right on the first send).
3. `frame_sum` in the row `id` = 4: first answer 3 (the number of rows in the frame, not
   the sum asked, E8); after one question (the sum of `delivery_items.total` over those
   rows) 6396+2282.5+384, right. The sum 9062.50 was given by the tutor.

---

## 10. Step 8: a window function in a subquery

Tasks 16 and 17: the student writes the query. Documentation: PostgreSQL 17, 3.5 Window
Functions (page https://www.postgresql.org/docs/17/tutorial-window.html, excerpt only). By the
excerpt: a window function works on the rows left after FROM, WHERE, GROUP BY and
HAVING; to filter or group rows after the window calculations, use a sub-select. The
student also found on the page the paragraph that window functions are allowed only in
the SELECT list and ORDER BY and are forbidden in WHERE, GROUP BY and HAVING (a screenshot
of the page, version not visible; that paragraph was not read in the version 17 excerpt).

**10.1 The two rows with the largest total in each site (task 16).** Table:
`delivery_items` (the 11 rows of section 1.3).

The student first described a plan that did not fit the task: filter the frames by the
sum, then output `first_value` and `last_value` (U5). After the tutor said the task needs
the rows themselves and asked for the order of the six rows of site 1, he answered the rows
1 and 3 (right), and that the query must not name rows (a question of his, answered).
Then the inner query was written (right, with `rank()`), and the whole query after four
sends:

```sql
SELECT ss.id AS id, ss.site AS site, ss.total AS total
FROM (SELECT di.id AS id,
             di.site_id AS site,
             di.total AS total,
             rank() OVER (PARTITION BY di.site_id ORDER BY di.total DESC) AS pos
      FROM delivery_items AS di) AS ss
WHERE pos < 3
ORDER BY ss.site, ss.total DESC;
```

Run on the live database (2026-12-13): 6 rows.

| `id` | `site` | `total` |
|---|---|---|
| 3 | 1 | 6396.00 |
| 1 | 1 | 2584.00 |
| 11 | 2 | 297.00 |
| 10 | 2 | 184.50 |
| 7 | 3 | 2840.00 |
| 8 | 3 | 408.00 |

The sends before it:

- Send 1: the outer `SELECT` used `di.id`, `di.site_id`, `di.total`, but the alias `di` exists only inside the
  subquery; the database answered error 42P01, missing FROM-clause entry for table di. Answered
  delivery_items to the question what the name `ss` stands for (U6), then right: the subquery. The columns of the
  subquery were named `ss.site_id` (E9), then `ss.site` (right).
- Send 2: `WHERE pos < 2` kept one row per site, 3 rows (E10). The next send used `pos < 3`.
- Send 3: no `ORDER BY` (E11); the task fixed the order. The next send had it.
- `rank()` was used where `row_number()` would do. Here no two rows of one site have equal
  `delivery_items.total`, so both give the same result (the data, not the function). With equal
  totals `rank()` would keep more than two rows per site; this was not tested (open question 12).

**10.2 The latest revision of each estimate number (task 17).** Table: `estimates` (8 rows;
`UNIQUE (number, revision)`, `CHECK (revision > 0)`).

```sql
SELECT ss.id, ss.site, ss.number, ss.revision, ss.status
FROM (SELECT e.id AS id,
             e.site_id AS site,
             e.number AS number,
             e.revision AS revision,
             e.status AS status,
             rank() OVER (PARTITION BY e.number ORDER BY e.revision DESC) AS pos
      FROM estimates AS e) AS ss
WHERE pos < 2
ORDER BY ss.number ASC;
```

Run on the live database (2026-12-13): 6 rows, right on the first send.

| `id` | `site` | `number` | `revision` | `status` |
|---|---|---|---|---|
| 6 | 2 | EST-2024-007 | 1 | approved |
| 1 | 1 | EST-2025-001 | 1 | approved |
| 8 | 1 | EST-2025-014 | 3 | draft |
| 4 | 4 | EST-2025-019 | 1 | rejected |
| 3 | 3 | EST-2025-022 | 1 | approved |
| 5 | 3 | EST-2026-003 | 1 | draft |

- `UNIQUE (number, revision)` means no ties inside a partition, so `rank()` equals
  `row_number()` here.
- Estimate EST-2025-014 has three revisions: 1 (sent), 2 (approved) and 3 (draft). The
  latest revision is a draft. Which revision counts as in force is the student's decision
  (open question 2).
- The output column is named `site` (the alias of the subquery); the task asked for
  `estimates.site_id`; accepted, the values are the same.

---

## 11. Practice

- Seventeen tasks and three repetition tasks, 48 items, steps 1 to 8 (all items of the plan).
- The student wrote the query in tasks 3 and 4 and in R2, right on the first send each
  time. In tasks 8 and 9 the first sends were wrong (the window without `PARTITION BY`,
  or `ORDER BY di.site_id` in its place) and the right query came after narrowing
  questions (4 and 1).
- The student asked for the rule to be explained after two wrong answers in task 5
  (the default frame with peers), and then set the order of work (section 13).
- Questions of the student in this topic: the purpose of window functions, examples of
  where they are used without code, the full path of the topic files in the
  repository (`07-window-functions/notes_07.md` and so on, from `context_07.md`
  section 5; the folder layout of the repository was not seen), how many tasks were
  done, one repetition task for each item already covered, a Russian translation of the
  definition of `lag` from the page (given in the chat as a plain translation), and
  whether `first_value` is the first row of each frame (step 6), whether the filter on the
  window result must work on another table without naming rows (step 8; yes), and whether a
  screenshot of the page is the text to read (step 8; yes). Answered in the chat
  (tutor's own suggestions, not from the documentation).
- Tasks 1 to 17 and R1 to R3 were checked by the tutor on the live database (task 8
  after a connection timeout, 1.5).
- PGExercises: no change since topic 6 (`context_07.md`, 7.4).

---

## 12. Open questions

1. **No migration history in the remote project** (1.4). Carried from topic 5.
2. **Which revision is in force.** Task 17 (step 8) returns the latest revision of each
   estimate number by `rank() OVER (PARTITION BY number ORDER BY revision DESC)`. For EST-2025-014
   it is revision 3, a draft, while revision 2 is approved. Whether in force means the latest
   revision or the latest approved one is the student's decision. **Closed 2026-12-13: the revision in force is the latest approved one** (for EST-2025-014 that is revision 2, `estimates.id` 7). The query of task 17 returns the latest revision, not the latest approved one; a query for the approved revision needs `WHERE e.status = 'approved'` inside the subquery (assessment, not run).
3. **Plan against catalogue price** needs the unit conversion tables. Carried.
4. **`INSERT ... SELECT` with a NULL natural key in the source** is not tested.
   Carried.
5. **Functional dependence in `GROUP BY`** (7.2.3) is not tested. Carried.
6. **`ANY` and `ALL` with NULL on a table** is not tested. Carried.
7. **Debts from topic 4, untouched:** no `CHECK` on the dates of `sites`; delivery
   line 7 is dated before the start of its site; no `from_unit_id <>
   materials.unit_id` rule in `material_unit_conversions`.
8. **`schema-design.md`, doubled marker** in the "Deferred to Block 2" list
   (`- - **Estimate versioning, remainder**`), and the indented paragraph below it.
   Not corrected; the student decides.
9. **Section numbers of topic 7.** 3.5, 4.2.8, 9.22 (Table 9.65) and 7.5 are confirmed
   against search excerpts of the version 17 pages (2026-11-15, 2026-12-08). 7.2.5 is unchecked, the pages
   were not read to the end, anchors are not confirmed.
10. **PGExercises** Aggregates 11 to 22: those with window functions (15 to 20 and part
    of 22) are for after this topic. **Postponed by the student, 2026-12-13.** The debt is carried to `context_08.md`.

11. **Connection timeouts to the live database** (1.5): three in a row on 2026-12-08,
    cause unknown, not repeated on 2026-12-12 and 2026-12-13.

12. **`rank()` against `row_number()` for the first N rows with equal values.** The two queries of step 8 had no equal values inside a partition. Closed 2026-12-13 on a test list (a VALUES list, not on the tables): `rank() <= 1` kept 3 rows, `row_number() <= 1` kept 2 (`rules_07.md`, 8.5).

---

## 13. How the tutoring should run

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

Added in topic 6 (from `context_07.md`):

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
- After two wrong answers in a row on the same question, show the rule from the
  documentation instead of a third narrowing question. (Superseded in topic 7, see
  the end of this section.)
- Traps (NULL, equal values, the default frame) are put into tasks and not named in
  advance. If the student asks why a task was given, explain on other examples, not
  on the data of the task.
- A reference to a rule of an earlier sheet names every rule needed for the case, not
  only one of them.

Added in this topic:

- The student writes the window queries himself in items 2, 4 and 8 of the plan and
  predicts the result of a given query in the others.
- Order of work after a wrong answer, set by the student on 2026-11-15: narrowing
  questions on his own data, one at a time, until he answers right or asks for an
  explanation; an explanation only when he asks, and then on his data. The rule of
  showing the documentation rule after two wrong answers does not apply. This is the
  rule of topic 4 above (wrong answer: a narrowing question until he answers or asks
  for the answer). The tutor's `instructions.md` was corrected to the same order.
- Review tasks, one for each item already covered, on request of the student, on other
  data than the tasks of the item.
- When a call to the live database fails, the task says so and the values come from the
  earlier check and `seed.sql`; they are compared with the database when the connection
  returns.
- A question about a window names the function or says that all functions in the query
  share one window.

Superseded: the line of `notes_06.md` that tutor errors are not written in the
repository files. Following `context_07.md`, section 5, the log in `mistakes_07.md`
has the parts E, U and T.
