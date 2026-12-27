# Mistakes - Topic 8, indexes and EXPLAIN

Kept in three parts, because the three move independently:

- **E - execution.** The mechanism was known; something else reached the answer.
  Includes incomplete answers: a question with several parts answered in part.
- **U - understanding.** The mechanism itself was wrong.
- **T - tutor.** Errors of the tutor: wording, data, sources, pointers.

Records are kept during the session and written at the end of each major step.
This file covers step 1: two tasks (5 items).

---

## E - execution (1)

| # | What happened | Note |
|---|---|---|
| E1 | Task 1, item 1 - the number of rows of `delivery_items` read by the `Seq Scan` node - answered 6, the number of rows with `site_id = 1` (the rows that pass the condition) | Closed with one question: for how many rows of the table the node checks the condition `site_id = 1`. Answered 11. The rows read against the rows emitted, which the documentation separates for the `rows` value |

---

## U - understanding (0)

| # | What was wrong | How it was closed |
|---|---|---|
| - | None so far | - |

---

## T - tutor (1)

| # | What was wrong |
|---|---|
| T1 | Task 1, summary: `cost` was described as the estimated cost until the first row and the full cost, in conditional units. The version 17 excerpts seen at that time showed only the `rows` and `width` text and the `COSTS` option text; the description of the start-up and total cost came from excerpts of older versions, and the unit was not seen in any excerpt. A summary written with more certainty than was checked, as T2 of topic 7 |

---

## Metric

To be written at the end of the topic.
