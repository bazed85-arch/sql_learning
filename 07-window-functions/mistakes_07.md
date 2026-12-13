# Mistakes - Topic 7, window functions

Kept in three parts, because the three move independently:

- **E - execution.** The mechanism was known; something else reached the answer.
  Includes incomplete answers: a question with several parts answered in part.
- **U - understanding.** The mechanism itself was wrong.
- **T - tutor.** Errors of the tutor: wording, data, sources, pointers.

Records were kept during the session and written at the end of each major step.
This file covers steps 1 to 8: seventeen tasks and three repetition tasks (48 items).

---

## E - execution (11)

| # | What happened | Note |
|---|---|---|
| E1 | Task 1, item 4 - the columns of the select list that cause the error of the query without `OVER ()` - only `di.total` was named | Returned as incomplete. `di.id` came in a later answer after the rule was shown (U1). Same shape as the incomplete answers of topic 6 |
| E2 | Task 5, item 2 - the rows in the default frame of the row `delivery_items.id` = 4 - answered 1, 2, 4, 5, with row 3 left out | Closed with one question: is the date of row 3 earlier or later than that of row 4 (earlier). The rows 1, 2, 3, 4, 5 followed. A row left out of a list, as in E1 |
| E3 | Task 6, item 2 - the answer yes typed with the Russian layout active (the letters come out as another word) | Accepted as yes, as E8 and E12 of topic 6 |
| E4 | Task 6, item 3 - the value of `run_total` in the row `id` = 9 asked; the reason was given (the latest date, so the sum of all `delivery_items.total`) and no number | Accepted: the reason is right and the value, 18390.00, is the sum already known. A reason instead of the value asked, the reverse of E1 and E7 of topic 6 |
| E5 | Task 9, item 2 - `row_number` in the row `delivery_items.id` = 6, whose `total` is 2580.00 and which has two larger values in site 1 - answered 4 | Closed with one question: how many rows of site 1 have a larger `delivery_items.total` (2). Then 3 |
| E6 | Task 10, item 2 - `lag` in the row `delivery_items.id` = 10 - answered NULL; the row was taken as the first of its partition without looking at the dates (row 11 has the earlier date) | Closed with one question: which of rows 10 and 11 is earlier by `deliveries.delivery_date` (11). The student: he had not noticed. Then 297. A check of the data skipped, mechanism known |
| E7 | Task 12, item 3 and task 13, item 3 - the values typed as 2584 followed by two brackets, and as 184,50 with a comma | Typing slips, both accepted as 2584 and 184.50. Both values were right |
| E8 | Task 15, item 3 - the value of `frame_sum` in the row `delivery_items.id` = 4 asked; answered 3, the number of rows in the frame | Closed with one question: the sum of `delivery_items.total` over those rows. Then 6396+2282.5+384. The frame was right; a count given instead of the sum, as E4 (a different thing than asked) |
| E9 | Task 16, outer `SELECT` - the column of the subquery named `ss.site_id`; inside the subquery it is `di.site_id AS site` | Closed with one question: how the column is named inside the brackets (`site`). Then `ss.site`. The student knew the aliases of the subquery; the name was taken from the table |
| E10 | Task 16 - `WHERE pos < 2` for the two largest rows of each site; the query returned 3 rows, one per site | Closed with one question on his own rows: the values of `pos` for rows 3 and 1 and which of them the condition lets through. The next send had `pos < 3`. The mechanism (a filter on the window result in an outer query) was right |
| E11 | Task 16 - no `ORDER BY` in the query, though the task fixed the order of rows | Closed by saying the order is not set without `ORDER BY`; the next send had it |

---

## U - understanding (6)

| # | What was wrong | How it was closed |
|---|---|---|
| U1 | Task 1, item 4: a query with an aggregate and no `GROUP BY` was not taken as one group. The student: the rule 2.3 is about `GROUP BY`; then: the query has no `GROUP BY` (twice, no number of groups given) | After two answers that did not address the question, the tutor showed the texts of rules 2.1 and 2.3 of `rules_05`; then `di.id` was answered. Without `GROUP BY`, one group holds all 11 rows, so `di.id` and `di.total` have no single value |
| U2 | Task 5, item 1: the default frame of a row with `ORDER BY` - the value of `run_total` for the row `id` = 1 given as 2584 (the frame ends at the current row; the peer row 2 left out); then the frame of row 1 named as rows 2 to 6 (the rows after the current row) | A narrowing question did not close it, and the tutor showed the rule of the documentation (the rule of `context_07.md`). The student said he could not follow how the rule works and asked for another narrowing question (T4). The frame was then explained on his data: the dates of site 1 as four steps (rows 1 and 2; row 3; rows 4 and 5; row 6), the frame runs from the start through the whole step of the current row. After that rows 1 to 5 for row 4, equal `run_total` for peers, and 2584 with `ORDER BY di.id` were answered right |
| U3 | Task 8, item 1, the window of the row `id` = 7 in a query with `ORDER BY d.delivery_date` and no `PARTITION BY` - the rows of the window named as rows 6 and 7 only (the peers); then row 11 (`site_id` 2, an earlier date) answered as not in the window | Closed with two questions: the date of row 11 against row 7 (earlier), then whether row 11 is in the window (yes). Then the window was given as rows 1 to 7, 10 and 11 by a screenshot. Same family as U2: the default frame starts at the start of the partition and the peers are only its end |
| U4 | Task 8, item 1 (second send) and task 9, item 1 (first send): the column of the partition put after `ORDER BY` (`ORDER BY di.site_id`) with no `PARTITION BY`, in a query that should number rows separately for each site | Closed with one question each time: the word in `OVER` of his own query of task 3 that divided the rows by `site_id` (task 8), the part of `OVER` of his task 8 query that was missing (task 9). Both times the next send was right. The gap is `PARTITION BY` (which rows form the window) against `ORDER BY` (in which order they go) |
| U5 | Task 16, the plan of the query: to filter the frames by the sum and then output `first_value` and `last_value` - the frame and the first and last values were taken as a way to select rows, and a filter on a window result was not seen as a second query | Closed with two questions on his rows: which two rows of site 1 must stay (rows 1 and 3, answered right), then the inner query with the position column (right on the first send). The need for a subquery was reached through the error of the outer query |
| U6 | Task 16, the error 42P01 of the outer query: asked what the name `ss` stands for, the student answered the table `delivery_items` (the name of the source of the inner query) | Closed with one question: what follows the closing bracket of the FROM clause (`AS ss`). Answered the subquery. The outer query reads only the columns that the subquery outputs, under the names given by `AS` |

**Pattern.** U1 is the gap of topic 5 (the group formed without `GROUP BY`, rules_05
2.1) in a new place: the same `sum`, with and without `OVER`. Tasks 2, 3 and 4 had no
wrong answer; the two queries written by the student (tasks 3 and 4) were right on
the first send. U2 is the new gap of this topic: the default frame of an ordered window
(peers included, nothing after them). It was shown once, in task 5, and held in task 6
(rows 6 and 7 as peers across two sites, the latest and the earliest date) and in task
7 (NULL sorted last, so its frame holds all rows) and in the repetition tasks. U3 and U4 are the same area in step 4: with no
`PARTITION BY` the window is all rows and its frame still starts at the first row (U3),
and a column that should divide the rows was put into `ORDER BY` (U4, twice). The three
numbering functions themselves (`rk`, `dr`, `rn` of task 8, items 2 to 4) and the order
of `DESC` (task 9) were right on the first send.

---

## T - tutor (7)

| # | What was wrong |
|---|---|
| T1 | Task 1, item 4: the student was sent to `rules_05`, 2.3 only, for a query that has no `GROUP BY`. The case needs 2.1 (what is a group) and 2.3 together. The student: the rule is the wrong one. Admitted; both rules named afterwards. Same kind as T15 of topic 6: a reference that does not carry the case |
| T2 | Every task of this topic gives the documentation page and a summary from memory; the pages of version 17 cannot be fetched, and section numbers (3.5, 4.2.8, 9.22, 7.2.5) were not opened. Disclosed in each task and in the plan, but the summaries are not read from the page. Same kind as T1 and T11 of topic 6. Numbers 3.5, 4.2.8, 9.22 and 7.5 were confirmed later against search excerpts (2026-11-15) |
| T3 | First message: the plan was shown with two questions folded into one (accept the plan, and whether files changed). The student answered the second only; the plan was taken as accepted by silence and said so in the next message, instead of asking again |
| T4 | Task 5: after two wrong answers the tutor showed the rule of the documentation instead of a third narrowing question, as `context_07.md` required. The student said he could not follow how the rule works and wanted another narrowing question; the tutor then explained the frame itself, and in the next message said the explanation comes after a first wrong answer. The student set the order: narrowing questions until he answers right or asks for an explanation. The rules of `context_07.md` and of the project instructions had disagreed with his wish (a rule applied without asking how he wanted it); `instructions.md` was corrected afterwards |
| T5 | Task 8, item 1, narrowing question: which rows fall into the window of the row `id` = 7 in the student's query - the query had three window functions, and the question did not say which. The student: for which function? All three had the same window, but he could not know it. The question was repeated with that said |
| T6 | The message that opened item 5 of the plan named it with a typo, `lag` twice (`lag` and `lag`, `lead`). Noticed by the tutor and corrected in the next message |
| T7 | Task 16, where to read: the task pointed to the last paragraph before the example on the page 3.5, while the page has one more paragraph that matters for the task (window functions are not allowed in `WHERE`). The student sent a screenshot of the page with both paragraphs and asked whether that is what to read. Answered yes, with what each paragraph says. The pointer was too narrow, as T15 of topic 6 |

**Pattern.** T1 and T2 repeat the failures of topic 6: a source named with more
certainty than was checked (T2), a pointer that did not cover the case (T1). T3 is a
question with two parts, which the rule of one question allows only in the first
message. T4 is a rule of the teaching order carried from a file and applied against
the student's way of learning; he had to correct it over several messages. T5 is a question that could be read two ways
(which function), as T13 and T14 of topic 6. T6 is a slip in a message. Step 5 (`lag` and `lead`, tasks
10 and 11) had one wrong answer of the student (E6) and no gap of understanding; the
tie-break `di.id` in the window `ORDER BY` kept the order of two peers fixed, and the
answers for rows 2 and 3 were right. Step 6 (`first_value` and `last_value`, tasks 12
and 13) had no wrong answer; the trap of the default frame (`last_value` returning the
current row's own value) held on the first send, as the frame of task 5 (U2) had been
explained earlier. Step 7 (explicit `ROWS BETWEEN`, tasks 14 and 15) had one wrong answer (E8, a count for a
sum); the frames, the partition edges and the order by date in site 2 were right on the first send.
Step 8 (a window function in a subquery, tasks 16 and 17): the student wrote the queries. Task 17 was
right on the first send. Task 16 took four sends: a plan that mixed up the frame and the filter (U5),
the names of the outer query (U6, E9), the boundary of `pos` (E10) and the missing `ORDER BY` (E11).
The inner query with `PARTITION BY` and `ORDER BY ... DESC` was right on the first send. T7 is a pointer to the
documentation that was too narrow.

---

## Metric

Scores out of 10, the tutor's assessment from the log above, not a measurement.
Topic 7, seventeen tasks and three repetition tasks, 48 items. E 11, U 6, T 7.

| Metric | Score | Why |
|---|---|---|
| Execution discipline | 8 | All eight items of the plan were done. The queries written by the student were right on the first send in tasks 3, 4, 17 and R2; tasks 8, 9 and 16 needed several sends (a column of the partition put in `ORDER BY`, U4; the names and the boundary of `pos`, E9, E10; the missing `ORDER BY`, E11). Steps 5, 6 and 7 had one small slip each (E6, E7, E8). |
| Complete answers | 7 | A row left out of a list (E2), one column of two (E1), a count or a reason instead of the value asked (E4, E8). Nine substantive items of E in 48 items, a higher share than in topic 6 (12 in 90); two more are typing slips (E3, E7). |
| Understanding | 7 | The gaps are the frame and the peers (U2, U3), the partition against the order (U4), and, in step 8, the filter on a window result and the names outside a subquery (U5, U6). Each was closed by narrowing questions and held later: the default frame in tasks 6, 7, 12 and 13, `PARTITION BY` in tasks 9 to 13, the subquery in task 17 (first send). |
| Recording discipline | 9 | The student asked for the record after each step, caught a rule conflict between `context_07.md` and the instructions (T4), asked for a path of the files in the repository, and set the order of narrowing questions that went into `instructions.md`. The topic had a pause of weeks (between 2026-11-15 and 2026-12-08); the records were intact when it resumed. |

Tutor side: seven errors against eighteen in topic 6. T1, T2 and T7 are a pointer or
a source that did not cover the case (the same kind as T1, T11 and T15 of topic 6),
T3 and T5 are questions with two readings or two parts (as T13 and T14), T4 is a rule
carried from a file and applied against the student's wish, T6 is a typing slip in a
message. No tutor error was found in steps 6 and 7.
