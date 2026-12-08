# Mistakes - Topic 7, window functions

Kept in three parts, because the three move independently:

- **E - execution.** The mechanism was known; something else reached the answer.
  Includes incomplete answers: a question with several parts answered in part.
- **U - understanding.** The mechanism itself was wrong.
- **T - tutor.** Errors of the tutor: wording, data, sources, pointers.

Records were kept during the session and written at the end of each major step.
This file covers steps 1 to 3: seven tasks and three repetition tasks (21 items).

---

## E - execution (4)

| # | What happened | Note |
|---|---|---|
| E1 | Task 1, item 4 - the columns of the select list that cause the error of the query without `OVER ()` - only `di.total` was named | Returned as incomplete. `di.id` came in a later answer after the rule was shown (U1). Same shape as the incomplete answers of topic 6 |
| E2 | Task 5, item 2 - the rows in the default frame of the row `delivery_items.id` = 4 - answered 1, 2, 4, 5, with row 3 left out | Closed with one question: is the date of row 3 earlier or later than that of row 4 (earlier). The rows 1, 2, 3, 4, 5 followed. A row left out of a list, as in E1 |
| E3 | Task 6, item 2 - the answer yes typed with the Russian layout active (the letters come out as another word) | Accepted as yes, as E8 and E12 of topic 6 |
| E4 | Task 6, item 3 - the value of `run_total` in the row `id` = 9 asked; the reason was given (the latest date, so the sum of all `delivery_items.total`) and no number | Accepted: the reason is right and the value, 18390.00, is the sum already known. A reason instead of the value asked, the reverse of E1 and E7 of topic 6 |

---

## U - understanding (2)

| # | What was wrong | How it was closed |
|---|---|---|
| U1 | Task 1, item 4: a query with an aggregate and no `GROUP BY` was not taken as one group. The student: the rule 2.3 is about `GROUP BY`; then: the query has no `GROUP BY` (twice, no number of groups given) | After two answers that did not address the question, the tutor showed the texts of rules 2.1 and 2.3 of `rules_05`; then `di.id` was answered. Without `GROUP BY`, one group holds all 11 rows, so `di.id` and `di.total` have no single value |
| U2 | Task 5, item 1: the default frame of a row with `ORDER BY` - the value of `run_total` for the row `id` = 1 given as 2584 (the frame ends at the current row; the peer row 2 left out); then the frame of row 1 named as rows 2 to 6 (the rows after the current row) | A narrowing question did not close it, and the tutor showed the rule of the documentation (the rule of `context_07.md`). The student said he could not follow how the rule works and asked for another narrowing question (T4). The frame was then explained on his data: the dates of site 1 as four steps (rows 1 and 2; row 3; rows 4 and 5; row 6), the frame runs from the start through the whole step of the current row. After that rows 1 to 5 for row 4, equal `run_total` for peers, and 2584 with `ORDER BY di.id` were answered right |

**Pattern.** U1 is the gap of topic 5 (the group formed without `GROUP BY`, rules_05
2.1) in a new place: the same `sum`, with and without `OVER`. Tasks 2, 3 and 4 had no
wrong answer; the two queries written by the student (tasks 3 and 4) were right on
the first send. U2 is the new gap of this topic: the default frame of an ordered window
(peers included, nothing after them). It was shown once, in task 5, and held in task 6
(rows 6 and 7 as peers across two sites, the latest and the earliest date) and in task
7 (NULL sorted last, so its frame holds all rows) and in the repetition tasks.

---

## T - tutor (4)

| # | What was wrong |
|---|---|
| T1 | Task 1, item 4: the student was sent to `rules_05`, 2.3 only, for a query that has no `GROUP BY`. The case needs 2.1 (what is a group) and 2.3 together. The student: the rule is the wrong one. Admitted; both rules named afterwards. Same kind as T15 of topic 6: a reference that does not carry the case |
| T2 | Every task of this topic gives the documentation page and a summary from memory; the pages of version 17 cannot be fetched, and section numbers (3.5, 4.2.8, 9.22, 7.2.5) were not opened. Disclosed in each task and in the plan, but the summaries are not read from the page. Same kind as T1 and T11 of topic 6. Numbers 3.5, 4.2.8, 9.22 and 7.5 were confirmed later against search excerpts (2026-11-15) |
| T3 | First message: the plan was shown with two questions folded into one (accept the plan, and whether files changed). The student answered the second only; the plan was taken as accepted by silence and said so in the next message, instead of asking again |
| T4 | Task 5: after two wrong answers the tutor showed the rule of the documentation instead of a third narrowing question, as `context_07.md` required. The student said he could not follow how the rule works and wanted another narrowing question; the tutor then explained the frame itself, and in the next message said the explanation comes after a first wrong answer. The student set the order: narrowing questions until he answers right or asks for an explanation. The rules of `context_07.md` and of the project instructions had disagreed with his wish (a rule applied without asking how he wanted it); `instructions.md` was corrected afterwards |

**Pattern.** T1 and T2 repeat the failures of topic 6: a source named with more
certainty than was checked (T2), a pointer that did not cover the case (T1). T3 is a
question with two parts, which the rule of one question allows only in the first
message. T4 is a rule of the teaching order carried from a file and applied against
the student's way of learning; he had to correct it over several messages.

---

## Metric

To be written at the end of the topic.
