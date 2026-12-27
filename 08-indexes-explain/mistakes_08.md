# Mistakes - Topic 8, indexes and EXPLAIN

Kept in three parts, because the three move independently:

- **E - execution.** The mechanism was known; something else reached the answer.
  Includes incomplete answers: a question with several parts answered in part.
- **U - understanding.** The mechanism itself was wrong.
- **T - tutor.** Errors of the tutor: wording, data, sources, pointers.

Records are kept during the session and written at the end of each major step.
This file covers steps 1 to 5: twelve tasks (29 items).

---

## E - execution (2)

| # | What happened | Note |
|---|---|---|
| E1 | Task 1, item 1 - the number of rows of `delivery_items` read by the `Seq Scan` node - answered 6, the number of rows with `site_id = 1` (the rows that pass the condition) | Closed with one question: for how many rows of the table the node checks the condition `site_id = 1`. Answered 11. The rows read against the rows emitted, which the documentation separates for the `rows` value |
| E2 | Task 6, item 2 - whether `materials` holds both rows with NULL in `article_no` under a unique index - answered no | Closed with one question: how many of the 12 rows of `materials` have NULL in `article_no` (2); then yes. The mechanism (UNIQUE and NULL) is known from topic 2; the cause was not asked (a slip, or the reading of the item, see T2) |

---

## U - understanding (0)

| # | What was wrong | How it was closed |
|---|---|---|
| - | None so far | - |

---

## T - tutor (5)

| # | What was wrong |
|---|---|
| T1 | Task 1, summary: `cost` was described as the estimated cost until the first row and the full cost, in conditional units. The version 17 excerpts seen at that time showed only the `rows` and `width` text and the `COSTS` option text; the description of the start-up and total cost came from excerpts of older versions, and the unit was not seen in any excerpt. A summary written with more certainty than was checked, as T2 of topic 7 |
| T2 | Task 6, item 2: the item asked whether the table holds both rows (present tense), while the data of the table already held them; the intended question was whether a unique index admits two NULLs. The answer no may come from this reading. The item could be read two ways, as T5 of topic 7 |
| T3 | Task 5, summary: the line that `USING btree (...)` in `indexdef` names the index type and the columns in order was placed among the lines taken from the documentation; it comes from the query result and was not marked. A statement from a query result written as documentation text |
| T4 | Tasks 7 to 10, expectations: `context_08.md` held that on tables of the project the planner would choose `Seq Scan`, and the tutor expected `Seq Scan` for `status = 'open'` (half of the table) with an index. Both did not hold on the live database (`Index Scan` for a primary key condition on 11 rows; `Index Scan` at cost 1438.54 against 1791.00 for half of the table). The tutor assumed the correlation of `status` was near zero and did not check `pg_stats` before the task. The student's predictions were right. An assessment carried and not checked, as T2 of topic 7 |
| T5 | Task 12, reply after item 3: the message said that `training_orders` has nothing to do with the query, a sentence about a table that the query does not mention and that the student had not asked about. A slip in a message, as T6 of topic 7 |

---

## Metric

To be written at the end of the topic.
