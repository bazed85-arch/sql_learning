# Rules - window functions

**Block 1 - Topic 7 - window functions**

Reference sheet. Read before writing any query with `OVER`, a window frame, or a filter on the result of a window function.

Rules only - no history of who got what wrong. Each rule states the **mechanism**, not just the conclusion.

Target: PostgreSQL 17 / Supabase.

Sources: the PostgreSQL documentation, version 17: 3.5 Window Functions (`tutorial-window.html`), 4.2.8 Window Function Calls (`sql-expressions.html`), 9.22 Window Functions, Table 9.65 (`functions-window.html`), 7.5 Sorting Rows (`queries-order.html`).

**Checked:** the page addresses, section numbers and titles above appear in search excerpts of the version 17 pages. The excerpts also gave: the rows seen by a window function (3.5), the sub-select for filtering after the window calculations (3.5), the frame forms and the meaning of the offset in `ROWS` mode (4.2.8), and the descriptions of `row_number`, `rank`, `dense_rank`, `lag`, `lead`, `first_value`, `last_value` (9.22).

**Not checked:** the anchors inside the pages (`#...`); the full text of the pages (the fetch tool refused them, only search excerpts were read); section 7.2.5 Window Function Processing (never opened); the sentence that `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` is the whole partition (seen in an excerpt of the version 18 page; the behavior itself was run on the live database).

Every rule below was run on the live database (`construction-supply`) unless it says otherwise. The queries ran on `delivery_items` (11 rows, `SUM(total)` 18390.00), `deliveries.delivery_date`, `estimates` (8 rows), `sites.start_date` (NULL for site 5) and `materials.article_no` (NULL for materials 3 and 7).

---

## 1. What a window function is

**1.1 A window function call has `OVER` directly after the function name and arguments.** The same function without `OVER` is a plain aggregate or a plain function. `sum(di.total) OVER ()` gives 18390.00 on every one of the 11 rows; `sum(di.total)` alone is one value for the whole table.

**1.2 A window function does not collapse rows.** Every input row stays one output row (11 rows in, 11 rows out); the function adds a value computed from related rows. `GROUP BY` returns one row per group.

**1.3 A window function reads the rows left after `FROM`, `WHERE`, `GROUP BY` and `HAVING`** (3.5). A row removed by `WHERE` is not in any window: with `WHERE di.site_id = 2`, `count(*) OVER ()` is 2 and `sum(di.total) OVER ()` is 481.50, not 11 and 18390.00.

**1.4 Window functions run after `GROUP BY` and after the aggregates.** `sum(sum(di.total)) OVER ()` on `GROUP BY di.site_id` is the sum of the three group sums, 18390.00, and `count(*) OVER ()` is 3 (the groups, not the 11 rows). An aggregate inside the argument of a window function is allowed.

**1.5 The reverse is an error:** `sum(sum(di.total) OVER ())` gives `aggregate function calls cannot contain window function calls` (42803).

**1.6 An aggregate without `OVER` and without `GROUP BY` is one group of all rows.** Selecting `di.id` next to `sum(di.total)` without `OVER` gives error 42803, because `di.id` has no single value in a group of 11 rows. With `OVER ()` there is no grouping and the query is valid (rules_05, 2.1).

**1.7 Window functions are allowed only in the `SELECT` list and in `ORDER BY`.** In `WHERE` the error is `window functions are not allowed in WHERE` (42P20); in `HAVING`, the same error with `HAVING`. In `ORDER BY` it works: `ORDER BY row_number() OVER (ORDER BY di.total DESC)` returns rows 3, 7, 1 first. `GROUP BY` was not run (documentation text from the older page, not from version 17).

---

## 2. PARTITION BY and the named window

**2.1 `PARTITION BY` divides the rows into groups (partitions); the function is computed inside the partition of the current row.** `sum(di.total) OVER (PARTITION BY di.site_id)` is 14404.50 for the rows of site 1, 3504.00 for site 3, 481.50 for site 2. Rows keep their identity; every row of a partition carries the same value.

**2.2 Without `PARTITION BY` the whole result is one partition.**

**2.3 NULLs in the `PARTITION BY` column form one partition.** `count(*) OVER (PARTITION BY m.article_no)` is 2 for materials 3 and 7 (both `article_no` NULL) and 1 for the others. Run by the tutor, not tested with the student.

**2.4 `PARTITION BY` is not `ORDER BY`.** A column that should divide the rows, written only after `ORDER BY`, orders the rows but does not separate them: `row_number() OVER (ORDER BY di.site_id)` counts 1 to 11 across all sites; `row_number() OVER (PARTITION BY di.site_id ORDER BY ...)` restarts at 1 for each site.

**2.5 A named window is declared once and used by name:** `WINDOW w AS (PARTITION BY di.site_id ORDER BY d.delivery_date, di.id)` after `FROM`/`WHERE`/`GROUP BY`/`HAVING` and before the final `ORDER BY`; `OVER w` in the select list. Several functions can share one window. A question about a window must say which function it is about, because one query can hold several windows (and one window can serve several functions).

---

## 3. ORDER BY inside OVER, the default frame, peers

**3.1 `ORDER BY` inside `OVER` sets the order of the rows inside each partition, for the function.** It does not set the order of the output rows; the final `ORDER BY` of the query does.

**3.2 Peers are rows equal in all the columns of the window `ORDER BY`.** Rows 1 and 2 of site 1 (both dated 2025-03-18) are peers under `ORDER BY d.delivery_date`; under `ORDER BY d.delivery_date, di.id` no two rows are peers.

**3.3 Default frame:**

- with `ORDER BY` in `OVER`: from the start of the partition through the current row **and all its peers**;
- without `ORDER BY`: the whole partition (all rows are peers).

Running total of site 1 under `ORDER BY d.delivery_date`: 2762.00, 2762.00, 9158.00, 11824.50, 11824.50, 14404.50. Peers get the same value; the frame ends after the last peer.

**3.4 With no `PARTITION BY` the frame still starts at the first row of the whole result, not at the first row of the site.** Running total `sum(di.total) OVER (ORDER BY d.delivery_date)` over all 11 rows: 3243.50 for rows 1 and 2 (rows 10 and 11, dated 2024, come first), 18390.00 for the latest date.

**3.5 The last row by date has a running total equal to the sum of the whole partition,** because its frame holds every row.

**3.6 Sorting NULL:** NULL is larger than any value (7.5). `ASC` puts NULLs last, `DESC` puts them first: `row_number() OVER (ORDER BY s.start_date ASC, s.id)` gives site 5 (`start_date` NULL) number 6; with `DESC` it gets number 1. Rows with equal NULLs are peers; `rank() OVER (ORDER BY m.article_no)` gives both NULL rows (materials 3 and 7) rank 11.

**3.7 Add a unique column to the window `ORDER BY` (a tie-break such as `di.id`) when peers would make the result ambiguous.** The order of two peers is not set by the `ORDER BY`: the same query may number them 1, 2 or 2, 1 (assessment from the documentation, 9.22; the live data gave a stable order).

---

## 4. Numbering: row_number, rank, dense_rank

**4.1 All three need `ORDER BY` in the window and number the rows of the partition in that order.** They take no argument.

**4.2 `row_number()` gives 1, 2, 3 ... with no repeats.** Peers get different numbers, in an order the `ORDER BY` does not set.

**4.3 `rank()` gives peers the same number and leaves a gap after them.** Its value is the `row_number` of the first peer. Site 1 by date: 1, 1, 3, 4, 4, 6.

**4.4 `dense_rank()` gives peers the same number and no gaps;** it counts peer groups. Site 1 by date: 1, 1, 2, 3, 3, 4.

**4.5 `PARTITION BY` restarts the numbering in each partition.** Without it the numbering runs over all the rows.

**4.6 `DESC` in the window `ORDER BY` numbers the largest value first.** `row_number() OVER (PARTITION BY di.site_id ORDER BY di.total DESC)`: the largest `total` of the site is 1.

---

## 5. lag and lead

**5.1 `lag(value, offset, default)` takes `value` from the row `offset` rows before the current row in the partition; `lead` from the row `offset` rows after.** `offset` defaults to 1, `default` to NULL (9.22).

**5.2 If there is no such row, the result is `default`.** The first row of a partition gives NULL for `lag` and the last row gives NULL for `lead`. `lag(di.total, 2, 0)` on site 1 by date: 0, 0, 2584.00, 178.00, 6396.00, 2282.50.

**5.3 `lag` and `lead` look at the order of the window `ORDER BY`, not at the order of the table or the `id`.** For site 2 row 11 (2024-09-20) comes before row 10 (2024-10-03): `lag` of row 10 is 297.00, `lag` of row 11 is NULL.

**5.4 They do not use the frame:** the whole partition is reachable by offset, whatever the frame clause says (assessment: the page excerpt does not say it; not run with an explicit frame).

---

## 6. first_value and last_value

**6.1 `first_value(value)` and `last_value(value)` take `value` from the first and the last row of the window frame, not of the partition** (9.22).

**6.2 With the default frame the last row of the frame is the current row (or its last peer), so `last_value` returns the current row's own value.** With `ORDER BY d.delivery_date, di.id` (no peers) `last_value(di.total)` equals `di.total` in every row. This is the trap of the default frame.

**6.3 `first_value` with the default frame is the first row of the partition,** the same in every row of the partition (2584.00 for site 1).

**6.4 `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` makes the frame the whole partition.** Then `last_value` is the last row of the partition for every row: 2580.00 for site 1 (row 6), 256.00 for site 3 (row 9), 184.50 for site 2 (row 10, the later date).

---

## 7. Explicit frame

**7.1 Form:** `ROWS BETWEEN frame_start AND frame_end`, each bound one of `UNBOUNDED PRECEDING`, `offset PRECEDING`, `CURRENT ROW`, `offset FOLLOWING`, `UNBOUNDED FOLLOWING` (4.2.8).

**7.2 In `ROWS` mode the offset is a number of rows:** a non-null, non-negative integer; the bound lies that many rows before or after the current row. Rows are counted in the order of the window `ORDER BY`. Peers are not special: rows 4 and 5 of site 1 have the same date, and each still sees exactly one row before it under `1 PRECEDING`.

**7.3 The frame is a part of the partition.** At the edges it is shorter: `ROWS BETWEEN 1 PRECEDING AND CURRENT ROW` has 1 row in the first row of every partition (the row itself), 2 elsewhere; `ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING` has 2 rows at the first and last row of a partition and 3 inside.

**7.4 Examples on site 1 (by date, then `id`):** `1 PRECEDING AND CURRENT ROW` gives `frame_sum` 2584.00, 2762.00, 6574.00, 8678.50, 2666.50, 2964.00; `1 PRECEDING AND 1 FOLLOWING` gives 2762.00, 9158.00, 8856.50, 9062.50, 5246.50, 2964.00.

**7.5 Not run, not in the plan:** the default `frame_end` when only `frame_start` is written; `RANGE` and `GROUPS` frames; `EXCLUDE`.

---

## 8. A window function in a subquery or CTE

**8.1 A window function cannot be in `WHERE` (1.7); filter on its result in an outer query.** Put the window function in a subquery in `FROM` (or a CTE) under a name, then write `WHERE` on that column in the outer query (3.5).

**8.2 The outer query sees only the columns that the subquery outputs, under their output names.** Names that exist only inside the brackets (a table alias such as `di`, a column before its `AS`) are not visible outside: `SELECT di.id ... FROM (...) AS ss` gives `missing FROM-clause entry for table "di"` (42P01); the outer query writes `ss.id`, and `ss.site` when the subquery has `di.site_id AS site`.

**8.3 First N rows of each group:** number the rows in the subquery (`PARTITION BY group ORDER BY value DESC`), keep `pos <= N` (or `pos < N + 1`) outside. `pos < 2` keeps one row per group, `pos < 3` two. Two rows of each site by `total`: 6 rows (3 and 1, 11 and 10, 7 and 8).

**8.4 Latest revision per key:** `rank() OVER (PARTITION BY e.number ORDER BY e.revision DESC)` and `pos < 2` gives one row per `estimates.number` (6 rows; EST-2025-014 gives revision 3, a draft). The result holds the latest revision, not the latest approved one.

**8.5 `rank()` against `row_number()` in a first-N filter:** with equal values `rank()` gives peers the same number, so `rank() <= 1` can keep more than one row per group; `row_number() <= 1` keeps exactly one. On a test list ('a' 10, 'a' 10, 'a' 5, 'b' 7): 3 rows by `rank`, 2 rows by `row_number`. On the live data both give the same result, because no two rows of one partition have equal values (`estimates` has `UNIQUE (number, revision)`; `delivery_items.total` has no equal values inside a site). Write `row_number()` with a tie-break when exactly N rows are required.

**8.6 The final `ORDER BY` must be written in the outer query.** Without it the order of the output rows is not set, even when the subquery orders its rows.

---

## Checklist before running a query with a window function

1. One output row per input row, or one per group? Window function (`OVER`) or `GROUP BY`?
2. Which rows does the window see? Name the `WHERE` and `GROUP BY` that run before it.
3. Is `PARTITION BY` present? Which column divides the rows? Is a column that should divide the rows put into `ORDER BY` instead?
4. Is `ORDER BY` in `OVER`? That means a running frame and peers. Is the window order unique (a tie-break)?
5. What is the frame? Default (start through the last peer), the whole partition (no `ORDER BY`), or explicit (`ROWS BETWEEN ...`)? Rows or peers?
6. `last_value`: is the frame the whole partition? With the default frame it returns the current row's value.
7. `lag` and `lead`: which `ORDER BY`, which offset, which default? What stands in the first and last row of a partition?
8. `rank`, `dense_rank` or `row_number`? Are there equal values in the window order? Which numbers do they get?
9. Where is the filter on the window result? Not in `WHERE`: in an outer query on a subquery or a CTE; the outer query uses the output names.
10. First N per group: is exactly N required? Then `row_number()` with a tie-break.
11. NULLs: where do they sort (last for `ASC`, first for `DESC`)? Do they form one partition and one peer group?
12. Predict the number of rows and a few values from the data first; then run and compare. Rows in and rows out of a window query are equal; a filter on the outside changes that.
