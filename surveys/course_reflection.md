# Course Reflection — the slot

**Due: Friday Dec 11, 2026, 11:59 PM** (the Studio 12 feedback response closes the
same night). **Started in class on Wed Dec 9** (D97): D95 made Friday asynchronous,
so Wednesday is the last class meeting and the survey opens there.

**Graded inside Participation (9%)**, for completion only — submitted or not.
One credit, exactly like every other participation item; the rule is in
[`participation_grading.md`](participation_grading.md).

**What it is not.** It is not a course milestone. The milestone chain closes at
M17, the reproducible package, due Sun Dec 6 (D91); Week 16 carries no milestone
(D54), and the last Friday collects this reflection under participation instead.
It is also not the M16 conference reflection, which is a milestone with its own
brief, worked in the two asynchronous sessions after the Expo (D91). Keep the two apart
in the gradebook and in how they are described to students.

**Why the last day.** The final session is the course-closing reflection
session. Writing it while the semester is still in the room produces a different
document from one written a week later, and the point of the exercise is the
first one.

---

> **Instrument written 2026-10-27** at Professor Moreira's request, with one goal:
> specific feedback on how to improve the course. (Until then this file recorded
> only the slot, the deadline and the grading rule, which are settled: D54 for
> the date, D57 for the grading.) The Qualtrics Advanced Format import file
> [`qualtrics_course_reflection.txt`](qualtrics_course_reflection.txt) is the
> source of truth for the wording; this page describes it.

**What must be true of it, whatever it asks**

- It is a reflection, so it is graded on submission, never on what it concludes.
  A student who reports that the course changed nothing earns the same credit as
  one who reports that it changed everything.
- It is distinct from the University's course evaluation, which is anonymous,
  administered separately, and never graded. Say that on the page so the two are
  not confused.

---

## The instrument

**Survey name.** Qualtrics project *HONR 46400: Course Reflection Survey*
(`SV_e9SBBr3EWozGLmS`); students see *Course reflection: scientific discovery and AI
in research*. Started in the room during the last class meeting (Wed Dec 9, meeting 42,
from 1:20 PM), about thirty minutes; students who need more time finish on their own
(finish-later is on) by the Friday deadline.

**No name is collected.** Candid criticism is the point, so the survey asks for no
name or username and Qualtrics is set to anonymize responses (no IP address or
location). Credit is verified the way the Brightspace item already asks: a
screenshot of the survey's confirmation page uploaded to *Participation:
Reflection Survey*. With four students a project can still be recognized from
what is written, so the intro promises that the answers are read **only after
final grades are submitted**. That is a promise to keep.

**How it is built.** Every question is forced except `anything_else` (19 of 21
items; the intro is text). Back button on, finish later on, responses anonymized. The
custom end-of-survey message reads "Thank you. Your HONR 46400 Course Reflection
response has been recorded. To get credit, take a screenshot of this page now and
upload it to Brightspace under Participation: Reflection Survey." (Until 2026-12-09 the
live survey still showed Qualtrics' default message; this page said otherwise.)
Availability opens **Wed Dec 9, 1:00 PM** and closes Sat Dec 19, 12:00 AM (Eastern).
⚠ The Brightspace folder's end date equals its due date (Fri Dec 11, 11:59 PM), so the
seven-day half-credit window cannot be used through that folder unless its end date
is extended.

| Block | ID | Type | What it asks | The decision it informs |
|---|---|---|---|---|
| Intro | `intro` | text | Purpose, credit rule, no-name rule, not the University evaluation, how to prove submission | — |
| Your semester as a researcher | `research_lesson` | essay | The most important thing learned about trustworthy evidence, read backwards from the Expo claim, and where it happened | Which weeks and milestones actually teach the course's core idea |
| | `ai_division` | essay | The task where AI helped most and the decision refused to any tool, and what prepared each | Whether the AI workflow is taught where it is used |
| What you learned: before and now | `level_before` | matrix (11 × 5) | Retrospective level, as of the first week, on eleven skills mapped to the seven syllabus learning outcomes (problem, question, method choice, design limits, sources, data provenance, reproducible analysis, AI checking, uncertainty, writing, public defense). Scale: could not do it · only with step-by-step help · with a guide or example · on my own · well enough to teach it | The starting point the course worked from |
| | `level_now` | matrix (11 × 5) | The same eleven skills and scale, now | Where the course moved students and where it did not (read the before–now pairs per student) |
| | `learning_change` | essay | Where they grew most and what caused it; where least and what would have helped | Which parts of the course produce the gains |
| Your experience in the course | `overall` | single choice | Overall experience, Excellent to Very poor | A summary signal |
| | `experience` | matrix (8 × 5, agree scale) | Milestone clarity, timely feedback, safety to ask, instructor access, ownership of the project, curiosity, the MW/F format, AI making them careful rather than dependent | The climate and structure of the course |
| | `experience_why` | essay | What shaped the experience most, for better or worse | Reads the two items above |
| What helped and what to change | `components` | matrix (16 × 5) | How much each part of the course helped the project: book, IYT, lessons and notebooks, lab meeting, Friday studios, milestone instructions, written feedback and numbered requests, mentoring emails and action plan, mentor meetings, AI Research Ledger, AI tools, poster labs, pitches and peer review, presenting at the Expo, package and cold run, reproducing colleagues' packages (M18) | What to keep, fix, or cut, part by part |
| | `keep` | essay | The one part to keep exactly as it is, named precisely | Protects what works from the next redesign |
| | `change_first` | essay | The one change to make first: where, what instead, what it fixes | The first revision for next fall |
| | `cut_add` | essay | One thing that cost time without helping, one thing missing | Scope: what to remove and what to add |
| Pace, feedback, and AI | `workload` | single choice | Workload against courses with the same credit | Calibration of the total load |
| | `hardest_stretch` | single choice | The milestone stretch hardest to keep up with (M1–4, M5–7, M8–10, M11–16, M17–18, none) | Where the calendar is overloaded |
| | `pace_fix` | essay | What made it hard, and the timing, instruction or support change that would help | The fix for that stretch |
| | `feedback_fix` | essay | One change to how feedback reached the student (reviews, numbered requests, emails, meetings) | The feedback and mentoring system |
| | `ai_fix` | essay | Where Ask, Verify, Document and the ledger helped or got in the way, and one change | The AI workflow and its paperwork |
| Looking ahead | `recommend` | single choice | Would recommend to a friend or colleague in the Honors College | A summary signal, read with `advice_next` |
| | `advice_next` | essay | What to tell a friend or colleague deciding whether to take the course, including the warning if they chose "with a warning" | The course's honest description |
| | `anything_else` | essay, optional | Anything else | — |

**Cut first if the room runs short:** `experience_why`, then `recommend` and
`advice_next`. Keep `level_before`/`level_now`, `change_first`, `components` and
`keep` whatever happens.

**Reading four responses.** After final grades: tabulate `components`,
`experience`, and the `level_before`/`level_now` pairs side by side (four rows each,
so read counts and each student's own shift, never averages). The before column is a
retrospective self-report written at the end of the course, so it measures how
students now see their starting point, not a pretest; treat a large shift as a lead
to read against `learning_change`, never as a measured learning gain;
read `change_first`, `cut_add`, `pace_fix`, `feedback_fix` and `ai_fix` together
and list each named location with its proposed change; where two or more
students name the same place, that change goes first into the next edition's
plan, and every adopted change is recorded in `_project_docs/DECISIONS.md`.
