> **Registry status (2026-07-23).** D1–D11 are legacy seeds from MGMT474: D2/D3/D9
> are DROPPED for HONR 46400, D10 is superseded by D14, the rest survive only where
> restated below or in CLAUDE.md. D12–D16 are the 2026-07-19/20 HONR rulings; parts
> of D12 (sequencing) and D13 (Friday section format) are superseded by **D17**.
> D17–D21 (2026-07-22/23) govern the current v2 build. The full v1 build is
> preserved at git tag `v1-compass-build`.

# Course Design Decisions

This document records design decisions made during course development and the reasoning behind them. Decisions here are **load-bearing** — changing them requires deliberate review, not casual edits. New AI assistants and contributors should read this to understand WHY conventions exist before proposing changes.

---

## Decision 1: Flat Notebook Structure

**Decision:** All 21 notebooks live in `/notebooks/` (flat, not nested by week).

**Rationale:**
- Easier to link/reference (simple URLs).
- Clear sequential numbering (`nb00`–`nb20`).
- Students navigate linearly through days.
- GitHub displays flat lists better than nested directories.

---

## Decision 2: 60/20/20 Split for All Examples

**Decision:** Always use 60% train, 20% validation, 20% test.

**Rationale:**
- Consistency across all 21 notebooks.
- Students learn ONE splitting pattern.
- Sufficient validation data for tuning.
- Realistic test set size for course-scale datasets.

---

## Decision 3: `RANDOM_SEED = 474` Everywhere

**Decision:** All random operations use seed 474 (the course number, QM47400).

**Rationale:**
- Complete reproducibility — students get identical outputs.
- Easier to debug — same results every time.
- Course-specific seed (not the generic `42`).
- Memorable for students.

---

## Decision 4: Google Colab + Gemini (Not Local Jupyter)

**Decision:** Primary platform is Google Colab; AI assistance is Google Gemini.

**Rationale:**
- Zero setup for students (no installation issues).
- Consistent environment (same Python/library versions across all students).
- Built-in GPU access (for the deep-learning day).
- Gemini AI assistance integrated natively.
- Accessible from any device.

**Implication for notebook design:** Code must run in a fresh Colab runtime. No hardcoded local paths. Imports must be standard scientific-Python or pip-installable on first cell.

---

## Decision 5: Exclude Admin Materials from Git

**Decision:** `_adm_stuff/` is in `.gitignore`. Instructor notebooks (`*_instructor*.ipynb`) and `video_guides/` are also gitignored.

**Rationale:**
- Student privacy (contact info, accommodations).
- Sensitive data (grades, evaluations).
- Large files (homework solutions, zip archives).
- Public repo — cannot include private materials.
- Instructor solutions must not leak to students browsing the repo.

---

## Decision 6: Micro-Videos (≤12 min each)

**Decision:** All videos capped at 12 minutes maximum.

**Rationale:**
- Attention-span research suggests 10–15 min is optimal for instructional video.
- Mobile-friendly (students can watch on phone).
- Easy to re-watch specific topics.
- Forces concise, focused content.
- ~6 videos per day = ~1 hour total video, leaving time for hands-on notebook work.

---

## Decision 7: "PAUSE-AND-DO" (Not "Exercise" or "Assignment")

**Decision:** Use "PAUSE-AND-DO" terminology for the 10-minute in-notebook practice blocks.

**Rationale:**
- Clear action signal — pause the video, do this now.
- Distinguishes from graded assignments (which are separate).
- Emphasizes active learning over passive reading.
- 10-minute scope — not homework, not a project.
- Builds an engagement habit across all 21 notebooks.

---

## Decision 8: Instructor-First Notebook Editing Workflow

**Decision:** The instructor notebook (`nbNN_*_instructor.ipynb`) is the source of truth. The student notebook (`nbNN_*_student.ipynb`) is generated from it by copy-then-strip-`INSTRUCTOR SOLUTION`-cells.

**Rationale:**
- Single source of truth — solutions and student version cannot drift.
- Solutions live next to the prompts they answer (easier to maintain).
- Student notebook is generated, never hand-edited; this guarantees the student version is always derivable.
- Allows last-minute solution polish without re-writing the student version separately.

**Implication:** Every cell that should be excluded from the student version MUST contain the literal string `INSTRUCTOR SOLUTION`. The strip script keys on this marker. Unmarked solution cells leak into the student notebook.

---

## Decision 9: CV-First Evaluation, Test-Set Locked Until nb14

**Decision:** From `nb09` onward, all model-performance claims come from cross-validation. The test set (`X_test`, `y_test`) is locked — no model evaluation touches it until `nb14`'s "Opening the Locked Test Set" ceremony.

**Rationale:**
- The test-set-lock ceremony in nb14 is pedagogically central. If the test set is touched 30 times beforehand, the ceremony loses meaning.
- Cross-validation is the professionally honest evaluation method; the course teaches it as the spine.
- Students learn that "I peeked at the test set 30 times before reporting accuracy" is the most common subtle leak in industry.

**Exceptions:**
- `nb14` cell 33 only — the one authorized test-set opening.
- `nb18` Kaggle-submission demo — uses `X_test` to simulate predicting on a held-out CSV (production-pipeline pattern, not model evaluation).

**Implication:** Before every commit in `nb09`–`nb20`, run `scripts/audit_cv_first.py`. The only acceptable hits are the nb14/nb18 exceptions.

---

## Decision 10: Narrative Polish Pattern (nb08 Style)

**Decision:** Every student-notebook markdown cell follows the nb08 narrative style — named business stakeholder in "Why This Matters", flowing prose over bullet lists, inline `"A question that often comes up here"` Q&A blocks, explicit section bridges, warm wrap-ups bridging to the next notebook.

**Rationale:**
- Students read notebooks alone, often late at night. The voice must be encouraging and complete, not skeletal.
- Named stakeholders (HomeValue CFO, MedScreen chief medical officer) make business framing concrete instead of abstract.
- Inline Q&A pre-empts the most common confusions, reducing "I'm stuck and don't know what to ask" moments.
- The `"A question that often comes up here"` phrase is grep-findable for tooling and audits.

**Implication:** New markdown cells longer than ~150 words should be checked against the polish pattern before commit. See `CLAUDE.md` for the polish helper script and the audit checklist.

---

## Decision 11: MC Option-Length Parity in All Assessments

**Decision:** In every multiple-choice question (quizzes, midterm, any future exam), all options must sit in the same length-and-elaboration band: every option ≥ 60% of the question's longest option, and per bank the correct option is strictly longest in ≤ 40% of questions (target ~25%, chance). Distractors carry their own flawed-but-specific rationale at the correct option's elaboration and connector-word density.

**Rationale:**
- In 2026Summer, correct options were authored as full decisions-with-rationale while distractors stayed terse. Two students independently reported (extra-credit program, 2026-06-12) that "always pick the longest option" scored ~100%. Hypothesis tests confirmed it: correct-is-longest in 96% of quiz questions (250 analyzed) and 99.5% of midterm questions (210 analyzed) vs. 25% chance, p < 10⁻¹²³; the midterm's connector-word density showed the same cue.
- Length-balanced, equally-elaborated distractors restore the assessments' validity: the only way to eliminate an option is to recognize the misconception it encodes.

**Exceptions:** none. Numeric/label options satisfy the band by formatting all options in the same shape (e.g., `k = 2` / `k = 100`).

**Implication:** Before importing any quiz/exam CSV to Brightspace, run `python scripts/audit_answer_length.py --file <csv>` — PASS is mandatory. Authoring spec: `scripts/_distractor_rewrite_instructions.md`; per-bank rules embedded in `_quizzes/2026Summer/quiz_generation_plan.md` §4.5 and `_midterm_exam/2026Summer/midterm_generation_plan.md` §5.6. All 48 quiz CSVs and 14 midterm case CSVs were rewritten to this standard on 2026-06-12.

---

## Decision 12: Adopt the RDSS Taxonomy Outright — the Inquiry Compass (2026-07-19)

**Decision:** Retire the four-approach grid (description / statistical inference /
predictive modeling / causal reasoning) as the course's classification scheme and
adopt the book's own taxonomy: every research question is classified by **kind**
(descriptive vs causal inquiry, RDSS ch. 7) and **reach** (the data at hand / a
population beyond the data / cases not yet seen) — branded in course materials as
the **inquiry compass**. The four deep-dive modules survive as named compass
positions: Description (nb06, descriptive · data at hand), **Generalization**
(nb10, descriptive · population — renames "statistical/observational inference"),
Prediction (nb12, descriptive · unseen cases), Causal reasoning (nb13, causal
kind). MIDA + diagnosis remain the cross-cutting machinery.

**Rationale:**
- The old grid stood *beside* the textbook's taxonomy: students read RDSS ch. 7's
  two-family split while the course taught four families, with no student-facing
  reconciliation. Deriving the positions from kind × reach makes the course and
  its book one system.
- The claim-boundary drills survive stronger: every overclaim is now a **compass
  crossing without its license** — sample→population licensed by a sampling data
  strategy (violation: the silent upgrade), observed→unseen licensed by
  prediction-time honesty + held-out diagnosands (violation: leakage),
  descriptive→causal licensed by assignment/identification (violations:
  after-therefore-because, design mimicry). "You buy kind and reach with your
  data strategy, and you prove the purchase with diagnosis."
- Prediction gets an honest textbook home: nb12 authors the design-library entry
  RDSS stops short of — "Observational: predictive" — in the book's own
  declare-diagnose-redesign format (I = target for unseen units; leakage = a
  data-strategy violation; held-out performance = a diagnosand; baseline
  comparison = redesign).
- EDA is taught as the **explore → declare → confirm loop**, not a topic:
  upstream M-calibration (nb04), the named anchor (nb06), the §9.1.3
  whole-procedure rule (nb09), and ch. 22 pivoting/reconciliation (nb17).

**Implication:** `course_config.yaml` now carries `inquiry_framework:` (replacing
`approaches:`); `planning/INQUIRY_MAP.md` (renamed from QUANTITATIVE_APPROACH_MAP)
is canonical; the notebook template block is `## 🧭 Inquiry & Claim Boundary` with
`**Inquiry emphasis:**` (validator updated); the schedule column is `inquiry`
(renamed from `approach`); the student template is
`project/templates/INQUIRY_DECLARATION.md` with kind/reach checkboxes and a
crossing-licenses table; the CLAUDE.md critical rule is "Inquiry-Declaration
Justification". Notebook filenames (e.g., `nb02_four_approaches*`) were kept for
link stability — display titles changed everywhere.

---

## Decision 13: Friday Studios + Phase 1–2 Compression (2026-07-20)

**Decision:** Every Friday is a **studio**: ≈10 min topic recap + ≈10 min
instructor presentation of the next project milestone (from its Brightspace
brief) + ≈30 min supervised milestone/project work with rotating consults. No
new topic content on Fridays. Simultaneously, Phases 1–2 compress from 14
meetings to ~10: P1 = M1–M4 (nb00=1, nb01=2 lectures), P2 = M5–M11 (nb02–nb05
one lecture each), with Phase 2 content ending Wed Sep 16 (week 4). Freed slots
flow to Phase 3 (now M12–M22: nb06=1, nb07/nb09/nb10 two lectures each). nb08
becomes the async Friday-studio module (Oct 2, M05 work day). Every milestone is
kicked off on a Friday; three due dates moved (M00 Aug 26→Aug 28, M03 Sep
16→Sep 18, M05 Oct 7→Oct 2); hard anchors (M07 Oct 9/16, M12 Nov 6, M16 Nov 17,
M22 Dec 7/9, M23 Dec 11) unchanged.

**Rationale:** The prior calendar front-loaded question-formulation and
literature/measurement (32% of the semester) while layering milestone
presentations on top of new Friday content. A fixed weekly rhythm — learn
Mon/Wed, consolidate and build the project Fri — protects project time,
makes milestone expectations explicit, and moves students into the technical
phases (data, answer strategies, diagnosis) a week earlier.

**Implication:** `scripts/schedule_data/part1–4.py` rewritten; lecture labels
derived via `lecture_labels()` in `scripts/notebooks_map.py`; session guides and
notebooks reference lectures (never meetings or dates).

---

## Decision 14: Undergraduate-Friendly Voice (2026-07-20 — supersedes D10's punctuation habits)

**Decision:** Keep D10's narrative machinery (named-stakeholder "Why This
Matters" openers, "A question that often comes up here" Q&A blocks, prose over
bullets, bridges, warm wrap-ups) but enforce an undergraduate-friendly voice:
em-dashes ≤ 20 per notebook and ≤ 1 per markdown cell; every technical term
introduced as bold term → one-sentence plain definition → concrete example;
sentences ~12–25 words; second person throughout; no fourth-wall meta-references
about how the material was constructed.

**Rationale:** The built notebooks averaged ~2 em-dashes per markdown cell and
introduced compass/RDSS jargon without plain-language onboarding — reading as
AI-generated and taxing for honors students with no quantitative background.
MGMT474's student notebooks (the course's infra ancestor) demonstrate the
target: same pedagogy, restrained punctuation, term-definition-example rhythm.

**Implication:** `scripts/voice_lint_notebooks.py` gains an em-dash budget,
banned meta-phrases, and date-pattern checks; `_project_docs/ACTIVITY_TEMPLATE.md`
§5 rewritten; all 20 notebook sources rewritten and rebuilt.

---

## Decision 15: Material/Schedule Split, Dataset Zip, Password-Gated Instructor Tab (2026-07-20)

**Decision:** The site splits into **Material** (topic-indexed: notebook Colab
badge, dataset zip, readings — generated by `scripts/build_material_page.py`)
and **Schedule** (date-indexed calendar) tabs, QM670-style. All datasets live in
`notebooks/data/` and ship as one bundle `notebooks/data/honr46400_datasets.zip`
(regenerated by `scripts/make_dataset_zip.py`), linked from both pages. A new
**Instructor** tab is client-side encrypted (password held in gitignored
`_production_kit/page_password.txt` since D26,
`scripts/protect_instructor_page.py`, wired post-render) and lists Colab badges
pointing at the private repo
`davi-moreira/2026F_evidence_driven_research_purdue_HONR464_instructor`, synced
by `scripts/sync_instructor_repo.sh` from gitignored local material.

**Rationale:** Students need a stable topic-indexed resource catalog separate
from the calendar; a single zip is the offline data path; the instructor needs
the same one-click Colab access to solution notebooks without ever committing
them to the public repo. The page password is a courtesy lock — the private repo
plus GitHub auth is the real protection.

---

## Decision 16: Fabricated Citations Removed Course-Wide (2026-07-20)

**Decision:** The planted-fake-citation teaching device (previously nb00, nb03,
nb08, nb15) is removed entirely. Citation-verification skills are taught with
real, retrievable sources that students locate and confirm. `scripts/audit_sources.py`
now treats the former planted-fake names as a hard blocklist with no disclosure
exemption.

**Rationale:** The device required fourth-wall meta-asides ("fabricated for the
verification exercise") that undercut the course's own evidence-integrity spine
and read as AI-generated filler. Verifying real sources exercises the same
skill without shipping fakes in student material.

---

## Decision 17: Prompt-Architecture Rebuild — the v2 Course (2026-07-22, instructor ruling)

**Decision:** The instructor's Fall 2026 master prompt governs the course
architecture. The course is rebuilt as **16 weekly topics (nb00–nb15, one
notebook per week)** over a **43-meeting calendar** (41 in-person + 2 async;
NO class Wed Nov 18, the day after the Expo), with **milestones M0–M15**.
Weeks 5–9 follow the DeclareDesign design library (RDSS ch. 15–18): one week
each for observational descriptive, observational causal, experimental
descriptive, prediction, and experimental causal designs — prediction treated
as its own answer objective, never forced into either grid. The **inquiry
compass (RDSS ch. 7) is retained as the question-classification layer**
(taught Week 2, used in every declaration); the retired four-approach grid
does NOT return. Friday studios adopt the four-section format: stand-up /
milestone kickoff + AI sprint / peer + AI red-team / revise + submit.

**Rationale:** The instructor ruled (2026-07-22) that the new prompt's
architecture must govern and new material be developed. RDSS carries both
layers natively (ch. 7 for questions, ch. 14–19 for designs), so the compass
and the pathway weeks are one system, not competitors.

**Implication:** Supersedes D12's notebook sequencing (compass concepts and
claim-boundary machinery survive) and D13's Friday section format (the
studio-Friday principle — no new topic content on Fridays — survives). All 20
v1 notebooks, 24 v1 milestone briefs, and the 44-meeting schedule are replaced;
v1 is preserved at tag `v1-compass-build` and mined per
`planning/SOURCE_AUDIT_V2.md` §7.

---

## Decision 18: Flipped Classroom — the Student Research Lead System (2026-07-22)

**Decision:** Every Mon/Wed lecture from Week 2 onward is led by a **Student
Research Lead (SRL)** running a Socratic investigation (never a summary
presentation): a concrete puzzle first, prior beliefs elicited, commitment
before AI, directed Gemini use, human-vs-AI comparison, assumption probing,
revision, and a closing defense. 25 lead slots ÷ 5 students = 5 leads each,
assigned by rotation seats A–E in the schedule data. The 50-minute classes use
fixed four-section architectures (Mon 9/22/12/7; Wed 7/23/12/8) enforced by
the session-guide generator. SRL performance is graded on a rubric
(conceptual correctness, Socratic quality, assumption exposure, productive AI
use, AI interrogation, inclusion, time management, connection to research
decisions, handling uncertainty).

**Rationale:** The master prompt's central pedagogy; with a 5-person honors
seminar, frequent leading is feasible and rehearses exactly the skills the
Expo and the final defense assess.

**Implication:** `scripts/schedule_data/` carries `srl_slot` + `srl_focus`
per lecture; the SRL handbook/templates/rubric live in `project/srl/`;
Week 1's two lectures stay instructor-led to model the format.

---

## Decision 19: AI Stack — Gemini Primary, GenAI Studio Reviewer Bench (2026-07-22)

**Decision:** Google Gemini (in/alongside Colab) remains the embedded
in-notebook research assistant; all prompts are REWRITTEN for the v2 material.
**Purdue GenAI Studio** (genai.rcac.purdue.edu) is built out as the course's
reviewer bench: custom role models (base model + system prompt + course
knowledge base), shared via a course group, with required milestone
touchpoints (M5 Causal Identification Skeptic; M7 Prediction & Leakage
Auditor; M9 Poster Critic + Robustness & Sensitivity Reviewer; M13
Reproducibility Auditor) and an OpenAI-compatible-API Colab proof-of-concept
(Colab Secrets, never keys in code; manual-UI fallback is a first-class path).
Materials use the six-level taxonomy (prompted role → custom model → RAG
assistant → sequential multi-role workflow → autonomous agent → multi-agent
orchestration) and implement GenAI Studio only at levels 1–4 — it has NO
native agents and materials never claim otherwise.

**Rationale:** Rewriting 84 working Gemini prompts to a different primary tool
buys nothing; GenAI Studio's verified capabilities (custom models, RAG KBs,
groups, multi-model comparison, OpenAI-compatible API) map exactly onto the
reviewer-role pedagogy and the model-disagreement lessons.

**Implication:** Role specs + KB strategy + PoC live in `genai_studio/`;
student access must be verified by the instructor before the semester (open
item); the SDIIVDD discipline (Specify → Delegate → Interrogate → Inspect →
Verify → Document → Defend) becomes the course's full AI-collaboration loop
with Ask → Verify → Document as its everyday shorthand.

---

## Decision 20: The Course Book — 37 Chapters, Six Parts (2026-07-22)

**Decision:** Build the full 37-chapter open-access Quarto book ("Evidence-
Driven Research: How to Design, Analyze, Verify, and Defend Empirical
Research") in `book/`, rendered into `docs/book/` with a site Book tab.
Chapters synchronize with the v2 notebooks + site (Part I ↔ nb00; II ↔
nb01–03; III ↔ nb04–08; IV ↔ nb07–09 + cross-cutting; V ↔ nb10–12; VI ↔
nb13–15), each carrying: the research decision, conceptual explanation, a
STEM worked example, a Colab lab link, recommended AI prompts, a "Do not
delegate" box, an AI failure case, a verification lab, project transfer, and
a defend-your-decision activity. RDSS remains the assigned theory text.

**Rationale:** Instructor ruling (2026-07-22): full book, synchronized with
the new notebooks and site. Building it AFTER the notebooks stabilize keeps
one source of truth; `scripts/validate_book_sync.py` enforces chapter↔notebook
links both ways.

---

## Decision 21: The AI Research Ledger (2026-07-22)

**Decision:** The v1 "AI-use ledger" habit and per-deliverable disclosure
block are unified into ONE structured artifact: the **AI Research Ledger**,
with fixed fields (task delegated · tool used · prompt · output summary ·
decision · verification method · remaining concern · responsible researcher).
Every notebook carries a ledger-entry block; every milestone submission
appends to the student's cumulative ledger inside the Research Project
Dossier. The claim ledger (claims, evidence, verification, boundaries)
remains a DISTINCT instrument: the claim ledger tracks what the research
asserts; the AI Research Ledger tracks what AI did and how it was checked.
Missing ledger entries keep the v1 penalty: the rubric's Craft criterion
scores 0 and the submission is returned.

**Rationale:** One named artifact, taught on day 1 and audited at every
milestone, turns the responsible-AI-use rule from a habit into a graded,
inspectable record — and gives the M13 red-team and M15 portfolio their
primary source.

---

## Decision 22: Week-aligned numbering, quiz-first Fridays, notebook-embedded SRL briefs, confirmed assessment (2026-07-27)

**Decision:** Instructor ruling, seven parts.
1. **Renumbering:** the weekly topic notebooks run `nb01`–`nb16` so the week
   number always equals the notebook number (formerly `nb00`–`nb15`; files,
   registry keys, Topic NN headers, book links, and planning docs all shifted;
   milestones keep M0–M15 and studio notebooks keep ms00–ms15).
2. **SRL assignment:** lead slots are randomly assigned at the start of the
   semester — the seat A–E rotation is retired. No student-facing "five times"
   promise; no five-day SRL-page release.
3. **SRL briefs:** each lecture's SRL guidance is a STUDENT-VISIBLE
   `### 🎤 SRL Lead Brief` cell opening that lecture in its notebook (after
   `# Lecture N`, before the 🧩 Research Puzzle). The old instructor-only "SRL
   page" cells are retired. Briefs must be simple to follow, and must leave
   explicit room for the lead's own staging ("the brief is a floor, not a
   ceiling"). The voice linter allow-lists the exact role name
   "Student Research Lead"/"Student-led" (proper noun, not third-person voice).
   The SRL guide is also a course-book appendix (`book/srl.qmd`).
4. **Friday studios are quiz-first:** 0–10 weekly multiple-choice topic quiz
   (printed, solo, graded) · 10–15 stand-up · 15–32 milestone kickoff +
   AI-supported sprint · 32–42 peer + AI red-team review · 42–50 revise,
   ledger, submit. Quiz masters + keys + D2L banks: `_quizzes/2026Fall/weekly/`
   (gate: `scripts/audit_answer_length.py --file`).
5. **Assessment (confirmed):** Lecture Notebook Completion 10 · Quizzes 20 ·
   SRL performance 20 · Final Project Milestones 20 · Final Project 20 ·
   Research artifact (paper/chapter/note) 10.
6. **Course book:** retitled "Evidence-Driven Research in AI-era: How to
   Design, Analyze, Verify, and Defend"; presented as a work in progress under
   development across the semester.
7. **Site:** course description replaced verbatim (no bold); learning outcomes
   mirror it; the AI-tagline blockquote, async/no-class bullets, midterm/exam
   sentence, revision-policy block, and Milestone Chain section are off the
   home/syllabus pages — the milestone chain and weekly architecture now live
   in nb01 Lecture 1 (dateless; dates stay on Schedule). The tagline drops its
   em dash: "your arm, your RA, not your brain."

**Rationale:** Instructor review of the v2 build (2026-07-27): align numbering
with weeks for student legibility; make the SRL system simpler, public, and
creative; add weekly retrieval practice with a graded quiz; settle grading
weights; de-clutter the public pages while keeping operational detail in the
first notebook, the book appendix, and the schedule.

---

## Decision 23: EDRAI book-first loop, agnostic book, translations, notebook de-cluttering (2026-07-27)

**Decision:** Instructor ruling, second review round.
1. **EDRAI.** The course book's acronym is **EDRAI** (*Evidence-Driven Research
   in AI-era: How to Design, Analyze, Verify, and Defend*). Reading model:
   **EDRAI chapters are the required reading; the matching RDSS chapters are
   recommended** — EDRAI exists to translate RDSS to the econ/STEM/business
   undergraduate audience. Every chapter carries a Reading box naming its RDSS
   companions, and a verification-section callout stating: **AI can review AI,
   but the last decision is always human.** The Book tab opens in a new tab.
2. **The book-first loop.** Going forward: (a) notebook content must reflect
   the book; (b) the instructor manually reviews and updates the book; (c) the
   assistant then articulates and incorporates those reviews across the course
   material (notebooks, guides, site); (d) the book stays
   **institution-agnostic** (usable by instructors/students outside Purdue —
   generic "course platform", "AI reviewer bench", "your research conference"
   phrasing in chapter bodies; Purdue specifics only as parentheticals).
3. **Translations.** EDRAI ships in Brazilian Portuguese (`book-pt/` →
   `docs/book-pt`) and Spanish (`book-es/` → `docs/book-es`). The English
   edition is the source of truth; translations are regenerated from it after
   EN edits. Render all three books on any book change.
4. **Notebook de-cluttering.** The vacuous "all positions (…)" inquiry-emphasis
   tags and the pipe-separated build-provenance metadata lines are retired from
   student-facing cells (validator updated; the end-of-notebook Sources &
   Provenance section stays). The course's opening claim standard is now: "An
   AI tool generated this, the source exists, and I read, confirmed, and
   criticized the underlying argument or technique before using it."
5. **nb01 welcome.** The first notebook opens Lecture 1 with the professor's
   introduction (bio, Palmeiras, Carnaval de Olinda; images in
   `images/professor/`), mirroring the MGMT305 opening-lecture format.
6. **Syllabus de-policying.** The late-policy line and the Poster & Conference
   and Reproducibility policy sections are removed from the syllabus page
   (reproducibility remains enforced through milestones and notebooks).

**Rationale:** Instructor review 2026-07-27 (second round): make the book the
reviewable center of the course with a clear propagation loop, open it to
audiences beyond Purdue (including PT-BR/ES readers), tighten the student
notebooks to content that serves the reader, and raise the claim standard from
"the source exists" to "I read, confirmed, and criticized it."

---

## Decision 24: EDR|AI — the self-contained manual (2026-07-27, third review round)

**Decision:** Instructor ruling.
1. **Title/brand:** the book is **EDR|AI — Evidence-Driven Research in the Age
   of AI** (subtitle: How to Design, Analyze, Verify, and Defend) in all three
   languages; the site tab reads "Book: EDR|AI" and opens in a new tab.
2. **Self-contained manual:** chapter bodies carry NO course furniture
   (milestones, studios, quizzes, rubrics, "this course"). The three closing
   sections (Verification laboratory · Project transfer · Defend your
   decision) are replaced by ONE final **"It is your turn"** section per
   chapter; the 37 sections chain into a complete research project and a draft
   research artifact by the end of the book. Sync-validator element set
   updated accordingly.
3. **Domains:** worked examples come from econ, political science, business,
   and biology, at undergraduate level, in a friendly first-person-researcher
   register (the ch. 2 "run the assay… that part is mine" passage is the
   exemplar).
4. **The AI loop:** the book teaches AI use as a LOOP (prompt → output →
   interrogate → refine → run again; agentic tools run loops autonomously),
   formally introduced in ch. 3 with SDIIVDD as the checklist that governs
   every cycle; chs. 19–20 and 35–36 build on it.
5. **Apparatus:** in-chapter Reading boxes retired; the verification guide is
   now a book APPENDIX (book/verification-guide.qmd, from
   ai_resources/verification_guide.md) and all chapter links point at it; new
   appendices: About the Author; Part I opens with an overview page + mermaid
   diagram of the book's arc; Part I retitled 'Research when AI does
   "everything"'; every book page carries a language switcher (EN · PT-BR ·
   ES) via include-before-body.
6. **nb01:** an explicit ⚙️ Setup section (setup + readiness + AI Research
   Partner) precedes Lecture 1; Lecture 1 is the orientation lecture
   (professor intro with updated title line — Quantitative Methods Department,
   Director of the Daniels Undergraduate Business Honors Program — student
   intros, course at a glance, weekly rhythm + milestone chain, grading,
   materials/logistics, questions), with the SRL Lead Brief and Research
   Puzzle moved after orientation.

**Rationale:** make EDR|AI a book that stands entirely on its own — a manual
any student anywhere can follow to a finished, defensible research artifact —
while the course wraps around it, not the other way round.

## Decision 25: Book/course separation — companion notebooks, For Instructors, book-anchored milestones (2026-07-28, fourth review round)

**Decision:** Instructor ruling. The book and the course are DIFFERENT
artifacts, coupled only through the book-first loop.

1. **The book owns its notebooks:** every chapter has its own companion Colab
   notebook (`notebooks/book/chNN_<slug>.ipynb`, plus `pt/` and `es/`
   editions), generated from the chapter sources by
   `scripts/build_book_notebooks.py` (rerun after any chapter edit). The
   chapter badge opens the companion notebook — a reader runs the chapter's
   code and completes its "It is your turn" section there, with no course.
   Each chapter's "Colab laboratory" section introduces the companion notebook
   first, then names the classroom lab (course notebook nbNN) as
   companion-course material with an inline Colab link.
2. **The course refers to the book:** (a) readings — EDR|AI chapters required,
   RDSS recommended (unchanged); (b) course notebooks derive from the book's
   chapters (lecture structure/dynamics unchanged); (c) every milestone brief
   M0–M15 carries a "Book Anchor — It Is Your Turn" section + submission-table
   row: students complete and submit the anchored chapters' "It is your turn"
   sections (milestone NN anchors the chapters whose primary lab is
   nb(NN+1); the 16 anchors partition all 37 chapters).
3. **For Instructors appendix** (`for-instructors.qmd`, all three editions):
   presents the companion course and makes its material available — the
   two-artifacts model, the weekly SRL/studio architecture, the milestone
   chain, and a table of all 16 course labs with their chapters and Colab
   links.
4. **Front matter:** About the Author moves from the appendices to directly
   AFTER the Preface (unnumbered page); book author is "Davi Moreira" (no
   title); new preface/description blurb — "an open research manual for
   undergraduates who aspire to produce high-quality research with scientific
   impact…" (domains list and "A work in progress" dropped from the blurb; the
   in-preface work-in-progress callout stays).
5. **Validator:** `validate_book_sync.py` now also requires each chapter to
   link its companion notebook, the For-instructors appendix to exist in all
   three editions and link all 16 labs, and PT/ES chapters to link their
   localized companions.

**Rationale:** a reader anywhere can complete the whole manual from the
chapter badges alone, while the course consumes the book (readings, derived
labs, milestone-collected "It is your turn" chains) and the book presents the
course to instructors — separation with an explicit, validated interface.

## Decision 26: Locked instructor area, IYT rubrics, review banners, seeded simulations (2026-07-28, fifth review round)

**Decision:** Instructor ruling.
1. **The For-Instructors appendix is password-locked** in all three editions:
   `protect_instructor_page.py` (now a multi-page registry) AES-GCM-encrypts
   `docs/book*/for-instructors.html` at each book's post-render, alongside the
   site's `docs/instructor.html`; the gate page tells visitors to request the
   password by email (dcordeir@purdue.edu). The password is NEVER released:
   it now lives ONLY in gitignored `_production_kit/page_password.txt` (or env
   `HONR_INSTRUCTOR_PASSWORD`); the script has no default, and the literal was
   scrubbed from all committed docs. (Caveat recorded: the old literal exists
   in public git history from the pre-D26 era; rotating it is Davi's call.)
2. **Every "It is your turn" section has a grading rubric**, generated by
   `build_book_notebooks.py`: one 0/1/2 row per step (criterion = the step's
   first sentence) plus a standing craft-and-verification row. Released in
   BOTH places: a rubric cell in the chapter's companion notebook (students
   see exactly what is graded) and `<edition>/_iyt-rubrics.qmd`, included at
   the end of the locked For-Instructors appendix for grading.
3. **Under-development banners:** while the book is in development, every
   chapter opens with a localized `.review-pending` warning callout. The
   registry `planning/BOOK_REVIEW_STATUS.yml` tracks per-chapter review; when
   Davi reports a chapter reviewed, flip its flag, run
   `scripts/update_chapter_review_banners.py` (idempotent, all three
   editions), and re-render.
4. **Seeded visual simulations (standing content rule):** whenever possible,
   chapters embed code that generates a seeded (SEED=464) simulation visually
   presenting the concept — code block + pre-generated figure in the chapter
   (figures built offline by `scripts/build_book_sim_figures.py` with
   localized labels; no render-time execution), automatically flowing into
   the companion notebook as runnable cells. First tranche shipped: ch11
   (random vs convenience sampling), ch14 (overfitting, train vs holdout),
   ch15 (randomization distribution). Extend chapter-by-chapter as the
   review advances.
5. **Book publication funding:** tracked as course task issue #17 in the
   private companion repo (Innovation Hub AI-in-Teaching grants as best fit;
   Libraries/Press, Honors College, Daniels School as parallel routes).

**Rationale:** give the course-facing half of the book real (if courteous)
access control with graded instruments inside it; make the development status
honest to readers and trackable for review; and make the book's concepts
visible, not just stated — reproducibly, in the reader's own hands.

## Decision 27: Book polish — switcher, Part I figure, author page, notebook header spec (2026-07-28, sixth review round)

**Decision:** Instructor ruling.
1. **Language switcher** rebuilt as pill buttons (bordered, hover state,
   active edition filled dark and non-clickable); one `_lang-switcher.html`
   copied identically to the three editions.
2. **Part I figure**: the mermaid flowchart is retired; the overview page
   embeds a designed monochrome figure (cover aesthetic) generated by
   `scripts/build_book_part1_figure.py` → `<edition>/images/part1_arc.png`,
   localized ×3.
3. **part1-overview carries the under-development banner** like every
   chapter: `update_chapter_review_banners.py` gained an EXTRA_PAGES list and
   the registry a `part1_overview` key.
4. **Author page enriched** from davi-moreira.github.io: applied-data-science
   span, prior appointments (UFPE; visiting at Emory and UC San Diego GPS),
   2017 best Brazilian PolSci/IR dissertation prize, what he does at Purdue
   now; ×3 editions.
5. **Companion-notebook header spec**: EDR|AI logo (site URL, width 300)
   above the title · "Authored by Davi Moreira" linking to the book ·
   companion line · links · the one rule. The sentence "It belongs to the
   book, not to any course…" is REMOVED, and the standing rule is: **no
   artifact-boundary meta-commentary in reader-facing content** (never tell
   readers what an artifact is NOT part of).
6. **Badge caption fix**: chapter badges rewritten to
   `[![](badge){fig-alt="Open In Colab"}](url)` so Pandoc's implicit-figure
   rule stops printing a stray "Open In Colab" caption under the badge (×111).
7. **Preface shows the book**: `images/edrai_book.png` (3D mockup) embedded
   after the work-in-progress callout ×3; the flat cover
   (`edrai_cover.png`) remains the Quarto cover-image.

**Rationale:** presentation polish round — the book should look like the
object on its own cover: designed, consistent, and free of generator
artifacts.

## Decision 28: The book voice policy + preface restructure (2026-07-29, seventh review round)

**Decision:** Instructor ruling.
1. **Voice policy:** the book must never read as AI-generated. The policy is
   `_project_docs/BOOK_VOICE_POLICY.md`, adapted for the undergraduate
   audience from the "rewrite-introduction" style guide
   (github.com/mgaldino/agents-workflow). The book's teaching devices
   (second person, stakeholder openers, Q&A blocks, bold term → definition →
   example) STAY; the tells go: contrast-formula defaults, pivot-word
   accumulation, typographic emphasis, default triads/symmetry, generic
   smart phrases, vague upgrade words, synthetic endings, filler, inserted
   transitions, empty compression. Mechanical subset enforced by
   `scripts/voice_lint_book.py` (per-language tell lists; warnings by
   default, `--strict` on newly written prose; baseline: 129/129 files
   clean). New prose is drafted under the policy; existing chapters are
   swept as Davi reviews them (banner workflow); PT/ES follow EN.
2. **Enrollment language banned:** never state that a reader "does not need
   to be enrolled in a course"; frame the book positively as a self-learning
   resource instead. All existing instances swept (preface ×3, For
   Instructors ×3).
3. **Preface restructured ×3:** opening (what the book is, the one message,
   six parts + RDSS) → **For students** (chapter anatomy, companion
   notebooks, the It-is-your-turn chain, self-learning) → **For
   instructors** (condensed pointer to the locked appendix, password by
   email) → **Languages**. The `description:` blurb was REMOVED from the
   three `_quarto.yml` (it rendered as duplicate text at the top of the main
   page).
4. **Main page image** (reaffirmed from the 8701499 fix): the cover slot
   shows `edrai_book.png` only; `edrai_cover.png` is unused on the page.

**Rationale:** the book's credibility depends on sounding like its author;
a policy plus a linter makes that testable instead of aspirational, and the
preface now speaks to each of its two readers directly.

## Decision 29: One brand — the site follows the book; logo in every notebook; AI-image disclosure (2026-07-29)

**Decision:** Instructor ruling.
1. **The course site matches the book's aesthetics**: sidebar logo replaced
   with the EDR|AI wordmark (`images/edrai_logo.png`); the Purdue-gold link
   and sidebar colors retired from `styles.css` in favor of the book's look
   (cosmo defaults, neutral `#f4f4f3` sidebar, ink accents).
2. **The EDR|AI wordmark opens every notebook**: `nbbuild.py` now prepends a
   generated logo cell to every built notebook (topics and studios,
   instructor and student), so sources stay logo-free and the brand changes
   in one place; the same cell was injected once into all existing built
   notebooks. The book's companion notebooks already carried it (D27).
3. **AI-image disclosure**: a small muted note under the book image on the
   main page, ×3 editions, saying the image is AI-generated and provisional
   while the book is under development.

**Rationale:** one visual identity across book, site, and notebooks, and
honest labeling of generated artwork — the book practices the disclosure it
teaches.

## Decision 30: AI-generic voice, agentic-era framing, Friday 10/5/30/5, nb01 restructure (2026-07-29, eighth review round)

**Decision:** Instructor ruling, 18 items.
1. **Syllabus:** EDR|AI listed before RDSS; translations described as "AI
   generated"; the milestone-collection sentence dropped from the book bullet.
2. **Friday studio rearchitected:** four sections, 10 quiz / 5 stand-up /
   30 milestone kickoff + AI-supported sprint / 5 revision-ledger-submission.
   The peer + AI red-team block is RETIRED; the kickoff line is now "your
   instructor presents the milestone in the course Brightspace page, then you
   work on it with your AI assistant." Students WORK ON milestones at the
   studio (no weekly presentations). "No new topic content, ever" loses the
   ", ever". Applied in course_config.yaml, schedule_data part1–4
   (timelines retimed 15–45/45–50, red-team segments excised), regenerated
   MEETING_SCHEDULE + session guides, CLAUDE.md.
3. **AI-generic voice (student-facing):** notebooks never name a specific
   AI product; "Gemini" swept to AI-partner phrasing across all 32 notebook
   sources (416 mentions) and 5 book chapters ×3 editions (ch19/27/28/33/34;
   ch31's concrete disclosure examples deliberately keep the tool name). The
   template element is renamed **"AI Prompt"** (validator +
   ACTIVITY_TEMPLATE.md updated). CLAUDE.md mission/Monday lines genericized.
4. **Agentic-era framing (standing rule):** AI is more than a chatbot;
   asking AI/agents to DO things is encouraged, while review, curation, and
   the final decision stay human. Touchpoints added: preface ¶2 ×3, nb01
   partner cell, companion-notebook how-to bullet ×3 languages. ch03 already
   taught the agentic loop (D24). **Brainstorming** is named as a partner
   role (nb01 + ch03 ×3).
5. **nb01:** Inquiry & Claim Boundary panel now explains its own parts
   (Inquiry emphasis / Design pathway / claim table); the five design
   pathways are named wherever referenced; M0 is "worked on", not presented;
   the AI Research Partner cell moved directly before the Research Puzzle;
   the never-delegate list links book ch. 4; every code cell has an
   expectation lead-in and a "Reading the output" cell (with the seeded
   numbers verified against execution).
6. **Code-cell narration (standing rule, D30):** every code chunk in course
   and book notebooks is preceded by what it is expected to do and followed
   by a "Reading the output" explanation. Implemented: nb01 (exemplar) + the
   companion-notebook generator (all 111). Remaining course notebooks
   (nb02–nb16, studios) get it as Davi's review advances.

**Deferred, flagged for Davi:** milestone briefs still say "you present a
3-minute walkthrough" (presentation model retired?); the
milestone_presentation_review fields in schedule_data still describe
present+review Fridays; GenAI Studio reviewer touchpoints at M7/M9 lost
their Friday home (M5/M13 live in async modules); the syllabus still lists
the four required GenAI Studio reviews (M5, M7, M9, M13).

**D30 addendum (2026-07-29, same day): deferred items a–d resolved by
extending the same policy.** (a) All 16 milestone briefs: cadence is now
kickoff → develop → submit → revise; studio-presentation parentheticals and
"Presentation"/"Clinic" spec rows replaced by **Studio work** rows; walkthrough
phrasing removed from rubric cells; red-teaming YOUR OWN work (and M13's
replication + red-team identity) kept; briefs are AI-generic (Gemini swept).
(b) schedule_data: all "M# presented:" values → "worked at the studio and
submitted"; "(presented + submitted/due)" → "(worked + …)"; guide label is now
**Studio work / review**; schedule + guides regenerated. (c)+(d) GenAI Studio
reviewer roles are **recommended everywhere, required nowhere** (syllabus,
home page, briefs M5/M7/M9/M13, schedule fields, notebook sources nb10/nb14/
ms09/ms13 — rebuilt). Lecture-block activities that are real course
components (Evidence Defenses, poster gallery walks, hot-seat rounds, the
Expo) are unchanged. The home page's Course Materials and AI Tools blocks
were resynchronized with the syllabus (book first, AI-generated translations,
companion notebooks, GenAI recommended).

## Decision 31: nb01 = orientation + Colab exercise; M5 goes live; attendance/participation split (2026-07-29, ninth review round)

**Decision:** Instructor ruling, 10 items.
1. **nb01 Lecture 1 is orientation only, ending at Questions.** Everything
   from the Research Puzzle to the end of Lecture 1 is now a submitted
   exercise ("Your First Colab Mission") that doubles as Colab training:
   run/edit/add cells, with three **🧱 Build it** tasks (add your own text and
   code cells) and an explicit submit instruction. The AI Research Partner
   section sits after Materials and Logistics; Materials and Logistics is
   fully hyperlinked; the SRL brief links the book's SRL appendix and states
   the swap policy (swap weeks allowed, notify the instructor one week
   ahead); "research seminar, not a statistics survey" and "all code is
   provided" dropped; briefs/rubrics/deadlines sentence simplified to
   Brightspace.
2. **The Course at a Glance teaches what students LEARN**: the working
   structure of contemporary scientific research (question → design →
   evidence along the pathways → verification → uncertainty → public
   defense) with AI agents inside it — added to nb01 and the For-Instructors
   appendix ×3 (which also drops its stale red-team Friday sentence).
3. **M5 is no longer async.** Friday Oct 2 is a regular in-person studio:
   calendar invariant is now 43 = 42 in-person + 1 async
   (validate_calendar updated; the async note removed);
   meeting 17 rewritten to the 10/5/30/5 frame; m05 brief, nb06, ms05,
   registry title, nb01 chain, and planning docs de-asynced. M13's
   Thanksgiving async module stays.
4. **Grading split:** Lecture Notebook Completion (10%) becomes
   **Attendance 1%** (iClicker, 85% target) + **Participation 9%** (rubric:
   notebook completion, feedback surveys, in-class activities) — in
   course_config.yaml, the syllabus, and nb01.

## Decision 32: One visible lecture framework — seven active-voice moves, per lecture (2026-07-29, tenth review round)

**Decision:** Instructor ruling.
1. **The MW lecture architecture nb01 presents is now visible in every topic
   notebook** (nb02–nb16): nbbuild injects a 🗺️ "Today's frame" cell after
   every `# Lecture N` heading — Monday (9/22/12/7) for Lecture 1, Wednesday
   (7/23/12/8) for Lecture 2, a day-neutral frame for single-lecture
   notebooks; nb01 and the async module are exempt.
2. **The seven moves are renamed in active voice** and required IN EVERY
   LECTURE: 🔮 Predict First (was Pause & Predict) · 🛠️ Run the Study
   ("Hands-On" variants → "Run It Live") · 🔍 Read the Evidence · ⚖️ Make a
   Design Choice · 📝 Practice · 🎯 Take It to Your Project (was Project
   Transfer) · 🛡️ Defend Your Decision (was Exit Defense). The 33 missing
   per-lecture instances were authored (uniform ritual closers anchored to
   "today's research decision" + bespoke cells for nb04-L2 Read, nb10-L2 and
   nb16-L2 Practice). `validate_notebooks.py` enforces all seven per lecture.
3. **The book matches**: the SRL appendix (×3 editions) presents the same
   four blocks and names the seven moves; nb01's Mon/Wed cells name them too.

**Rationale:** students get one identical, visible framework for what to do
in every lecture; leads inherit structure instead of inventing it.

## Decision 33: All seven moves INSIDE the 50-minute frame — the homework tail retired (2026-07-29, eleventh review round)

**Decision:** Instructor ruling ("do not overwhelm my students with homework;
fit all moves inside the MW lecture structures").

1. **Placement.** Every one of the seven moves, plus the lecture's 📒 AI
   Research Ledger row, runs INSIDE the 50-minute lecture and sits ABOVE that
   lecture's `### ⏸` line. Monday's blocks now host: 🧩+🔮 (block 1), 🛠️
   (block 2), 🔍 + a spoken 📝 drill + ⚖️ (block 3), 🎯 + 🛡️ + 📒 (block 4).
   Wednesday's: 🧩 + a spoken 📝 retrieval drill of Monday's decision rule +
   🔮 (block 1), 🛠️ with 🔁/🔬 folded into the lab's iterative control
   (block 2), 🧑‍⚖️ + ⚖️ + peer defense (block 3), 🎯 + 🛡️ + 📒 (block 4).
   Block boundaries and minute splits are unchanged (D22).
2. **In-class weight.** 📝 runs aloud (writing optional); ⚖️ is one committed
   written line defended aloud (full paragraph = optional depth); 🎯 is one
   sentence (deep transfer lives at the Friday studio and in the book's "It
   is your turn" chain); 🛡️ keeps its short ritual form, completed by the
   ledger row and the spoken Claim Ticket.
3. **The ⏸ cell changed meaning**: "Optional depth from here", placed after
   the closing moves; everything below it (and every 🏠-labeled prompt) is
   enrichment, never required — the required homework tail is retired.
   Wednesday's old full-length 📝 drill lives on below the line as optional
   depth. 🏠 labels now read "Optional depth."
4. **Machinery.** nbbuild frames rewritten (Wednesday finally names 🔍; both
   days name all seven + 📒 and the ⏸ rule; day-neutral and nb13 conference
   variants); validate_notebooks enforces placement per lecture (moves + 📒
   above ⏸; 🔁/🔬/🧑‍⚖️ above a ⏸ notebook-wide); ACTIVITY_TEMPLATE §7/P3
   updated; all 25 lectures transformed and rebuilt; nb01's week-structure
   cells and the book SRL appendix (×3) updated to match.
5. **Exemptions.** nb01 (orientation), nb14 (async), and nb13 (conference
   week): below nb13's ⏸ is the CONFERENCE PATH (Expo fieldwork + reflection
   studio → M12), kept as own-time work with its own frame cell wording.
   Editorial calls made in the sweep: nb11-L2's Final-Lock section and
   nb12-L2's mock-symposium briefing moved into class; nb04-L1's genie-test
   section, nb08's ##4 model-checks deep dive, and similar depth sections
   became optional; nb09-L1's 📝 gained an inline power definition.

**Rationale:** the required path now fits the room. Depth is preserved but
opt-in; milestone-level transfer keeps its Friday/It-is-your-turn home; and
the visible frame finally tells the truth about when each move happens.

## Decision 34: The D33 evaluation rulings — alignment sweep, validator hardening, and the Wednesday accuracy lock (2026-07-30, twelfth review round)

**Decision:** Instructor-directed evaluation of the D33 build (course task #18),
run through two independent reviews (a Claude specialist review committed as
`LECTURE_STRUCTURE_REVIEW.md`, then an OpenAI Codex critique that recomputed
its counts and audited the repository; artifacts in gitignored
`_adm/codex_reviews/2026-07-30_d33-mw-lecture-structure/`). Rulings applied:

1. **§9① — the demoted arcs stay optional, and assessment aligns to the
   required path.** nb07's list experiment and nb10's placebo/leave-one-out
   arc remain below the ⏸ line (nb07's required §2 survey experiment already
   executes the experimental-descriptive signature; D30 forbids moving new
   teaching to Friday). Everything that still REQUIRED them was realigned:
   week07 quiz Q5 replaced with a survey-experiment measurement item; the
   M18/M26 schedule fields (minute_dynamic, hands_on_activity,
   student_artifact, instructor_prep, risks_contingency, dataset_simulation)
   no longer demand the optional cells; nb10's required 📝 item F became
   self-contained (week10 Q4 is licensed by it and stays); nb08 hoisted a
   compact cross-validation + distribution-shift probe above the ⏸ into the
   verdict section (one provided code cell), which licenses week08 Q4/Q5 and
   the M7 boundary language — the full five-check laboratory stays optional
   (now §7). "Moves to homework" contingency phrasing retired from the
   schedule data.
2. **§9② — one live prompt per lecture, machine-checked.** nb03-L1's
   seed-source snowball prompt demoted to 🏠 (rewrite + prediction stay
   required; running it is optional). nb03 keeps TWO in-class exchanges (the
   live chain-chase + the gap-attack), per the template's standing exception;
   the validator caps required (non-🏠) prompts above the ⏸ at 1 per governed
   lecture (nb03: 2), with the 🏠 label required in the SAME cell as the
   prompt. Label standardized to `**🏠 Optional depth.**` everywhere (12
   stale "Homework depth" strings purged; nb13 keeps its conference-path
   labels).
3. **§9③ — the frame names both optional markers.** All three generated
   frames now close: "🏠-marked items and everything below the ⏸ line are
   optional depth."
4. **The notebook close is never optional.** `nbbuild.py` normalizes the ⏸
   region at build: the ⏸ cell text is standardized, and each notebook's
   Wrap-Up → Sources & Provenance → thank-you is hoisted ABOVE the final
   ⏸ line, so the close and the provenance record sit on the required path
   (nb13 exempt — its below-⏸ is the conference path, not optional depth).
   Section numbers renumbered to read sequentially above the line (nb02,
   nb04, nb07, nb08, nb12, nb16); optional tails carry the last numbers.
5. **Validator hardening.** `validate_notebooks.py` now requires exactly one
   `### ⏸` HEADING per governed lecture (the old character count let prose
   mentions satisfy it, and a missing heading made the placement checks pass
   vacuously); requires Wrap-Up and Sources above the final ⏸; enforces the
   one-live-prompt cap; and bans the retired homework-depth label.
6. **The Wednesday accuracy lock (from the specialist review, resized by the
   Codex critique).** Wednesday block 3 keeps its D22 boundaries (30–42) and
   gains an internal split: 30–38 peer defense + adversarial questioning,
   38–42 SRL synthesis + instructor accuracy lock — the lead states the
   room's conclusion and its uncertainty, and the instructor corrects any
   claim that survived challenge but is wrong before it can enter a ledger.
   Applied to all 13 ordinary Wednesdays in the schedule data (the
   compressed Evidence-Defense Wednesday keeps its full 30–42; Week 1's
   instructor-led Wednesday models the move); session-guide generator keeps
   sub-range labels visible; SRL handbook, prep template, intervention
   protocol, implementation guide, and the book SRL appendix ×3 updated.
7. **Rejected from the specialist review** (per the Codex critique, verified
   against the repository): the 7/20/15/8 Wednesday retime (breaks D22), the
   four-heading collapse and Mon/Wed unification (heading count is not
   transition count; implementation far larger than claimed), and the fixed
   Weeks 2–5/6–11/12–16 guidance-fading schedule (expertise reversal does not
   license calendar fading; safeguards never fade). Write-then-speak 📝 and
   the ⚖️ "I chose X over Y because Z" grammar remain candidates to pilot in
   the room, not pre-semester rewrites. Stale operational docs reconciled
   (instructor guide: quiz-first 10/5/30/5 Friday, random SRL slots, SRL 20%,
   AI-generic voice).

**Rationale:** both reviews agreed the pedagogy holds; the defects that
mattered were contract defects — material promised as optional was still
assessed or scheduled as required, and enforcement had blind spots. The
sweep makes "above the ⏸ line" a true statement of what is required, makes
the validator able to notice when it stops being true, and buys Wednesday a
consolidation moment without reopening D22. Feasibility in the room (block-4
timing, Wednesday block 2) remains to be observed in Weeks 1–2, not assumed.

**Same-day addendum (the weight propagation + the instrument).** The D33
in-class weights were propagated into the closing prompts themselves: the 14
heavy 🎯 cells (all Wednesday closes + nb02-L1, nb03-L1, nb08-L1, nb12-L1)
now ask for ONE in-class sentence, with the milestone spine compacted into a
labeled Friday-studio preview and the answer cell reduced to one field; the
13 heavy 🛡️ cells now run the four-field ritual at one line per field, each
keeping its lecture-specific boundary hint. Measured on the rebuilt
notebooks: required 🎯 prose 135 → 73 mean words with 0/24 lectures carrying
numbered required tasks (was 14/24); 🛡️ 81 → 53. nb11's two 🎯 cells stay as
built — they capture in-room gallery/defense output, which IS that block's
work. The feasibility instrument now exists as
`_project_docs/D33_EVALUATION_PROTOCOL.md`: four dry-run cases (nb03, nb08,
an ordinary Monday, an ordinary Wednesday), a boundary-and-move timing sheet,
an AI-latency field, six predeclared pass criteria, an observer form, ledger
audits, and the first-two-weeks review rule with its cut order (Wednesday
block 2 first; the ⏸/🏠 pilots next; the accuracy lock lengthens before any
frame moves; D22 reopens only on two failed levers in both weeks).

## Decision 35: EDR|AI Architecture v0 — the independence axiom, 39 lessons, 12 practice stations, and the design freeze (2026-07-30, book design evaluation)

**Decision:** Instructor ruling on the EDR|AI book design evaluation (course
task #20), run through two independent ultra-effort OpenAI Codex reviews and
two Claude analyses. The full chain is recorded on the private task as Records
1–6; session artifacts in gitignored
`_adm/codex_reviews/2026-07-30_book-project-design-review/` and
`_adm/codex_reviews/2026-07-30_book-native-redesign-proposal/`.

Both reviews converged: the book's content inventory is sound, but **37
identically equipped chapters are the wrong unit for the practice apparatus**,
and several flagship methods examples teach invalid analysis. Chapter review is
FROZEN until Architecture v1.

1. **The independence axiom (binding).** EDR|AI is an independent,
   self-contained research manual. It must work for a reader at any
   institution, on any calendar (semester, quarter, trimester, none), in any of
   its three languages, with no course attached. HONR 46400 is its first
   adopter, not its skeleton. Course structures — 16 weeks, nb01–nb16,
   milestones M0–M15, the Purdue Expo, SRL machinery, weekly quizzes — may
   constrain ONLY the adoption crosswalk in the For Instructors appendix, never
   the book's spine, and never a chapter body. A machine leakage scan enforces
   this (Phase 2).

2. **Two grains, 39 lessons.** Chapters are *lessons* (reading units); the full
   pedagogical apparatus lives at *stations* (practice units). Two lessons are
   added where both reviews found load-bearing gaps: **uncertainty foundations**
   (estimand → estimator → sampling/randomization distribution → standard
   error/interval → dependence) placed BEFORE ch10, which needs it for its own
   bias/variance/power discussion; and **research ethics and data governance**
   (competent-authority determination, permissions, privacy, de-identification,
   AI data-exposure rules) after ch10. Total 39. The "37 chapters" branding is
   retired rather than merging useful lessons to preserve numerology.

3. **Architecture v0 — 12 versioned practice stations (PROVISIONAL).** Adopted
   from the Codex round-2 counter-proposal. Current chapter numbers are trace
   labels only; production uses immutable semantic lesson IDs.

   | Station | Lessons | Defensible checkpoint |
   |---|---|---|
   | 1. Govern the work | ch1–4 | Responsibility statement, AI/data-handling rules, AI ledger, early red-flag screen |
   | 2. Frame the inquiry | ch5–6 | Objective, units/outcomes/conditions, target/reach, provisional claim boundary |
   | 3. Ground it in verified evidence | ch7–8 | Evidence registry, search log, evidence map; explicit revision of Station 2 |
   | 4. Declare and diagnose provisionally | ch9 → uncertainty foundations → ch10 → ethics/governance | MIDA/Contract v0, diagnosands, permission status, redesign record |
   | 5. Develop the pathway | route hub + ch11–15; ch16 optional complex overlay | Objective × target/reach × data-strategy × warrant declaration; Contract v1 |
   | 6. Govern data and measurement | ch17–18 | Provenance, management, measurement, route-specific permission recheck |
   | 7. Produce a reproducible first analysis | ch19–20 | Route-specific result with uncertainty, restart-and-run-all, environment and claim–output checks |
   | 8. Stress-test and adjudicate | ch21–24 | Robustness, negative-test, diagnostic, adversarial-review, adjudication record |
   | 9. Write, bound, and disclose | ch25–26 + ch31 + rewritten ch33 | Stand-alone research note/report draft, claim–evidence table, AI disclosure |
   | 10. Adapt and defend | ch27–30 as genre branches | One chosen adaptation (poster, talk, brief, other) + defense rehearsal; not yet public release |
   | 11. Reproduce and package | ch32 + ch34 | Independent cold run and reusable package |
   | 12. Release and direct the next cycle | rewritten ch37; ch35–36 optional advanced | Release audit, final dossier, stopping rule, next-study agenda |

   **Versioned, not irreversible.** Checkpoints produce numbered versions with
   reasons, never locked passes — anything else contradicts the book's own
   Declare → Diagnose → Redesign method. Station 4 produces Contract v0 plus a
   permission status; route diagnosis, measurement, permissions, and
   realized-data changes each generate a later version.

   **Four persistent rails** cross every station: ethics/permissions/data
   exposure · evidence, provenance, reproducibility · AI activity, verification,
   human decisions · uncertainty, claim boundary, revision history.

   **The Research Dossier CONTAINS the Contract, it does not equal it.**
   Components: Design Declaration/Contract versions · Evidence Registry ·
   permissions record · data/measurement documentation · analysis/claim ledger ·
   AI ledger · communication artifacts · reproducibility package · revision
   history.

   **Route model — four independent dimensions**, never three conflated ones:
   objective/inquiry; target and reach; data strategy; identification /
   generalization / validation warrant. A currently unidentified causal
   question remains CAUSAL. The five pathway forms of the design layer are
   preserved (observational descriptive · observational causal · experimental
   descriptive · prediction · experimental causal); ch16 is a cross-cutting
   complex-design overlay, not a sixth pathway. Station 5 runs a route hub with
   recognition practice across all forms, full dossier work on the selected
   branch, and one deliberate contrast case.

   **Reproduce before you publish.** Restart-and-run-all, environment capture,
   and claim-to-output agreement belong to the Station 7 first-analysis
   checkpoint; the author's pre-release self-reproduction gates public release
   (Station 11); later peer reproduction is a distinct exercise.

   **A rubric cannot authorize research.** The Station 4 checkpoint is
   "document required determinations and permissions", with states `cleared` ·
   `formal determination required` · `pending` · `not authorized/stop`. No
   collecting, acquiring, linking, transferring, or uploading restricted,
   identifiable, or proprietary real data until the status is documented; safe
   public or synthetic feasibility work is permitted meanwhile.

   v0 is **provisional by design**. It becomes Architecture v1 only after the
   Phase-3 prototypes and cold pilots pass (see `BOOK_DESIGN_ACCEPTANCE.md`).

4. **Retired claims and apparatus.** D24's "the 37 It-is-your-turn sections
   chain into a complete project" is retired — the chain does not produce a
   complete artifact; the accumulation promise moves to the 12 station
   checkpoints, and chapter IYT becomes short practice feeding them. D25(1)'s
   per-chapter companion notebooks are replaced by per-station workbooks
   (physical file count stays provisional until the Station 5/10 prototypes —
   generated-file count is not a maintenance measure). D26's auto-derived
   first-sentence rubrics are retired in favor of authored analytic rubrics with
   stable criterion IDs, route/genre addenda, and exemplar pairs, stored in
   `planning/BOOK_ASSESSMENTS.yml`. D26's seeded-simulation rule and the
   review-banner workflow are unchanged. Non-computational stations are called
   **workbooks**, not laboratories.

5. **F7 — the instructor lock is retired.** A password recoverable from public
   git history still opened all four committed pages, so the encryption was
   theater. The adoption guide, crosswalk, and rubrics are published openly; the
   **private instructor repo** — already "the real protection" — holds
   everything genuinely private (solutions, keys, quiz banks). The post-render
   encryption step and the password file are removed.

6. **Secondary dispositions.** The SRL appendix (`book/srl.qmd`) leaves the
   general appendices in all three editions — it is course machinery, and the
   course keeps its own canonical copy at `project/srl/`. The 111 legacy
   compatibility notebooks are SKIPPED: the book is weeks old, banner-flagged on
   every chapter, and unannounced, so no external reader is known to depend on
   those paths; HTML paths stay stable and semantic lesson IDs are adopted now.
   The review registry is confirmed accurate — nothing is reviewed yet.

7. **The phase plan.** Phase 0: this decision + `BOOK_DESIGN_ACCEPTANCE.md`.
   Phase 1 (independent of architecture, release blockers): the F2/F3 methods
   corrections, the F9 factual fixes, the F7 lock retirement. Phase 2:
   `BOOK_ARCHITECTURE.yml` (immutable lesson IDs, station assignments),
   `COURSE_BOOK_CROSSWALK.yml` (the 16-row map, machine-verified against
   `MEETING_SCHEDULE.csv` and the milestone briefs), `BOOK_ASSESSMENTS.yml`
   skeleton, and rewritten generator/validator with course-leakage scan and
   prerequisite-timing check — this MUST precede inserting the two new lessons,
   or the renumbering desync bites. Phase 3: build the two new lessons and EN
   prototypes of Stations 4, 5, 7, and 10/11; run the cold note-only solo path;
   then freeze v1 and amend D24–D26 and CLAUDE.md. Phase 4: remaining station
   workbooks, authored rubrics + exemplars, de-coursing the chapter bodies
   (Part VI retitle, ch33/ch37 rewrites), citations apparatus, locale
   regeneration. **Chapter review resumes only after the v1 freeze.**

8. **Trimmed from the Codex round-2 list** (right in principle, oversized for a
   one-maintainer project at this stage): the 111 legacy shims (item 6); full
   WCAG 2.2 AA assistive-technology QA across three languages — basic
   accessibility folds into the acceptance criteria and the workbook generator,
   full testing waits until v1 so it does not test throwaway artifacts; and the
   exemplar-provenance BUILD GATES — the registry fields are adopted from day
   one, but failing builds on "unexplained culture-specific adaptation" waits
   until exemplar translations exist.

9. **The next Codex review targets the Phase-3 prototypes**, not another paper
   proposal. Both verdicts said the whole evaluation chain lacked real
   artifacts and cold pilots; a third round on prose would repeat that gap.

**Rationale:** the evaluation found the book promising a complete, self-contained
route it does not deliver, teaching several methods incorrectly, shipping 33
"laboratories" that contain only a scratch cell, and grading with rubrics
truncated to a step's first sentence. The architecture that produced those
defects is the per-chapter uniform kit; the fix is to separate reading grain
from practice grain, put the apparatus where the research decisions actually
cluster, and validate the result on real artifacts before freezing it. The
independence axiom is what keeps the fix from importing Purdue's calendar into
a manual meant for any reader anywhere. Timing: none of this blocks the Fall
2026 launch — the course notebooks are separate artifacts and the early
milestone anchors are identical under both architectures.

## Decision 36: Translation deferred to project end; autonomous completion of Phases 1–4 (2026-07-31)

**Decision (Davi's directive, this date):**

1. **PT/ES translation is FROZEN until the end of the D35 build.** English is
   the only edition edited and rendered through Phases 1–4. The PT/ES books
   stay online, and every PT/ES page carries a prominent development notice
   (injected via each edition's `_lang-switcher.html` include) stating that
   the translation is under development and that the English edition is the
   version of reference, with a link to it. Language buttons remain on every
   page in all editions; a reader who clicks Português or Español lands on a
   page carrying the notice. Once Phase-3 insertions make the EN structure
   diverge, the PT/ES buttons on EN pages route to the PT/ES index rather
   than the per-page counterpart.
2. **Every deferred item is logged in `planning/TRANSLATION_BACKLOG.md`**,
   created by this decision — including the round-4 PT/ES ch14 errors, the
   never-crossed ch21/ch22, the PT/ES preface bounded-claim fix, and the
   round-4-required human PT/ES methods review. This amends D23's
   resynchronize-on-every-edit rule for the duration of the build. The 6.2
   release blocker transfers to the backlog unchanged: translations still may
   not ship *as current* before syncing — the per-page notice is what makes
   the interim state honest.
3. **Autonomous completion mandate:** the assistant executes Phases 1–4
   end-to-end without stopping for approval, running the two-role Codex loop
   (mirror-mode partner + adversarial critique, xhigh; ultra only on Davi's
   explicit word) on every substantive unit. Davi reviews the finished
   English artifact manually at the end.
4. **Course readings update from the machine-verified crosswalk** (Phase 2,
   re-run after the Phase-3 lessons land). Topics change only if the
   validator proves a change necessary, and every such change is logged for
   Davi's review.
5. **Endpoint and order:** Phases 1–4 complete in English → hand-off → Davi's
   manual review → translation, performed once, after the review settles the
   text.

**Rationale:** four adversarial review rounds showed that every English change
forces a PT/ES propagation whose fidelity no English-substring scanner can
certify (rounds 3–4), tripling work-in-progress while the architecture
redesign is still moving the text. Freezing translation until the text stops
moving removes triple maintenance during Phases 2–4, and matches round 4's own
requirement of a human methods reader per language — which is only worth
staging once, on settled prose.

## Decision 37: Architecture v1 FROZEN — the two grains are real, chapter review reopens (2026-08-01)

**Decision.** EDR|AI Architecture is frozen at **v1**. The structural questions
D35 left provisional are settled and machine-enforced, so the shape of the book
stops moving and **chapter review reopens** (D35's freeze is lifted).

**What v1 fixes, all validator-enforced:**

1. **Two grains, both real.** 39 lessons (reading) and 12 practice stations
   (doing). Stations exist as generated pages and workbooks with authored
   practice content, versioned checkpoints, the four rails in station-specific
   form, and authored rubrics. The preface teaches the distinction and every
   lesson points to the station its work feeds.
2. **Identity is immutable and proven.** Lesson ids, `url_path`, and companion
   paths survive insertion — demonstrated twice in the live repository by
   activating the two new lessons, with every projection (briefs, BOOK_MAP,
   material page, companions, TOC) regenerating itself. `identity_epoch`
   enforces it: a rename or URL move fails the build.
3. **One validated loader.** Every book consumer reads
   `scripts/book_manifest.py`; nothing derives identity from a filename
   prefix or a display number; orphan artifacts are rejected in both
   directions.
4. **Institution-agnostic bodies.** The A2 leakage scan reports zero and is a
   HARD GATE. The lesson-to-lab mapping lives in the For Instructors appendix
   as a generated table.
5. **The two load-bearing lessons ship**: uncertainty foundations (before
   ch10, which needed it) and research ethics and data governance.

**What v1 does NOT claim.** Acceptance test A1 was RUN on 2026-08-01 and
returned **No**: a solo reader reaches a defensible plan, not an original
empirical claim. The three causes are recorded and fixed
(`planning/BOOK_DESIGN_ACCEPTANCE.md`), including the architectural gap the
pilot exposed — nothing acquired data, so Station 6 now opens with an
acquisition route keyed to permission status. P1 stays BOUNDED and the preface
says what the book actually delivers. Freezing the architecture is not
claiming the promise; it is fixing the shape so the remaining work is content,
not structure.

**Open, tracked, not blocking the freeze:** station workbooks still need worked
examples, starter data, and faded scaffolds (A4); route/genre rubric addenda
and exemplar pairs are unauthored (A6, and exemplars need real consented
student work); Part VI's retitle; PT/ES remain frozen under D36 with their
backlog; prediction's book-wide classification still needs Davi's ruling.

## Decision 38: The Twelve Studios become the book — amended Option 1, "Studio" naming, the practice-first chapter template, real bibliography (2026-08-03)

**Ruling (Davi).** Implement the structure loop's final recommendation
(`planning/BOOK_STRUCTURE_OPTIONS.md`): the twelve practice units become the
book's twelve navigational parts. Four modifications rule the implementation:

1. **"Studio", not "Station."** The reader-facing word is **Studio**
   everywhere (pages, pointers, preface, workbooks, proposal). The machine
   layer keeps the immutable `station` ids and YAML keys — display is derived,
   identity never moves (A10). Studio pages live at
   `book/studios/studioNN-<id>.html`; the old `stations/stationNN-*.html`
   URLs stay alive via per-page aliases.
2. **The chapter template turns practice-first.** The standalone
   "Recommended AI prompts" section is retired — every AI prompt attaches to
   the exercise/practice step it serves inside "It is your turn". "The Colab
   laboratory" section is removed; its companion-notebook introduction folds
   into "It is your turn" (the section Davi prefers). **Worked examples must
   come with data and evidence** — a seeded code block or named real dataset
   generating the numbers the prose quotes, plus a citation to real published
   material.
3. **A real reference apparatus.** Chapters carry in-text citations to real,
   independently retrieved published material (`book/references.bib`);
   every entry is opened before it is cited; unverifiable candidates queue,
   never ship.
4. **The T&F proposal follows the book.** The filled proposal DOCX's ToC +
   abstracts section is regenerated to the twelve-Studio structure; Davi's
   manually reviewed sections before it are preserved untouched.

**Mechanics shipped with this ruling:** `scripts/build_book_toc.py` generates
the `chapters:` block of `book/_quarto.yml` from the manifest (the last
hand-maintained ordering source closes); the TOC and studio pages are
PROJECTION-level validator checks (stale ones fail the run but never withhold
the lock — the N2 deadlock class); two lessons re-rank into their studio
(`ai-disclosure` 310→262, `poster-to-note` 330→264 — the only two order moves,
both enacting D35's dossier-first adjudication); `poster-to-note` becomes
`role: core` retitled "From Dossier to Research Note" (url_path immutable);
studio openers carry the `#checkpoint` anchor and each studio's last lesson
routes the reader back to it; lesson pointers are role-aware (core / branch
pathway or genre / optional overlay); the six former parts survive as
non-navigational arcs on the "How this book is organized" front page
(repurposed part1-overview.qmd, same URL). Display numbers 29–35 relabel;
projections regenerate mechanically. PT/ES stay frozen (D36) and now also
diverge structurally — the translation pass will regenerate their TOCs from
the same manifest.

**D38 implementation record (2026-08-03).** All four parts shipped:
(A) the Studio migration — generated TOC, `book/studios/` with aliases,
`#checkpoint` anchors, role-aware pointers, two re-ranks, ch33 core;
(B) the practice-first template across all 39 chapters — prompts attached to
their IYT steps (mapping from a Codex partner run; 3 duplicates dropped),
"The Colab laboratory" folded into "It is your turn"; (C) 108 verified
citations from 67 new bibliography entries, each independently resolved
before inclusion (93 direct, 14 via Crossref, Belmont via archival copies);
(D) 39/39 worked examples now carry seeded data AND published evidence, with
`DATA_PENDING`/`EVIDENCE_PENDING` empty and enforcing. Where code and prose
disagreed, the prose was corrected to the executed output. The T&F proposal
DOCX was regenerated from the ToC heading down (12 studios, renumbered
abstracts); every paragraph above that heading is byte-identical to Davi's
reviewed text, machine-verified.

## Decision 40: Milestone chapters close every studio; new-tab links; titled bibliographies (2026-08-03)

**Ruling (Davi).** Three directives, all book-side:

1. **Book hyperlinks always open in a new tab.** Implemented as
   `book/_page-behavior.html` (include-after-body): every link in the page
   BODY gets `target="_blank" rel="noopener"`; navigation chrome (sidebar,
   TOC, breadcrumbs, next/previous) and same-page anchors keep native
   behavior, so the book never navigates away from the reader's place. The
   include also demotes the citeproc-generated bibliography heading to h2.
2. **Chapter bibliographies live in a titled section.**
   `reference-section-title: Bibliography` in `book/_quarto.yml`: chapters
   that cite get a "Bibliography" section above their reference list;
   pages without citations get none.
3. **The studio "checkpoint" becomes a Milestone chapter.** Each studio is
   now TWO generated pages: the OPENER anticipates the milestone (the
   authored `milestone_reason`, what it produces, the `hands_forward`
   chain sentence, and a per-lesson list of the piece each lesson's "It is
   your turn" hands the milestone) and keeps route/acquisition guidance
   plus the legacy `#checkpoint` anchor; the **Milestone chapter**
   (`book/studios/milestoneNN-<id>.qmd`, unnumbered, LAST in its part)
   carries the details — "What you bring" checklist, practice steps
   (`#milestone`), the version-not-a-pass rule, the four rails, "Where
   this milestone sits" (the 12-milestone chain ending in the released
   research artifact), revisit, the authored rubric, and the workbook
   badge. Reader-facing titles are artifact-first ("Milestone 2: Your
   question, declared").

**Scaffold guarantee.** BOOK_STATIONS.yml gains four authored fields per
station — `milestone_title`, `milestone_reason`, `hands_forward`,
`contributions` (lesson id → the IYT piece it hands the milestone; 39
lines authored from the actual IYT steps) — and the architecture validator
gains a scaffold gate: an active lesson with no contribution entry, or a
contribution naming a lesson outside the studio, fails the build. The
milestone chain (1→12) is generated on every milestone page and stated in
the preface and the organization page.

**Mechanics.** `build_station_pages.py` emits opener + milestone chapter +
workbook (workbooks retitled "Milestone N", same immutable paths);
`build_book_toc.py` appends each milestone chapter to its part;
`build_station_pointers.py` routes each studio's last lesson to
`milestoneNN-<id>.qmd#milestone` and rewords the core pointer; rubric
texts in BOOK_ASSESSMENTS.yml resworded station/checkpoint →
studio/milestone (ids untouched); the A2 leakage rule `course-milestones`
narrowed to course-CODED forms (`milestone M4`, `M4 brief`,
`milestone_04`) since bare "Milestone N" is now book vocabulary; the For
Instructors appendix disambiguates book Milestones 1–12 from course
milestones M0–M15; PT/ES replay steps logged in TRANSLATION_BACKLOG.md
items 12–13. Identity untouched: station ids, lesson urls, and workbook
paths are unchanged; old `#checkpoint` deep links land on the opener's
anticipation section.

**Process.** Built through the two-role Codex loop: a mirror-mode partner
run (gpt-5.6-sol, xhigh, read-only) ran the same assignment in parallel;
its material is merged with attribution in
`_adm/codex_collab/2026-08-03_studio-milestones-links-bib/`. The partner
merge adopted the link-accessibility layer, the native external baseline,
and three integrity repairs (Studio 4's measurement inversion — Contract
v0 carries a provisional operationalization, measurement is assessed in
Studio 6; Studio 11's solo-proxy label; Studio 12's stale-run gate). The
review round (same model/effort, `review --base e9eb85a`) returned four
findings, all confirmed and applied: the stale-run gate widened to any
package change, the milestone checklist made role-aware (branch/optional
pieces bind only when their condition holds), the solo proxy aligned with
Studio 11's produces and rubric, and a visible new-tab cue added beside
the assistive note. Declined partner recommendations (recorded for Davi):
"References" as section title with a per-chapter static include; rank-free
milestone URLs and un-numbered milestone titles; the per-lesson IYT gap
list, manifest-level milestone identity, `_iyt-rubrics` retirement, and
the release-bundle final-artifact definition stay queued for the chapter
review.

## Decision 41: Option 2 — the studio-first route-selective semester (2026-08-03, ruled; structural phase shipped 2026-08-04)

**Ruling (Davi).** The course adopts **Option 2** of
`planning/COURSE_REFRAME_OPTIONS.md` (studio-first, route-selective), updated
for the post-D40 book. The course is conditioned on the book, never the
reverse; the book does not change. (No D39 exists — the number was reserved
by the options memo and the book took D40 first; the gap is deliberate.)

**What the ruling fixes:**

1. **The weekly spine is the Studio arc.** W1–W4 = Studios 1–4; **W5 is the
   route hub** (Studio 5): all five pathway lessons anchor there as
   `route-required` — each student reads their OWN route plus one
   instructor-assigned contrast, class runs a five-route jigsaw with
   advocate roles independent of project routes, and
   `hybrid-complex-designs` binds only when the design has stages (the
   course's blanket adopt-optional-as-required policy bends for
   route-conditional lessons). W6=S6, W7–8=S7 (build / clean-restart
   verify), W9=S8, W10=S9, W11–13=S10 (poster / defense / public test),
   W14–15=S11 (+S9 close), W16=S12.
2. **The three repairs are binding**: pathway declared at M4; the bounded
   research-note v0 (M9) exists BEFORE poster adaptation; author
   self-reproduction AND a release preflight gate the Nov 6 poster lock
   (two blocking gates on the M10 row).
3. **The D40 naming bridge.** Course milestones M0–M15 stay the
   submission/Brightspace ids and each presents a **book Milestone
   version**: M6+M7 are versions 1–2 of Book Milestone 7, M10–M12 versions
   1–3 of Book Milestone 10, M13+M14 versions 1–2 of Book Milestone 11,
   M14 also closes Book Milestone 9 (v2). "Course milestone M#" and "Book
   Milestone N" are never abbreviated to a bare shared "Milestone N" in
   course surfaces. The bridge is machine-readable: crosswalk schema 1.1's
   `book_milestones:` blocks (+ `route_selection:`,
   `supporting_gate_milestones:`), validated per row.
4. **Checkpoint semantics**: a checkpoint FIRES once (first version) and
   later submissions are `revisit` events. M12/nb13 is a legal
   **revisit-only calendar container** (the Expo week presents no new
   lesson); `validate_book_sync.py` check 3 now requires ≥1 assignment of
   any purpose per notebook, and the For Instructors adoption table lists
   revisit-only labs explicitly.
5. **Identity is untouched**: calendar, 50-minute frames (D22/D33/D34),
   assessment weights (1/9/20/20/20/20/10), notebook slugs and student
   filenames (permanent compatibility ids), brief filenames, lesson and
   station ids, book URLs. Notebook display titles change only when their
   content is rebuilt.

**Structural phase (shipped with this record):** crosswalk rewritten
(39-lesson bijection: pathway lessons 5+1 → M4; data-provenance +
measurement → M5 with the D40 Contract-operationalization revisit;
ai-as-programmer → M6; ai-analytical-assistant → M7; the four stress-test
lessons → M8; the four Studio 9 lessons incl. poster-to-note + ai-disclosure
→ M9; difficult-questions → M11; research-packages alone anchors M14);
BOOK_STATIONS.yml joined the crosswalk lock; schema-1.1 validation added;
briefs' Book Anchors, BOOK_MAP, the For Instructors adoption table, and the
Material/Instructor pages regenerated; course_config v3 (weeks, milestone
titles, pathways at W5, GenAI touchpoints remapped M4/M7/M10/M13);
PROJECT_MILESTONES chain retitled with the Book Milestone column;
COURSE_MASTER_PLAN v3 (§2 studio table, §4 route hub, §7 attendance/
participation split, §8 post-D40 book description); M1's broken M2 link
fixed. Process: two-role Codex loop — mirror-mode partner blueprint +
diff review (gpt-5.6-sol, xhigh, read-only), artifacts in
`_adm/codex_collab/2026-08-03_option2-implementation/`.

**Content phase (tracked, before the Aug 24 launch):** (B) milestone-brief
prose rebuild M3–M15 (titles/artifacts/rubrics; retitle only, never
re-slug) + quiz banks W5–W12 + GenAI role spec re-anchoring + SRL briefs;
(C) `scripts/schedule_data/` meeting rewrite (m12–m43 semantic fields, all
34 columns) + regenerated schedule/guides + `update_schedule_badges.py`
milestone-label handling + nb05–nb16 source rebuild via
`_production_kit/nb_sources/` with display titles updated at cutover;
(D) Synthetic Colleague infrastructure (persona templates, per-studio
generation workflow, audit rubric, Case 464), per the memo's device
section. Declined from the partner run (recorded): staging the crosswalk
as an inactive candidate until notebook cutover — Davi ordered
implementation; the transition is disclosed here and in the crosswalk
header instead. Deferred validator hardening: `validate_coverage.py`
exactly-one-nb-token rule; lock validator-version rejection in
`require_lock()`.

**D41 review-round record (2026-08-04).** The Codex diff review
(gpt-5.6-sol, xhigh, read-only; verdict in
`_adm/codex_collab/2026-08-03_option2-implementation/review_verdict.md`)
returned do-not-ship with six findings — a session auto-commit had shipped
the structural phase mid-review as `a3faef8`; this corrective commit applies
every confirmed finding: (1) the naming bridge is now GENERATED — 
`build_milestone_anchors.py` renders a marked Book-Milestone-bridge block
into every brief (book Milestone number/title/version from the crosswalk +
BOOK_STATIONS, route-conditional reading on M4, revisit and gate lines, and
a D41 rebuild note), and all sixteen briefs are retitled "Course milestone
MN — <D41 title>" so bare "Milestone N" stays book vocabulary; (2) the
Material page, adoption table, and every brief carry an explicit
rebuild-in-progress notice until the nb05–nb16 content cutover, replacing
the false "derived from" claims; (3) schema-1.1 validation is a real state
machine (bridge↔event agreement both directions, checkpoint fires exactly
once, revisit only after its checkpoint, route policy tied to
route-required rows, first-read ⇒ home anchor, typed gate booleans,
schema_version enforced; VALIDATOR_VERSION 1.1) — all ten corruption
fixtures, including the review's seven, are caught; (4) Book Milestone 11
corrected: M13 is peer cold-run PRACTICE preceding version 1, M14's
checkpoint is v1; (5) `taught_in`, the reading-model fields, the master
plan's Week-7 sentence, and the kickoff reviewer set (M4/M7/M10/M13) no
longer contradict the route policy, and the stale "37 It is your turn
sections" sentence is fixed in all sixteen briefs; (6) `require_lock()`
verifies the COMPLETE locked manifest set (assessments + leakage policy
included). Queued counter-proposals for Phase B: structured
version/status fields instead of free-form version_label; one typed loader
generating the milestone registry, PROJECT table, brief bridges, and
adoption labels; separating lesson ownership / student assignment /
version contribution, which `home_anchor` currently overloads.

**D41 content-phase completion record (2026-08-04).** Phases B, C, and D
are COMPLETE and the transition state is closed. Shipped through the
two-role Codex loop (a 1,620-line mirror-mode content blueprint —
redistribution maps with cell-level reuse, eight full draft meeting dicts,
forty draft quiz items, the cutover sequence — merged with an independent
Claude track and executed by coordinated subagents, every artifact
machine-gated): (B) all 16 briefs carry the studio-first artifacts; quiz
banks W5–W12 rebuilt + the missing week06 created, all parity-gated, keys
teaching the guarded formulations with misconceptions as distractors only;
the five-touchpoint GenAI bench (M4/M7/M8/M10/M13 — the old M9 pairing
split); SRL-adjacent protocols re-anchored. (C) `scripts/schedule_data/`
parts 1–4 fully studio-first (43 meetings × 34 fields; colleague beats per
the kit cadence; naming bridges in every milestone field); ALL 16 course
notebooks rebuilt or adapted (nb05 route hub with five verified route
cards; nb06 governance; nb07/nb08 the build/verify pair; nb09 stress-test
with the pre-registration card; nb10 the bounded-note week; nb11 gates;
nb12 pitch; nb13 revisit-only public test; nb14 practice-not-checkpoint
cold run; nb15 note-v1+package; nb16 release audit) plus all 16 ms studio
sources; display titles cut over (nb14 keeps the "Async module" prefix the
async validator keys on); the three rebuild notices removed and every
projection regenerated; instructor repo synced (32 notebooks, 16 guides).
(D) the Synthetic Colleague kit: public `project/colleague/` (README with
sourced learning-science claims, 7-move audit protocol, 4-row rubric,
synopsis form with generic-case/withdrawal/retention consent, Case 464)
and the private generation kit (error menus for all 12 studios keyed to
the misconception manifest, generation workflow with pre-release
verification, persona template, Case 464 key); syllabus disclosure inside
Participation. Full validator suite green (architecture, sync, milestones,
calendar, adoption, anchors, book map, badges, misconceptions local,
citation audit, voice ×16). Session-limit interruption mid-build was
recovered by state assessment + targeted repair (nb12's corrupted cell,
one voice violation) + one relaunch. Remaining known work: the Codex
review round over the content diff (in flight at this record); GenAI role
spec deep rewrite and SRL handbook refresh remain adequate-but-unpolished;
first live generation of the five colleague personas happens when student
synopses arrive (Week 2).

**D41 review-round record — content phases (2026-08-04).** The closing
Codex review (gpt-5.6-sol, xhigh, read-only; verdict in
`_adm/codex_collab/2026-08-04_d41-content-phases/review_verdict.md`)
returned do-not-ship with nine confirmed findings; all nine are applied:
(1) the consolidated quiz ANSWER_KEY regenerated wholesale from the weekly
key files (it had kept pre-cutover questions for W5/W8/W10) and its
week-6-async header error fixed; (2) nb05's three methods defects repaired
— the Hajj card relabeled as the intention-to-treat effect of WINNING the
lottery (the file has no attendance variable; the pilgrimage's own effect
needs IV), the Bonilla card stripped of its equivalence-from-failure-to-
reject verdict ("did not detect a frame effect of this size" replaces
"frame-STABLE"; the frames are named as a real intervention used to
measure), and the retrieval prompt's "unfound in a minute = fabricated"
replaced with unresolved-as-status; (3) the audit cadence made REAL: ten
scored beats now scheduled (W2-W6, W8-W11, W16 Wednesdays; Studio 1 is the
modeled Case 464, Studio 11 is graded through M13 itself) and every surface
says best 8 of 10; (4) required GenAI touchpoints say "required" on the
schedule surfaces and the instructor guide's table carries the five current
roles; (5) M4's reading burden made route-conditional on both graded
surfaces and W5's meeting openers aligned to the notebook; (6) nb09's
primary panel split — unadjusted marginal contrast alone, covariate-
adjusted contrasts in their own labeled panel, the "does the target
quantity change?" gate added; (7) nb10's claim ladder replaced with the
kind-x-reach claim-license matrix and results ordering re-anchored to the
predeclared primary (interval width demoted to one input); (8) M7 requires
two independent re-derivations with a pre-declared tolerance and route-
conditional precommitment language; M9's poster content brief is an
ungraded handoff to M10 kickoff (note-first made operational); (9)
`validate_coverage.py`'s pipe-parser fixed (structural " | ", so "EDR|AI"
is content) and the gate is GREEN for the first time this build — the
earlier completion record's "full validator suite green" claim was wrong
by omission of this gate, corrected here. Queued counter-proposals: one
typed registry for audit events/touchpoints/artifact lists; route/estimand
cards for teaching cases; canonical structured quiz items rendering both
bank and key.

## Decision 42: References sections; Studio 10 venue contracts; Studio 12 closes mode-neutral with its agent lessons kept (2026-08-04)

**Ruling (Davi).** Three directives: (1) the chapter bibliography section is
titled **References**, not Bibliography; (2) Studio 10 must honestly serve
formats beyond the poster; (3) the Studio 12 lessons-vs-description mismatch
is evaluated and resolved whichever way is better for the book, with a
stated preference for keeping something about AI agents.

**1. References.** `reference-section-title: References` (amends D40's
Bibliography choice). Toolchain fact, verified twice: Pandoc keeps the
section id `#bibliography` whatever the visible title, so no anchors moved;
the demotion include now keys on the stable `div#refs` container, which
also survives the future localized titles (Referências / Referencias —
TRANSLATION_BACKLOG item 13 updated).

**2. Studio 10 — the venue contract is the universal scaffold.** No new
lesson; all four lesson classifications unchanged. The studio's authored
content now opens with a **venue contract** (audience, medium, limits,
required elements, accessibility, submission rule, question channel) and a
**content map** locating claim, evidence, boundary, uncertainty, and
disclosure; a format table routes poster / live talk / talk-with-slides /
written brief / other through the existing lessons, transferring named
techniques rather than whole lessons. The guide renders on the opener, the
milestone chapter, and the workbook (the practice references it). Practice
steps: contract → content map → build with trace → test in the format's
actual mode → rehearse (written questions when the venue has no live ones).
Rubric criterion 5 resynced with diagnostic 0/1/2 levels. Chapter touch-ups:
ch27 names what travels with a figure vs what is poster-only; ch28 separates
the audit's universal spine from poster procedure; ch29 adds the
slides-serve-the-spoken-spine paragraph; ch30 is de-postered and admits
written questions. Poster-criticism's milestone contribution returned to an
honest poster-only condition — the milestone, not the lesson, owns the
general audit.

**3. Studio 12 — lessons kept, description made true.** Ruled direction:
keep the two optional agent lessons in place (they need a mature draft, so
earlier placement fails; ch37 consumes their outputs; moving them would
ripple through station ranks, TOC, and the M15 bridge for no content gain)
and make the studio genuinely mode-neutral. The confirmed defect the
partner run exposed: ch37's core IYT required a multi-agent portfolio
(loop decomposition, conflict + override, independence check) that a
reader who correctly skips the optional lessons cannot produce. Now: the
practice records a **review mode** (no AI / one assistant / several
loops) and attaches only the evidence that mode produces; ch37's portfolio
step is producible in all three modes; ch35's setup is conditional; ch36
diagnoses a load-bearing pair whether it agrees or disagrees. The release
audit marks items clear / pending / **blocking**, the decision is release
or **withhold pending a named repair** (a valid final version under D35's
version-not-pass rule), the dossier carries a manifest, and a
package-current-with-cold-run blocking gate joined the rubric. The
milestone chain sentence on every page now ends on the decision ("whether
your finished research artifact leaves your hands"), not a promised
"released and defended". The studio's framing closes the ch01 thesis:
zero, one, or many tools — the release standard does not change.

**Machine layer.** `build_station_pages.py` renders `genre_guide` on all
three studio surfaces and the decision-honest chain; the architecture
validator requires route/genre chooser guides wherever a studio has
route/genre-branch lessons. Course ripple: zero briefs changed (titles
stable); BOOK_STATIONS/ASSESSMENTS re-locked.

**Process.** Two-role Codex loop (gpt-5.6-sol, xhigh, read-only): mirror
partner run merged with attribution
(`_adm/codex_collab/2026-08-04_refs-studio10-studio12/`) — Codex-only
contributions: the stable-id toolchain fact, the venue-contract scaffold,
the ch37 impossibility, the guide-placement gap, the withhold semantics;
Claude-only: the References implementation, thesis-closure framing, course
ripple check. Declined/queued: a dedicated policy-brief lesson (generic
venue-contract path suffices until Davi wants the genre taught in depth);
ch37 retitle to "Release Audit and the Next Study" (kept the
AI-management-portfolio identity the course deliverable depends on;
mode-adaptive wording achieves the same coherence); strict criterion-5 ↔
produces machine-sync (texts legitimately diverge in explanatory tails).
Diff review round (same model/effort, `review --base a6389a7`): three
findings, all confirmed and applied — ch37's IYT now tells the no-AI mode
to skip the prompts, run the checks manually, and close the ledger with
the scope line; ch36's closing step logs the pair, diagnosis, and check,
with an override only when one occurred; and the transfer notes restore
the interval-OR-caveat formulation (uncertainty shown where the design
licenses it) instead of demanding intervals on every quantitative
visual, in ch27, ch29, and the Studio 10 contribution line.

## Decision 43: The research-first on-ramp — curiosity before the tools, kits before the milestones (2026-08-04)

**Ruling (Davi).** Implement `planning/BOOK_OPENING_OPTIONS.md`'s
recommendation (Option 4) and its adjustments 1, 3, 4, and 5; adjustment 2
(the author-review gate) stays with Davi, to start after this lands. Also:
update the Studio 1 and Studio 2 content in the filled T&F/CRC proposal.
The experienced sequence is now: **human curiosity → ledger and rules →
verified AI assistance → formal research question.**

**The on-ramp.** Studio 1's opener and workbook open with a human-only
**opening move** (authored `opening_move` field; generator renders it as
"Start without a tool"): four handwritten lines — what you want to
understand, why it matters, your starting belief, and the evidence that
would revise it — with a hard no-AI stop. Studio 1 is retitled **"Begin
the research and govern the work"** (display only; id, rank, URLs
unchanged). Ch1 bridges from the committed curiosity and widens it; the
preface leads research-first; the organization figure is rebuilt as the
research road (curiosity capsule → six stages → a DECISION endpoint that
honors D42's release-or-withhold, four rails beneath). Course side: the
Week-1 units and master plan carry the new title, and nb01 visibly
creates the ledger before its first prompt (instructor repo synced). The
first-AI invariant — human commitment → ledger opened → AI prompt →
independent check → ledger row — is now explicit on every surface.

**Practice kits (A4 tranche, Studios 1–4).** Authored `practice_kit`
fields (worked example · half-finished faded task · starter · verification
check) render into the four studio workbooks, threaded on the book's own
restaurant-prices running example from ch1; completeness is
validator-enforced. The partner run's alternative kit thread (Indianapolis
hot-days, NCEI) is recorded as a candidate for the analysis studios.

**Tiered opening.** Each Studio 1 lesson keeps ONE core AI cycle (ch1
locate-and-verify sources — the citation catch; ch2 the boundary
red-team; ch3 the SDIIVDD delegation; ch4 list-every-claim-to-verify, the
partner run's argued flip); the other eight prompts carry an *Optional
depth* label. M0 requires the Book Milestone 1 checklist's named
contributions, not prompt count, in both the submission row and the Book
Anchor intro.

**Instruments and positioning.** `planning/COLD_TEST_PROTOCOLS.md`: the
45–60-minute first-mile protocol (hard prompt-before-ledger gate,
five-move reconstruction, numerator reporting, IRB determination flag)
and the second-A1-pilot frame (unaffiliated reader, book-only,
no-permission route, claim-or-evidence-based-withhold pass; toys never
lift A1). `planning/RDSS_COVERAGE_MATRIX.md`: the
adopted/adapted/omitted/EDR|AI-original map; the preface now says EDR|AI
"draws its design framework from" RDSS (MIDA, declare-diagnose-redesign),
a companion and on-ramp, never a translation. CAUGHT for Davi: official
RDSS ch. 4 is the DeclareDesign/R quickstart, so `READING_MAP.md`'s
"RDSS ch. 4 §literature" citation conflicts with the official contents
and needs his correction.

**The proposal DOCX.** Studio 1 and Studio 2 passages inserted after the
Part I/II headers; the structure preamble names the twelve Studios and
Milestone chapters; ch1/ch5 abstracts carry the research-first opening
(backup saved beside the file). FLAGGED for Davi: the FILLED proposal's
ToC is still the six-part structure frozen Aug 1 — it never received the
twelve-studio regeneration D38's record describes; regenerating it is a
decision, not done silently.

**Process.** Two-role Codex loop (gpt-5.6-sol, xhigh, read-only): mirror
partner drafts merged with attribution
(`_adm/codex_collab/2026-08-04_d43-implementation/`); kept over
counter-proposals: the restaurant-prices kit thread (continuity) and
ch2's boundary red-team as core. PT/ES: replay entries only (D36). Diff
review round (same model/effort): five findings, all confirmed and
applied — the S3 faded task now audits LIVE AI output instead of implying
a planted citation (D16); the S2 worked example's reach is bounded to the
retrievable panel (no silent upgrade toward the group, per INQUIRY_MAP);
the S4 redesign stops pretending a fixed panel removes price-dependent
survival and narrows the estimand instead; the workbook opening-move cell
asks for all four lines with a field template; and the cold-test protocol
gains participant data management (IDs, redaction, consent for quotes and
photos, approved storage, deletion date) required before recruitment.

## Decision 44: Front-matter numbering; the arc made experiential; publication-ready Studio 10; Studio 12 as the agentic special topic (2026-08-05)

**Ruling (Davi).** Four directives: (1) "How this book is organized" must
not be enumerated — only Studios and lessons carry numbers; (2) the D43
arc must be PRESENTED inside Studios 1–2 and their lessons, with AI
brainstorming licensed as a structured way to push the curiosity toward
its later formalization; (3) Studio 10 must cover formats beyond the
poster — the goal is an artifact ready for publication and/or
presentation (paper, seminar, talk, poster, other); (4) Studio 12 becomes
a special topic whose core is advanced AI and agentic-AI research
practice, with the organization figure and prose reviewed afterward.

**1. Numbering.** The organization page is H1 `{.unnumbered}` front
matter. Side effect deliberately banked: Quarto's chapter numbers now
equal the manifest's Lesson N labels (chapter 1 = Lesson 1; the old
off-by-one is gone). The banner updater re-anchors on an H1 when a page
has no YAML (partner-run catch).

**2. The arc, experienced.** Studio 1's milestone_reason narrates the
four beats (curiosity → ledger and rules → verified AI assistance →
formal question) and Studio 2's closes them; ch5/ch6 bridges anchor
their beats. ch1 gains the licensed **structured brainstorm** after the
ledger: a divergence-partner prompt (five stretching questions,
NEW-labeled introductions, no ranking, no choosing, no novelty claims,
no citations) with an audit verify note; ch5's widening prompt gains the
same kept-or-rejected trail. The first-AI invariant holds; the brainstorm
is licensed, not required. Partner counter-proposal recorded: placing the
first brainstorm in Lesson 5 instead (the memo's decision trail into
Milestone 2) — declined for ch1 placement per Davi's "push their
curiosity … later formalize".

**3. Studio 10 = "Prepare to publish or present."** Retitled (display
only). The milestone produces the artifact itself, ready to submit or
deliver: the format guide's first-class rows are paper/research note
(developed from the Studio 9 note), seminar/conference talk (the pitches
spine expanded; ch29 teaches the expansion), short pitch, poster, other;
a transformation-memo step (what expands, compresses, moves, becomes
visual or spoken) precedes the content map; milestone retitled "Your
artifact, ready to publish or present" (course briefs re-bridged
mechanically). Course stays poster-focused (D41).

**4. Studio 12 = "Special topic: agentic AI, release, and the next
cycle."** ch35/36 flip to role: core (the milestone checklist now lists
their products as prerequisites; course M15 already required them, so
book and course align). The closing review runs as a directed team with
**capability honesty**: declare who chooses each next step — you, a
fixed script, or an agent that plans and calls tools — and never call a
manually sequenced chat autonomous (GenAI Studio supports human-sequenced
workflows; agentic execution waits on a verified platform). ch35/37 IYT
recentered on the team record; the no-backfill rule stands; the release
audit, dossier, stopping rule, and release-or-withhold decision remain
the milestone's practice with the blocking gates intact. M15 integrity
repairs: the manufactured-override advice replaced by an
independent-check drill; the crosswalk version label "released artifact"
corrected to "release decision and next-cycle record". QUEUED for Davi:
the advanced agentic authoring tranche (workflow-vs-agent lesson content,
planner/replanner loops, tool-using agents with permissions and
receipts, layered guardrails, observability, a risk-based role menu) —
substantive new chapter material, scheduled, never smuggled into
contribution language.

**Figure and prose.** Road stages 5–6 relabeled ("write and bound, ready
the artifact"; "reproduce, package; agentic review, decide"); the
organization page opens and closes on the release DECISION, matching
D42's withhold semantics; PT/ES labels staged (D36 replay).

**Process.** Two-role Codex loop (gpt-5.6-sol, xhigh, read-only): mirror
partner merged with attribution
(`_adm/codex_collab/2026-08-05_d44-opening-s10-s12/`). Declined and
recorded: Lesson-5-first brainstorm; "Special topic: Agentic-AI research
practice" as the S12 title; the ch37 retitle (course deliverable
anchor). Diff review round (same model/effort): three findings, all
confirmed and applied — the banner updater's H1 branch no longer crashes
on reinsertion (used the computed anchor; path regression-tested); Studio
12's purpose line is capability-honest ("agentic where your tools truly
plan and act, human-sequenced otherwise"); and the road figure's alt text
was resynchronized with its visible labels.

## Decision 45: The flip — the book opens with your curiosity (2026-08-05)

**Ruling (Davi), overruling D43's Option-4 middle path and parts of D44.**
Studios 1 and 2 are FLIPPED so the studio-and-lesson reading order itself
realizes the arc *human curiosity → ledger and rules → verified AI
assistance → formal research question*, with fluid transitions and an
engaging undergraduate narrative; the curiosity opening is grounded in the
Einstein scientific-discovery framework as presented by the Google
DeepMind position paper "LLMs can't jump" (Zahavy 2026); and AI is allowed
at EVERY step of the book — the reader keeps the final decision, and for
brainstorming in particular AI must be usable from the first page, before
the ledger formally exists (relaxing D43's ledger-before-prompt invariant
by ruling; the pre-ledger exchange keeps a simple receipt that becomes the
ledger's first row, marked retrospective). Also ruled: Studio 10's D44
identity must reach its chapters, and every studio's lessons must visibly
connect to the studio's proposal.

**Structure (identity preserved).** Station `frame-the-inquiry` takes rank
1, retitled "Begin with your curiosity", holding `curiosity-to-problem`
(ch5, rank 5 → the book's Lesson/Chapter 1) with NEW checkpoint
`curiosity-committed-v0` and milestone "Your curiosity, committed".
Station `govern-the-work` takes rank 2, retitled "Govern the work and
declare your question", holding ch1–ch4 plus `question-kinds` (station
move, D38 precedent) as the arc-closing lesson; checkpoint
`question-declared-v0` moved with it (the station now carries both
checkpoints, presented sequentially) and the milestone is "Your rules and
your question". Studio/milestone page URLs moved with the ranks; legacy
URLs alias-redirect both directions (generator `LEGACY_RANKS`). Rubrics:
the curiosity checkpoint got authored criteria; governance criterion 5
covers both artifacts plus a dedicated declaration criterion.

**Content.** ch5 rebuilt as the opening lesson: the Zahavy/Einstein
discovery cycle (cited, attributed as a position, never a capability
theorem), abduction, AI as divergence partner from page one (the
structured brainstorm with NEW-labeling lives here), the four-move funnel
that STOPS at the research problem — units, outcomes, conditions, kind,
and reach belong to ch6's formal declaration, which now owns a field-card
"formal declaration" section and closes the arc as Studio 2's last
lesson. ch1 opens downstream of the jump, receives the brainstorm receipt
retrospectively into the fresh ledger, and runs the first verified
delegation on the reader's own problem. Six authored transition sentences
join ch5→1→2→3→4→6→7. Preface, organization page, and road figure follow
("Studio 1: begin with your curiosity").

**Studio 10 chapters** now route by format: ch27 opens on venue viewing
conditions (paper/talk/poster) with the poster as the scan-path case;
ch28 declares the gallery walk and print lock poster procedure (a
manuscript cold read and a timed rehearsal are not gallery walks); ch29
is "Research Pitches, Talks, and Seminars" with the
not-one-artifact-at-different-speeds decision; ch30's decision block is
channel-aware (live, reviewer report, editor query, written response).

**Alignment sweep (12 studios, applied):** ch8 closes by revising or
defending the declared question against the map; ch9/uncertainty
foundations say "before you inspect outcome-bearing fields", honest for
existing-data projects; ch16 says primary-pathway-plus-contrast, not "all
four"; ch17 keeps the contract provisional; ch20 closes with the
milestone's restart/environment/trace checks; ch31's bridge stands on the
claim table; ch32 labels the author's cold restart a solo proxy; ch33
stops presuming the Studio 11 capsule; ch37's no-AI bypass removed (the
honest minimum mode is one assistant playing the review roles — D44's
core ruling). Studio 8 needed nothing.

**Course.** Crosswalk re-mapped: M0 = ch5, `frame-the-inquiry`,
curiosity checkpoint (its authored curiosity-map substance fit the flip
naturally); M1 = ch1–4 + ch6, both governance checkpoints; W1/W2 units,
master plan, and M0/M1 submission rows re-anchored; bridges regenerated.
FLAGGED follow-on, not done: the nb01/nb02 SOURCE content rebuild (their
instructional identities are still the pre-flip sequence; generated
course surfaces carry the D41 rebuild-in-progress notice).

**Process.** Two-role Codex loop (gpt-5.6-sol, xhigh, read-only): the
mirror partner VERIFIED the structural design, contributed the ch5/ch1/
ch6 narrative drafts, the transitions, the S10 routing, and the sweep's
fix list, and caught a duplicate-numbering defect and a jump-attribution
overreach ("no tool can" → Zahavy's argued position) in the base. Merged
with attribution (`_adm/codex_collab/2026-08-05_d45-flip-s1s2/`). Diff
review round (same model/effort): five findings, all confirmed and
applied — the For Instructors adoption table and BOOK_MAP regenerated
(two freshness gates the pipeline had missed); M0's checklist, purpose,
and chapter references reconciled with the curiosity milestone (a
version-zero commitment, not "nothing is a commitment"); ch5's step-5
prompt and closing verification made problem-level (no field card before
Studio 2); the cold-test protocol re-scoped to the ruled flow (receipted
brainstorm before the ledger; retrospective first row; new hard gate: no
tool-chosen problem, no receipt-less exchange); and the legacy
`/stations/stationNN-*` URLs from before the flip now alias-redirect
alongside the studio ones.

## Decision 46: Studio 2 rebalanced — the declaration gets its own lesson (2026-08-05)

**Ruling (Davi).** Studio 2 carried four governance lessons against one
question lesson. Rebalance it, connect the two purposes, rename freely,
rewrite as needed — and do not be lazy.

**Structure.** A new core lesson, **"Declare Your Research Question"**
(`declare-your-question`, rank 62, semantic source and URL — the
D37-proven insertion path), closes the studio. It takes the
formal-declaration material D45 had stuffed into ch6 and performs the
declaration as GOVERNED WRITING: the field card first (freezing the
human decisions), then AI-drafted candidate wordings under a
**show-what-changed** discipline (every differing word accounted for, no
new topics, the tool never chooses), the boundary pair, the stranger
test, and a dated version zero. Its seeded worked example proves "the
sentence chooses the rows" (one simulated menu world; wording A counts
listed entree prices, wording B counts what a student pays; two different
growth numbers); its AI failure case is declaration-level silent scope
change. ch6 returns to its compass identity and is retitled **"Choose
Your Question's Kind and Reach"** (the old title presented prediction as
a third kind, against the inquiry framework). The studio is retitled
**"Set your rules, shape your question"**, its steps interleave rule
beats and question beats, and its milestone_reason states the connection:
the rules are not a preface to the question; they govern how it is
written.

**Threading.** ch2's delegation map covers the declaration work
(candidate wordings delegable; kind, reach, and boundary never); ch3's
SDIIVDD run targets a claim the reader's starting belief makes; ch4's
ownership statement starts with the question's words. Contributions
rewritten to carry the thread; the practice kit's faded task now plants
an AI candidate wording that silently adds a population, which the reader
must reject with a written reason. Assessment progressions corrected:
objective, setting_time, and claim_boundary are defined by the
declaration lesson.

**Course.** Crosswalk M1 anchors the new lesson (home anchor; six
lessons at W2 — the partner run measured the load at ~11.6k words before
the insertion and specified load controls: staged reading, ch6 + the
declaration treated as one two-stage question lab, M1 graded as one
integrated artifact, never six notebook submissions). M1's display title
is "Your Rules and Your Question" (slug immutable) in the brief, master
plan, and course_config; briefs, adoption table, BOOK_MAP, TOC,
pointers, companions, schedule, and guides regenerated; displays after
rank 62 shift by one. RECORDED for the flagged course-content phase
(with nb01/nb02 from D45): the M1 brief's hand-authored body, the nb02
source, and the W2 quiz/SRL rebalance.

**Declined, recorded:** Codex's ch2/ch4 retitles ("Decide What AI May
Do", "Put Your Name on the Work") — the research-director and ownership
vocabulary anchors course material; its full alternative chapter draft
(equivalent coverage; mine was validator-clean first).

**Process.** Two-role Codex loop (gpt-5.6-sol, xhigh, read-only): the
partner adopted the structure with guardrails (ch6 and the new lesson
own different decisions; no duplicated field-card work; load-neutral in
practice) and contributed the retitle package, the contribution thread,
the reject-drill faded task, and the progression moves. Merged with
attribution (`_adm/codex_collab/2026-08-05_d46-studio2-balance/`). Diff
review round (same model/effort): five findings, all confirmed and
applied — ch6's new decision block had named prediction a third KIND
(fixed: descriptive or causal, prediction as its own compass position);
the worked example now computes the comparison its sentence asserts (a
retrieved overall-index benchmark in the code) and wording B is labeled
as what its rows measure; the declaration gains a required
uncertainty-and-limitations step (IYT, studio step, contribution, and
rubric criterion); the wording prompt carries the full field card so
show-what-changed can actually be enforced; and the canonical lesson
counts (CLAUDE.md, COURSE_MASTER_PLAN partition) now say 40.

## Decision 47: The completeness pass — every workbook developed, the chain explicit, every path drawn (2026-08-06)

**Ruling (Davi).** Assuming the book's goal — anyone, especially an
undergraduate, finishes with a fully developed research artifact after
completing every "It is your turn" and every studio milestone — ensure:
(1) IYT material and companion notebooks are fully developed and aligned
with their studio milestone; (2) all milestone material, especially the
workbook notebooks, is complete and fully developed; (3) completing all
milestones delivers what the book promises; (4) a figure presents every
path through the book, in "How this book is organized", matching the
existing figure's standard.

**Workbooks (A4 complete, 12/12).** Practice kits authored for Studios
5–12, continuing the restaurant-prices thread down the whole road: route
declaration with a causal-contrast drill (S5), provenance + measurement
(S6), declared-analysis result with seeded starter CODE (S7), pre-listed
robustness grid (S8), claim-evidence rows with a trace-or-cut drill
(S9), venue contract with a real mode test (S10), the five-part capsule
with the solo-proxy label (S11), and a capability-honest closing review
whose worked example WITHHOLDS pending a named repair (S12). Simulated
teaching records are labeled as such.

**Alignment (the partner audit, applied).** The 12-studio IYT ↔
contribution ↔ milestone audit found most alignments exact; every
confirmed repair shipped — highlights: ch5 dates the opening lines as
version zero; ch3 records a check's outcome even when nothing changed;
S3 carries the revised declaration; S4's MIDA carries every Contract v0
field; S5's prediction contrast is a real drill and its milestone
carries the bounded skip rule (primary + ONE contrast, resolving the
route-guide/checklist contradiction); ch17 closes with acquisition,
data-management, and the realized permission recheck; ch20's
contribution carries the restart/environment/trace closes; ch33 now
assembles the FULL stand-alone note (methods, results with uncertainty,
discussion, references, disclosure, package pointer); ch29 expands to
venue length; S11 assembles-then-runs and freezes a dated manifest;
ch35 declares each role's capability.

**The chain, explicit.** Every milestone's "What you bring" opens with a
generated carry-forward line naming the previous milestone's artifact as
an input, and authored `bring_note` rules bound the skip logic (S5) and
name the format inputs (S10). Completing the twelve milestones now
demonstrably assembles: the bounded note (M9) → the publication- or
presentation-ready artifact (M10) → the reproducible package (M11) → the
release-or-withhold decision with dossier and next-study agenda (M12).

**The all-paths figure.** `part1_paths.png`, generated beside the road
figure in the same monochrome standard: one spine (Studios 1–4), the
five-way pathway branch at Studio 5 with the optional overlay, the
rejoin (6–9), the four-way format branch at Studio 10, the close on YOUR
ARTIFACT. A new "Choose your path" section presents it: five pathways
in, four formats out, twenty end-to-end roads, one spine.

**QUEUED (tracked, not silently claimed):** route-specific Studio 7
analysis variants — the five A1 pilot paths need worked analysis
recipes beyond the observational-descriptive thread; a content tranche
for Davi to schedule. The second A1 pilot (D43 protocol) remains the
evidence standard for lifting the preface's bounded promise.

**Process.** Two-role Codex loop (gpt-5.6-sol, xhigh, read-only): the
partner's audit table and promise-chain findings were merged with my
kit authoring and figure implementation; its `receives:`/`bring_rule:`
design was adopted as the generated carry-forward + `bring_note`
mechanism. Attribution in
`_adm/codex_collab/2026-08-06_d47-completeness/`. Diff review round
(same model/effort): three findings, all confirmed and applied — the
Studio 7 starter now lands as a REAL executable code cell in the
workbook (generator splits fenced starters; the cell was executed as a
test), ch3's document step records the check's outcome either way (an
agreeing check no longer makes the workflow impossible), and Studio 5's
contrast rule names its own selection (any other route the reader
chooses) instead of pointing at a mapping the route guide never had.

---

## D48 — The plagiarism and attribution pass (2026-08-05)

**Ruling.** Davi asked for an audit of the book's plagiarism exposure,
especially where EDR|AI incorporates and "translates" the approach published
in RDSS (Blair, Coppock & Humphreys, *Research Design in the Social
Sciences*), with findings presented BEFORE any edit. After reviewing them he
ruled: apply everything necessary, replace the copied figures with our own
drawn in the house style of the "How this book is organized" figure, and have
Codex review the result.

**What the audit found.** Two independent tracks (a Codex research-integrity
audit in mirror mode and my own close-text comparison against RDSS pages
fetched verbatim) agree: **there is no verbatim or near-verbatim RDSS prose
anywhere in `book/*.qmd`.** The book's expression is its own. The real
exposure was attribution and licensing, in five kinds:

1. **A positioning statement that contradicted D43.** `references.bib` called
   RDSS "the theory text EDR|AI translates". The preface says the opposite,
   correctly. Now: "EDR|AI draws on and adapts its research-design framework."
2. **Two close conceptual paraphrases** at the openers of ch11 and ch13,
   tracking RDSS's distinctive framing of the observational-descriptive and
   experimental-descriptive pathways with no citation in either chapter.
3. **Framework use without point-of-use credit.** MIDA was introduced as
   "this book calls them MIDA"; "diagnosand", a term its authors coined, was
   used as assumed vocabulary; the pathway chapters and the Studio 4 pages
   taught an adapted design library with no local credit. A preface nod does
   not cover independently linkable pages.
4. **Citation-accuracy defects.** The *Science* surprise essay's authors were
   wrong in the bibliography (Michael Petroff / Molly King, for **Casey**
   Petroff and **Gary** King); ch31 attributed the book's own
   verification-disclosure rule to ICMJE, which requires only tool and
   purpose; ch27's screen-reader claim rested on a color-vision paper rather
   than WCAG; ch11 taught the four sampling groups as strictly nested, which
   a sampling frame is not.
5. **Licensing.** Eighteen exact RDSS figure conversions were committed to a
   public repository, and the repo's only license was MIT pointed at
   everything, with no statement covering book prose or third-party material.

**What was applied.** Point-of-use credit at every first teaching surface
(ch9, ch10, ch11, ch12, ch13, ch15, ch16, Studio 1, Studio 4 on both its
opener and its milestone step); the two paraphrases reworded to name and cite
the pathway they follow; ch14 now says plainly that prediction is EDR|AI's
own fifth pathway, extending rather than adapting RDSS's library, and
uncertainty-foundations carries the inquiry/estimand lineage sentence. Two
definitions were widened for fidelity, not just credit: a data strategy
includes **measurement** (stated outright in the 2019 article: "Measurement
techniques are also a part of data strategies"), and an answer strategy
includes **uncertainty and interpretation** (the 2019 article demonstrates the
uncertainty outputs; RDSS 2023 is where cleaning, estimation, interpretation,
and uncertainty are explicitly enumerated). The narrower versions were teaching
less than the labels promise. "Diagnosands" left the Studio 4
produces line and the Milestone 4 rubric in favour of the book's own plain
language (bias, wobble, and how often it would detect), with the coinage
credited where ch10 actually teaches it. Bibliography: authors corrected with
DOI added, plus two verified new records — `blair2019declaring` (APSR 113(3),
838–859, **CC BY 4.0**, the article that introduces both MIDA and diagnosands)
and `w3c2024wcag22`.

**The figures: the book draws its own.** The 18 `rdss_fig_*.png` files were
deleted. Attribution in a README is not permission, and the MIT license on the
`rdss` R package does not establish redistribution rights for converted book
figures. Nothing referenced them (their assignments pointed at v1 notebooks,
retired at tag `v1-compass-build`). In their place,
`scripts/build_book_concept_figures.py` generates three diagrams in the
monochrome house style of `build_book_part1_figure.py`, localized per edition
and frozen-edition aware: **`mida_map.png`** (ch9 — the four parts split into
what you assert on paper and what you run, with the alignment check as a
dashed arrow), **`diagnose_loop.png`** (ch10 — declare, diagnose, redesign,
with the honest call sitting outside the loop), and **`sampling_groups.png`**
(ch11 — the four groups drawn honestly, the frame overlapping rather than
nesting inside the accessible population). The standing rule, restored in
`planning/SOURCE_AUDIT.md` §8: re-implement, never embed.

**The datasets: the MIT notice now travels with the copies.** A live exposure
neither the preface nor the audit brief anticipated: the five CSVs in
`notebooks/data/` are redistributed from the MIT-licensed `rdss` package, and
MIT requires its notice to accompany every copy. Prose credit alone does not
satisfy it. `notebooks/data/LICENSE-rdss.txt` now reproduces the upstream
notice verbatim (YEAR 2021; Graeme Blair, Alexander Coppock, and Macartan
Humphreys, verified on CRAN) and `make_dataset_zip.py` ships it inside
`honr46400_datasets.zip`.

**Rights.** `LICENSE` now separates three kinds of material: code and
infrastructure under MIT; book and course text under the author's copyright,
all rights reserved; third-party quotations, figures, and datasets excluded
and governed by their own sources. **The all-rights-reserved default for the
text is a placeholder Davi can loosen** (a Creative Commons option was
offered); it forfeits nothing in the meantime.

**Verification discipline.** Every new bibliography claim was opened before it
was written. The 2019 APSR PDF was retrieved and read rather than trusted:
it confirmed the page range, the CC BY 4.0 licence, that the article
introduces both MIDA and "diagnosands", and — usefully — that measurement
belongs to the data strategy, which is what the ch9 fidelity fix now teaches.
Codex's proposed WCAG record carried the wrong year (2023); the published
Recommendation is dated 12 December 2024, and the record says so. Two Codex
claims that could not be verified (the pages and licence of the 2019 article
from the landing page alone) were verified from the PDF rather than repeated
on trust.

**Not applied.** Nothing was deferred silently. Codex's optional
Ask-Verify-Document clarification was judged unnecessary: the book presents
the mnemonic as its own habit, which it is, and its NIST citation supports the
underlying guidance.

**Process.** Codex partner audit (gpt-5.6-sol, xhigh, read-only, web enabled)
in mirror mode, merged with my own close-text track; artifacts and the merged
findings report in `_adm/codex_collab/2026-08-06_d48-plagiarism-audit/`.
PT/ES replay logged as TRANSLATION_BACKLOG item 20 (D36 freeze holds; the
figure script already carries PT and ES labels).

**Review round (same day).** Codex reviewed the pass as a research-integrity
specialist (gpt-5.6-sol, xhigh, read-only) and cleared the three new figures as
independent expression, but not the pass as a whole. Twelve findings, all
applied. Eight were errors in my own new text: Jasper Cooper was made an author
of the 2023 book (he coauthored the 2019 article only); the diagnosand
etymology ran backwards; MIDA was asserted as a universal rather than a named
framework; RDSS's subtitle was printed wrong; the MIDA figure's row labels
implied D and A are execution rather than declaration; the sampling figure put
"ineligible units" inside the target population and drew duplicates as a
region; ch11 blamed its causal limit on the absence of assignment, which is
also true of the observational-causal pathway; and ch5 called a student's
expected answer a measure of what the project taught anyone, where the Science
essay's gap is audience-level. Four were surfaces the first pass never reached:
`index.qmd` still said the book "translates RDSS" and called it an "open text";
Studio 5's route table, nb04, and nb05 taught borrowed vocabulary uncredited;
the LICENSE did not separate notebook code cells from notebook prose cells; and
WCAG's normative scope is web content, not printed boards.

**The lint (Codex's counter-proposal, adopted in part).** Codex argued that
scattered prose edits regress because studio pages and notebooks are generated
and drift silently, and proposed a rights-and-lineage manifest as the source of
truth with a lint over it. The full manifest is a project-sized task and is
queued below; the lint is not, so it shipped:
`scripts/audit_attribution.py` fails if any public teaching surface uses
**MIDA** or **diagnosand** without naming its source in the same file. It found
three companion notebooks on its first run, all fixed at the chapter source.

**QUEUED for Davi (flagged, not silently resolved).**
1. **The upstream data rights chain.** The `rdss` package's MIT licence covers
   the packaging, not each original investigator's authorization to
   redistribute their study data publicly, and the package documentation limits
   the LAPOP-derived resample to teaching use. `notebooks/data/README.md` and
   `planning/SOURCE_AUDIT.md` §8 now say exactly that instead of claiming the
   question is settled. Resolving it means a per-file manifest (archive/DOI,
   owner, licence or permission, allowed transformations, hash against the
   source archive), or replacing files with openly licensed or synthetic
   equivalents.
2. **The book's licence choice.** All-rights-reserved-but-free-to-read is a
   placeholder. A deliberate Creative Commons licence (CC BY, or CC BY-NC if
   commercial reuse is the worry) is available whenever Davi wants it.
3. **The Palmeiras crest** on the author page has no documented brand-use
   basis. Left in place because it is Davi's own bio page and his call.
4. **The rights-and-lineage manifest** covering every framework, dataset,
   quotation, and image.
5. A full near-verbatim comparison against the entire Princeton text remains
   **UNVERIFIED**; both passes checked changed passages, known RDSS surfaces,
   and repository assets, not every sentence against a licensed corpus.

## Decision 49: One Studio per week — the course realigned to the 40-lesson book (2026-08-05)

**Ruling (Davi).** Three directives:

1. **Update the course to the book's new version, structure, and design.**
   The book moved past the D41 alignment: 40 lessons (D46 added
   `declare-your-question`), Studio 1 is now the reader's curiosity alone
   (D45's flip), Studio 2 absorbed the question lessons, Studio 10 became
   venue-neutral and publication-ready (D42/D44), Studio 12 is the agentic
   special topic (D44), every workbook is developed (D47), and attribution
   is governed (D48).
2. **Every lecture from Week 1 Wednesday to the last lecture of Week 16 is
   updated and rewritten as needed.** Week 1 Monday stays the
   instructor-led orientation and is the only lecture exempt.
3. **One Studio per week.** Monday and Wednesday teach that Studio's
   LESSONS together with their "It is your turn" work; **Friday IS that
   Studio's MILESTONE.** The exceptions are Week 1 and the date-driven
   weeks.

**The mapping this produces — Studios 1–12 on Weeks 1–12.** It is not an
accident that this fits: the fixed dates land exactly where the book
already wants them.

| Wk | Studio | Course M | Book M | The fixed date it carries |
|---|---|---|---|---|
| 1 | S1 Frame the inquiry | M0 | 1 | Mon = orientation (exempt) |
| 2 | S2 Govern the work | M1 | 2 | — |
| 3 | S3 Ground in evidence | M2 | 3 | short week (Labor Day) |
| 4 | S4 Declare and diagnose | M3 | 4 | — |
| 5 | S5 Develop the pathway | M4 | 5 | — |
| 6 | S6 Govern data and measurement | M5 | 6 | — |
| 7 | S7 First reproducible analysis | M6 | 7 | **URC abstract gate, Fri Oct 9** |
| 8 | S8 Stress-test and adjudicate | M7 | 8 | short week (October break) |
| 9 | S9 Write, bound, disclose | M8 | 9 | — |
| 10 | S10 Adapt and defend | M9 | 10 | — |
| 11 | S11 Reproduce and package | M10 | 11 | **poster lock, Fri Nov 6, TERMINAL** |
| 12 | S12 Release and next cycle | M11 | 12 | — |
| 13 | *(revisits)* public test | M12 | 10 v2 | **Expo, Tue Nov 17** |
| 14 | *(practice)* peer cold run | M13 | 11 practice | **async, Mon Nov 23** |
| 15 | *(revisits)* note v1 + package | M14 | 9 v2 + 11 v2 | — |
| 16 | *(revisits)* defenses + release | M15 | 12 v2 | **terminal, Fri Dec 11** |

**Why the fixed dates fall right.** The URC abstract needs a result, and
Studio 7 produces the first one (Week 7 Friday = Oct 9). The poster lock
needs reproduced numbers, and Studio 11 is the reproduction gate — so the
numbers that lock onto the poster on Nov 6 are the numbers that just
reproduced from a clean package. And Studio 12's release audit sits the
week BEFORE the Expo, which makes the Expo the release rather than a
rehearsal: you audit release before you release. The four post-studio
weeks then do what only they can — the public test, the peer cold run
(on someone else's package, since your own already exists), the revision
that adjudicates both streams of evidence, and the defense.

**Course policy recorded in the crosswalk, never inferred from the book:**
the five pathway lessons stay route-required (own route + one assigned
contrast; hybrid only for staged designs), and BOTH Studio 10 genre
branches are required because this course's venue contract mandates a
poster (the Expo) and an oral evidence defense.

**Load, stated honestly.** Two weeks carry more than their meetings do
comfortably: Week 2 teaches six lessons in two lectures (Monday takes the
four governance lessons as one arc, Wednesday the two question lessons),
and Week 8 teaches four lessons in ONE lecture because October break
removes its Monday. Week 8's lecture teaches the spine that unifies the
four — pre-list, run commensurable panels, read a negative test against
the null reference spread, adjudicate every flag against a real check —
and the four chapters carry their depth through their IYT sections. This
is the price of one-studio-per-week and it is recorded, not hidden.

**Identity untouched:** the calendar, the 50-minute frames (D22/D33/D34),
assessment weights, notebook slugs and filenames, course milestone ids
M0–M15, lesson and station ids, and every book URL. Display titles and
artifact specs change; identifiers never do.

**Merged from the partner run (adopted).** The independent Codex design
converged on the same week↔Studio map, which is itself evidence the
mapping is right, and caught one real gap: the poster lock and the Expo
each change a book artifact materially, so both now carry bridges instead
of changing it silently. Book Milestone 10 runs v1 (artifact ready, M9) →
v2 (the locked print edition, M10) → v3 (publicly presented, M12), and
Book Milestone 12 runs v1 (the release decision, M11) → v2 (released, with
what the public test returned, M12) → v3 (the final release, M15).

**Process.** Built through the two-role Codex loop plus multi-agent
orchestration: a mirror-mode Codex design partner ran the same assignment
independently while a 16-agent workflow wrote one teaching spec per week
and a semester-coherence critic audited them together; implementation ran
as further workflows over the briefs, the schedule, and the notebooks;
a Codex review round closes the build. Artifacts in
`_adm/codex_collab/2026-08-05_d49-one-studio-per-week/`.

**D49 implementation and review record (2026-08-06).** The realignment
shipped in full and both review legs are applied.

**Built:** the machine layer (crosswalk rewritten as a 40-lesson bijection
with twelve checkpoints firing once and the exception weeks carrying
revisits; config v4; milestone chain and master plan v4); all 16 milestone
briefs rewritten to their studios' `produces`; **all 16 course notebooks
and all 16 studio notebooks rebuilt**, every one executed clean and
validated; all 43 meeting dictionaries and the 16 generated session
guides; the 15 weekly quiz banks re-scoped and parity-gated; the colleague
cadence re-derived (studio N = week N, so the ten scored audits are simply
Weeks 2–6 and 8–12, Week 1 modeled and Week 7 an unscored preview).

**Orchestration.** A mirror-mode Codex design partner ran the same
assignment independently and converged on the identical week↔Studio map —
then caught a gap worth the whole run: the Nov 6 lock and the Expo each
materially change a book artifact but carried no bridge, so those
artifacts would have changed silently. Book Milestone 10 now versions
v1 (artifact ready, M9) → v2 (locked print edition, M10) → v3 (publicly
presented, M12), and Book Milestone 12 v1 (release decision, M11) → v2
(released, M12) → v3 (final, M15). Implementation ran as six workflows:
16 week specs plus a semester-coherence critic, 16 briefs, three notebook
waves, the schedule, the studio notebooks and quizzes, and two fix passes.

**The semester critic found seven defects**, all applied: eleven scored
colleague audits scheduled against a ten-audit rule (ruled and derived
once, with a standing rule never to hand-number an audit again); Week 14
still telling students their package work lay ahead when D49 has them
building it in Week 11; Week 13's Milestone version labels contradicting
the crosswalk on a criterion every station rubric grades; the `foos_etal`
example re-revealing the same surprise across five weeks (one owner per
beat now); the preliminary-edition label graded in Week 11 but taught
nowhere (it belongs to Studio 10's venue genre); and Book Milestone 10 v2
having no home in the lock week.

**The Codex review round returned fix-forward with eight findings**, all
applied. The five that mattered: Week 8's quiz and workbook collapsed a
negative CONTROL into a permutation-style null pile and called an
inside-the-spread reading a "clean pass" — both prohibited by the
misconception manifest, and invisible to the gate because quiz banks are
gitignored and the phrasing evaded the regex (the two checks are now
taught and assessed as different objects, with a bounded verdict replacing
"clean pass" here and in the Week 8 lecture notebook); the M7 workbook
stated the commensurability rule and then pooled sample and measurement
changes into one spread panel; Week 8's Friday could not fit its work, so
Wednesday now ends with a frozen unrun scaffold and Friday executes and
adjudicates only, with pending recorded honestly as pending; the M10 gate
code compared every poster number against one shared value and demanded an
inferential bound on all of them, so two estimates could never both pass;
and the Reproducibility Auditor was mandatory at M10 in the schedule while
the registry, brief, and workbook never required it — removed, since no AI
reviewer can make an author's own rerun independent, and kept required at
M13 where the package is someone else's.

**A gate that had stopped gating.** The misconception self-test deletes a
required correction from every surface and demands the scan fail, but it
mutated raw file text while the scanner reads normalized notebook JSON, so
a phrase that wrapped across notebook source lines survived the deletion
probe. The probe now mutates per cell on the joined source, and the full
self-test passes again.

**Left for Davi, deliberately not changed:** `book/part4-credible-evidence/22-diagnostics-and-negative-tests.qmd`
uses the same "clean pass" wording for a negative test. The passage teaches
the correct rule (read against the spread, never exact zero) and the
wording is a nuance, but the book is fixed under D49 and frozen for chapter
review under D35, so the call is his.

**Standing after the build:** all validators green — 16 student + 16
instructor + 16 studio notebooks structurally valid and voice-clean, the
misconception gate clean and self-proving, citation integrity clean across
16 notebooks and 41 chapters, book architecture and sync consistent at 40
lessons, coverage clean across 43 meetings, calendar invariants holding,
and the milestone system consistent with every fixed date anchored.

---

## D50 — The conference block: milestone renumbering and the post-conference studios (2026-08-22)

**Decision.** The course milestone track is renumbered **M0–M15 → M1–M17**, and
Studios 11 and 12 move from Weeks 11–12 to Weeks 15–16. Weeks 11–14 become the
**conference block**. Concretely:

1. **M1–M10 present Book Milestones 1–10 one-to-one and in order.** The old
   off-by-one (course M(n) presented Book Milestone (n+1)) is gone. The course
   is 1-based like the book.
2. **Weeks 11–14 anchor no new lesson.** They carry Book Milestone 10 forward as
   versions 2, 3, and 4, and they exist to turn the Studio 10 artifact into a
   printed poster that has already survived criticism, then to deliver it:
   - **M11 Poster first draft** — due AT CLASS on the Week-11 Wednesday, because
     the structured four-reviewer round runs in that same session.
   - **M12 Peer review submission** — the four review surveys, completion-graded.
   - **M13 Final poster lock** — **Sunday, November 8, 11:59 PM, TERMINAL**.
   - **M14 Go-public package** — audience analysis, three timed pitches
     (30 s ≤75 w · 90 s ≤200 w · 2 min ≤300 w), poster-integration outline,
     question strategy, and the public invitation post.
   - **M15 Conference reflection** — the coded audience tally and its
     adjudication, due Sunday, November 29.
3. **Studios 11 and 12 run POST-conference on Weeks 15–16, in the STANDARD
   frame**: Monday and Wednesday teach the studio's lessons with their "It is
   your turn" work, and Friday IS that studio's milestone. **M16** presents Book
   Milestone 11 (and carries the research note revised after public criticism);
   **M17** presents Book Milestone 12 and closes the course, terminal.
4. **The peer cold run moves in-class.** The Thanksgiving asynchronous
   replication module is retired. On the Week-15 Wednesday a colleague runs your
   capsule from your written instructions alone while you run theirs, and Friday
   is the repair block. Handing packages across a table beats doing it alone over
   a holiday, and it makes the reproduction failure visible in the room.
5. **Calendar.** Friday, November 20 becomes **asynchronous** (post-Expo
   audience-data capture), joining Monday, November 23 (in-person 42 → 41,
   async 1 → 2; total stays 43). `poster_deadline` moves from 2026-11-06 to
   **2026-11-08**, matched to QM 47400's lock so both courses print on one run.

**Rationale.**

- **Packaging and release do not gate poster development.** Book Milestones 11
  and 12 are about reproducing and releasing a finished result. Under D49 they
  sat between the last studio and the Expo, which spent two of the four
  pre-conference weeks on work the poster does not need, and left no room to
  criticise the poster before it locked.
- **The new order is more faithful to the book, not less.** Book Milestone 12 is
  "release and next cycle", and release genuinely comes after the public test:
  what the room returns is part of what you release. The book's twelve Studios
  keep their own order; the course inserts a conference block between Studio 10
  and Studio 11. The independence axiom (D35) is untouched — the book's spine
  was never renumbered to suit the course.
- **Peer criticism before the lock.** Four readers who did not confer are four
  checks. A defect found in class costs an evening; the same defect found at the
  Expo costs the claim.
- **The print window.** Locking Sunday night gives a full working week to print
  and hand posters back, so the Week-12 Friday studio and the Week-13 Monday
  dress rehearsal both run on the real printed board.

**Imported from QM 47400** (both courses present at the same URC Expo): the
draft-abstract milestone (M6), the **conference application with its
proof-of-submission PDF** (M7, which the course previously lacked entirely), the
poster first draft on a shared template and rubric, the timed-pitch
specification with word ceilings, the invitation post, the structured peer-review
instrument, and the proof-of-presentation photograph. QM 47400's own poster
deadline moved from Tue Nov 10 to Sun Nov 8 in the same pass.

**Not imported:** the group contract, the intra-group peer evaluation, the
two-round instructor/TA meeting schedule-and-confirm cycle (all group-project
machinery; HONR 46400 projects are individual), and Poster-to-Product.

**Mechanics.**
- `course_config.yaml` — calendar, the 17-milestone map, `weeks` with `also_due`,
  GenAI Studio touchpoints repositioned (Poster Critic moves to the DRAFT, M11,
  where criticism can still change the poster).
- `planning/COURSE_BOOK_CROSSWALK.yml` — 17 rows; new `also_nb:` field for a
  milestone that spans two calendar weeks (M15 covers Weeks 13–14).
- `scripts/schedule_data/part3.py`, `part4.py` — meetings 29–43 rebuilt; the
  Studio 11 and Studio 12 lecture records were RELOCATED rather than rewritten.
- Validators updated: `validate_milestones.py` (17 milestones, new anchors),
  `validate_book_architecture.py` (M1..M17; the nb column is no longer a
  partition), `validate_book_sync.py` (`also_nb`), `validate_session_readings.py`
  (a studio's calendar week is READ from the crosswalk, never assumed equal to
  its rank), `validate_calendar.py` (two async labels, the Nov 8 lock).
- Notebooks: nb11 and nb12 are new conference-block notebooks; the Studio 11 and
  Studio 12 notebooks became nb15 and nb16. The D49 revision and close notebooks
  are archived at `_production_kit/nb_sources_d49_retired/`.
- Briefs: 10 renamed +1, three new (M11, M12, M14), four repurposed, two archived
  under `_research_project/2026Fall/_retired_d50/`.

**Superseded:** D49's "Studios 1–12 on Weeks 1–12" for Weeks 11–16 only. Weeks
1–10 are untouched, and the D49 shape still governs them.

---

## D51 — QM474 Final Project grading adopted for individual HONR projects (2026-08-22)

**Decision.** HONR 46400 adopts the operative Fall 2026 QM474 Final Project
proportions — **30 / 20 / 10 / 20 / 20** — while preserving this course's five
individual projects. The standalone **Research artifact
(paper/chapter/note) 10%** course category is retired and its ten course points
move into **Final Project**, which rises **20% → 30%**. The top-level assessment
contract is now Attendance 1% · Participation 9% · Quizzes 20% · Student
Research Lead performance 20% · Final Project Milestones 20% · Final Project
30% = **100%**.

**Reference adjudication.** QM474's current canonical project reference, source
syllabus, rendered syllabus, and Brightspace reconciliation agree on five
components: Milestone Deliverables 30% · Peer Evaluation 20% · Peer Review 10%
· Conference Poster Presentation 20% · Instructor/TA Evaluation 20%. Its older
40/20/40 summary is stale and is not imported.

**The individual-project mapping.** HONR keeps QM474's five proportions, but
maps the functions to work this course already requires:

| QM474 component | HONR 46400 equivalent | Share of Final Project | Course points |
|---|---|---:|---:|
| Milestone Deliverables | **Final Research Artifact and Milestone Synthesis** — the final paper, chapter, or research note | 30% | 9 |
| Peer Evaluation | **Individual Research Process and AI-Management Portfolio** — accountability demonstrated by the student's own ledger, checks, conflicts, and overrides | 20% | 6 |
| Peer Review | **Peer Review** — structured reviews of classmates' posters and a record of how criticism was used | 10% | 3 |
| Conference Poster Presentation | **Poster and Expo Presentation** — the individual locked poster and required public presentation | 20% | 6 |
| Instructor/TA Evaluation | **Instructor Evaluation and Evidence Defense** — the instructor evaluates integrative command of the final dossier through the individual oral defense | 20% | 6 |
| | **Total** | **100%** | **30** |

The first slot does not repeat M1–M17: HONR's developmental submissions remain
a separate 20% top-level category, so the 30% project slot evaluates their
integrated final scholarly artifact. Under the exact QM proportions, the final
paper/chapter/note is directly worth 9 course points rather than the former 10;
the entire former 10-point category still enters Final Project, and the fifths
redistribute one point across the other terminal evidence.

**Scoring determinism.** Each Final Project grade item produces an independent
0–100 score: the M17 Final Research Artifact rubric; the M17 Individual Research
Process and AI-Management Portfolio rubric; the M12 Final Project Peer Review
rubric; `0.70 ×` the M13 poster-quality score plus `0.30 ×` the M15 live Expo
presentation score; and the instructor-scored Evidence Defense Protocol rubric.
M12/M13/M15/M17 milestone scores remain process scores and are not inputs to
those Final Project calculations. The `70/30` split is an HONR operational
ruling inside QM474's imported 20% Poster Presentation slot: the persistent,
auditable poster carries the majority and public explanation/question handling
remains material.

**What does not transfer.** No group contract, intra-group peer evaluation,
teammate score adjustment, group meeting cycle, or Poster-to-Product assessment
is created. HONR's peer review remains cross-project criticism performed by each
student. No TA is assumed.

**Participation wording.** The public syllabus paragraph is exactly:
`Participation includes feedback surveys, lecture-notebook completion, and other constructive contributions to the course.`
This does not abolish the colleague audits; they remain one possible constructive
contribution rather than a separately promised syllabus subcategory.

**Implication.** `course_config.yaml`, `syllabus.qmd`,
`planning/ASSESSMENT_ARCHITECTURE.md`, `planning/COURSE_MASTER_PLAN.md`, the
Brightspace generator and its ignored output, nb01's grading table, and the
M13/M15/M16/M17 grading language must remain synchronized. D22/D31/D41 remain
historical records; D51 supersedes their assessment-weight statements only.

---

## D52 — One Final Project with QM474's same five component items (2026-08-23)

**Decision.** This decision explicitly supersedes **D51's grading design**.
HONR 46400 no longer splits project grading between a 20% Final Project
Milestones category and a 30% Final Project category. Those two categories merge
into exactly one top-level **Final Project worth 50%**. The full course contract
is Attendance 1% · Participation 9% · Quizzes 20% · Student Research Lead
performance 20% · Final Project 50% = **100%**.

**The five items are not translated or renamed.** The Fall 2026 QM474 public
`../../../predictive_analytics/2026F_predictive_analytics_QM474/syllabus.qmd`
supplies the exact labels; its canonical project reference
(`_final_project/2026F/final_project_milestone_reference.md` in the QM474
repository) confirms the internal shares while abbreviating the last two labels:

| Final Project item | Share of Final Project | Course points |
|---|---:|---:|
| **Milestone Deliverables** | 30% | 15 |
| **Peer Evaluation** | 20% | 10 |
| **Peer Review** | 10% | 5 |
| **Poster Presentation at the Purdue Undergraduate Research Conference** | 20% | 10 |
| **Instructor/TA Evaluation** | 20% | 10 |
| **Total** | **100%** | **50** |

This supersedes D51's functional substitutions: Final Research Artifact and
Milestone Synthesis is not a component name; Individual Research Process and
AI-Management Portfolio does not replace Peer Evaluation; Poster and Expo
Presentation does not replace the conference-presentation item; and Instructor
Evaluation and Evidence Defense does not replace Instructor/TA Evaluation.
The paper, portfolio, poster rubric, and defense remain graded evidence inside
the five named items.

**Project mode.** Individual work is the default. Students may complete a group
project only with instructor approval before shared work begins. With the
five-student enrollment, at most one group of two or three may be approved.
Approval must
preserve at least three active projects so every student can review at least two
other live projects. It must also permit a Peer Evaluation plan with two
observers per individual researcher and a nonempty submission set for every
student. It does not change the five items or their weights. Shared artifacts
receive common rubric-row scores; all explicitly individual performances and
records remain individually scored, so milestone scores may differ only through
those individual rows.

**Peer Evaluation remains actual peer evaluation.** For an approved group, each
member confidentially evaluates every teammate, with no self-rating, following
QM474's mechanics. For an individual project, the instructor assigns two project
peers early enough to observe scheduled studio work, milestone checks,
reproduction work, and defenses; those classmates confidentially evaluate the
researcher's observable preparation, research contribution, communication,
dependability, and reciprocal support. Peer Evaluation is per student and is
separate from Peer Review, which scores each student's structured criticism of
other projects. Every student receives a nonempty set of evaluations to submit;
the classmates a student rates need not be the classmates who rate that student.

The HONR Peer Evaluation conversion is explicit because QM474 does not publish a
1–5-to-percentage formula: `received_rating_score = min(100, 100 × mean received
rating / 3)` and `item score = 0.80 × received_rating_score + submission points`.
Complete required evaluations with usable comments earn 20 submission points;
non-submission earns 0 submission points and therefore reduces only the
non-submitter. A missing rating is omitted from the intended recipient's mean.
If evaluator non-submission leaves no valid received rating after instructor
follow-up, the intended recipient receives the neutral 80-point received-rating
portion (equivalent to a mean rating of 3); no substitute evaluator is added
after the observation period. Any moderation of strategic ratings is
documented.

**Deterministic scoring.** Milestone Deliverables is the equal-weight mean of
the seventeen M1–M17 scores. Every student completes Peer Review. Poster
Presentation at the Purdue Undergraduate Research Conference is `0.70 ×` M13
poster quality + `0.30 ×` the student's M15 live presentation; a group shares
only the poster-quality subscore. Instructor/TA Evaluation is `0.50 ×` M17 Final
Research Artifact + `0.25 ×` M17 AI-management portfolio + `0.25 ×` individual
Evidence Defense; a group shares only the final-artifact subscore. The
instructor records the last item if no TA is assigned.

**No duplicate raw scores.** M12, M13, M15, and M17 remain milestones inside
Milestone Deliverables, but their milestone rubrics score process, timeliness,
versioning, and response. Their distinct terminal rubrics feed Peer Review,
Poster Presentation at the Purdue Undergraduate Research Conference, or
Instructor/TA Evaluation. No raw rubric score is copied into two component
calculations.

**Participation wording remains locked.** The public syllabus paragraph is
exactly: `Participation includes feedback surveys, lecture-notebook completion, and other constructive contributions to the course.`

**Supersession boundary.** D52 supersedes D51's top-level weights, five renamed
components, individual-only assumption, and scoring formulas. D51 remains in the
record as the superseded decision. D22/D31 retain their historical force except
where their assessment-weight statements conflict with D52; D50's calendar and
milestone dates are unchanged.

---

## D53 — The Final Project syllabus text is QM474's, adopted verbatim (2026-08-23)

**Decision.** The public syllabus section `### Final Project (50%)` is now the Fall 2026
QM 47400 Final Project section **copied word for word**, with only the changes listed
below. D53 changes **no weight, no component name, and no scoring rule** — D52 remains
the governing grading decision in full. What changes is *where the operational detail
lives* and *how the syllabus reads*.

**Instruction.** Davi, 2026-08-23: "replace the Final Project section in the course
webpage syllabus (and all syllabus related material) with exactly the same text we use
for the qm474 course - except by the percentages." When asked how literal the copy
should be, he chose verbatim plus the minimum edits needed to keep the text from being
false for HONR, and chose to move the operational machinery out of the syllabus.

**Source of truth.** `predictive_analytics/2026F_predictive_analytics_QM474/syllabus.qmd`,
the `### Final Project (35%)` section and its five numbered items.

**The six permitted deviations — the complete list.** Any other difference is a defect.

| # | QM 47400 | HONR 46400 | Why |
|---|---|---|---|
| 1 | `### Final Project (35%)` | `### Final Project (50%)` | the percentage; HONR's Final Project is 50% under D52 |
| 2 | "In groups, students will complete a practical predictive analytics project" | "Students will complete a practical evidence-driven research project", followed by the individual-default / approved-group sentence | HONR is individual-by-default (D52), and the subject is not predictive analytics |
| 3 | item 2, "productive teamwork" | "productive research work" | "teamwork" is false for a solo researcher |
| 4 | item 3, "Each group will review … other teams' posters" | "Each student will review … the other projects' posters" | no teams by default |
| 5 | item 4, "due date indicated in the syllabus" | "due date indicated in the course schedule" | D13 confines dates to `schedule.qmd` |
| 6 | item 5, "your instructor and the TA will evaluate" | "your instructor will evaluate" | HONR has no TA (D52: "The instructor records the last item if no TA is assigned.") |

The five internal shares — 30 / 20 / 10 / 20 / 20 — are **identical in both courses**, so
despite the instruction's wording there was nothing to change inside the list.

**Sentences adopted from QM474 after verifying they are true for HONR.** Each was checked
against the calendar before being kept, not assumed:

- *"We will not hold our usual class immediately following the Poster Presentation."*
  True. The Expo is Tue 2026-11-17; HONR meets Mon Nov 16 and then **skips Wed Nov 18**,
  resuming Fri Nov 20 asynchronously.
- *"printed and distributed during a dedicated Poster Presentation Preparation class."*
  True. Meeting 34, Fri 2026-11-13 — "the printed poster arrives: rehearse on the real
  thing."
- *"submitted by the due date indicated in the course schedule."* True. The terminal
  poster lock is Sun 2026-11-08, 11:59 PM (M13), a print run shared with QM 47400.
- *"A poster template and assessment rubric will be shared."* The rubric exists. **The
  template does not.** D53 converts a known content gap into a public syllabus promise;
  it is due by M11 on Wed 2026-11-04 and is tracked as workstream L3 on the private
  course tracker.

**Where the removed machinery went.** The syllabus previously carried the component
table with its share-of-course column, the four per-component scoring formulas, the
project-mode rules, and the Peer Evaluation conversion. All of it moves to
`_research_project/2026Fall/final_project_grading_and_project_modes.md` — the "comprehensive
set of project guidelines" the new text promises, published to Brightspace — and to
`brightspace/gradebook_spec.md`. **Nothing is repealed.** The syllabus governs the
weights; the guidelines document governs the operational detail.

**Implication.** `syllabus.qmd`, `planning/ASSESSMENT_ARCHITECTURE.md`,
`_research_project/2026Fall/final_project_grading_and_project_modes.md`,
`scripts/build_brightspace_kit.py`, nb01's grading cell, and the instructor operations
docs must stay synchronized. The standalone conference-URL line that used to follow the
grading scale was deleted as a duplicate — item 4 now carries that URL.

**Supersession boundary.** D53 supersedes only the *syllabus prose* of D52's Final
Project section. D52's weights, component names, scoring formulas, project-mode rules,
and Peer Evaluation mechanics all stand unchanged. D51 remains superseded. D50's
calendar is unchanged.

---

## D54 — M17 is retired: the last Friday is the course reflection session (2026-08-23)

**Decision.** The course runs **M1–M16**. There is no course milestone M17. The last
Friday of the semester is the **course reflection session**, so there is no studio slot
for an M17 submission, and nothing in the course sets M17: not the schedule, not the
gradebook, not the handout PDFs, not the milestone mean. Week 16 is unchanged as
teaching: Monday and Wednesday still teach Studio 12's lessons through nb16.

**Instruction.** Davi, 2026-08-23: "make sure to record that we will not have m17 as we
will use the last friday for reflection, so no need to set it in the course anywhere
even knowing we have the material."

**The material is kept, and simply unassigned.** Retiring a milestone is not deleting
its content. These survive, unassigned:

- `_research_project/2026Fall/_retired_d54/milestone_17_release_and_final_chapter.md`
  (archived under the `_retired_*` convention D50 established)
- `book/studios/milestone12-release-next-cycle.qmd`, the book's own Milestone 12, which
  the book keeps in full: **no course milestone now presents Book Milestone 12**
- `notebooks/student/nb16_release_next_cycle_student.ipynb`, which still teaches
  Week 16 with its milestone framing removed
- `notebooks/student/_retired_d54/ms11_presentation_package_student.ipynb` and
  `notebooks/student/_retired_d54/ms15_final_chapter_portfolio_student.ipynb` — BOTH
  held M17's release-audit / final-chapter / portfolio material. `ms11`'s entry in
  `scripts/notebooks_map.py` claimed it was "M14 studio — the go-public package",
  which was simply wrong: its content is M17's. **M11, M12 and M14 have no studio
  notebook and never did**, which the map's bad label had been hiding.
- the authored course-additions section for M17, parked under `retired:` in
  `_research_project/milestone_course_additions.yml` in case a later edition revives it

**What the reading chain does NOT lose.** The Week-16 row stays in
`planning/COURSE_BOOK_CROSSWALK.yml` with its `assignments:` intact, because Week 16
still teaches `managing-ai-agents`, `conflicting-agents` and `final-portfolio`, and
each is that lesson's **home anchor**. Removing the row would break the home-anchor
partition, drop three chapters out of `planning/READING_FEEDBACK_SCHEDULE.md`, and fail
`validate_book_architecture.py`. The crosswalk answers *what Week 16 teaches*; it does
not answer *what the course collects*.

The row therefore survives but **loses its milestone identity**: it is now
`milestone: null`, so no consumer can print "M17" from it, and it declares
`teaches_station: release-next-cycle` so the session-reading validator can still map
Studio 12 to Week 16 without a graded checkpoint. Four scripts learned to skip
milestone-less rows: `milestone_map.py`, `build_milestone_anchors.py`,
`validate_book_architecture.py` and `validate_session_readings.py`. The row's
`book_milestones:` bridge is now empty and its station event is `introduce`, not
`checkpoint` — `release-audit-v1` is deliberately never reached, which
`validate_book_architecture.py` reports as its standing Phase-4 warning.

**One declaration, every consumer.** The live chain is the `milestones:` table in
`course_config.yaml`. `scripts/milestone_map.py` reads it through `live_milestones()`,
and both course-facing consumers inherit the retirement from that single edit:

| Consumer | Effect |
|---|---|
| `scripts/build_handout_pdfs.py` | 16 milestone PDFs, not 17. No M17 handout is produced. |
| `scripts/update_schedule_badges.py` | the three Week-16 rows print "No milestone" instead of a Book Milestone link. The suppression is no longer hardcoded to the string "M17". |

A milestone dropped from `course_config.yaml` therefore disappears from the PDFs and
from the schedule at the same moment, with no second list to remember.

**Grading.** `milestone_deliverables` becomes the equally weighted mean of the
**M1–M16** scores. No weight anywhere changes: Final Project stays 50%, and its five
QM474 component names and 30/20/10/20/20 shares are untouched, so D52 and D53 stand.

**Grading, resolved.** Davi ruled the three open questions the same day, in session:

1. **Instructor/TA Evaluation is scored from the final poster submission.** Davi's
   words: "the final poster submission." `course_config.yaml` and
   `_research_project/2026Fall/final_project_grading_and_project_modes.md` both now
   read: 100% instructor evaluation of the poster locked at **M13**, judged as
   research communication (traceable argument, reproducible results, uncertainty and
   limitations at the claim, verified sources, honest AI disclosure) — a different
   judgement from the **Poster Presentation** component, which scores poster quality
   against the M13 rubric plus the live Expo delivery.
2. **The final research chapter and the AI-management portfolio are dropped from all
   student-facing material.** Davi chose "Drop both". The Project Mission line in
   `syllabus.qmd` now ends the course at the reproducible package, the bounded
   research note, and the written reflection. Both instruments survive only in
   `_retired_d54/`.
3. **The last Friday's reflection is graded as its own light deliverable**, sitting
   outside the milestone mean. It is collected under **Participation (9%)**, which
   keeps every published weight intact and adds no sixth Final Project component, so
   D52 and D53 are untouched. `syllabus.qmd` §Participation and
   `course_config.yaml assessment:` both say so.

⚠ **Still open — the Evidence Defense.** With Instructor/TA Evaluation moved to the
poster, the individual oral Evidence Defense carries **no grade weight**. It is still
scheduled as in-class practice in the Week 15 and Week 16 Wednesday peer-defence
blocks, and the Project Mission still names "an oral evidence defense" as a course
deliverable. Davi has not been asked whether the defense should stay as ungraded
practice, be folded into a graded component, or be retired outright. Until he rules,
it stays in the schedule as practice.

⚠ **Worth a look — the poster now drives two components.** M13's poster supplies 70%
of Poster Presentation (20% of the project) *and* 100% of Instructor/TA Evaluation
(20%), so a single artifact now determines 34 of the project's 100 points. That is a
direct consequence of ruling 1 and is recorded here so it is a choice on the record
rather than an accident.

**Supersession boundary.** D54 supersedes only D50's milestone *count*: the chain is
M1–M16, not M1–M17. D50's conference block, its renumbering of M1–M10 onto Book
Milestones 1–10, and its Weeks 15–16 post-conference studios all stand. D52's weights
and component names stand. D53's syllabus prose stands.

---

## D55 — every milestone is due the Sunday after its Friday studio (2026-08-23)

**Decision.** A milestone is **worked at its Friday studio and due that Sunday at
11:59 PM**. The Friday studio is unchanged as the working session; what moves is the
deadline, off the studio's own evening and onto the end of the weekend.

**Instruction.** Davi, 2026-08-23: "make sure that all milestones due dates on friday
will be updated to sunday right after it."

**The shift, milestone by milestone.**

| Was | Now |
|---|---|
| M1 Fri Aug 28 | **Sun Aug 30** |
| M2 Fri Sep 4 | **Sun Sep 6** |
| M3 Fri Sep 11 | **Sun Sep 13** |
| M4 Fri Sep 18 | **Sun Sep 20** |
| M5 Fri Sep 25 | **Sun Sep 27** |
| M6 Fri Oct 2 | **Sun Oct 4** (carries the URC draft abstract) |
| M7 Fri Oct 9 | **Sun Oct 11** (carries the URC application + proof) |
| M8 Fri Oct 16 | **Sun Oct 18** |
| M9 Fri Oct 23 | **Sun Oct 25** |
| M10 Fri Oct 30 | **Sun Nov 1** |
| M14 Fri Nov 13, 5:00 PM | **Sun Nov 15, 11:59 PM** |
| M16 Fri Dec 4 | **Sun Dec 6** |

**Three deadlines deliberately do NOT move**, because the conference block depends on
their weekday position and Davi ruled each one:

- **M11** stays **Wed Nov 4, at class**. It was never a Friday deadline.
- **M12** stays **Fri Nov 6, 5:00 PM**. Its Sunday-after is Nov 8, which is the
  terminal poster lock: peer criticism has to reach authors *before* the lock, and
  `validate_milestones.py` hard-fails on two milestones sharing a due date. Davi's
  call: keep Friday.
- **M13** is already **Sun Nov 8, 11:59 PM**, terminal, and shares QM 47400's print
  run. **M15** is already **Sun Nov 29**.

**M14 was a judgement call and Davi took it.** Moving it to Sun Nov 15 leaves the
invitation post about 36 hours of lead time before the Tue Nov 17 Expo. He chose the
Sunday anyway; the tightened lead time is on the record.

**What changed in the tree.** `course_config.yaml milestones:` is the source of truth
and every consumer follows it. Also updated by hand, because they carry the dates in
prose: the chain table and notes in `planning/PROJECT_MILESTONES.md`; the `Due:` line
and the studio-work rubric row of each brief in `_research_project/2026Fall/`; the
fixed anchors and success line in `scripts/validate_milestones.py`; the
`milestone_developed` fields and the Friday closes in `scripts/schedule_data/part1–4.py`;
and nb01's week-architecture cell, which now says a milestone "is due that Sunday at
11:59 PM" without printing a calendar date (D13 still forbids dates in notebooks).

**Stale antecedents this cleared.** Chasing the dates surfaced four D50 leftovers,
all fixed: M15's post-release note pointed at a "release audit at M17, four days
before the Expo" that no milestone created (it now points at the **M13 lock**, nine
days before, which is genuinely the pre-Expo release decision); the Week-13 dress
rehearsal listed "M17 submitted" as student prep (now **M14**); nb01 said the poster
"locks the Friday before" the Expo (it locks on a Sunday, more than a week before);
and nb16 closed with "next comes the public test" although Week 16 is after it.

**Not the deadline, the work.** The studio itself is unchanged: milestones are still
built in the room, not at midnight. Brief prose that said "submitted the same day" or
"submit at studio close" now says "submitted by Sunday", and the Friday close still
says submit — the Sunday is a deadline, not an instruction to wait.

## D56 — One `data.zip`, the Calling Bullshit reference dropped, and the no-class days made visible (2026-08-23)

Three separate rulings, taken together because they touch the same generators.

**1. The student dataset bundle is `notebooks/data/data.zip`.** It supersedes
`honr46400_datasets.zip` (D15, D48) and is the single bundle for BOTH the course and
the book. Membership is unchanged — the five `rdss` CSVs, `README.md`, and the MIT
notice `LICENSE-rdss.txt`, which still ships inside every copy (D48 stands). Two
things did change:

- **The archive stores its members under `notebooks/data/`.** That is the first path
  `load_course_data()` falls back to, so a student who unzips the bundle in the
  directory they run from can execute every notebook offline with no edit. This
  closes `planning/AUDIT_FIXLIST.md` item L7, open since the v2 build.
- **`.gitignore` now negates `docs/notebooks/data/data.zip` as well.** Without that
  second negation the rendered copy was ignored, never committed, and never
  published: the old bundle's Pages URL returned **404 for the whole life of the
  repo**, so every "all datasets (.zip)" link on the Material page was dead. The new
  URL is verified live.

The Schedule page now carries the download link, which it never did despite CLAUDE.md
and the data README both claiming it. The frozen PT/ES editions still name the old
file and are logged in `planning/TRANSLATION_BACKLOG.md` (D36).

**2. Bergstrom & West, *Calling Bullshit*, is dropped from the entire course.** Not
demoted — removed. The `cb_reading` column is gone from the schedule schema, so
`planning/MEETING_SCHEDULE.csv` is now **43 × 34**, and with it went the label, the
`OPTIONAL_EMPTY` exemption, the session-guide emitter, the schedule-row emitter, the
`validate_coverage.py` gate, the `callingbullshit.org` entry in `audit_sources.py`'s
domain allowlist, the `Bergstrom.{0,20}West` entry in its verified-citation registry,
`course_config.yaml sources.secondary_book`, and the reference itself from four
notebook sources, the schedule footer, and seven planning documents. Order matters:
the two `audit_sources.py` entries must be deleted LAST, after the notebooks are
rebuilt, or the citation gate fails on its own material. Historical audit records
(`planning/AUDIT_FIXLIST.md`, `planning/FINAL_REPORT_V2.md`) keep their mentions;
they are point-in-time records, not live references.

**3. The five no-class MWF days are printed, not silently skipped.** `Mon Sep 7`
(Labor Day), `Mon Oct 12` (October Break), `Wed Nov 18` (the day after the Expo),
`Wed Nov 25` and `Fri Nov 27` (Thanksgiving) carry no meeting number, so
`planning/MEETING_SCHEDULE.csv` has no row for them and every printed calendar used
to jump straight past them. They now appear on the Schedule page, in the schedule
`.docx`, in the syllabus `.docx`, and in the Brightspace weekly units — which also
stopped announcing "the three meetings" over as few as one. The wording lives once,
in `scripts/validate_calendar.py PUBLIC_NO_CLASS_LABEL`, next to the `HOLIDAYS` set
it must agree with; every printed surface reads it from there. A break day takes its
Week from a meeting in the **same calendar week**, which is the only rule that files
Fri Nov 27 under the Thanksgiving week rather than the week starting three days later.

Two deadlines were landing ON closed days — SRL slots 03 and 12 had their preparation
scripts due on Labor Day and on October Break. `scripts/assign_srl_slots.py` and
`scripts/build_participation_schedules.py` now step the "two days ahead" deadline back
to the previous day the class actually meets (Fri Sep 4 and Fri Oct 9).

**The Schedule page is held to 65,535 characters** and had grown to 76,654 bytes. It
is now ~62.7 KB, and `scripts/update_schedule_badges.py` FAILS if a render breaches
the ceiling, so it cannot silently regress. What paid for it, all in generators and
none of it costing a student any information: the page turns off the Quarto features
it does not use (`toc`, `anchor-sections`); the Notebook column is a text link rather
than the badge image (the Material page keeps the image); one script sets the
new-tab behaviour instead of 186 inline attributes; the table's CSS moved to
`styles.css`; Week and Studio are bold from CSS; a Studio's full title is spelled out
on its week's first row and shortened on the repeats; and a reading cell that repeats
chapters the same week already linked above NAMES them (`Ch. 40 *(linked above)*`)
instead of relisting the links. That last one is deliberately exact: an earlier draft
said "this week's chapters", which would have told a Week-16 student to submit three
chapters' *It is your turn* sections when only one is due.

`code-copy` and `code-annotations` are off **site-wide** rather than on the schedule
page alone, because a page-level override forked a second 498 KB bootstrap bundle
into `docs/` for one page. No page on this site carries a code block.

---

## D57 — Participation becomes a completion contract: "It is your turn" is collected, feedback goes per studio, and the 9% stays undivided (2026-08-23)

**Instruction.** Davi, 2026-08-23, seven points: collect every required chapter's
"It is your turn" section, due on the date the chapter was to have been read, graded
by completion; move the feedback survey from per chapter to per studio, submitted
right before each new studio starts; add the student profile survey (Aug 30) and the
course reflection (Dec 11) to participation; **do not** use the proposed internal
split; **do not** require the lecture notebook; keep the syllabus Participation
section generic on the web page and in the `.docx`; update everything necessary.

**Decision.** Participation is **9%, undivided**, and it is a completion contract.
Every required item is worth the same single credit; the block is their sum. Four
item families, and nothing else:

| # | Item | Count (typical student) | Due | Graded |
|---|---|---:|---|---|
| 1 | EDR\|AI **"It is your turn"** sections | 36 | 11:59 PM on the date that chapter's reading was due | completion |
| 2 | **Studio feedback survey** — one Qualtrics link, 12 responses | 12 | 11:59 PM on the Sunday that ends the studio week | completion |
| 3 | **Student profile survey** | 1 | Sun Aug 30, 2026 | completion |
| 4 | **Course reflection** | 1 | Fri Dec 11, 2026 | completion |
| 5 | **Scored Synthetic Colleague audits** | 10 | at each audit's session | completion |
| | **Baseline N** | **60** | | |

Credit is `1.0` on time, `0.5` within seven days, `0` otherwise. The lowest
`d = ⌈0.10 × N⌉` credits are dropped automatically (**d = 6**), and

```
participation points = 9.0 × (sum of the highest N − d credits) / (N − d)
```

The syllabus clause "other constructive contributions to the course" is a
**documented adjustment of at most ±0.9 points** on that result, never a bucket with
its own weight.

**Four things are retired.**

1. **The proposed internal split.** `surveys/reading_feedback_grading.md` had carried
   an unratified 5% reading feedback / 2% lecture-notebook completion / 2% class
   contribution proposal, flagged in its own text as Davi's decision to make. He made
   it: rejected. It must not be reinstated. The file is now
   `surveys/participation_grading.md` and states the whole undivided contract.
2. **Lecture-notebook completion.** Lecture notebooks are class instruments. Nothing
   is collected from them and nothing is graded on them. The phrase leaves the
   syllabus, the `.docx`, `course_config.yaml`, the Brightspace kit, the assessment
   architecture and the master plan.
3. **The colleague audits' "best 8 of 10" rule.** `project/colleague/` scored ten
   Studio audits on a four-row, eight-point rubric and counted the best eight
   inside the 9%. That was a fifth weighted instrument hiding in an undivided
   block. Each scored audit is now ONE participation credit like every other, and
   the four-row rubric decides whether the credit was earned (5-8 full, 3-4 half,
   2 or below none) rather than carrying a weight of its own. The global drop rule
   already absorbs more than the best-8 allowance did. This raises the baseline to
   **N = 60** and **d = 6**.
4. **Per-chapter reading feedback.** Forty responses a semester was an instrument
   competing with the work it was meant to improve. Twelve per-studio responses
   replace them, closing the same Sunday night as that studio's milestone — one
   deadline closes the whole week. The trade is resolution: a studio-level response
   cannot be filed under one chapter, so every anchor prompt now asks the student to
   name the chapter inside the answer, and the defect channel asks which chapter too.

**Why "It is your turn" moved out of the milestone submission tables.** The book's
closing sections were handed in bundled into the Friday milestone, days after the
reading they belong to. Collecting them on the reading date does three things at
once: it makes the reading deadline real, it puts the practice next to the chapter
that teaches it, and it gives Studio 12 — which D54 left teaching but collecting
nothing — something to collect. Each brief keeps its Book Anchor and still carries
the work into the dossier; the submission row now says the sections were already
handed in and are **not collected a second time**. No milestone rubric score changes,
because the row was never separately scored.

**The two schedules are generated, never hand-written.**
`scripts/build_participation_schedules.py` now emits three files from
`planning/MEETING_SCHEDULE.csv` plus the book manifest:

- `planning/IYT_SUBMISSION_SCHEDULE.md` — the ONE instruction paragraph to
  paste into every assignment, the **21** Brightspace assignments to create (one per
  due date, each collecting the chapters that share it), and all 40 chapters with
  their dates, links and companion notebooks. This is the file Davi builds from.
- `planning/STUDIO_FEEDBACK_SCHEDULE.md` — the 12 studios and their close dates. It
  replaces `planning/READING_FEEDBACK_SCHEDULE.md`, which is deleted.
- `planning/SRL_ASSIGNMENT_SCHEDULE.md` — unchanged.

`scripts/build_reading_feedback_survey.py` becomes
`scripts/build_studio_feedback_survey.py`, emitting
`surveys/studio_feedback_instrument.md` and `surveys/qualtrics_studio_feedback.txt`.
The measurement core is untouched: the six-item spine, Paas's nine-point effort
rating, the four-version rotating anchor, the unscored `coverage` item, the AI-use
pair, the defect channel and every source citation survive the move. What changed is
the unit of observation and the wording that follows from it.

**Ten of the twelve feedback deadlines are the Sunday that ends the studio week**,
which is also that studio's milestone deadline (D55). Studio 12 has no studio after
it, so its response closes **Fri Dec 11**, with the course reflection.

**The syllabus stays generic**, on the web page and in the `.docx`, as Davi asked:
one paragraph, no sub-weights, no dates, no per-item machinery. It names the surveys,
the "It is your turn" submissions, the reflection and the contribution clause, says
the items are scored for completion and timeliness rather than for the opinions they
express, notes that the lowest few are dropped, and points at the course page for the
list and the dates. The operative detail lives in `surveys/participation_grading.md`,
the way D53 moved the Final Project machinery out of the syllabus.

**The two new instruments are slots, not drafts.** `surveys/student_profile_survey.md`
and `surveys/course_reflection.md` record the deadline, the completion rule and the
constraints any version must satisfy, and say plainly that Davi is supplying the
content. Neither invents questions he has not written.

**Files changed.** `course_config.yaml` (a new `participation:` block, the machine
record of all of the above); `syllabus.qmd`; `scripts/build_syllabus_docx.py`;
`scripts/build_brightspace_kit.py`; `scripts/build_participation_schedules.py`;
`scripts/build_studio_feedback_survey.py` (renamed);
`planning/ASSESSMENT_ARCHITECTURE.md` (a new Participation section);
`planning/COURSE_MASTER_PLAN.md`; all sixteen milestone briefs in
`_research_project/2026Fall/`; `surveys/` (three new files, three retired);
`brightspace/gradebook_spec.md` (regenerated); `CLAUDE.md`.

---

## D58 — The quiz category is retired, "It is your turn" becomes IYT Practice at 10%, and SRL rises to 30% (2026-08-23)

**Instruction.** Davi, 2026-08-23: "drop the quizzes from the assessments (keep the
files and what we have developed for future use) in this course edition. add more 10%
to the participation and 10% to the SRL" — then, on the follow-up question about how
the extra participation weight would be justified: "instead of adding 10% to the
Participation part, lets create a 'IYT Practice' item where students must submit the
IYT book chapters with 10%."

**Decision.** Four moves, and the weights still sum to 100.

| Component | Was | Now |
|---|---:|---:|
| Attendance | 1% | 1% |
| Participation | 9% | **9%** |
| **IYT Practice** | — | **10%** (new) |
| Quizzes | 20% | **retired** |
| Student Research Lead | 20% | **30%** |
| Final Project | 50% | 50% |
| **Total** | **100%** | **100%** |

**1. The quiz is retired for this edition, and the material is kept.** No quiz is
administered and nothing is scored on one. This is a retirement, never a deletion:
`_quizzes/` (gitignored), every quiz builder, and `scripts/audit_answer_length.py`
stay exactly where they are, and `NEW_COURSE_SETUP.md` still treats the
quiz→D2L-CSV pipeline as reusable machinery for a future edition. A later edition
turns the category back on by restoring one line in `course_config.yaml assessment:`
and one section in the Friday frame.

**2. The Friday studio gives the ten minutes to the work.** `srl.friday_sections`
drops from four sections to three, still summing to 50:

```
0–5   research stand-up
5–45  milestone kickoff + AI-supported sprint     (was 30 min)
45–50 revision, ledger, submission
```

Monday and Wednesday are untouched. `scripts/build_session_guides.py` asserts the
50-minute sum and bins each authored segment by its start minute, so it followed the
config with no change; the fourteen Friday `minute_dynamic` records in
`scripts/schedule_data/part1–4.py` were rewritten by hand, deleting the quiz clause
and shifting the clock ranges. Where a retired quiz item named a misconception the
week must correct, at most one such idea was folded into the sprint's opening as
something the room settles aloud. No new activity block was invented.

**3. "It is your turn" leaves Participation and becomes its own 10% category.** D57
had made the book's closing sections item family #1 inside the undivided 9% — 36 of
its 50 credits. Carrying 72% of a block's credits while being the only family with a
per-chapter deadline made the block's name misleading: a student who did every survey
and skipped the book still read as a participation problem. The two contracts are now
separate instruments, each with D57's mechanics:

| | IYT Practice | Participation |
|---|---|---|
| Weight | **10%** | **9%**, still undivided |
| Items | the EDR\|AI "It is your turn" sections | studio feedback ×12 · profile survey ×1 · course reflection ×1 |
| Baseline N | 36 (34 everyone + 2 pathway, +1 when the design has stages) | 14 |
| Due | 11:59 PM on the date that chapter's reading was due | as D57 set them |
| Graded | completion | completion |
| Credit | 1.0 on time · 0.5 within seven days · 0 otherwise | same |
| Drop `d = ⌈0.10 × N⌉` | 4 | 2 |
| Formula | `10.0 × (highest 32 credits) / 32` | `9.0 × (highest 12 credits) / 12` |

The "other constructive contributions" clause stays where it was, as a documented
adjustment of at most **±0.9** course points on the participation result. It did not
scale, because the participation block did not.

**D57's three bans survive intact.** No internal split of the 9%; no lecture-notebook
completion; no per-chapter reading feedback. Moving a family OUT of the block is not
splitting the block.

**4. Student Research Lead rises to 30%.** A weight change and nothing else — the
rubric, the five randomly-assigned slots and the instrument are untouched. The
component's *name* is [D59]'s ruling, not this one; the *number* is this one's.

**What the milestone briefs now say.** Each brief's submission table already told
students their "It is your turn" sections were "already submitted, not collected
again here". That sentence stays true; only its category name changed, from "as a
participation submission" to "under **IYT Practice**", across all sixteen briefs. No
milestone rubric score changes, because the row was never separately scored.

**Everything that had to move.** `course_config.yaml` (the assessment block, the
re-partitioned `participation:`, the new `iyt_practice:`, the Friday frame);
`surveys/participation_grading.md`; `scripts/build_participation_schedules.py`;
`syllabus.qmd` and `scripts/build_syllabus_docx.py` (the weights table, the Quizzes
section deleted, an IYT Practice section written);
`scripts/build_schedule_docx.py`; `scripts/build_brightspace_kit.py` (the Quizzes
category out, an IYT Practice category in, SRL at 30);
`scripts/schedule_data/part1–4.py`; `planning/ASSESSMENT_ARCHITECTURE.md`;
`planning/COURSE_MASTER_PLAN.md`; `_project_docs/INSTRUCTOR_IMPLEMENTATION_GUIDE.md`;
`_project_docs/COURSE_MATERIAL_WORKFLOW.md`; `CLAUDE.md`; `README.md`;
`book/for-instructors.qmd`; the sixteen milestone briefs; and nb01, whose
orientation cell carried both the "Fridays open with a printed ten-minute quiz"
bullet and the course's grading table.

**The syllabus's Final Project section was not touched.** D53 adopted QM 47400's text
word for word with exactly six permitted deviations, and this ruling changed no Final
Project weight, component name or scoring rule.

⚠ **INHERITED OPEN ITEM — the Synthetic Colleague audits have no home.** An
adversarial verification pass over this change surfaced a contradiction that D58 did
not create and did not resolve. `project/colleague/README.md` and
`project/colleague/audit_rubric.md` both tell students that each of the **10 scored
Studio audits is one participation credit**, converted 8/8 → full, 3–4 → half, ≤2 →
none, and they cite D57 for the rule. But D57's participation contract listed exactly
four item families summing to N = 50, and the audits were not among them; D58 leaves
participation at N = 14, and they are still not among them. Ten graded credits
therefore point at a pool that has never contained them.

The fix is a ruling, not an edit, because either answer moves real numbers:

- **The audits ARE participation credits.** Then N = 24, `d = ⌈0.10 × 24⌉ = 3`, and
  the divisor becomes 21 — in `course_config.yaml`, `surveys/participation_grading.md`,
  `planning/ASSESSMENT_ARCHITECTURE.md`, the Brightspace spec and `CLAUDE.md`.
- **The audits are NOT graded.** Then both colleague documents must stop promising a
  credit, and the 0–2 rubric becomes formative feedback with no conversion.

Nothing was changed on either file pending Davi's call. Until he rules, the course
states a grading rule it cannot honour.

---

## D59 — The graded component is "Student Research Lead", with no "Performance" (2026-08-23)

**Instruction.** Davi, 2026-08-23: drop the word **Performance** from the component
name. It becomes **Student Research Lead**, or **SRL** where the abbreviation is
already in use.

**Decision.** A naming change and nothing else. The component is scored exactly as
before, on `project/srl/srl_rubric.md` across the five slots each student is randomly
assigned. This ruling moved no weight, changed no rubric row, and touched no scoring
formula or instrument. Its weight is **30%**, but that number is **D58's**, not this
entry's: D58 retired the quiz category, created IYT Practice at 10%, and raised the
Student Research Lead component from 20% to 30% on the same day. The two rulings are
independent and landed in the same working tree; read D58 for the weight and this entry
for the name. `course_config.yaml assessment.srl_performance`
keeps its key, which is a machine identifier no student ever sees, and the Brightspace
category it feeds was already labelled "Student Research Lead" — after this rename the
gradebook and the syllabus read word for word alike for the first time.

**Why the word goes.** The component grades the whole leading responsibility: the
preparation submitted two days ahead, the live session, and the synthesis and defence
that close it. "Performance" narrowed the name to the middle third, the fifty minutes
in the room, and it read as a verdict on the person rather than on the work. What is
graded is the leading, so that is what it is called.

**Where it was applied.** `syllabus.qmd` — the weights table row, the section heading,
now `### Student Research Lead (30%)` once D58's weight is applied, and the body sentence, which reads "Your
**leading** is assessed on preparation, disciplinary accuracy, …" so the section does
not carry the retired word one line under its own heading.
`project/srl/srl_rubric.md` — the title is now `# SRL Rubric (100 points)` and the
opening paragraph says those scores "make up the SRL share of your course grade".
`planning/ASSESSMENT_ARCHITECTURE.md`, `planning/COURSE_MASTER_PLAN.md` and
`_project_docs/INSTRUCTOR_IMPLEMENTATION_GUIDE.md`, in their component tables and
weight recitations. And two generators, because the string lives in them and never in
their output: `scripts/build_syllabus_docx.py` (the weights row and the bold lead-in of
the Student Research Lead paragraph, kept identical to `syllabus.qmd` so the `.docx`
and the web page cannot diverge) and `scripts/build_participation_schedules.py` (the
**Weight.** line of `planning/SRL_ASSIGNMENT_SCHEDULE.md`). nb01's assessment table
changed at its cell source, `_production_kit/nb_sources/nb01_ai_arm_not_brain.py`.
Every generated artifact — the slot schedule, the syllabus `.docx`,
`project/srl/srl_rubric.pdf`, the student and instructor nb01, `docs/` — is regenerated
from those sources; nb01 and `docs/` were held back pending D58's weight table, so the
committed student notebook still prints the retired name until it is rebuilt. One
artifact no generator reaches:
`_syllabus/2026F/2026F_evidence_driven_research_purdue_HONR464.pdf` is a manual Word
export of the `.docx`, so it shows the old name until Davi re-exports it by hand.

**What was deliberately left alone.** Ordinary English uses of "performance" that
describe the live act rather than the graded category: `project/srl/srl_rubric.md`'s
"Revision does not apply to a live performance the way it applies to a written
milestone", its counterpart in `planning/ASSESSMENT_ARCHITECTURE.md`, and
`project/srl/absent_lead_protocol.md`'s make-up option to lead a milestone-studio
segment "as a substitute performance". Those sentences are correct as written and the
rename does not reach them. Nothing in this log was rewritten either: D22, D31, D52 and
D53 recite the old name in their weight tables and they stay exactly as they are,
because they record what was decided on the day it was decided. The archived reviews
under `_adm/` and the pre-D33/D34 cell-source backups are untouched for the same
reason.

**One anchor moved.** The syllabus section id changes from
`#student-research-lead-performance-20` to `#student-research-lead-30` (the trailing
number is D58's weight, not this ruling's). No page, brief
or Brightspace unit in this repository links to it, so nothing breaks here; an off-repo
bookmark or an old email pointing at the previous fragment now lands at the top of the
syllabus page rather than at the section.

---

## D60 — Only the declared route's "It is your turn" section is collected (2026-08-23)

**Instruction.** Davi, 2026-08-23, on the Studio 5 pathway assignments: "lets
require only the declared route."

**Decision.** Week 5's IYT Practice collects **one** pathway chapter per student:
the one matching the route they declared for their own project. The
instructor-assigned contrast chapter is **still required reading** — it is argued
in Wednesday's jigsaw and ruled out in writing inside M5's graded artifact — but
its "It is your turn" section is never handed in. Ch. 19, Hybrid and Complex
Designs, is unchanged: it binds only when the design has stages, and it rides the
Monday assignment.

**Why it is the right cut.** Reading a second pathway in order to argue against it
is a different act from building your project's pathway, and only the second one
produces the artifact an "It is your turn" section asks for. D57 had collected
both because both were required reading; requiring a submission for a chapter the
student is deliberately not using turned a rule-out exercise into a second full
build. The rule-out survives where it belongs, in the milestone.

**What changed.**

| | Was (D57) | Now |
|---|---|---|
| Studio 5 assignments | 2 (Mon Sep 21 route, Wed Sep 23 contrast) | **1** (Mon Sep 21, declared route + ch. 19 when it binds) |
| Total IYT assignments | 21 | **20** |
| Pathway submission events | 10 (5 chapters × 2 roles) | **5** (5 chapters × 1 role) |
| Baseline per student | 36 | **35** (34 everyone + 1 declared route; 36 with stages) |
| Drops | `⌈0.10 × 36⌉ = 4` | `⌈0.10 × 35⌉ = 4` — unchanged |
| Full marks at | 32 on-time credits | **31** |

**Where it landed.** `scripts/build_participation_schedules.py` gained
`SUBMITTED_MODES`, which is `READ_MODES` minus `route-contrast`: the reading modes
and the collected modes are now two different lists, and only the second one makes
an assignment. Everything downstream regenerates from it, so
`planning/IYT_SUBMISSION_SCHEDULE.md` drops to 20 assignments and 40 rows on its
own. `scripts/session_readings.py` changes the schedule-page label for
`route-contrast` to say the section is *not* collected, which is the one place a
student could otherwise read a deadline that no longer exists. Hand-written
surfaces: `surveys/participation_grading.md`, `planning/ASSESSMENT_ARCHITECTURE.md`,
`course_config.yaml iyt_practice:`, `CLAUDE.md`, the M5 brief's submission row and
Book Anchor prose, and nb05's Lecture 1 project-transfer cell and Lecture 2
wrap-up, both rebuilt through `scripts/nbbuild.py nb05`.

**What did NOT change.** The contrast assignment itself, the jigsaw, M5's mandated
contrast section and its rubric, the route declaration, and the hybrid-stage test.
This ruling moves one submission, not the pedagogy around it.

---

## D61 — IYT Practice rises to 15% and Student Research Lead settles at 25% (2026-08-23)

**Instruction.** Davi, 2026-08-23, reading the weight table D58 had produced earlier
the same day: move five points from the Student Research Lead component to IYT
Practice. IYT Practice becomes **15%** and Student Research Lead becomes **25%**.

**Decision.** Two numbers change and nothing else does.

| Component | D58 | D61 |
|---|---:|---:|
| Attendance | 1% | 1% |
| Participation | 9% | 9% |
| **IYT Practice** | 10% | **15%** |
| **Student Research Lead** | 30% | **25%** |
| Final Project | 50% | 50% |
| **Total** | **100%** | **100%** |

**This amends D58's weights and only its weights.** Every other thing D58 settled
stands exactly as written: the quiz category stays retired for this edition with its
banks and builders kept; the Friday studio keeps its three sections summing to 50
(5 · 40 · 5); participation stays one undivided 9% over N = 14 credits with d = 2;
IYT Practice keeps D60's counts, N = 35 for the typical student and 36 when the
declared design has stages, with d = ⌈0.10 × 35⌉ = 4; both blocks keep the same
completion contract, the same credit rule (1.0 on time, 0.5 within seven days, 0
otherwise), and the same automatic drop. The Final Project keeps 50% and its
30/20/10/20/20 internal shares, so D52's and D53's rulings are untouched. The SRL
rubric, the five randomly-assigned slots, the preparation deadline and the instrument
are all unchanged; this ruling moves the component's weight, not its work. D59's name
for it — Student Research Lead, no "Performance" — is unchanged too.

One formula moves with the weight. IYT Practice is now

```
iyt points = 15.0 × (sum of the highest 31 credits) / 31
```

Participation's formula is still `9.0 × (sum of the highest 12 credits) / 12`, and its
"other constructive contributions" clause is still an adjustment of at most **±0.9**
course points. That ±0.9 is one tenth of the 9% block and belongs to it alone; it did
not scale with IYT Practice and it never touches the IYT result.

**Why the five points move.** The "It is your turn" chain is 35 graded submissions
spread across the whole semester, one for nearly every chapter the course requires,
and the sections chain into the student's actual research artifact — the book's
project spine runs through them. At 10% each submission was worth less than a third of a
course point, under half what a single studio feedback credit pays, while the Student
Research Lead component paid 30% for five flipped-lecture leads. The
imbalance was in effort against product, not in importance: leading a lecture is the
harder single act, but five of them do not outweigh a semester of building the
research project in writing. Fifteen and twenty-five put the two categories where the
work actually lands. The pair still sums to 40%, which is why nothing else in the
table had to move — attendance, participation and the Final Project are the same
numbers they were this morning.

**Where it was applied.** `course_config.yaml assessment:` (the two weight values and
the `iyt_practice:` block's points figure) is the machine spine, and the generators
read from it: `scripts/build_participation_schedules.py` (the IYT and SRL schedule
headers), `scripts/build_brightspace_kit.py` (the category weights and the assertions
that guard them, now pinned to 15 and 25), `scripts/build_syllabus_docx.py` (the
`.docx` weights table), `scripts/build_srl_packet.py` (the class announcement) and
`scripts/validate_session_readings.py` (a comment naming the category). Hand-written
student-facing surfaces: `syllabus.qmd` (the weights table rows and the
`### IYT Practice` / `### Student Research Lead` section headings — those bodies state
no numeral and were left alone), `surveys/participation_grading.md`,
`planning/ASSESSMENT_ARCHITECTURE.md`, `planning/COURSE_MASTER_PLAN.md`, and nb01's
assessment table at its cell source
`_production_kit/nb_sources/nb01_ai_arm_not_brain.py`. Repository rules: `CLAUDE.md`
(the See Also rows, the IYT Practice rule heading and body, the milestone Book-Anchor
paragraph, and a new Version 6.9 block) and
`_project_docs/INSTRUCTOR_IMPLEMENTATION_GUIDE.md`. Checked and deliberately not
edited, because they name the category or the role without ever stating a weight:
`README.md`, `book/for-instructors.qmd`, every milestone brief under
`_research_project/2026Fall/`, and `project/srl/`. Every generated artifact — the
schedules, the syllabus `.docx`, the Brightspace kit, the SRL packet, the student and
instructor notebooks, `docs/` — is rebuilt from those sources rather than edited.

**One side effect worth recording.** Because the weight lives inside the syllabus H3
headings, the rendered anchors moved: `#iyt-practice-10` became `#iyt-practice-15` and
`#student-research-lead-30` became `#student-research-lead-25`. Nothing inside the
repository links to the old anchors, but D58 caused the same breakage when it renamed
`#student-research-lead-performance-20`, so any Brightspace announcement or email that
deep-links a syllabus assessment section needs re-checking.
The syllabus PDF under `_syllabus/2026F/` is a manual Word export and shows the old numbers until Davi
re-exports it by hand.

**The three authorities are unchanged.** `surveys/participation_grading.md` remains
the operative contract for both completion blocks,
`planning/ASSESSMENT_ARCHITECTURE.md` remains the reasoned account of the whole
assessment design, and `course_config.yaml` remains the machine source of truth every
generator reads. Anything that disagrees with those three is stale and follows them,
not the other way round. Nothing earlier in this log was rewritten: D22, D31, D52,
D53, D58 and D59 recite the weights that were correct on their own dates and stay as
they are.

⚠ **D58's inherited open item is still open.** The 10 scored Synthetic Colleague
audits in `project/colleague/` still promise a participation credit that
participation's N = 14 contract does not contain. D61 does not touch participation, so
it neither creates nor resolves that contradiction; it still needs Davi's ruling.

---

## D62 — Davi's Word pass on the syllabus .docx is folded back into the generator (2026-08-23)

**Instruction.** Davi, 2026-08-23: "i have updated the
2026F_evidence_driven_research_purdue_HONR464 format and content. make sure to record
it and propagate for the course material accordingly."

**Context.** `_syllabus/2026F/2026F_evidence_driven_research_purdue_HONR464.docx` is a
GENERATED artifact — `scripts/build_syllabus_docx.py` rebuilds it from `syllabus.qmd`,
`planning/MEETING_SCHEDULE.csv`, and `course_config.yaml`, cloning QM 47400's Word
document for its styles. Davi edited the built file directly in Word. Left alone, the
next `build_syllabus_docx.py` run would have silently destroyed those edits. The rule
this establishes: **when Davi hand-edits a generated .docx, the edits are captured and
pushed back into the generator before the generator is ever run again.**

**Decision.** Five changes, all adopted, all now emitted by the generator.

| # | Kind | Change |
|---|---|---|
| 1 | content | Course-materials label `Theory text (free, recommended):` → **`Recommended:`** |
| 2 | content | `Grading:` lead-in drops its trailing "There is no curve." — the scale line already ends "(no curve)" |
| 3 | format | The **Grading scale** paragraph moves from the end of the Final Project criteria to **directly beneath the weights table** |
| 4 | format | The **AI Policy** body becomes **one bullet per principle** (7 bullets) instead of three runs of prose |
| 5 | content | `Some activities **are** done without AI` → `Some activities **may be** done without AI` |

**Why each stands.** (1) The RDSS text is recommended, not a "theory text", and the
shorter label matches how the web page already introduced it. (2) Saying "no curve"
twice in adjacent sentences is redundant. (3) A grading scale belongs with the weights
it grades; QM 47400 keeps it at the end of the Final Project list, and that placement
does not survive the HONR weight table sitting directly above. (4) Seven separate
obligations buried in three paragraphs are hard to point at when a student disputes
one; as bullets each rule can be cited on its own. (5) "are done" over-promised a
no-AI activity in every unit; "may be done" states the reservation without committing
to a cadence.

**Bullet mechanics.** Word created a new list definition (`numId` 15) for change 4,
a Symbol bullet indented 720 twips. The QM base already defines that exact list as
`numId` 14, previously unused in this build, so `NUM["ai_policy"]` was repointed from
2 (a Symbol bullet at 1440 twips — a visibly deeper indent) to 14. The regenerated
document is text-identical to Davi's, with the same bullet structure and indent.

**Propagation.** `syllabus.qmd` took changes 3, 4, and 5; it already read
"Recommended (free):" (change 1) and never carried the duplicated no-curve sentence
(change 2). Its AI Policy also gained the "AI is your arm and your research assistant,
not your brain" line, which the .docx carried and the web page did not. No other
surface in the repository contained the edited strings.

⚠ **Open item this exposed, NOT resolved here.** `syllabus.qmd` names
**Google Gemini** the "primary" research assistant, while the .docx says "Your own AI
assistant is the primary in-notebook research partner." **D30 retired Gemini from
student-facing material** in favor of AI-generic voice, so the web page is the stale
side of a direct contradiction in the same policy section. Changing it is outside the
five edits Davi made and needs his ruling.

---

## D63 — Davi's pass on the Week-1 welcome is folded back into its generator (2026-08-23)

The three Week-1 announcements were rewritten as Markdown in `_announcements/`
(Davi opens them in VS Code and pastes into Brightspace), warmed in tone, and
given a standing opening (`Hello everyone,`) and close (`All the best, / Prof.
Moreira`). Davi then edited the welcome and posted his own version. Following the
D62 rule, his text is the instruction and
`scripts/build_brightspace_kit.py::welcome_announcement()` was corrected until it
regenerates his wording exactly. Five edits, all adopted:

1. **The day-one prerequisite drops GenAI Studio.** "sign in to Google and to
   genai.rcac.purdue.edu. If either of those gives you trouble, we will sort it
   out together in class" becomes "sign in to Google." Nothing but Colab is asked
   for before Monday.
2. **The course's one idea is reframed for the welcome.** "AI is your arm and
   your research assistant, not your brain" becomes "AI can be used for
   scientific discovery and research. My goal is to prepare you to use it as your
   best research assistant." The positive capability claim leads; the
   *not your brain* half is not stated in the welcome.
3. **The no-quantitative-background reassurance is cut** ("If you have never done
   quantitative work before, you are in exactly the right place…").
4. **The Expo line is trimmed** to "It is required and graded." The "not a class
   day, so please look at your November schedule early" warning is cut.
5. **Two small ones:** "syllabus before Monday" becomes "before the first class",
   and the "See you Monday, August 24!" line before the sign-off is cut.

Verified: the regenerated `_announcements/01_welcome.md` is text-identical to
Davi's posted version, modulo Markdown emphasis markers that his editor's paste
flattens.

**Scope: the welcome announcement only.** Edit 2 changes how the course's
defining message is phrased *in one announcement*. CLAUDE.md's Project Mission,
the syllabus, the book and the notebooks still carry "AI is your arm and your
research assistant, not your brain", and none of them were touched. Whether the
new framing should propagate is Davi's call, not an inference from this edit.

⚠ **Exposed and UNRESOLVED — the GenAI Studio prerequisite.** Edit 1 removes
`genai.rcac.purdue.edu` from the only place students were told to have it working
before Monday, but other surfaces still require it in Week 1:
`planning/MEETING_SCHEDULE.csv` meeting 1 `student_prep` names it alongside Colab
and the course platform, and meeting 3 (the Friday M1 studio) runs a required
two-pass red team whose second pass is the GenAI Studio Socratic Research Tutor,
with a contingency that already assumes the role may fail to open. Either the
sign-in needs to be asked for somewhere else before Friday, or the M1 studio's
GenAI Studio pass needs to stop being load-bearing in Week 1. Needs Davi's
ruling.

---

## D64 — Davi's pass on the weekly-rhythm announcement (2026-08-23)

The second Week-1 announcement (`_announcements/02_how_the_course_runs.md`,
hand-written and gitignored) was edited and posted. Same rule as D62/D63: his
posted text is the instruction, and the file was rewritten until it matches
exactly (verified text-identical). Four cuts, all adopted:

1. **"Now that we have started,"** dropped from the opening sentence, so the
   announcement does not assume it is read after the first class.
2. **"There is no weekly quiz in this course and there are no weekly
   presentations"** cut from the Friday section. The paragraph now simply asserts
   what Friday IS. Consistent with D58, which retired the quiz — nothing is
   gained by announcing the absence of a thing students were never told about.
3. **The whole "What is due, and when" section cut** — all three bullets
   (milestone due the Sunday after its studio; each chapter's "It is your turn"
   due on the reading date under IYT Practice at 15%; the per-Studio feedback
   survey) and the "one deadline closes your whole week" paragraph. The
   announcement now describes the weekly *rhythm* only; the deadline contract
   lives elsewhere. See the open item below.
4. **The "Most weeks look exactly like this…" closing paragraph cut**, taking
   with it the conference-block and Expo pointers and the line saying milestone
   briefs, rubrics and schedule changes live on Brightspace.

**No rule changed.** D55's Sunday milestone deadlines, D61's IYT Practice at 15%
and D57's participation contract all still govern; this announcement simply stops
restating them.

⚠ **Exposed and UNRESOLVED — where students learn the deadline contract.** Cut 3
removes the only student-facing *announcement* that stated the three recurring
deadlines together. They still exist in `surveys/participation_grading.md`,
`planning/IYT_SUBMISSION_SCHEDULE.md`,
`planning/STUDIO_FEEDBACK_SCHEDULE.md`, `course_config.yaml` and each milestone
brief, and the syllabus carries the weights — but the syllabus is deliberately
generic on participation (D57) and none of those are pushed to students. Cut 4
also removes the only place this announcement told students that briefs and
rubrics live on Brightspace. Whether that is covered by the Brightspace items
themselves, or needs its own announcement, is Davi's call.

---

## D65 — Davi's pass on the SRL slot announcement (2026-08-23)

The third Week-1 announcement (`_announcements/03_srl_slots_and_logistics.md`,
generated by `scripts/build_srl_packet.py`) was edited and posted. Same rule as
D62/D63/D64: his posted text is the instruction, and
`build_announcement()` was corrected until it regenerates his wording
(verified word-for-word identical). Five cuts, all adopted:

1. **Both minute-frame tables lose the "Whose block" column.** They now carry
   Minutes and Section only. The frames themselves are unchanged (D22/D34), and
   who owns which block is still taught in `project/srl/srl_handbook.md`.
2. **The instructor-intervention specifics cut.** "I will step in during your
   session, and I want you to expect it rather than read it as a rescue" stands
   alone; the three examples (flagging a spreading error, seeding a cold call,
   handing an AI failure back to the lead) and "That is the design working, not
   you struggling" are gone.
3. **The "two days ahead" item cut from the logistics list** (4 items to 3). The
   prep-template contents and the "cheapest place to fix a session" framing go
   with it. The DEADLINE itself survives twice in the announcement: "you send me
   a plan two days ahead and I send notes back", and "a prep deadline two days
   before each one".
4. **The handbook item cut from "What to do now"** (3 items to 2), taking the
   links to `srl_handbook.md`, `srl_rubric.md` and `srl_prep_template.md`.
5. **"I am sending their brief separately today, and their preparation script is
   due …" cut**, leaving "First up is <lead>, on <date>."

**No rule, date, weight or rubric row changed.** The 25 slots, the 25%, the nine
rows, the hard cap and the two-days-ahead deadline all stand.

**Why cuts 3 and 4 do not strand anyone.** Every student still receives their own
`per_student/<name>.md` in Week 1 (README: "to each student individually, Week 1,
with the announcement"), which carries the handbook, the rubric and the prep
template, and each `slot_briefs/slot_NN_*.md` carries the template again about a
week before that slot. The announcement is now the *draw plus the shape of the
job*; the working documents travel with the individual messages. That routing
only holds if the per-student files are actually sent alongside the
announcement — the checklist item covers it.

---

## D66 — The course platform is authoritative for due dates; M2, M7, Studio-2 feedback and the SRL lead time move (2026-08-24)

**Ruling (Davi, 2026-08-24).** Where a due date on the course platform disagrees
with the repository, **the platform is correct and the repository is corrected**.
The repository stays the source of truth for the *rules*; the platform is the
source of truth for the *dates students actually see*.

Checking the platform's full 56-item due-date list against the repository turned
up four disagreements. All four resolve toward the platform.

| Item | Repository had | Platform has | Why |
|---|---|---|---|
| **M2** | Sun Sep 6 | **Mon Sep 7, 11:59 PM** | Labor Day: the deadline moves onto the holiday, so the long weekend is work time |
| **M7** | Sun Oct 11 | **Tue Oct 13, 11:59 PM** | October Break: the deadline clears the break rather than landing inside it |
| **Studio 2 feedback** | Sun Sep 6 | **Tue Sep 8, 11:59 PM** | the night before Studio 3 opens, which in that week is a Wednesday |
| **M12 clock** | Fri Nov 6, 5:00 PM | **Fri Nov 6, 2:30 PM** | ten minutes after the Friday class ends (1:30–2:20 p.m., HCRS-1054) |

**The SRL preparation deadline changes with them.** D18 set it at "two days
ahead", which the generators read as *two class days* and which put slot 01 on a
Friday for a Monday lecture. The platform has every SRL submission at **11:59 PM
the calendar day before the lecture**, and that is now the rule: `lecture − 1
day`, with **no class-day snapping** — a Sunday or a holiday is a perfectly good
submission date, because a deadline is not a meeting. Slots 01–03 become Sun Aug
30, Tue Sep 1 and Tue Sep 8, matching the platform exactly.

> **Consequence to watch.** The instructor's review window shrinks from a full
> working day to the morning of the lecture. `instructor_intervention_protocol.md`
> still promises returned notes; that promise is now same-morning.

**Two invariants are deliberately relaxed.** D55's "every milestone is due the
Sunday after its Friday studio" now has two holiday exceptions on top of the
three conference-block weekday pins, and the studio-feedback survey no longer
always closes on the same night as its milestone. Both are stated on the
student-facing surfaces rather than left implicit.

**Mechanics.** `course_config.yaml` carries the M2 and M7 dates directly, each
with the reason; a new `participation.items.studio_feedback.overrides` map
carries Studio 2's date, so `build_participation_schedules.py` computes the
Sunday rule and lets the config override it where the calendar moved. Nothing is
hand-edited in a generated file.

**Also folded here (D62 procedure).** The syllabus `.docx` was newer than its
generator, so Davi's Word pass was diffed out before the builder was ever run
again. Three instructions came back: blank paragraphs between the body blocks
(three of them above *Grading scale* and above *AI POLICY*, one everywhere
else); the embedded schedule header gains **"Section 002, Monday / Wednesday /
Friday, 1:30–2:20 p.m., HCRS-1054"**, matching the standalone schedule; and the
subject-to-change note ends **"The official source of record is the course
Brightspace page."** instead of naming briefs, rubrics and submission times. All
three now come out of `scripts/build_syllabus_docx.py`, verified by regenerating
and diffing to his file: 172 paragraphs against 172, differing only in the four
date/policy changes above. Trailing spaces Word left on a few runs were not
reproduced.

**Still open after this ruling** (reported, not fixed here):

- Every Friday studio row's homework field says **"Submit M*n* tonight
  (11:59 PM)"** while the same row's milestone field says the milestone is due
  the Sunday after. D55 moved the deadline and these strings did not follow.
  Corrected for M2 and M7 because their dates changed; **M5, M6, M8 and the rest
  still say "tonight"** and need Davi's call on whether the Friday submission is
  a real checkpoint or the wording is simply stale.
- The platform carries **three Extra Credit items**; the syllabus describes two.
  *Mid-term Course Evaluation* (Oct 2) has no counterpart in the syllabus text,
  which promises the bonus only for the **final** course evaluation.

---

## D67 — Enrolment rises to 7; the SRL draw gains a remainder policy and locked slots (2026-08-25)

**Context.** Davi supplied a fresh myPurdue classlist on 2026-08-25 showing
**7 students**, not 5: Andrew Jensen and Samantha Rose Yang McCabe joined after
the 2026-08-22 consolidation and after the SRL draw had already been announced
to the class. 25 leadable lectures no longer divide evenly, and
`scripts/assign_srl_slots.py` refused to draw at all in that case.

**Ruling — three rules, all in `assign_srl_slots.py`.**

1. **Lead counts are as even as the roster allows, and the remainder is drawn.**
   With 25 slots and 7 students, `divmod` gives 3 each with 4 left over, so
   **four students lead 4 times and three lead 3 times**. *Which* four is not a
   judgement call: the roster is shuffled with the same seeded RNG and the extra
   leads go to whoever comes out in front, so the remainder is never handed out
   by name, by seniority, or by enrolment date. The four original fairness
   constraints are otherwise unchanged (no consecutive slots, never both
   lectures of one week, a slot in each half of the semester).
2. **An already-announced slot is frozen.** A new `LOCKED` map pins slot → lead
   for any slot the class has already been told about, and the draw honours it.
   Week 2 is days away and its two leads are preparing, so **slot 1 (Erika
   Chiommino, Mon Aug 31) and slot 2 (Aren Dominic Damayo, Wed Sep 2) keep their
   dates**; slots 3–25 were redrawn across the full roster. `--ignore-locks`
   forces a clean draw when no announcement is outstanding.
3. **Uneven lead counts must cost nothing.** Each lead is scored on its own and
   the scores are **averaged** into the 25%, so three sessions and four sessions
   come to the same grade. This is now said in the announcement, the
   implementation guide and the gradebook spec, because an uneven count that
   looks like unequal work is the obvious fairness objection.

**Announcement.** `_announcements/03_srl_slots_and_logistics.md` is regenerated
by `scripts/build_srl_packet.py`, which now detects locked slots and opens with
a repost warning — *the dates have changed, Week 2 did not* — instead of
announcing a first draw. It is a repost, not a new post.

**Propagated.** `course_config.yaml` (`srl.leads_per_student: "3 or 4"`),
`CLAUDE.md`, the GenAI Studio README / setup guide / KB strategy, the
Brightspace kit generator (gradebook spec and checklist), the instructor
implementation guide, `COURSE_MASTER_PLAN.md`, `ASSESSMENT_ARCHITECTURE.md`, the
project-mode and peer-evaluation documents, and the Week-5 peer-defense
contingency in `scripts/schedule_data/part1.py` — with the lead out of the pool,
six students now pair evenly, so the old "one reader unpaired" note is wrong.
Historical records (SOURCE_AUDIT_V2, FINAL_REPORT_V2, DECISIONS D22, the
conversation log) keep "5 students": they document what was true then.

**Consequences Davi still has to rule on.**

- **M12 peer review goes from 4 reviews to 6** per student when everyone works
  individually. The brief now says six. Whether that is the workload he wants
  for one milestone is his call.
- **The roster is incomplete.** The 2026-08-25 source was the registrar
  classlist only, so both new students have no `username`, no `email`, and no
  study-path fields. Their SRL slot briefs render the address as
  `ADDRESS MISSING FROM THE ROSTER`. Re-export Brightspace once the shell is
  active and re-run `build_srl_packet.py`.
- **`sort_key` was renumbered** — the new students sort into positions 1 and 6,
  shifting every earlier index. Nothing outside `_adm/roster/` referenced an
  index, and the draw was regenerated, but an index recorded before 2026-08-25
  is stale.

---

## D68 — Enrolment settles at 6; the roster-change procedure is written down and every draw archived (2026-08-26)

**Context.** A myPurdue classlist Davi supplied on 2026-08-26 shows **6
students**: Grace Elisabeth Kuhlmann has dropped, one day after D67 took the
roster from 5 to 7. Three draws in five days is enough to say the procedure,
not just the outcome, needs to be a repository artifact.

**Ruling.** D67's two rules are confirmed and reused unchanged, which is what
"following the previous orientation" means for any future change:

1. **Week 2 stays locked.** `LOCKED` in `scripts/assign_srl_slots.py` still pins
   slot 1 (Erika Chiommino, Mon Aug 31) and slot 2 (Aren Dominic Damayo, Wed
   Sep 2). Those two were announced in draw 1 and have survived two redraws.
   Slots 3–25 were redrawn from scratch across the six enrolled students.
2. **The remainder is drawn, and costs nothing.** 25 slots over 6 students is 4
   each with 1 over, so **one student leads 5 times and five lead 4 times**, and
   which one was drawn with the rest of the assignment. Leads are averaged into
   the 25%, so 4 and 5 come to the same grade.

**The draw (seed 464).** Sami Stutler carries the extra lead. Erika, Aren,
Nediva, Samantha and Andrew lead four times each.

**New: `_adm/roster/ROSTER_CHANGE_RUNBOOK.md`.** The full procedure — archive
first, edit the roster and renumber `sort_key`, redraw, delete stale packet
files before rebuilding, regenerate the four dependent builders, archive the new
state, verify — plus the table of every file that carries the class size in
prose and therefore needs a hand edit. Historical documents are listed as
explicitly out of scope: they record what was true then.

**New: `_adm/roster/archive/`.** One directory per generation of the roster,
each holding the roster CSV, the SRL assignment, and the announcement that went
with it. This exists because draw 1 was overwritten before anyone thought to
keep it and had to be reconstructed from the announcement text; the recovered
copy is filed as `2026-08-22_5-students/` and marked partial. The archive is the
only record of what a student was told before a redraw.

**Announcement.** Regenerated as a repost. Its redraw notice is now neutral
about direction — "the class list moved", not "the class grew" — because a drop
reads as badly as an addition when the wording assumes growth. Singular
agreement fixed for the one-student case ("one of you leads five times").

**Propagated 7 → 6** across the same surfaces D67 named, with two that are not
simple substitutions:

- **M12 peer review** is 5 reviews per student, not 6 (it was 4 at n=5).
- **Week-5 peer defense** returns to an odd pool. D67 had recorded that six
  students pair evenly with the lead out; at n=6 five remain, one reader is
  unpaired, and the SRL takes the spare — the original note, restored.

**Still open.** Andrew Jensen and Samantha Rose Yang McCabe remain unprofiled
and have no `username` or `email`; their slot briefs still render
`ADDRESS MISSING FROM THE ROSTER`. Grace was also the course's only
clinical/behavioral student, so all four profiled students are now in
quantitative or engineering degrees — the "no quantitative background assumed"
floor now rests entirely on the two unprofiled students.

---

## D69 — Two required mentor meetings, imported from QM 47400 and carried on the ✚ (2026-08-27)

**Ruling.** Every student meets the instructor **at least twice**, on QM 47400's
own instructor-meeting calendar. The requirement is folded into four existing
milestones through the `✚` course-addition mechanism, so **no milestone ID is
created** and the chain stays **M1–M16** (D54).

**Why QM 47400's dates.** Davi teaches both courses this term and asked for the
HONR requirement to sit on similar dates. QM 47400 runs a two-round cycle in
which each round is **requested** in one milestone and **confirmed** in a later
one, with a separate TA leg and instructor leg. HONR 46400 has no TA, so the TA
leg is dropped and the instructor legs map one-to-one:

| Round | Meeting window | Requested at | Confirmed at | QM 47400 counterparts |
|---|---|---|---|---|
| Round 01 | Mon Oct 5 – Sun Oct 11 | **M4** (due Sun Sep 20) | **M7** (due Tue Oct 13) | M00 (Sep 20) → M04 (Oct 11) |
| Round 02 | Mon Nov 2 – Sat Nov 7 | **M8** (due Sun Oct 18) | **M14** (due Sun Nov 15) | M07 (Oct 18) → M13 (Nov 15) |

Three of the four HONR due dates fall on the **same day** as their QM 47400
counterpart; M7 differs only because D66 moved it off the Sunday for October
Break. Both meeting windows land in ordinary in-person weeks, and Round 02
closes the day before the terminal poster lock on Sun Nov 8.

**Why the ✚ rule is not widened.** `milestone_course_additions.yml` reserves the
schedule plus for what the Undergraduate Research Expo itself requires and the
Book Milestone does not carry. The mentor meetings pass that test rather than
bending it: the Expo application names a **faculty mentor of record**, and an
application whose mentor has never discussed the project does not stand. **M4
and M8 regain the mark** (M4's came off in the 2026-08-23 audit) and gain their
first "What this course adds" sections; **M7 and M14** append a confirmation
section to the ones they already had.

**Where the dates live.** `course_config.yaml mentor_meetings:` is the source of
truth. The milestone PDFs reject calendar dates by design, so they say "the
window your course platform posts"; the dated windows are published in the four
briefs, in `final_project_grading_and_project_modes.md`, and on Brightspace.

**Grading.** Both the request and the confirmation are collected inside their
milestone, so they score under **Milestone Deliverables**. No new grade
category, no change to any weight. An approved group sends at least one member
to each meeting, and it need not be the same member at both rounds.

**Files changed.** `course_config.yaml` (new `mentor_meetings:`),
`_research_project/milestone_course_additions.yml` (M04/M07/M08/M14 + the
amended header rule), the four briefs `milestone_04`, `milestone_07`,
`milestone_08`, `milestone_14` (submission row + dated section) and their PDFs,
`final_project_grading_and_project_modes.md`, `planning/PROJECT_MILESTONES.md`,
`schedule.qmd` (M4 and M8 now carry ✚), and the regenerated Brightspace kit.

**Open.** Brightspace itself is not updated: the four assignment descriptions
need the new PDFs uploaded, and there is no separate Brightspace item for a
meeting, by design. Under D66 the platform wins on dates, so if Davi publishes a
different window there, `course_config.yaml mentor_meetings:` is corrected to
match rather than the reverse.

---

## D71 — A same-size roster swap, and what it reveals about the draw (2026-08-28)

> **Renumbered 2026-08-28.** This was filed as D69, a number already taken by the
> mentor-meetings ruling above (2026-08-27, pushed in `1759284` before this
> session began). Nothing outside this file referenced the roster-swap decision,
> so it moves to the next free number rather than the mentor-meetings ruling,
> which `course_config.yaml`, `PROJECT_MILESTONES.md` and
> `milestone_course_additions.yml` already cite as D69.

**Context.** A fourth myPurdue classlist, two days after D68: **Samantha Rose
Yang McCabe is gone and Ishita Trivedi (036613336, Web Registered, Senior 105+)
is new.** The class size is unchanged at **6**, so this is a swap rather than a
resize — the first roster change that touches no count anywhere in the
repository.

**Ruling.** D67/D68's rules applied unchanged, exactly as
`_adm/roster/ROSTER_CHANGE_RUNBOOK.md` specifies. Week 2 stays locked — slot 1
(Erika Chiommino, Mon Aug 31) and slot 2 (Aren Dominic Damayo, Wed Sep 2) have
now survived three redraws. Sami Stutler again carries the fifth lead; the other
five lead four times each.

**The finding worth recording: a same-size swap barely moves the draw.** The
assignment is a deterministic function of (seed, n, constraints). When `n` does
not change, the slot → roster-*position* mapping is byte-identical and only the
students whose `sort_key` shifted get new dates. Trivedi sorts in at position 4,
ahead of Akand and Stutler, so **only Nediva Akand's dates moved**; Jensen,
Damayo, Chiommino and Stutler keep theirs exactly.

This is a desirable property — the fewest students possible have to rewrite
their calendars — but it has a failure mode. Four of six students will see an
announcement headed "the dates have changed" and find their own dates unchanged,
which reads as a redraw that never happened. Whenever a redraw leaves most of
the class untouched, say so in the covering message rather than letting the
generated announcement carry it alone. The runbook now records both halves.

**Scope.** Roster CSV, the draw, the packet and the four dependent builders were
regenerated; **no tracked file changed**, because no count moved. The archive
gains `2026-08-28_6-students/` and the runbook's draw-history table gains a
fourth row and a `Change` column.

**Still open, unchanged from D68.** Andrew Jensen and Ishita Trivedi are
unprofiled and have no `username` or `email`, so their slot briefs still render
`ADDRESS MISSING FROM THE ROSTER`. The course's only clinical/behavioral student
left with Kuhlmann; the "no quantitative background assumed" floor still rests
on the two unprofiled students.

---

## D70

**The reorder-staleness pass, the Studio 1 pre-ledger exception, and companion
renumbering** (2026-08-27/28)

**Context.** The book is WRITTEN in one order and READ in another. D45 ("the
flip") moved the curiosity chapter from position 5 to position 1; D50 reshuffled
the communicating chapters. Filenames kept their authoring-time numbers and
hand-written cross-references were never re-checked. The trigger was a student
report: Chapter 1's "It is your turn" step 8 told a week-one reader to log in an
"AI Research Ledger" and verify with "a named method from the Verification
Guide" — neither taught until Chapter 2 or later, in a chapter whose own body
says twice that the ledger does not exist yet.

**Ruling 1 — the Studio 1 pre-ledger exception (amends D21).** The AI Research
Ledger is TAUGHT in the book's Chapter 2. Everything a reader meets before it
may NOT name the ledger, "a named method", or the Verification Guide as
instruments already in hand. Chapter 1 keeps a plain **exchange log** — one line
per AI activity (task · tool · what you kept · how you checked) — and Chapter 2
opens the ledger by backfilling every one of those lines as a retrospective row.
An open forward-pointer is fine; a silent assumption is a defect. This is a
BOOK-position rule only: the course notebooks' 📒 ledger row is untouched, and
D21's "missing ledger entry scores Craft 0" still governs deliverables.

The exception is enforced in three places, not just prose: `build_book_notebooks.py`
carries `*_pre_ledger` variants of the how-to item, response cell, rubric standing
row, and closing cell, selected when `n == 1`; `build_station_pages.py` carries
`ledger_name`, applied in BOTH `milestone_page()` and `workbook()`.

**Ruling 2 — companions are renumbered to DISPLAY order.** All 39 stale
companions moved to their current reading position in all three editions, with
PT/ES badge URLs repointed (identity only — no translated prose touched, D36
freeze intact, logged as TRANSLATION_BACKLOG entry 21). This is permitted: the
A10 identity gate covers `id` and `url_path`, never `companion`. Note the known
cost — display-order names go stale again on the next reorder. Semantic
(unnumbered) names were considered and rejected in favour of tab-number parity
with the chapter heading.

**Ruling 3 — generated station pages now say so.** `book/studios/*.qmd` (12
openers + 12 milestone chapters) are generated from `planning/BOOK_STATIONS.yml`
but carried no banner, so they read as hand-editable. Every one now opens with a
GENERATED FILE — DO NOT EDIT block naming its sources. Edit the YAML, never the
page.

**What was fixed.** 14 hand-written cross-references across 9 chapters (five of
them "a later chapter teaches you X" pointers that now aim backwards, because
the uncertainty lesson sits at position 11); the Chapter 1 step-8 rewrite;
Chapter 2's ledger import, which took a singular "receipt" and only the
brainstorm, silently dropping three of four Studio 1 AI activities; milestone
requests naming a "responsibility statement" the book only teaches as an
OWNERSHIP statement, plus four instruments named as taught that no lesson
teaches ("red-flag screen", "cold pilot", "the audit", "analysis and claim
ledgers"); Studio 11's capsule parts, which contradicted Chapter 37 in both
directions; and five COURSE_LAB_NOTES entries naming nb11/nb12 where D50 moved
Studios 11-12 to nb15/nb16.

**Reviewed by Codex** (gpt-5.6-sol, max effort): 12 of 14 cross-reference fixes
sound, 1 FALSE, 1 imprecise. The false one is worth recording — a "fix" of mine
asserted the book "does not equip you" to make a cutoff decision, when Chapter 12
teaches Power and defines a statistical test. Codex also caught that an AI run
was labelled peer reasoning, which the Verification Guide defines as
pressure-testing by a second HUMAN. Verdict archived at
`~/.claude/codex-reviews/2026F_evidence_driven_research_purdue_HONR464/2026-08-27_reorder-staleness-and-step8/`.

**Deliberately NOT done, and still open for the author.** Four milestone titles
narrower than their artifacts (M1, M5, M8, M9); the "Lesson N" vs "Chapter N"
register (the studios use "Lesson N" consistently and correctly, since those
labels are generated from the manifest and followed the reorder automatically —
only hand-written prose rotted); and three milestones that never collect
something a lesson produces (M3's gap sentence, M4's AI boundary and governance
decisions, M9's note assembly). The last group changes what students are graded
on, so it is the instructor's call.

**Standing lesson.** Generated labels survived two reorders; hand-written
ordinals did not. Prefer naming a lesson's topic over its number in running
prose.


---

## D72 — The course says, once, how a Colab notebook becomes the PDF it collects (2026-08-28)

**The gap.** Every milestone collects `lastname_mNN.pdf`. Every student's work
lives in a Colab notebook. Colab has no export-to-PDF button, and until today
**no surface in this repository told a student how to bridge the two.** The only
mention anywhere was five words inside the IYT Brightspace paragraph
(`File → Print → Save as PDF`), with none of the preparation that makes it work.

**Why the preparation matters more than the menu path.** Printing captures what
is rendered. An unrun cell, a collapsed section, and a scrolling or truncated
output all print empty or clipped, so a student who did the analysis can hand in
a document that looks half finished. That failure is silent at the student's end
and indistinguishable, at the grader's end, from work not done.

**Ruling.** The routine is authored **once**, in `scripts/submission_pdf_howto.py`,
and projected onto two surfaces that can therefore never disagree:

1. **Every milestone PDF** closes with `## Making the PDF you hand in`
   (`scripts/build_handout_pdfs.py`), and the "What to submit" block opens with a
   one-line pointer to it.
2. **Every milestone brief** carries the same section inside a
   `<!-- submission-pdf-howto:begin/end -->` marker pair, injected by
   `scripts/build_milestone_anchors.py`, whose `--check` mode is already a CI
   gate, so the two surfaces stay in step automatically.

The IYT Brightspace paragraph (`scripts/build_participation_schedules.py`) gains
the two load-bearing steps in one clause: run all, expand collapsed sections.

**Content decisions.** Four preparation steps, the print dialog with **Background
graphics** on, landscape or reduced scale for wide tables, and a
verify-the-PDF-before-you-upload step that is deliberately framed as the same
habit the course applies to every other artifact. It also names one route NOT to
take: `jupyter nbconvert --to pdf`, which an AI assistant will confidently
recommend, needs a large LaTeX install inside Colab and then drops the symbols
and emoji these notebooks are full of. Warning about it is itself a worked
instance of the course's rule, so it is stated rather than left out.

**Constraints kept.** The text carries no em dashes, no calendar dates, no clock
times and no semester labels, so it passes the handout scanner unchanged and is
reusable in any future edition.

---

## D73 — Two defects found in commits that landed today, both fixed (2026-08-28)

Found while rebuilding the milestone PDFs; neither was caused by D72.

**1. Every milestone PDF announced the wrong Book Milestone title.** D70 put a
`# GENERATED FILE - DO NOT EDIT.` comment inside the YAML front matter of all 24
generated studio pages. `_title_of()` in `scripts/milestone_map.py` searched for
the page's H1 with `^# (.+)$` over the whole file, and a YAML comment opens with
the same two characters a markdown H1 does. Result: all sixteen PDFs read
*"This milestone presents Book Milestone 1: GENERATED FILE - DO NOT EDIT."*
Fixed by stripping leading front matter before the H1 search, which is what the
neighbouring `book_page()` already did. The other three H1 extractors read files
that have no front matter and are unaffected.

**2. Duplicate D69.** The roster-swap decision (2026-08-28) reused the number the
mentor-meetings ruling took on 2026-08-27. Nothing outside `DECISIONS.md`
referenced the roster swap, while three files already cite the mentor meetings as
D69, so the roster swap was renumbered **D71** with a note in place.

**Standing lesson.** A generated banner is content to every regex that reads the
file. Adding one to a generated page means checking every consumer that parses
that page, not only the ones that render it.

---

## D74 — The Student Research Lead becomes the Lab Meeting, and the lecture notebook becomes a collected completion contract (2026-08-31)

**Origin.** Davi reported that the students were afraid of leading the sessions,
and proposed retiring the SRL role and collecting the lecture notebooks instead.
Two independent design passes (Claude Code, and Codex `gpt-5.6-sol` at effort
`max`, read-only) converged on the same verdict about the straight swap and on
the same diagnosis of the fear; the memo is at
`_adm/codex_collab/2026-08-30_srl-redesign/codex_output.md`. Davi chose the Lab
Meeting model and ruled the weights himself.

**Ruling 1 — the class format.** Every Mon/Wed lecture from Week 2 opens with a
**ten-minute lab meeting**. One student is that lecture's **reporter**: seven
minutes on a decision from **their own project** and the evidence behind it,
then three minutes of questions from the room. The reporter does **not** teach
the lecture's concept. **The instructor leads from minute 10** and owns
accuracy, the AI tooling and the clock.

Why this shape: the anxiety was design-caused, and its largest source was being
graded on teaching unfamiliar quantitative content to peers. A reporter is the
only person in the room who has been inside their own project, so that source is
removed rather than softened. It also rehearses the exact performance the Expo
and the poster presentation grade in November.

**Ruling 2 — the fifty-minute frames.** Both MW frames still sum to 50.

| Day | Was | Now |
|---|---|---|
| Monday | 9 / 22 / 12 / 7 | **10 / 21 / 12 / 7** |
| Wednesday | 7 / 23 / 12 / 8 | **10 / 20 / 12 / 8** |

The lab meeting takes the opener; the 🧩 Research Puzzle folds into the front of
the investigation block and is now **run by the instructor**. Section boundaries
3 and 4 are unchanged (31–43 / 43–50 Monday, 30–42 / 42–50 Wednesday), so D22's
and D34's later-block rulings stand untouched. Friday's 5 / 40 / 5 studio frame
(D58) is not affected.

**Ruling 3 — the grade.** The **25% Student Research Lead category is retired**,
and the live nine-row rubric is **not applied this edition**. In its place:

| Category | Was | Now |
|---|---:|---:|
| Attendance | 1 | 1 |
| Participation | 9 | 9 |
| IYT Practice | 15 | 15 |
| Student Research Lead | 25 | — |
| **Lecture Notebooks** | — | **20** |
| Final Project | 50 | **55** |
| **Total** | 100 | **100** |

**Lecture Notebooks (20%)** is the course's **third undivided completion
contract**, with the same mechanics as participation and IYT Practice:

- **one submission per week per student**, the notebook `nbNN` worked in class;
- due **11:59 PM on the Sunday that ends the studio week** (Week 16 closes Fri
  Dec 11, the last class day);
- graded on **completion only** — worked through and handed in, never on whether
  the answers came out right, and never on how the live report went;
- credit `1.0` on time / `0.5` within seven days / `0` otherwise;
- `N = 16`, `d = ⌈0.10 × 16⌉ = 2`;
- `lecture notebook points = 20.0 × (sum of the highest 14 credits) / 14`.

It is **not participation** and never carries participation's ±0.9 contribution
adjustment. D57's ban stands in its amended form: lecture-notebook completion may
never be reintroduced **as a participation item**.

**Ruling 4 — the freed 5 points go to the milestones.** `1 + 9 + 15 + 20 = 45`,
so the remaining 5 are forced inside the Final Project. **Milestone Deliverables
rises from 15 to 20 course points** and the **Final Project rises from 50% to
55%**. This is the **seventh documented deviation** from D53's verbatim adoption
of QM 47400's Final Project text: the project-share column no longer reads
30/20/10/20/20, and because `20 / 55` does not terminate, the student-facing
syllabus now prints **course percentages** (20 / 10 / 5 / 10 / 10 of the final
grade) instead of project shares. `course_config.yaml` keeps the exact shares
(36.37 / 18.18 / 9.09 / 18.18 / 18.18, summing to 100.00) as the machine record.
No component was renamed, and no scoring rule inside a component changed.

**Ruling 5 — nothing is deleted.** Exactly as D58 kept the quiz banks after
retiring the quiz category, D74 keeps every SRL artefact on disk for a future
edition: all of `project/srl/` (handbook, rubric, Socratic question bank, AI
integration guide, prep template, peer feedback form, submission instructions,
absent-lead and instructor-intervention protocols), `scripts/assign_srl_slots.py`
and `scripts/build_srl_packet.py`. **Never delete an SRL file or an SRL script.**
What is retired is the grade category and the live role, never the material. The
per-lecture **questions guide is kept in full** and re-owned to the instructor.

**Ruling 6 — the draw carries over unchanged.** 25 slots over 6 students is still
`4/4/4/4/4/5`; the D69/D71 random assignment now names each lecture's **reporter**
instead of its lead. No re-draw, and no new fairness argument.

**Notebook cell changes.** `### 🎤 SRL Lead Brief` →
`### 📣 Lab Meeting: Today's Reporter` (the run of show, the AI trap and the
checkpoints are all retained, re-owned to the instructor); the injected
`### 🎤 My Lead Plan` → `### 📣 My Report Plan` (lines 1–4 for the reporter, line
5 for everyone else, so the whole room arrives with a question);
`### 🎤 Lead's Questions` → `### 🔎 Questions to Keep You Thinking`, **every
question verbatim**; the 🧩 Research Puzzle keeps its body and changes only who
opens it. `course_config.yaml`'s `srl:` block became `lab_meeting:`.

**A carried-forward D62 obligation, discharged here.** The syllabus `.docx`
(2026-08-25 15:19) was newer than its generator, so it held three unrecorded Word
edits by Davi. They were captured before anything regenerated and folded into
`scripts/build_syllabus_docx.py`: the blank-paragraph run above **Grading scale:**
and above **AI POLICY:** tightened from 3 to 1, and the embedded schedule header
gained a blank paragraph either side of its details line with the meeting pattern
abbreviated to **MWF** (propagated to `scripts/build_schedule_docx.py`, which
carries the identical sentence). The regenerated document was verified
text-identical to his file *before* any D74 content was applied.

**⚠ Left open.** D54's unresolved question is now sharper: with SRL retired, the
individual oral **Evidence Defense** still carries no grade weight, and the only
graded live performance left in the course is the M15 Expo presentation, worth
30% of a 10-point component — **3 course points**. Davi has not ruled on whether
the defense should stay ungraded practice, gain weight, or be retired.

---

## D74a — Week 1's notebook cannot be due before the rule existed (2026-08-31)

Found by Codex (`gpt-5.6-sol`, effort `max`, read-only) reviewing the D74
commit; the review is at
`~/.claude/codex-reviews/HONR464/2026-08-31_d74_review.md`.

**The defect.** D74 was ruled on **Mon Aug 31**, but its Sunday rule computed
Week 1's notebook as due **Sun Aug 30** — a date already in the past. Under the
published `1.0 / 0.5 / 0` credit rule every student would have started the
contract at half credit, or spent one of their two automatic drops, on an
assignment that did not exist when it came due.

**Ruling.** **Week 1's notebook is due Fri Sep 4, 2026, 11:59 PM.** Nothing in
this course is ever collected retroactively. The date is carried by
`course_config.yaml lecture_notebooks.items.weekly_lecture_notebook.overrides`,
the same D66 mechanism the studio-feedback survey uses, so the generator derives
it rather than being hand-corrected. `N` stays 16 and `d` stays 2.

**Four contract defects fixed with it,** all found in the same review:

1. **The assignment asked for a cell that does not exist.** The generated
   instruction required the 📣 My Report Plan cell in every notebook, but
   `nbbuild.py`'s `FRAME_EXEMPT = {1, 14}` deliberately gives nb01 and nb14
   none. The instruction now says "wherever the notebook has one" and names the
   two exemptions.
2. **The upload contract had two answers.** The schedule and the participation
   contract accepted `.ipynb` or PDF while the gradebook demanded PDF, and the
   filename rule told students to name a PDF `.ipynb`. Either format is
   accepted, and the extension must match the file actually uploaded.
3. **A false holiday rule.** The contract claimed holiday weeks shift the
   notebook date. No holiday override exists. Only Week 1 (this ruling) and
   Week 16 (Fri Dec 11) move; every other week takes its own Sunday.
4. **"One deadline rather than three" was inaccurate.** The notebook, milestone
   and studio survey are three separate submissions sharing one cutoff on nine
   Sundays. The wording now says so.

**Completion is checked, not judged.** At 20% the word "completion" was carrying
too much weight, so it is now defined observably: the file opens, the required
cells hold a genuine attempt rather than shipped placeholder text, the ledger
rows are present, and the words are the student's own. Correctness,
sophistication, prose quality, whether the code ran and whether a conclusion was
right have **no** effect on the credit.

**One student-facing sentence withdrawn.** The 📣 My Report Plan cell said "there
is no answer here you can get wrong." It was meant to defuse the anxiety D74
exists to remove, but in a course built on verifying claims it reads as
permission not to check. Replaced with: "You are not responsible for teaching
unfamiliar content: bring your current best account, name its uncertainty, and
let the room test it. The report is ungraded."

**A release lesson, recorded as a standing rule.** D74's generators were correct
while their *outputs* were stale: `_adm/roster/srl_packet/` and
`_announcements/03_srl_slots_and_logistics.md` still described a graded 25% SRL
role after the ruling landed, because both are gitignored and no `git status`
ever warned. **A cross-cutting ruling is not deployed until every ignored and
private generated output has been rebuilt and re-read for retired terminology.**

**⚠ Referred to Davi, not decided here.** Codex raised three design questions
that are his calls, not defects: (a) move the notebook to Thursday and the
survey to Friday, leaving the milestone alone on Sunday; (b) split the 10-point
Instructor/TA Evaluation into 5 for the M13 poster and 5 for the individual
Evidence Defense, which would give the oral outcome direct graded evidence
without disturbing any D74 top-level weight; (c) finish propagating D54, whose
"Instructor/TA Evaluation is 100% the M13 poster" rule is still contradicted by
`project/final_dossier/evidence_defense_protocol.md` and by `syllabus.qmd`.

---

## D75 — The lab meeting loses its reporter: an open round, nothing assigned (2026-08-31)

**Ruling.** The lab meeting **stays** as the opening moment of every Mon/Wed
lecture from Week 2, ten minutes, exactly where D74 put it. What changes is
everything about how it is populated:

- **No reporter is assigned.** Nobody is designated to present, on any lecture.
- **No slot draw.** The D69/D71 assignment is **withdrawn** for this edition.
- **No assigned question or request.** Nothing of the form "lines 1 to 4 if the
  slot is yours, line 5 if it is not." The room is asked nothing in advance.
- **No preparation.** Nothing about the lab meeting is prepared before class, by
  anyone.
- **The 📣 My Report Plan cell is removed** from every notebook.

What it is instead: **the instructor asks the room how the projects are going**,
and the room answers. What was decided since last time, what the evidence looks
like, where somebody is stuck. From minute 10 the instructor leads the lesson, as
D74 already ruled.

**Why.** D74 removed the fear of teaching unfamiliar content but kept a
designated, dated, individually-owned slot with a preparation cell attached. That
is still a performance with your name on a calendar. Davi asked for the moment
without the assignment. An open round has no slot to dread, needs no draw, no
packet, no announcement and no swap rule, and it reaches every student every
lecture instead of one student every fourth lecture.

**Nothing else about D74 moves.** The Mon 10/21/12/7 and Wed 10/20/12/8 frames
stand, both still summing to 50, and section boundaries 3 and 4 remain untouched,
so every D22 and D34 ruling survives. The weight table is unchanged:
**attendance 1 · participation 9 · IYT Practice 15 · Lecture Notebooks 20 · Final
Project 55 = 100**. The Lecture Notebooks completion contract is unchanged in
every number — `N = 16`, `d = 2`,
`20.0 × (sum of the highest 14 credits) / 14`, the Sunday rule, D74a's Fri Sep 4
Week-1 override and the Fri Dec 11 Week-16 close. Only its *content* list changes:
it no longer names any lab-meeting cell, because there no longer is one.

**Notebook cells.** `### 📣 Lab Meeting: Today's Reporter` → **`### 📣 Lab
Meeting`**, carrying one fixed stanza that states plainly that nobody is assigned
and nothing is prepared. The injected `### 📣 My Report Plan` cell is gone. The
🧩 Research Puzzle and the 🔎 Questions to Keep You Thinking guide are untouched.

**Ruling — delete nothing, again.** As under D74 and D58 before it, retirement
never means deletion. Kept on disk, unapplied: all of `project/srl/`,
`scripts/assign_srl_slots.py`, `scripts/build_srl_packet.py`, the drawn roster in
`_adm/roster/`, and `nbbuild.py`'s `REPORT_PLAN` constant, which is now gated by
`INJECT_REPORT_PLAN = False`. Setting that flag back to `True` and restoring the
draw is the whole cost of reinstating the reporter model in a future edition.

**⚠ Action for Davi, outside the repository.** If the Week-1 announcement
`_announcements/03_srl_slots_and_logistics.md` was already posted, students have
been told they hold slots on named dates. **Those slots are withdrawn and they
need to hear it**, in a short follow-up announcement: the lab meeting stays, no
one is assigned, nothing is prepared, and nothing about it is graded. The
repository cannot do this; the platform is where students actually read.

**Open, unchanged from D74a.** Codex's three referred questions still stand:
moving the notebook off Sunday, splitting the 10-point Instructor/TA Evaluation
between the M13 poster and the Evidence Defense, and finishing the D54
propagation. D75 touches none of them.

---

## D76 — The roster settles at four, and the group rule follows it down (2026-08-31)

**Fact.** A myPurdue classlist Davi supplied in session shows **four** students:
Andrew Jensen, Aren Dominic Manzo Damayo, Ishita Trivedi, Sami B Stutler.
**Erika Chiommino** and **Nediva Akand** are off the list. No drop date or reason
was given for either. The roster CSV was cut to four rows and `sort_key`
renumbered 1–4; both sides are archived under `_adm/roster/archive/`.

This is the fifth roster movement in ten days: 5 → 7 → 6 → 6 → **4**. Cap 15,
eleven seats open. `course.enrollment` is now **4**; any surface still reading 5
or 6 is stale.

**No re-draw, because there is no draw.** D75 withdrew the lab-meeting reporter
assignment hours earlier the same day, so the half of
`_adm/roster/ROSTER_CHANGE_RUNBOOK.md` that redraws slots and rebuilds the packet
did not run and must not run. The runbook now says so at the top. The drawn
assignment, the packet and `_announcements/03_srl_slots_and_logistics.md` are
retired in place with ⛔ banners and are **doubly stale** — they encode the
withdrawn model *and* a six-student roster that names both departed students,
Chiommino on the Week-2 Monday. Nothing was deleted (D75, D74 Ruling 5, D58).

**Ruling — at n = 4, an approved group may be two, never three.** This is not a
new policy, it is D52's existing condition applied to the new roster. D52 permits
a group only when at least three active projects remain and a Peer Evaluation
assignment is feasible. At four students a group of three leaves 3 + 1 = **two**
active projects, below `minimum_active_projects_for_peer_review: 3`; a group of
two leaves three and clears it. `course_config.yaml` therefore reads
`maximum_group_size: 2`, and every surface carrying the group-approval sentence
was changed from "one group of two or three" to "one group of two".
`maximum_approved_groups: 1` and `individual_project_peer_evaluators: 2` are
unchanged — at n = 4 a solo researcher is rated by two of the other three.

**Consequences that are arithmetic, not policy:**

- **M12 peer review is 3 reviews** per student when everyone works individually
  (6 at n = 7, 5 at n = 6, 4 at n = 5). `milestone_12_peer_review.md` updated.
  Its "at least two other live projects" floor still holds.
- **Peer defense pairs evenly for the first time this term.** Under D75 the whole
  room is in the pool, so four students make **two pairs** with nobody spare. The
  Week-5 contingency note in `scripts/schedule_data/part1.py` was corrected from
  "six students make three pairs".
- No weight, deadline, formula, or completion contract moved. Attendance 1 ·
  Participation 9 · IYT Practice 15 · Lecture Notebooks 20 · Final Project 55.
  The three N/d pairs are fixed by the calendar, not the roster, so participation
  (N = 14, d = 2), IYT (N = 35, d = 4) and lecture notebooks (N = 16, d = 2) are
  all untouched.

**Propagated to:** `course_config.yaml`, `CLAUDE.md`, `FABLE_BUILD_PROMPT.md`,
`genai_studio/{README,instructor_setup_guide ×2,knowledge_base_strategy}.md`,
`planning/{COURSE_MASTER_PLAN ×2,ASSESSMENT_ARCHITECTURE ×2,PROJECT_MILESTONES,COURSE_DESCRIPTION_ALIGNMENT}.md`,
`_research_project/2026Fall/{final_project_grading_and_project_modes,milestone_12_peer_review}.md`,
`project/final_dossier/peer_evaluation_instrument.md`,
`_project_docs/INSTRUCTOR_IMPLEMENTATION_GUIDE.md ×2`,
`scripts/{build_brightspace_kit,schedule_data/part1}.py`.

**Deliberately NOT changed — historical records keep their number:** the D69/D71
draw passages in `COURSE_MASTER_PLAN.md` and `ASSESSMENT_ARCHITECTURE.md` (both
already marked retired by D75), `SRL_GRADEBOOK_LABELS` in
`build_brightspace_kit.py` (a label for a category not created this edition), the
docstring in `assign_srl_slots.py`, and every version-history entry in `CLAUDE.md`
and `DECISIONS.md`. They document what was true then.

**⚠ Two things the repository cannot close.**

1. **Students must be told the Student Research Lead is gone**, and the Brightspace
   `NN_studio_lec_NN_srl` preparation items and the SRL grade category removed.
   Draft ready at `_announcements/2026-08-31_srl_retired.md`.
   `_announcements/02_how_the_course_runs.md` still describes the role in two
   places and `2026-08-24_important_dates_upcoming.md` still lists its deadlines.
2. **Half the class is unprofiled.** Jensen and Trivedi have no `email`,
   `username`, or study-path fields on record, because both arrived via registrar
   screenshots. At n = 4 that is two of four students, and there is no address on
   file for either. A Brightspace re-export plus their myPurdue study paths closes
   it.

**Composition note.** Both Applied Physics students were Chiommino and Akand.
The standing worry recorded since 2026-08-26 — that the room had become uniformly
quantitative and the notebooks' no-background floor was set too low — has lost its
evidence. What remains is one accountant, one aerospace engineer, and two students
nobody has profiled. Profile them before concluding anything about the ceiling.

---

## D77

**Twelve studio lecture decks, generated from the book (2026-08-31).**

**Ruling.** The course gains a fourth published artifact: **one revealjs lecture
deck per studio**, twelve in all, at `lecture_slides/studioNN.qmd` and published
at `<site>/lecture_slides/studioNN.html`. Studio *n* is Week *n* for n = 1..10;
Studios 11 and 12 are Weeks 15 and 16 (D50). Weeks 11 to 14 are the conference
block and carry no deck.

**A deck is a GENERATED VIEW of EDR|AI, never a parallel document.** This is the
book-first loop (D20) applied to a third artifact, on the same terms as the
companion notebooks (D25): the book is edited, and the deck follows. Nothing on
a deck is retyped from a chapter.

Each deck runs its studio's own arc, all of it read out of the book at build
time by `scripts/slide_parts.py`:

1. the studio opener's promise, its opening move, and the milestone ahead;
2. then, per chapter: a divider carrying the chapter's own "decision on the
   table", the `> **The research decision.**` thesis verbatim, a key-terms card
   harvested from the chapter's bold-term definitions, its argument, its figures
   and mermaid diagrams and worked-example code, its AI failure case, its
   "Do not delegate" rule verbatim, and its "It is your turn" steps;
3. then the milestone chapter: what it produces, what you bring, the practice,
   the four rails at that milestone, and the version rule;
4. and the one rule, on every deck's last slide.

**The editorial overlay.** Book prose does not fit on a slide unchanged, so each
chapter carries a slide plan at `planning/BOOK_SLIDE_PLANS/<lesson-id>.yml`:
per book section, the slides to cut it into, each with a headline, a few short
lines, and the speaker note the instructor teaches from. A plan is keyed by the
lesson's **immutable id**, never its number or filename (BOOK_ARCHITECTURE
schema 1.0). All 40 chapters have one, authored and adversarially verified
against their chapters. The overlay is OPTIONAL by design: a section with no
plan falls back to a mechanical rendering, so a deck is always complete.

**How the promise is kept.** A plan records the `source_sha256` of the chapter
it was written against. `scripts/validate_slide_sync.py` fails when a deck on
disk differs from a fresh build, when a plan's digest no longer matches its
chapter (STALE — the chapter moved and the plan must be revisited), when a plan
names a heading, figure, or code block the chapter does not have, when it cites
a key absent from `book/references.bib`, or when it breaks the student-facing
voice rules. It is a CI gate and a PostToolUse hook on `book/**/*.qmd`.

**Schedule.** A **Slides** column joins the schedule table, one `Deck` link per
row, ninth of nine columns. Two consequences, both deliberate:

- Deck paths are FLAT and SHORT (`lecture_slides/studio01.html`). The rendered
  schedule page is held to a 65,535-character ceiling and had 2,631 characters
  of margin; a folder-per-deck path would have breached it.
- The `data.zip` link left the Notebook column, where it repeated on all 43 rows
  for a single file, and is stated once in the footer under the table. Margin
  after both changes: 2,165 characters.

**What does NOT change.** The **Lecture Notebooks 20%** contract (D74) is
untouched: the notebooks are still the collected weekly artifact, and the decks
are an instructor-and-student reference beside them, graded on nothing. Whether
a deck should ever REPLACE the notebook as the collected artifact is a separate
ruling, with its own weight-table consequences, and is not made here.

**Design.** The decks carry the EDR|AI brand (D29), not a second look: ink
`#1a1a19` on white, hairline rules, the book's own type colour. Exactly two
accents, each earning its place by function — crimson `#8a1c2b` for what may not
be delegated, amber `#9a6a00` for an AI failure. Theme:
`lecture_slides/_theme/edrai-slides.scss`.

**Kept, not deleted.** Nothing was retired to make room for this.

⚠ **For Davi.** The slide-plan pass read all 40 chapters against what a class
will see and found eight CHAPTER defects it had no authority to fix — a
contradiction about how long a check took, one claim carrying two different
evidence pairs, a pitch that is three minutes in one section and 90 seconds in
another, prose that disagrees with its own code, a citation inside quotation
marks, and a chapter still naming Gemini after D30. They are tabled at the foot
of `planning/BOOK_SLIDE_PLANS/README.md`. Correcting a chapter stales its plan
by design; that is the mechanism working.

---

## D78

**The studio decks get a real visual system: a fixed frame, two voices, and a
runtime fit (2026-09-02).**

**Why.** Teaching from `studio02` on the morning of Wed Sep 2 exposed the deck's
first build as structurally, not cosmetically, wrong. Content sat in the top
third of a 1600×900 canvas with the lower two-thirds empty on nearly every
slide; body text ran the full 1424px measure at ~110 characters a line; and the
builder's character-counting density heuristic shrank the type on slides that
had room to spare while a long worked example still ran off the bottom. D78
replaces the layout, not the content. **Nothing a deck says changed** — D77's
rule that a deck is a generated view of EDR|AI is untouched, and
`validate_slide_sync.py` passes unchanged.

**The frame.** Every content slide is now the same four rectangles, stated in
canvas pixels, so the composition never shifts across 122 slides:

| | |
|---|---|
| left/right margin | 88px |
| brand mark | a 76×3 ink rule at y = 44 |
| eyebrow | y = 72 |
| title | y = 104, always, whatever its length |
| body region | y = 218 to y = 818 — 600px, 67% of the canvas |
| text column | 1120px, about 62 characters |

The full-width hairline UNDER the title is **withdrawn**: it drew a line clear
across the canvas and then left the band beneath it empty. The short ink mark
above the eyebrow replaces it and is shared with the dividers, which carry the
same mark in white.

**Two voices, and the distinction is the point.** The deck's own scaffolding —
titles, eyebrows, lists, labels — is set in **Source Sans 3**. The book's
verbatim words — the research decision, the divider promise, the failure quote,
the creed — are set in **Source Serif 4**. Typography says which sentences came
straight off the page. Both fall back to faces that are already installed or
already bundled with Quarto, so a room with no network renders a correct deck.

**The fit is measured, not guessed.** `lecture_slides/_theme/fit.html` measures
each slide's real rendered height in the browser and scales the body to the
region — **growing a sparse slide as readily as it shrinks a crowded one**, then
placing it with a capped optical lead so three lines sit under the title rather
than marooned mid-canvas. The builder's `.dense/.denser/.densest` stamping is
retired IN PLACE: `density()` and its thresholds stay in
`scripts/build_studio_slides.py` behind `STAMP_DENSITY = False`, and the theme
keeps the three classes, so an older deck still renders and one constant
reinstates the mechanism. **A slide never silently loses content**: past the
floor it spills and warns on the console rather than clipping.

**Generator changes** (`scripts/build_studio_slides.py`): each slide's body is
emitted as one `::: {.slide-body}` block so the theme can place it; a card label
that only restates the slide's own title is dropped; key terms go to two columns
from two terms up; the closing slide's creed, line, and links become their own
blocks; the title-slide `<span style='font-size:66%'>` hack is gone, replaced by
real hierarchy in the theme; and the deck header now includes `_theme/head.html`
and `_theme/fit.html`.

**Brand.** D29 and D77 are unchanged and binding: ink on white, hairline rules,
crimson `#8a1c2b` for what stays human, amber `#9a6a00` for an AI failure, and
no third decorative colour. The AI-failure amber was briefly darkened during
this work for contrast on its own wash and has been **restored to the specified
value**; a token fixed by a ruling is not a design variable.

**Defects this pass found and fixed, each verified in a real render:**

1. `Source Sans 3` and `Source Serif 4` lose their quotes through Sass
   interpolation, and an unquoted family name whose token starts with a digit is
   invalid CSS — Chrome discarded the whole declaration and the entire deck fell
   back to Times. The stacks are built with `unquote()` around embedded quotes.
2. The dividers hung 88px to the left of every content slide: two `!important`
   padding rules of different specificity were fighting, and the wrong one won.
3. `scrollHeight` is clamped to at least `clientHeight`, so an under-full slide
   reported "exactly full" and both the growth step and the optical lead were
   silently no-ops. Content height is now measured across the body's children.
4. Flex children shrink by default, so a tall code block squeezed itself into the
   region, CLIPPED its last lines, and reported the squeezed height — the fit
   pass then concluded it fit. Children keep their natural height.
5. Quarto's own `.reveal pre.sourceCode code { max-height: 500px }` outranks a
   bare `pre code` override and cut long worked examples off mid-block.
6. reveal's `.reveal pre { font-size: .55em }` COMPOUNDED with the code's own
   size to 0.35 of the body: code three times smaller than the prose beside it,
   about 12px on the canvas. The block now inherits the body size and the ratio
   is set once, on the code.
7. The "pre-fit the neighbours" pass could never run — reveal keeps every other
   section at `display: none`, where nothing is measurable. Removed rather than
   left as code that reads as working.

⚠ **For Davi.** Studio 2's slide 109 (*Same world, two sentences, two answers*)
carries a 38-line worked example. It now fits, at the smallest size the theme
allows; every other code slide in the deck sits at a comfortable size. If that
example were split in the CHAPTER, the slide would follow. That is a book edit,
not a theme one.

**Codex's part.** Run as an independent design specialist in parallel
(`~/.claude/codex-collab/2026F_HONR464/`). It independently identified defects 6
and 7 above, and caught the amber token drift. Findings 1 to 5 and the layout
system are Claude's. Codex's reading that `_theme/head.html` and
`_theme/fit.html` are "outside the authorized locations" was a constraint from
the brief it was given, not a repository rule: `_theme/` is the deck theme, and
the generated `studioNN.qmd` files were never hand-edited.

---

## D79 — The Lecture Notebooks category is retired, and the whole SRL weight moves into the Final Project (2026-09-04)

**Ruling.** The **Lecture Notebooks grade category is retired for this edition**,
five days after D74 created it. Nothing from a Monday or Wednesday lecture is
collected or graded any more:

- **No Lecture Notebooks category**, no notebook dropbox, no notebook due on any
  date. `assessment.lecture_notebooks` is removed.
- **The weekly notebook is still worked in class and is still the lesson.** It is
  simply not a submission. Students open it, work it, and keep it.
- **Nothing said in the lab meeting is graded either**, exactly as D75 ruled. The
  ten-minute open round is untouched — it stays, nobody is assigned to it, and
  nothing is prepared for it.

**The weight.** All **25 points** freed by retiring the Student Research Lead now
sit inside the **Final Project, which rises 55% → 75%**. The four-category table:

| Category | Weight |
|---|---:|
| Attendance | 1 |
| Participation | 9 |
| IYT Practice | 15 |
| Final Project | 75 |
| **Total** | **100** |

**The split inside the project.** The weight goes **mostly to Milestone
Deliverables, which rises from 20 to 33 course points**, and the other four rise
proportionally: Peer Evaluation 10 → 12, Peer Review 5 → 6, Poster Presentation
10 → 12, Instructor/TA Evaluation 10 → 12.

| Component | Project share | Course share |
|---|---:|---:|
| Milestone Deliverables | 44% | 33% |
| Peer Evaluation | 16% | 12% |
| Peer Review | 8% | 6% |
| Poster Presentation at the Purdue Undergraduate Research Conference | 16% | 12% |
| Instructor/TA Evaluation | 16% | 12% |
| **Total** | **100.00%** | **75%** |

**Why that split and not another.** The 20 points came off **weekly collected
work**. M1–M16 is the weekly deliverable chain that survives the retirement, so
that is where the weight belongs. Loading the November one-shots instead — the
poster, the Expo presentation, the instructor's terminal evaluation — would have
changed what the course rewards, moving weight from steady work toward a single
week. Two alternatives were considered and rejected: restoring QM 47400's
verbatim 30/20/10/20/20 (it pushes Peer Evaluation to 15 course points, heavy for
peer ratings in a four-student individual-project seminar), and scaling D74's
shares up proportionally (it splits the difference without a reason of its own).

**Both columns now terminate.** `75 × 0.44 = 33`, `75 × 0.16 = 12`,
`75 × 0.08 = 6`. No component carries a rounding remainder, which is why
Milestone Deliverables no longer reads 36.37 rather than 36.36. Student-facing
surfaces still print **course percentages** (33 / 12 / 6 / 12 / 12), the practice
D74 adopted, kept here for continuity with what students were already told to
read.

**This AMENDS the seventh deviation; it does not open an eighth.** D53 adopted
QM 47400's Final Project section verbatim with a documented list of deviations.
D74's seventh was "the five numbered items no longer print QM 47400's shares."
That is still the deviation. Only the numbers move.

**No component was renamed and no scoring rule inside a component changed.**
Milestone Deliverables is still the equally weighted mean of the M1–M16 milestone
scores; Poster Presentation is still `0.70 ×` M13 + `0.30 ×` M15; Peer Evaluation
is still 80 received-rating points plus 20 submission points; Instructor/TA
Evaluation is still the M13 locked poster (D54). Peer Evaluation and Peer Review
remain two different items.

**Participation and IYT Practice are untouched in every number.** 9% and 15%;
`N = 14` and `N = 35`; `d = 2` and `d = 4`; the same credit rule
(`1.0` / `0.5` / `0`) and the same two formulas. The ±0.9 contribution adjustment
still belongs to the 9% block alone. **D57's ban survives in the form D74 left
it**: lecture-notebook completion may never return **as a participation item** —
and since D79 it is not any kind of graded item.

**Ruling — delete nothing, a fourth time.** As under D58 (the quiz banks), D74
and D75 (the SRL suite), retirement never means deletion. Kept on disk,
unapplied:

- `course_config.yaml`'s whole `lecture_notebooks:` block, now carrying
  `retired_this_edition: true`, `retired_by:` and `retired_weight: 20`;
- `planning/LECTURE_NOTEBOOK_SCHEDULE.md`, still generated, now behind a
  retirement banner that names it a record rather than a rule;
- the generator in `scripts/build_participation_schedules.py`, still callable and
  still producing the instruction block and the dated table;
- every string `scripts/build_brightspace_kit.py` used to emit for the category —
  the label, the gradebook bullet, the dated due-date table and both checklist
  to-dos — all preserved verbatim behind the new
  `LECTURE_NOTEBOOK_CATEGORY_ENABLED = False`;
- the retired sections of `surveys/participation_grading.md`,
  `planning/ASSESSMENT_ARCHITECTURE.md`, `planning/COURSE_MASTER_PLAN.md`,
  `_project_docs/ACTIVITY_TEMPLATE.md`,
  `_project_docs/COURSE_MATERIAL_WORKFLOW.md`,
  `_project_docs/INSTRUCTOR_IMPLEMENTATION_GUIDE.md` and the commented-out
  paragraph, weights row and numbering entry in `scripts/build_syllabus_docx.py`.

Reinstating the contract in a future edition costs: restore
`lecture_notebooks: 20` under `assessment:`, put `final_project:` back to 55,
clear `retired_this_edition`, set `LECTURE_NOTEBOOK_CATEGORY_ENABLED = True`, and
rerun the two generators.

**What the authoring rules keep.** D74's notebook-design constraints stand as
**pedagogy**, not as a grading obligation: every writing move still leaves a
visible, fillable place; each lecture's required path still fits its 50 minutes;
material below a lecture's `### ⏸` line or behind a 🏠 label is still optional
depth. What is gone is the sentence that made those things a credit.

**⚠ Action for Davi, outside the repository.** The announcement
`_announcements/2026-08-31_srl_retired.md` tells students, in a table, that
**lecture notebooks are 20%** of their grade and are collected weekly. **If it was
posted, they need to hear that it changed** — and this is the second grade-contract
change in five days, so the correction should say so plainly rather than quietly
replacing the table. `_announcements/2026-09-04_lecture_notebooks_retired.md` is
written for that. The Brightspace gradebook also needs the four categories built
from the regenerated `brightspace/gradebook_spec.md`: the Final Project block is
still at QM 47400's original 35%-total shares (10.5 / 3.5 / 7 / 7) and is missing
**Peer Evaluation** entirely, which is why the platform reports the gradebook
summing to 53 rather than 100.

**Open, unchanged.** The three questions D74a and D75 carried forward still
stand: moving deadlines off Sunday, splitting the Instructor/TA Evaluation
between the M13 poster and the Evidence Defense, and finishing the D54
propagation. D79 touches none of them. It does sharpen one of D74's open items:
with both the SRL role and the notebook contract retired, **the only graded live
performance left is the M15 Expo presentation** — 30% of a 12-point component, so
3.6 course points.

## D80 — Instructor review requests travel into the next milestone and are graded: the Instructor Request Record (2026-09-15)

**Ruling.** Beginning with **M4**, every milestone submission carries the
specific requests Professor Moreira issued when reviewing the immediately
preceding milestone. The requests appear in the Brightspace feedback and in the
mentoring email attached to that review, numbered `IR-MNN-##` where `MNN` is the
milestone in which they are graded (the M3 review issues `IR-M04-01`,
`IR-M04-02`, …). They are collected in one student-visible **Instructor Request
Record** that opens the next artifact right after its version line, and that
record is graded as part of the next milestone score.

M1 has no previous review and therefore no record. For the 2026 Fall transition
M1, M2, and M3 remain under the contracts published when they were submitted;
the first graded record is M4, carrying the requests from the M3 review. An M3
revision inside the seven-day window is rescored under the M3 rubric only.

**What counts as a graded request.** Only a numbered `IR-` request enters the
adjustment. Each states one observable action, why it matters, its completion
check, and whether it is shared or individual. The same request repeated on
both surfaces keeps one ID and counts once. General comments and longer-horizon
advice are advice, never hidden grading requirements. A request can reduce a
score only if its numbered wording reached the student at least 48 hours before
that milestone's deadline; a later request is reissued under a new target ID.

**What counts as addressed.** The student either completes the request and
gives an exact location in the current submission, or does not adopt it and
gives a specific scientific reason grounded in evidence, design, ethics or
permissions, or feasibility, together with the choice made instead. A direct
reason counts even when the instructor would choose differently; the quality of
the choice is judged by the ordinary rubric, once. A missing row, an
unlocatable "done", or "I disagree" without a reason is unaddressed.

**The mechanism.** Let `U` be the number of unaddressed numbered requests. After
the existing rubric, hard caps, and late rule are applied:

`recorded milestone score = max(0, adjusted score − min(20, 5 × U))`

Five points per unaddressed request, capped at twenty per milestone. Where the
milestone is revision-eligible the deduction follows the standing revision rule;
M13 stays terminal. At M12 the adjustment touches only the M12 process score in
Milestone Deliverables, never Peer Review; at M13 only the process score, never
poster quality or Instructor/TA Evaluation; at M15 only the written reflection,
never the live Expo presentation.

**Why this mechanism.** Three designs were compared with Codex (partner run,
gpt-5.6-sol, max, read-only): a new 10-point criterion, a bounded post-rubric
deduction, and a Craft cap or return-for-completion rule. The bounded deduction
was chosen because it keeps the five-virtue rubric architecture and every
authored weight intact, works identically across sixteen differently weighted
briefs and the M12/M13/M15 split scores, makes every numbered request
consequential, and protects scientific judgment through the reasoned
non-adoption route. Each milestone is worth 2.0625 course points, so one
unaddressed request costs about 0.10 course point and the cap about 0.41. The
new-criterion design would have taken ten points from substantive rows in
different places in different briefs; the cap design would have varied with each
brief's Craft weight and stacked awkwardly on the ledger return rule.

**Why the rule at all.** The M1–M3 cycles showed feedback detaching from the
next artifact: requests made in the M2 review (a data go/no-go table, a field
card, the compass vocabulary, a separate ledger) reappeared unanswered at M3.
The record makes feedback part of the visible research chain: students may carry
it out or defend a better choice, but may not answer it with silence.

**What does NOT change.** The Final Project shares (33 / 12 / 6 / 12 / 12), the
equally weighted mean over M1–M16, every rubric row and weight, every hard cap
and blocking gate, the late rule, the seven-day revision rule, and the AI
Research Ledger rule (Craft 0 and return) are untouched. No new Final Project
component is created; `planning/BOOK_ASSESSMENTS.yml` keeps its authored
scientific criteria because this is a course-level post-rubric adjustment, not a
book checkpoint. The milestone handout PDFs, which are book-first, do not
change.

**Surfaces.** All sixteen briefs in `_research_project/2026Fall/` gain the
student-visible rule: a clause in the submission table, a numbered component
(or the M1–M3 transition exception), a Definition of Done or Submission
Expectations row, the carry-forward adjustment after the rubric or process
table, a Penalties bullet where a Penalties section exists, and a pitfall
("The invisible response"); M11, M12, and M14 rename Three Traps to Four Traps.
While the files were open, three stale component shares were corrected (M12
Peer Review 5% → 6%; M13 and M15 Poster Presentation 10% → 12%) and M15's
rubric introduction now says "defense revision record" instead of
"carry-forward record", so two different records no longer share a name. The
canonical rule is recorded in `planning/ASSESSMENT_ARCHITECTURE.md`,
`_research_project/2026Fall/final_project_grading_and_project_modes.md`,
`CLAUDE.md`, and this entry; the student announcement is
`_announcements/2026-09-15_instructor_request_record.md`.

**Instructor operating rule.** Every review ends with one block, "Requests to
carry forward to MNN (graded in MNN)", listing the numbered requests with Do /
Why / Completion check / Scope; the mentoring email reproduces the same IDs and
wording. A request added by email that is not yet on Brightspace gets the next
ID and is posted as a dated Brightspace addendum. Never grade an unnumbered
comment as a carry-forward request. During the compressed M11 → M12 → M13
sequence, return the block fast enough to meet the 48-hour notice or roll the
request forward.

**⚠ Action for Davi, outside the repository.** Post the announcement and update
the M4 Brightspace instructions before the Fri Sep 18 studio; enter the M3
feedback with its `IR-M04-##` block for each student (the private feedback files
already carry it); tell students in class on Wed Sep 16 that the rule begins
with M4.

---

## D81 — The permission blocking gate is retired; the permission determination stays, and is scored (2026-09-21)

**Ruling.** The `permission-status-honoured` blocking gate is **RETIRED for this
edition**. It read, verbatim and kept here as the record:

> **Blocking gate.** No work at or after Studio 4 proceeds past a not-authorized
> determination. This is not scored and cannot be averaged away.

It rendered on the nine Book Milestone pages M4–M12 and their nine companion
notebooks, and was restated in the M4, M5 and M6 course briefs and in nb04. It
renders nowhere now.

**What is NOT retired: the permission determination itself.** This ruling removes
an un-averageable stop, never the requirement. The permission status remains

- a **Research Contract field** (`ethics_permission_status` in
  `planning/BOOK_ASSESSMENTS.yml`), taught by the ethics and data-governance
  lesson with its four states (cleared / formal determination required / pending
  / not authorized);
- a named element of **criterion 5** of station `declare-and-diagnose` ("...your
  permission status, and a redesign record");
- part of the **ethics rail** that criterion 4 scores on every station;
- a **Definition of Done row** in M4 ("Permission determination"), M5 and M6
  ("Permission recheck"), all unchanged.

**What replaces the gate in the three course briefs.** Where the brief previously
returned a submission ungraded, the failure is now a scored deduction:

| Brief | Was | Now |
|---|---|---|
| M4 | Undeclared status, or data work planned under *not authorized*: returned before grading | Undeclared permission status: *Contract completeness & alignment* drops to Developing at best |
| M5 | Pathway needing permissions M4 did not grant: returned until rechecked | Same, with no recheck recorded: *Pathway & compass alignment* drops to Developing at best |
| M6 | Work past a *not authorized* determination: returned ungraded | Status moved to *not authorized* with no recorded change of route: *Governance correctness (provenance & measurement)* drops to Developing at best |

M6's closing instruction now reads "record the route you are taking instead and
come to me" rather than invoking the gate.

**The other blocking gates are untouched.** D81 is about the permission gate
alone. Still standing, unchanged: M12's `package-current-with-cold-run` gate
(release must match the Studio 11 cold run), M13's two gates (the author
self-reproduction log and the release preflight), and Studio 1's two gates (tool
readiness and a hand-written version zero).

**DELETE NOTHING — the retirement is IN PLACE**, the fifth time this rule fires
(after D58's quiz banks, D74/D75's SRL suite and D79's `lecture_notebooks:`
block). Kept on disk, unapplied: all nine gate entries in
`planning/BOOK_ASSESSMENTS.yml`, each now carrying `retired_this_edition: true`,
and the rendering branch in `scripts/build_station_pages.py`, which skips the ids
in the new **`RETIRED_GATE_IDS = {"permission-status-honoured"}`** constant.
`_research_project/milestone_course_additions.yml` keeps its twelve 2026-08-23
`instructor_notes` about the gate verbatim, behind a staleness banner, because
they are the record of a real audit. **Reinstating costs two edits:** empty
`RETIRED_GATE_IDS`, clear the nine `retired_this_edition` flags, rerun
`build_station_pages.py` and the handout PDFs.

**Surfaces changed.** `planning/BOOK_ASSESSMENTS.yml` (source) →
`book/studios/milestone{04..12}-*.qmd` and
`notebooks/book/studios/studio{04..12}_*.ipynb` (generated);
`_research_project/2026Fall/milestone_0{4,5,6}_*.md` and their PDFs;
`_production_kit/nb_sources/nb04_anatomy_of_design.py` →
`notebooks/student/nb04_anatomy_of_design_student.ipynb`;
`scripts/schedule_data/part1.py` (4 spots) and `part2.py` (1) →
`planning/MEETING_SCHEDULE.{csv,md}` and the session guides. The studio decks
never carried the gate and are unaffected.

**⚠ Action for Davi, outside the repository.** The M4 Brightspace instructions
and any M4/M5/M6 page already posted still state the gate; replace them with the
regenerated PDFs. Students told in class that a not-authorized determination
stops the project need to hear the amended rule: the determination is still
required and still scored, and it no longer halts the milestone on its own.
Purdue's own human-subjects requirements are unaffected by this course decision
and continue to apply independently.

## D82 — The carry-forward record opens every milestone from M4, on every surface, and the rubric scores it (2026-09-25)

**Why.** A 2026-09-25 audit (Claude, with an independent Codex pass) found that
none of the sixteen milestone PDFs students are handed asked for either thing the
mentoring cycle depends on: the numbered review requests of D80 and the
action-plan commitments added to the briefs on 2026-09-21. Worse, each PDF opened
"Everything this milestone asks for goes inside it, as sections in the order
below", and neither appeared below. The Brightspace instruction copies (built
2026-09-15) lacked the action-plan component and still printed the gate D81
retired; the studio workbooks, which three of four M4 submissions were printed
from, had no place for either. The mismatch was designed into the pipeline by the
2026-08-23 book-first ruling, so re-rendering could not fix it.

**Ruling (instructor, 2026-09-25).**

1. **One carry-forward record, from M4 on.** It opens every milestone artifact and
   holds two parts: every numbered `IR-MNN-##` request from the last review (D80),
   and every step the student's action plan sets for this milestone. Each item is
   marked **Done** with its location, or **Not adopted** with a reason and the
   choice made instead. M1 to M3 do not collect it (their briefs keep the
   component as a preview, marked *not collected*); the plan is first issued with
   the M2 review and D80 starts at M4, so M4 is the first milestone where both
   parts exist for everyone.
2. **The PDF says THAT, never WHAT.** Every milestone PDF from M4 opens with a
   short **Start here** block: the record comes first, what it holds, how to
   answer each item, and how it is scored. It does not restate the requests or
   the plan, which are personal and live in the review email and the plan. This
   is a narrow amendment to the 2026-08-23 book-first ruling: the carry-forward
   opening is not a course "addition", so `classification` and the Expo-only
   "What this course adds" rule are unchanged. The same block opens every brief
   (M4 on) inside `<!-- carry-forward-start -->` markers. Mentor voice, second
   person, written to an undergraduate.
3. **The schedule plus marks M4 to M16.** `milestone_map.marked_on_schedule()`
   ORs the carry-forward rule into the Expo `schedule_mark`; the legend says what
   the plus now means.
4. **The rubrics score the book and the course together.** Every milestone-score
   rubric from M4 opens with *What this rubric scores*, mapping the book
   milestone's own checks (complete and specific, versioned with its reason,
   judgments owned, the four rails, the milestone's product) onto the course
   rows; where a check was not visibly scored, its clause was added to that
   row's top band. A new row, **Carry-forward: your action plan's steps (10)**,
   is added from M4, and the other rows are **rescaled proportionally to 90**
   (largest-remainder rounding, every band range rescaled with them), so no one
   course virtue pays for it. A plan step that is also a numbered request is
   scored once, through D80's adjustment, not in the row. D80's adjustment
   itself is unchanged (5 points per unaddressed request, cap 20, 48-hour
   notice). M12 and M13 process scores take the same row the same way
   (M13's per-member share becomes the last two rows, 28 points).
   **M1 to M3 rubrics are left exactly as graded**; M4 carried no numeric score
   this edition, so its revised rubric changes no recorded grade.
5. **In the course PDF, the book's 10-point table is relabelled** *The book's own
   checks*, with a line saying the course rubric scores them inside its rows.
6. **Workbooks from Milestone 4** open with a book-neutral *Answer your last
   review first* cell and a response table (the book stays institution-agnostic).
7. **Brightspace instruction copies are generated** from the current briefs by
   `scripts/build_brightspace_kit.py` (new `brightspace/milestones/` step), and
   the M11 unit now says *at the start of class*, not 11:59 PM.

**Revised after the independent Codex review (same day, before any student
submitted under it).** (a) The PDF no longer claims the book page is the whole
submission: item 2 sends the student to the Brightspace assignment for the
complete course checklist, files and rubric, and the lead says "Your main file
is `lastname_mNN.pdf`" instead of "everything goes into one file". (b) The plan
row is scored **individually** (even in an approved group), by formula:
`10 × eligible steps addressed ÷ eligible steps`, rounded. Eligible steps are
those in the latest plan version sent **at least 48 hours before the deadline**
(a new protection for plan steps, parallel to D80's for requests); steps that are
also numbered requests are excluded and counted once through D80; with no
eligible steps the student names the plan version checked and earns the full
10. The row scores the response; research quality stays in the substantive rows.
(c) M6 and M9 already scored the version reason in *Uncertainty* and
*Verification*; the Craft clause added in the first pass is removed so one
defect lowers one row. (d) M12's preface no longer claims the Peer Review rubric
scores the book product and rails. (e) M13's missing-ledger rule now says 18
points. (f) Brightspace milestone HTML rewrites repository-relative links to
their GitHub pages and fails on a missing target or a missing pandoc.
**Declined:** putting milestone-specific checklists in the PDF (the instructor
ruled the PDF must not detail requirements), and removing M12's
"at least one reasoned rejection" requirement (a deliberate pedagogy, flagged to
Davi rather than changed).

**Single source.** `scripts/milestone_carry_forward.py` (the PDF block, the brief
block, the schedule legend, the workbook cell, `FIRST = 4`), read by
`build_handout_pdfs.py`, `build_milestone_anchors.py`, `update_schedule_badges.py`
(through `milestone_map`) and `build_station_pages.py`.

**Also fixed.** M12's additions text no longer assumes five projects and four
reviews (`milestone_course_additions.yml`).

**Not changed.** Weights, D80's rule, hard caps, revision and late rules, the
Expo additions and every M1 to M3 score.

**⚠ Action for Davi, outside the repository.** Replace the posted M5 to M16
instructions and PDFs on Brightspace with the regenerated ones (M5 is due
Sun 2026-09-27), send the announcement drafted at
`_announcements/2026-09-25_carry_forward_record.md`, and update the Brightspace
rubric objects to the new rows and weights if rubrics are attached there.

## D83 — Further Research Routes: six book-only chapters, ten chapter extensions, and a field guide, with the live course untouched (2026-09-25)

**Why.** A 2026-09-25 gap audit (Claude and an independent Codex partner run,
`_adm/codex_collab/2026-09-25_edrai-uncovered-paths/`) found that EDR|AI
taught one kind of project very well and nothing else. It had no qualitative
route, no evidence-synthesis route, no text-as-data route, and no
quasi-experimental causal route. Chapter 12 named difference-in-differences,
regression discontinuity and instrumental variables, then said "this book does
not teach these". The audit sorted the missing designs into three tiers:
A (full new material), B (a section in an existing chapter), and C (beyond an
unsupervised semester).

**Ruling (instructor, 2026-09-25).** Implement every Tier A, B, and C design in
the English edition, in the book's voice and for its four domains, with Codex
reviewing the work. PT/ES stay frozen (D36).

**What changed in the book.**

1. **Six new lessons, chapters 41–46, in a book-only TOC section "Further
   Research Routes"** placed after Studio 12 and its milestone
   (`book/part7-further-routes/`; opener `further-routes-overview.qmd`):
   - `natural-experiments`: difference-in-differences, event studies,
     regression discontinuity, interrupted time series
   - `survey-experiments`: vignettes, conjoint, list experiments
   - `audit-studies`: correspondence audits and AI-system audits
   - `text-as-data`
   - `qualitative-inquiry`
   - `evidence-synthesis`: scoping reviews and small meta-analyses

   Each chapter follows the full lesson template, including its own companion
   notebook and "It is your turn" section. Five of them carry a seeded
   simulation (SEED = 464) with numbers bound in `MISCONCEPTION_MANIFEST.yml`
   (188 claims).
2. **Tier-B sections inside ten existing chapters**, inserted before "An AI
   failure case":
   - ch10: preregistration and the pre-analysis plan
   - ch11: description over time, description over space, and "a language model
     is not a sample of people"
   - ch12: process tracing
   - ch14: rolling-origin forecast evaluation
   - ch15: crossover, switchback and N-of-1 designs
   - ch16: mixed-methods integration, and simulation as the research
   - ch17: missing data
   - ch18: measurement as the contribution, including validating AI labels
   - ch25: subgroups and mechanisms, and external validity and transport
   - ch32: replication with new data

   **No "It is your turn" section of an existing chapter changed**, because they
   are a live IYT contract. The one exception is the false parenthetical in
   ch12 step 4, which now points to Chapter 41 and the field guide; the task
   itself is unchanged.
3. **Appendix C, "Further Designs: A Field Guide"** (`book/further-designs.qmd`):
   instrumental variables, synthetic control, staggered-adoption DiD,
   ethnography, QCA, network analysis and Bayesian analysis. Each entry covers
   the question the design answers, its warrant, a picture, what it demands,
   the role of AI, and where to learn it.
4. **Scope.** The book's declared scope widens from quantitative empirical
   research to empirical research whose answers are precise and checkable.
   The qualitative lesson states the adaptation, which is that MIDA still
   applies but the answer is a bounded account with an evidence trail. The
   preface and `planning/RDSS_COVERAGE_MATRIX.md` are updated to match.
   This record answers the positioning note in `BOOK_DESIGN_ACCEPTANCE.md`.

**Machinery.** The book tooling changes are these:
- **Manifest.** New lesson fields `scope: book-only` and `section:`, a
  `sections:` registry, and `part7`, all in `BOOK_ARCHITECTURE.yml`.
- **`book_manifest.py`.** Adds the `studio_lessons`, `course_lessons` and
  `not_adopted_ids` helpers.
- **Validator.** New rules check scope, section and role, and enforce that TOC
  order equals rank order. The A2 leakage scan now also covers section pages
  and `extra_sources`, which names the appendix.
- **Studio 5 opener.** The station-pages generator adds a "Beyond the five
  pathways" section to it.
- **Pointers.** The six new lessons get their own "further route" pointer.
- **Slide plans.** A new `omit:` key keeps the new sections off the course
  decks. Omissions are validated before any deck write, and
  `scripts/test_d83_guards.py` holds the negative tests (now a CI step).
- **Course isolation.** `COURSE_BOOK_CROSSWALK.yml` gains a `not_adopted:`
  list, and `session_readings` iterates adopted lessons only.

**The live course did not move.**
- **Numbering.** Chapters 1–40 keep their numbers.
- **IYT Practice.** It still collects 35 sections.
- **Decks.** All twelve studio decks are byte-identical to `3324345`.
- **Course surfaces, all unchanged:**
  - schedules and MEETING_SCHEDULE
  - milestone briefs and PDFs
  - `schedule.qmd`, `material.qmd`, `instructor.qmd`
  - `for-instructors.qmd`
  - `course_config.yaml`
  - the Brightspace kit
- **Companion notebooks.** Among the 40 existing ones, only the ten whose
  chapters gained sections changed, and they only gained cells (ch15's
  companion also carries the repointed step 4).
- **Frozen editions.** `book-pt/` and `book-es/` are untouched.

**Review.** Every item was authored by one agent and then adversarially verified
by a second, specialist agent. Codex (gpt-6-astra, effort max, read-only) then
ran five parallel reviews.
- **r5 (tooling) completed.** Verdict: ship after fixes, with three findings,
  all fixed.
- **r1–r4 (content) were cut off.** Codex hit its ChatGPT-plan usage limit
  after about nine minutes, before writing their final findings lists.
- **The interim notes were still used.** They name the problems Codex had
  confirmed, including:
  - list-experiment privacy overstated;
  - an audit exercise contradicted by its own simulation;
  - AI-label-correction variance not matching its target;
  - the synthesis chapter letting design decide the question's kind;
  - reflexive thematic analysis judged by counts and falsifiability;
  - Goodman-Bacon and de Chaisemartin–D'Haultfœuille weights conflated;
  - synthetic-control placebo ranks read as p-values without qualification;
  - replication compared without the original estimate's uncertainty.
- **How they were handled.** Each note was independently reproduced and ruled
  on, and a specialist pass looked for more problems of the same kinds.
- **Tally.** 38 accepted, 17 adapted, 3 declined (each with a verified reason),
  and 17 further problems found and fixed. Full table:
  `_adm/codex_collab/2026-09-25_edrai-further-routes/reports/corrections.md`.
- **Still to do:** a full Codex re-review of r1–r4 once the quota resets
  (2026-09-30).

**Not changed.** Every weight, contract, due date and milestone. The course does
not adopt, collect or schedule the new chapters. Chapter review banners stay
on all eight new pages until Davi reviews them.

**Pre-existing, not fixed here.** CI's two misconception steps fail on HEAD
because the ch21 `specification-spread` allow window is stale: pin
`27715dcc…`, live `16a5cb02…`, after auto-commit `354a1ee` edited the
paragraph. A person must confirm the paragraph still corrects the wording, then
re-pin it.

**Follow-up, same day (instructor: "keep going until it's all done").**
- **The ch21 pin.** The window was re-read against auto-commit `354a1ee`. That
  edit only swapped "tools a later chapter adds" for "the interval tools you
  already have", so the paragraph still corrects "the honest range is"; it does
  not endorse it. The allow window is re-pinned to `16a5cb02…`, with a comment in
  `MISCONCEPTION_MANIFEST.yml`. CI's misconception steps go green again.
- **ch32.** "This chapter is about reproduction." now reads "Most of this
  chapter is about reproduction … Its last section turns to replication with new
  data." The slide plan was reread and restamped, with a comment explaining why
  its deck bullet stays as it was: the deck omits the replication section. The
  studio11 deck is byte-identical.
- **Numbers.** The synthesis chapter's "an effect near 1.8 points" is now bound
  to `fig_evidence_synthesis.pub_m`.
- **Codex re-review.** It is scheduled for 2026-09-30 18:07, after the quota
  resets, as a session-scheduled task. If that session is gone by then, launch
  the four briefs in `_adm/codex_collab/2026-09-25_edrai-further-routes/codex/`
  by hand.

---

## D84 — The URC abstract draft moves to M6; M7 keeps the conference application (2026-09-28)

**Ruling (Davi, 2026-09-28).** Milestone M6 requests the **draft** of the
conference abstract; M7 requests the **conference application**, submitted with
the final abstract.

- **M6 (Sun Oct 4)** gains Component 6, *The URC abstract draft*: 150–250 words
  on the question, why it matters, the governed data and measures, the declared
  analysis, and what that analysis will and will not show. **No result is
  claimed**: M6 precedes the first executed analysis, so the draft states what
  the analysis will estimate and how its uncertainty will be reported. It lives
  inside `lastname_m06_data_governance.pdf`. No rubric weight moves: the draft is
  scored inside the existing *Uncertainty & measurement error* (overclaiming) and
  *Craft, ledger & communication* (presence, length) rows. Components 6–9 became
  7–10; the generated carry-forward opening was rebuilt to match.
- **M7 (Tue Oct 13)** keeps the Expo application and its proof
  (`lastname_m07_conference_application.pdf`) and replaces the "internal gate"
  with *The final abstract (your M6 draft, revised)*: revised for the M6 review
  and the verified result, pasted exactly as submitted. The rubric row *Craft,
  ledger & abstract gate* is renamed *Craft, ledger & conference application*
  (same 13 points); its bands now name the application confirmation. The Friday
  Oct 9 studio still checks the final abstract before students apply.
- **PDFs.** `milestone_course_additions.yml`: M06 becomes `additions` with the
  schedule mark (the published abstract is on the narrowed rule's own list of
  Expo additions); M07's section 1 becomes the final abstract. Both PDFs rebuilt.
- **Loop timing.** The M6 review must reach students early enough for the
  application: any abstract change is issued as a numbered `IR-M07-##` request at
  least 48 hours before the M7 deadline (D80).
- Propagated to `course_config.yaml` notes, `scripts/schedule_data/part2.py`
  (meetings 17, 19, 20 → schedule, session guides), `PROJECT_MILESTONES.md`,
  `INSTRUCTOR_IMPLEMENTATION_GUIDE.md`, and the M8 back-link. Historical records
  (earlier DECISIONS entries, BUILD_STATUS, FINAL_REPORT, AUDIT_FIXLIST) are left
  as written.
- ⚠ For Davi outside the repository: replace the M6 and M7 PDFs and instruction
  text on Brightspace, and tell students (M6 is due Sunday).

## D85 — The Expo application follows the conference's own instructions; title + four-part abstract in M6 and M7 (2026-10-07)

**Ruling (Davi, 2026-10-07).** M7 asks students to apply to the Fall Undergraduate
Research Expo by following the conference's official pages (Guidelines and Apply,
both last updated 2026-08-30, and the OURConnect abstract-submission how-to guide,
last updated August 2026, read on 2026-10-07), after revising their abstract for
the M6 review email and the Round 01 mentor meeting. M7 also collects the revised
**title and abstract** as their own file, and M6 now asks for the **project title**
alongside the abstract draft.

- **Facts verified on the official pages (2026-10-07):** abstracts are due in
  OURConnect **Wed Oct 14, 2026, 11:59 PM**; the title is capped at **125
  characters** and the abstract at **2,000 characters**, spaces included; in-person
  submissions are posters, with an opt-in to be considered for a talk (a talk
  replaces the poster); the poster session is **Tue Nov 17**, PMU North & South
  Ballrooms, with at least two availability slots required; the primary mentor
  approves in OURConnect; final abstract updates close **Nov 2** and mentor
  approval **Nov 4**; the Expo's AI guidance bars AI-generated abstracts and
  requires disclosure of generative-AI use. These replace the brief's earlier
  "roughly 150–250 words" and "deadline TBD / posted on Brightspace".
- **Abstract structure (both milestones):** four parts. (1) Four sentences:
  research question; the answer (M7: the verified result, no stronger than the
  route licenses; M6: the expected answer stated as an expectation, never a
  finding); background, gap, and objective or hypothesis; contribution. (2) The
  dataset, with EDA results and insights where possible. (3) Study design, sample
  size, data-collection tools, analytical technique. (4) The primary finding,
  stated succinctly with its numbers and uncertainty and no "discuss later" (M6:
  the exact result the declared analysis will report), then broader impact,
  limitations, and future directions. **The title highlights the research problem
  and the answer** (M6: the answer the project is working toward).
- **M7 brief:** new file `lastname_m07_title_abstract.pdf` (title and abstract as
  entered in OURConnect, character counts, and a change list tied to the review
  comments, `IR-M07` requests, and meeting decisions); the notebook drops from nine
  parts to eight; Component 8 is rewritten as the OURConnect walkthrough (login,
  portal, every field, Submit vs. Save, confirmation checks, mentor approval);
  `lastname_m07_conference_application.pdf` now holds the confirmation email plus
  a My Abstracts screenshot; the Round 01 record names the title and abstract
  decisions; a new pitfall covers the saved-but-never-submitted abstract.
- **M6 brief:** Component 6 becomes *The project title and URC abstract draft*,
  with the same structure and limits.
- **Rubrics:** no weight moves. In M7 the *Craft, ledger & conference application*
  bands and in M6 the *Craft, ledger & communication* bands now name the structure
  and the limits. ⚠ M6 was due Sun Oct 4, before this ruling; the M6 submissions
  already in hand should not lose points for a missing title or structure.
- **PDFs:** the M06 and M07 blocks in `milestone_course_additions.yml` rewritten
  (no dates, per the PDF rule) and both PDFs rebuilt. Propagated to
  `course_config.yaml` (`urc_abstract_deadline`), `PROJECT_MILESTONES.md`,
  `INSTRUCTOR_IMPLEMENTATION_GUIDE.md`, and `scripts/schedule_data/part2.py` (M6
  homework), followed by a rebuild of the meeting schedule and session guides.
- ⚠ For Davi outside the repository: replace the M7 (and M6) instructions and PDFs
  on Brightspace, add the `lastname_m07_title_abstract.pdf` file to the M7
  assignment, post the OURConnect how-to guide, and approve each submission in
  OURConnect once it arrives.
- **Amended the same day (Davi, 2026-10-07, second instruction).** Four additions
  to the abstract structure in both milestones, in briefs and PDFs: (1) the
  abstract is **one structured paragraph**, with no line breaks, its structure
  carried by the order of the four parts; (2) sentence 3 now requires the **main
  hypothesis** (M7: what the student expected before the analysis ran; M6: the
  testable expectation the design will confront), replacing "objective or
  hypothesis"; (3) sentence 3's background must state the **main conclusion of the
  literature** (from sources read and verified, never an AI summary), and sentence 4's
  contribution is **how the answer adds value to that conclusion**; (4) students
  **can present expected results**, labeled as expected ("I expect", never "I
  find"), with what each rests on; an uncomputed number may appear only as an
  expectation with its source. At M7, sentence 2 may carry the expected answer when
  the result is not final, citing the Expo FAQ's acceptance of anticipated
  findings, and the verified result goes into the same OURConnect submission
  before the Nov 2 final-updates deadline. M6's former ban on any direction
  for an uncomputed result became "never word an expectation as a finding".
- **Amended again the same day (Davi, 2026-10-07, third instruction).** Parts 2
  (data) and 3 (study design) of the abstract now carry the course book's material
  and examples, in both briefs and both PDFs. Part 2 points to Ch. 20 (provenance:
  the county-turnout worked example and its three denominators), Ch. 21
  (concept → construct → indicator) and Ch. 12's confirmatory/exploratory split,
  which keeps EDA insights labeled exploratory. Its example is built from Ch. 21's
  flexible-scheduling case (16 sites × 60, one 1–7 item, a retest of a random
  tenth). Part 3 points to Ch. 10 (data strategy = sample + collection tools; answer
  strategy = estimate + uncertainty), Ch. 12 (sample size justified by diagnosis:
  12 per version under 10% power, 400 over 90%), Ch. 11 (*Dependence, and what it
  costs*: the sample size counts independent units; verified by rerunning the
  chapter's code, 63.2% coverage treating 60 flats as independent vs 91.7% with 12
  buildings as the unit) and the Studio 5 pathway chapters (Ch. 14–19). Its example
  is built from Ch. 12's reorder-button case (randomized, 400 per version,
  difference in means with a 95% interval). The PDFs use the book's own "Lesson NN"
  labels; the briefs keep "Ch. NN", as their Book Anchor sections do.

## D86 — Week 10 gains a course-only companion notebook on data communication and poster design (2026-10-21)

**Ruling (Davi, 2026-10-21).** The Week 10 lecture material on the schedule covers,
besides the Studio 10 book lessons (nb10), an adapted version of QM 47400's
`nb17_data_communication_poster`. It is published **only on the course schedule,
not in the book**.

- **The notebook:** `notebooks/student/nb10b_data_communication_poster_student.ipynb`
  (source `_production_kit/nb_sources/nb10b_data_communication_poster.py`; build
  `nbbuild.py nb10b`). The three adaptations Davi named: the EDR|AI wordmark replaces
  the QM 47400 logo (injected by nbbuild like every course notebook); the narrative is
  research on the EDR|AI approach (licensed comparison, figure honesty, claim boundary,
  uncertainty on the page, redundant encoding, compass position), never a predictive
  model; and the poster half is an evidence-driven research poster for the Fall Expo
  (six required blocks, read path, judges' criteria, the four-part Expo abstract of
  D85), never a business case. AI elements follow the course: a partner briefing,
  commit-before-AI, a required prompt modification, an interrogation, a Human-Only
  Checkpoint for the title and abstract, Defend Your Decision, and a ledger row.
- **Figures are drawn in code, none copied.** QM 47400 nb17's figure files are mostly
  third-party (pages from *Storytelling with Data*, press screenshots, a web comic,
  stock photos, memes), and D48 bars committing a figure copied from a copyrighted
  source. Every figure is redrawn from `lapop_brazil`, `foos_etal`, or a seeded
  simulation (seed 464); Section 16 reproduces nb10's 4.31 ± 0.33 against
  4.83 ± 0.32 exactly, so the week's two notebooks agree.
- **Verified for this build (2026-10-21):** the Fall Expo poster guidelines (size no
  more than 4 ft either way, standard 4 ft wide by 3 ft tall, AI guidance) and the
  Office of Undergraduate Research judge evaluation criteria PDF (version 6/4/2026);
  the Kastellec & Leoni (2007) and Erren & Bourne (2007) DOIs through CrossRef; Tufte
  and Knaflic in Open Library; Crameri et al. (2020) on colour-vision deficiency
  (8% of men) through its PMC text. `audit_sources.py` gains the three chart-gallery
  domains and the five works.
- **Machinery, kept minimal:** `notebooks_map.COMPANIONS` registers companions by
  the topic they accompany; `update_schedule_badges.py` prints a short
  "+ Poster design" Colab link under nb10's badge on the three Week 10 rows (a text
  link, not a second badge, because of the 65,535-character ceiling); `nbbuild.py`
  builds a companion without lecture frames and runs the voice and citation gates on
  it; `validate_misconceptions.py --local` certifies its freshness. A companion is not
  one of the 16 template notebooks, is not on the Material page, is not a book
  companion, and, like every lecture notebook since D79, is never collected.
- **Aligned with the poster kit built the same day** (the parallel poster session,
  D87): the template arrives with M10 (`lastname_m10_poster.pptx` + `.pdf`), M11
  revises it, the rubric grades the M13 lock; the notebook links
  `project/poster/honr464_poster_template.pptx` and
  `Evidence_Driven_Research_Poster_Rubric.pdf` and uses the template's print minimums
  (title 72 pt, headings 32, body 24, captions and references 18).
- ⚠ **Open:** EDR|AI ch. 33's worked example says the compost interval is "roughly
  ±9 bushels per acre", but the chapter's own seeded code prints ±3.7 and ±3.1 per
  group (difference interval 1.0 to 10.6). Left for Davi's chapter review; the
  companion does not use that example.
- **Aligned to the final D87 template (same day).** Sections 11 to 13, Exercise 2 and
  the wrap-up now use the template's own structure: a headline banner and seven areas
  (The question and what it adds · Design: what your claim needs · Data and
  measurement · Main result · Checks and verification · What it means, and where it
  stops · Sources, AI use, and credits), its type minimums (title 72, headline 44,
  headings 32, substantive content 24, captions/references/footer 18), and its
  one-line-per-tool AI disclosure. Following the template's caption rule, the worked
  example now reports the interval of the **difference** (0.51, 95% interval 0.05 to
  0.98) instead of noting that the two group intervals overlap, and its reach is a
  population beyond the data (adults in Brazil) whose warrant the teaching resample
  cannot carry, per the population-inference standard.

## D87 — The Expo poster template and the poster rubric exist; M10 collects the poster draft file (2026-10-21)

**Ruling (Davi, 2026-10-21).** Adapt QM 47400's poster template
(`qm474_poster_template.pptx`) and poster-only rubric
(`Predictive_Analytics_Poster_Rubric`) to this course, so they ask for research the
way EDR|AI teaches it rather than a business case and a predictive model. M10 (Sun
Nov 1), in addition to what Book Milestone 10 requires, collects the student's
**poster draft file** built on the template. The rubric is the one Davi uses to grade
the **final poster** (M13). This closes the syllabus promise D53 made ("a poster
template and assessment rubric will be shared") and workstream L3 of the D50 open
items.

- **One source:** `scripts/build_poster_kit.py` writes
  `project/poster/honr464_poster_template.pptx`,
  `project/poster/Evidence_Driven_Research_Poster_Rubric.{docx,pdf,xlsx}`, and the
  rubric block of the M13 brief between `<!-- poster-rubric:begin/end -->`
  (`--check` reports a stale block). The template build reads QM 47400's file only for
  the Purdue mark, whose Daniels School half is cropped.
- **The template:** 48 × 36 in, the Expo's standard 4′ × 3′ board (verified on the
  Fall Expo guidelines page, 2026-10-21; QM 47400's file is 34 × 22.5 in). Same visual
  family as QM 47400's (grey outer columns, black bars with Purdue-gold headings,
  Arial) because both courses print in one run. A headline banner carries the finding
  and the qualifier that changes how it reads; three unequal columns give the main
  result the centre. Six areas: the question and what it adds; design (kind, reach,
  target, warrant); data and measurement (observations kept apart from independent
  units); main result; checks and verification; what it means and where it stops;
  plus sources, on-poster AI disclosure (tool, purpose, what was changed or kept, how
  it was checked, as the Expo requires) and credits. A crimson "PRELIMINARY DRAFT" tag
  stays through M11 and is deleted at the M13 lock; the footer's "Preliminary results"
  status stays. Slide 2 is a hidden guide page (print spec and type minimums: title
  72, headline 44, headings 32, substantive content 24, captions and references 18;
  export slide 1 only; the panel → rubric → chapter map). The example is ch. 32's
  simulated checkout comparison (SEED = 464), redrawn with a second panel for the
  difference the headline is about: B − A = 3.2 points, Welch 95% interval −2.5 to
  9.0 (recomputed here).
- **The rubric:** eight criteria, one per panel group, four bands, 100 points:
  question, context & contribution 10; target, design & warranted claims 15; data,
  provenance & measurement 12; analysis, checks & verification 15; results & figure
  honesty 15; interpretation, uncertainty & limitations 15; sources, AI disclosure &
  credit 8; visual communication & accessibility 10. On the five virtues: compass 25,
  evidence 20, verification 30, uncertainty 15, craft 10 (the old M13 rows were
  20/15/25/20/20). It **replaces** M13's five-row poster-quality table; the weight is
  unchanged (70% of Poster Presentation, 12% of the course). Package craft (README,
  licence, manifest) leaves the poster score: the gates and the M13 process score check
  it now and M16 scores it. The rubric scores what the poster communicates; the grader
  checks its truth against the M9 note, the package, the run records and the ledger.
  Six hard caps, each applied once: fabricated or materially misattributed source (7);
  computed result with no trace, result or bound that fails to reproduce, author
  rerun sold as independent (4); claim beyond its identification or reach warrant
  (6); confirmed AI contribution missing from the on-poster disclosure (7).
- **Briefs:** M10 collects `lastname_m10_poster.pptx` + `lastname_m10_poster.pdf`
  (always their own files), moves the spoken spine into the defense file, puts the
  version line and the Instructor Request Record in the contract file, adds a
  correction route to "nothing new" (a dated corrected M9 version, then the poster),
  separates computed results (cell) from quoted statistics (source), and says
  production polish is graded at M13. M10's PDF gains a "What this course adds"
  section (classification `additions`; the ✚ was already there from D82). M11 names
  the template and asks for a Poster Critic run made before class. M12's surveys use
  "four peer-review lenses", so they are not confused with the eight-criterion rubric.
  M13: one-page poster-only print file, the signed checklist moved to the gates PDF,
  disclosure on the poster itself, causal wording allowed only with a defended
  identification argument (it used to forbid it for every observational project,
  against INQUIRY_MAP), traces to cell or source, and the stale criterion names in
  its penalties corrected. The M10 workbench (`ms09`) follows.
- **Independent review (Codex, gpt-6-astra, max effort; read-only;
  `_adm/codex_reviews/2026-10-21_poster-kit/`).** Adopted: the compass fix (prediction
  is an objective, not a third kind; reach names a population), the Expo-compliant AI
  fields, "interval or justified caveat", the correction route, the stale penalty
  names and pointer weights, the one-page print file, 24 pt for substantive content,
  the three-column hierarchy, the difference panel, observations vs. independent
  units, and **no forced refutation**: M10 asks students to mark every Poster Critic
  flag accepted, partly accepted, or rejected, and never to reject a valid one.
  Declined: fixed band scores (the course's rubrics use ranges), renaming M11's title,
  and editing the book (chapter review is frozen).
- ⚠ **For Davi, outside the repository:** replace the M10, M11, M12 and M13
  instructions and PDFs on Brightspace (the HTML in `brightspace/milestones/` is
  regenerated); attach the template and the rubric PDF to M10 (and again at M11/M13);
  post `_announcements/2026-10-21_poster_template_and_rubric.md`. M12 also still
  requires each author to "reject at least one finding"; that is the same forced
  refutation removed from M10, left for your call.
- ⚠ **Open for the chapter review:** EDR|AI ch. 32's worked example reads "within
  overlapping intervals" as the uncertainty of the difference. Overlap of two
  intervals is not the interval of the difference; the template now shows the
  difference itself, and the chapter should follow when it is reviewed.

**Amended again (Davi, 2026-10-26): the kit is used, not just available, and M11 is
the complete poster.** Davi asked that M10 make students actually use the template,
its instructions and the rubric, and that M11 collect the poster PDF; asked whether
"final" meant M11 replacing the M13 lock, he chose the complete poster at M11 with
M13 kept as the print lock.

- **M10** (brief, PDF additions, workbench `ms09`): start from the template file
  itself (no blank slide, slide size unchanged); read and follow the hidden guide page
  (print size, type minimums, figures with alt text, export slide 1 only); read the
  rubric before building, and hand in a **rubric self-check** in `lastname_m10.pdf`,
  one line per criterion (sections that carry it, today's band, the change that moves
  it up), scored for honesty and specificity, never for the band chosen. New DoD row;
  the Craft row names the guide page and the self-check. No weight moved.
- **M11** (brief and PDF): collects **`lastname_m11_poster.pdf`** (renamed from
  `lastname_m11_posterdraft.pdf`), the **complete poster PDF**: every template section
  in final form, no bracket, prompt or EXAMPLE item, print-ready except the repairs
  the peer review finds; draft tag kept until M13; slide 1 exported as one full-size
  page; the rubric self-check updated in the trace file. Storyboard, DoD, rubric
  wording ("sections", not "six blocks") and the quoted-statistic trace aligned; the
  wrong "Expo's standard board" for 34 × 22.5 in removed. The milestone title and its
  weights are unchanged. `milestone_course_additions.yml` M11 becomes `additions` with
  a "This version is your complete poster" section, because the M11 PDF was the book
  page alone and said nothing about the poster file.
- **Template guide page:** its rubric map was stale after the 2c8486d rubric
  amendment (it sent Methods to criterion 4); it is now generated from `RUBRIC`, so it
  cannot drift again. It also names the self-check and the new M11 filename.
- ⚠ **For Davi:** on Brightspace, replace the M10 and M11 instructions and PDFs (and
  their HTML from `brightspace/milestones/`), and attach the rebuilt template to M10
  and M11. Tracker #27 covers the posting.

## D88 — nb10b keeps QM 47400 nb17's images beside its code-drawn figures, a scoped exception to D48 (2026-10-21)

**Ruling (Davi, 2026-10-21).** "Keep most of the images we have in nb17 in nb10b, along
with the code you have developed": many of them teach data communication and research
development, not business communication. The code-drawn figures stay, untouched; the
images go beside them.

- **Scope.** This is an exception to D48's rule against committing figures copied from
  copyrighted sources, limited to the course-only Week 10 companion (D86). The book is
  untouched and D48 still governs it, and every other course surface.
- **What was added.** 44 files in `notebooks/figures/data_communication/`, copied from
  QM 47400's `notebooks/figures/` by Davi himself (the auto-mode permission classifier
  blocked the assistant's copy twice). Each sits beside the code figure that makes the
  same point on research data: the two context charts; Kastellec and Leoni's (2007)
  table-to-graph conversions; the truncated-axis broadcast; the dual and triple axes;
  Knaflic's (2015) cleanup, hierarchy, color, emphasis, and story sequences (now the
  new §5.1 and the classic walk-through in §8); and the research-writing images
  (forest, project history, abstract vs paper, writing rules, the PHD Comics word-count
  strip). `pie-vs-bar.png` and `data_ink.png` were already in the course folder.
- **Credits.** Every caption names its source when it is visible on the image or certain
  (Knaflic 2015, Kastellec and Leoni 2007, Andy Kiersz/Business Insider with Yahoo
  Finance data, a Fox News broadcast, Jorge Cham/PHD Comics 2016); otherwise it says the
  original source was not recorded. The notebook's Sources & Provenance carries the full
  credit paragraph, and `notebooks/figures/README.md` lists the folder.
- **Left out.** The Steve Jobs 3D pie (retired under D48), QM 47400's business poster
  template (replaced by the D87 HONR template), the machine-learning pipeline diagram
  (prediction-specific, against D86's adaptation), and the Python and R logos (not
  copied, so the logo strip was dropped).
- **All 19 code cells kept** and re-executed; the voice, citation, and misconception
  gates pass.

**Amended the same day (Davi, 2026-10-21).** The template is **34 × 22.5 in**,
QM 47400's format, not the Expo's 48 × 36 standard, and it has a section for each
part Davi named: **Abstract**, **Methods**, **Conclusions**, **Limitations**, a
**References** section separate from the **AI use disclosure**, and
**Acknowledgments** as a section like the others. The author photo slot returns,
using QM 47400's example photo of Davi. Four columns: Abstract · The question and
why it matters · What is already known | Design · Data and measurement · Methods |
Main result · Checks and verification | Conclusions · Limitations · AI use
disclosure · References · Acknowledgments. Type minimums in the file: title 54,
headline 32, headings 24, substantive content 18, captions and references 13. The
rubric keeps its eight criteria and weights; only its panel names and its size
reference changed. Briefs, the M10 PDF additions, the M10 workbench and the
announcement now say 34 × 22.5 in.

## D89 — The M9 note is the poster's first full draft; the "nothing new on the poster" rule is retired (2026-10-23)

**Ruling (Davi, 2026-10-23).** Facilitate the students' poster development: the M9
research note is written under the course poster template's thirteen sections, so it
is the poster's first full draft, and the poster may grow beyond it. Davi rejected the
rule that nothing on the poster may be new. Applied to this term (no student had
started M9; the announcement goes out Fri Oct 23, more than 48 hours before the Sun
Oct 25 deadline) and to future editions.

- **One source for the sections.** `scripts/poster_sections.py` holds the thirteen
  sections in the template's order (Abstract · The question and why it matters ·
  What is already known · Design: what your claim needs · Data and measurement ·
  Methods · Main result · Checks and verification · Conclusions · Limitations · AI use
  disclosure · References · Acknowledgments), each with what the note writes under it.
  The template's section bars read that list (`build_poster_kit.py` stops if a bar is
  missing or out of order); `build_poster_kit.py` writes the M9 brief's block between
  `<!-- note-sections:begin/end -->` (`--check` covers it with the M13 block, and the
  new `--blocks` regenerates both without the binaries); `build_handout_pdfs.py`
  fills the `{{NOTE_SECTIONS}}` token in the M9 additions; the M9 workbench (`ms08`)
  imports it.
- **M9.** The note opens with the version line, a working title and the headline
  sentence, then the thirteen sections, each in full sentences (*Acknowledgments* may
  be one line). Length rises from one to two pages to **two to four**, references and
  table not counted. The book's five moves are kept and located inside the sections
  (spine in Question + Known; method in Design + Data + Methods, one paragraph each;
  results in Main result; headline in the banner sentence + Conclusions; limitations
  and references in their own); the identification card moves to *Design*; the AI
  disclosure becomes the note's *AI use disclosure* section; the claim-to-evidence
  table stays its own file and now **travels to the printed poster**. Rubric weights
  and rows unchanged; the Craft row's format standard now names the poster sections,
  the Definition of Done and the submission table follow, and a fifth pitfall ("the
  section saved for the poster") is added. `milestone_course_additions.yml` moves M09
  from `pure` to `additions` with the schedule mark, because the note is now the first
  draft of the printed poster, which is on the narrowed rule's own list; the M9 PDF
  gains "What this course adds". The book page is untouched (it already asks for "a
  stand-alone research note or report draft"), so no book change is needed.
- **The rule retired: "nothing on the poster may be new."** It was course-only (the
  book never teaches it). Its wording, kept here as the record: *"Nothing on the
  artifact may be new. Every result, figure, and citation that appears on it also
  appears in your M9 note … If a check this week changes a number, do not quietly fix
  the poster: keep the submitted M9 note, write a dated corrected version with its
  evidence table updated, then update the poster"*; *"The artifact adapts the note; it
  never outruns it"*; the hard cap *"An element on the artifact that does not appear in
  the M9 note (or in a dated corrected version of it) caps Evidence integrity &
  provenance at Beginning"*; and the penalty *"A claim on the artifact that is larger
  than the same claim in your M9 note: Compass & pathway alignment scores Beginning."*
- **What replaces it: new is welcome; untraced is not.** Anything added after M9 (a
  result, figure, check or citation) enters first as a new row in the
  claim-to-evidence table, marked with the milestone that added it and traced to its
  cell or source, then goes on the board; a changed number updates its row, with no
  corrected note version. M10's transformation memo closes with a **New since M9**
  list. M10's hard cap becomes "a result, figure, or citation with no row in your
  claim-to-evidence table" (Evidence integrity), and the Compass penalty becomes "a
  central claim that materially exceeds its identification or reach warrant", the
  D87 poster rubric's own threshold (as amended after review, below). The M10 rubric rows keep their names and weights; the DoD keeps its
  "Adaptation rule" row with the new specification. The M13 rubric lead and the
  template guide page now check the poster against the claim-to-evidence table, not
  the M9 note.
- **Surfaces changed.** M9 and M10 briefs and PDFs; M13 brief (rubric lead, generated
  block); `milestone_course_additions.yml` (M09 additions; M10 additions paragraph;
  D89 notes on both, the old notes kept as the record); the template (guide page rule;
  section bars from the list); the `ms08` and `ms09` workbenches (ms09's check now
  flags elements with no table row and lists the traced new ones); nb09's wrap-up;
  Studio 9/10 rows in `scripts/schedule_data/part3.py` (schedule, session guides);
  the Brightspace milestone pages; the schedule's M9 note.
- **Not changed.** M16's research note v2 keeps its own brief; it inherits the
  section structure only in practice. The rubric documents
  (`Evidence_Driven_Research_Poster_Rubric.*`) carry no M9-note wording and were not
  rebuilt.
- ⚠ **For Davi, outside the repository:** replace the M9 and M10 instructions and
  PDFs on Brightspace (M13's too, for the one-line rubric lead), attach the rebuilt
  `honr464_poster_template.pptx` to M9 and replace it on M10, and post
  `_announcements/2026-10-23_m9_note_is_your_poster_draft.md` **today**. It also
  withdraws the "nothing on the poster may be new" sentence of the 2026-10-21
  announcement.

**Amended the same day after the independent review (Codex, gpt-6-astra, max
effort, read-only; `~/.claude/codex-reviews/honr464/2026-10-23_d89_verdict.md`).**
All six findings were confirmed and fixed, and the table-snapshot part of Codex's
counter-proposal was adopted.

1. **Length and deadline contradictions.** M9's Purpose still said "one to two pages";
   it now says two to four. The Studio 9 and Studio 10 schedule rows ("submits
   tonight", "due at Friday's studio") and the M9 workbench checklist ("submitted the
   same day") now say Sunday, 11:59 PM, as D55 rules.
2. **One failure, one band.** A claim (M9) or a result, figure, or citation (M10) with
   no table row now sits in the rubric's Beginning band, matching its hard cap or
   penalty; Developing is reserved for a row that exists but traces thinly. Both
   briefs state that a cap and a penalty naming the same failure apply once, to the
   row they name. M10's Compass penalty now uses the D87 threshold, "a central claim
   that materially exceeds its identification or reach warrant"; a verb only slightly
   strong is scored at Proficient and not capped.
3. **The table is collected (the snapshot).** M9 rows are marked M09. M10 collects the
   current claim-to-evidence table in the contract file (submission table, Component
   2, a new Definition of Done row, the M10 PDF additions), every row marked with the
   milestone that added it and each row added since M9 naming its evidence, check, and
   boundary. M13 freezes the current table in the package and lists the rows added
   since the M12 peer review, each with its check (package row and a new Definition of
   Done row). The ms09 check now reads each row's milestone, evidence and check, warns
   on a row that names none, and says it is an inventory check, not a verification.
4. **Interval or a justified reason.** The Main result section, M9's results bullet,
   its Definition of Done and its Uncertainty row now ask for the interval or range the
   design supports or, where it genuinely carries none, the precise reason, matching
   the D87 poster rubric and Davi's 2026-09-16 guidance not to manufacture an interval.
5. **The M9 note is the history, not the ceiling.** The ms09 headline prompt now
   compares the poster line with its current table row and warrant, and its checklist
   says a line stronger than the note is fine when a newer row and check earned it.
6. **Generator guards.** `build_handout_pdfs.py` stops if a milestone in
   `poster_sections.TOKEN_MILESTONES` (M09) lacks `{{NOTE_SECTIONS}}` exactly once, or
   if any `{{…}}` token survives; `build_poster_kit.py` requires exactly one begin
   marker followed by one end marker. Fixtures for missing, doubled, misspelled and
   reversed cases fail with a message.

Declined from the counter-proposal for this term: stable row IDs (the milestone mark
carries the snapshot) and a separate fill-in scaffold (the workbench's section table
and the brief's per-section guidance serve). Codex's note stands that two to four
pages is defensible as a synthesis of existing work, not because of the notice
period.


## D90 — M11 is the final poster, graded with the poster rubric; M13 locks the print file (2026-10-26)

**Ruling (Davi, 2026-10-26).** M11 is where students finalize the poster: they work
only on their final poster, on the course template, following the poster rubric
and the feedback they receive on M10. The poster rubric grades **the M11 final
poster** (Davi's choice when asked, over keeping it on the M13 print file). M10
collects only the Studio 10 book milestone plus the poster draft on the template,
and must not point students to M13. Davi also renamed the M11 instructions file to
`milestone_11_final_poster.{md,pdf}`.

- **M11** (`milestone_11_final_poster.md`, title "Final Poster"; `course_config`
  title "Final poster"): rewritten. It works from three things only: the M10
  feedback (numbered `IR-M11-##` requests), the template (keep working in the M10
  file, follow its guide page), and the rubric. Files: `lastname_m11_poster.pdf`
  (final form, draft tag removed, slide 1 as one full-size page) and
  `lastname_m11.pdf` (Instructor Request Record, action-plan commitments, rubric
  self-check updated from M10, ledger rows). No venue contract, memo, content map,
  or new rehearsal. The storyboard, traceability sweep, reach check and required
  Poster Critic run are gone (the Poster Critic stays optional, as a last reading).
  Two scores, as M13 had: a 100-point **M11 process score** (final file on time and
  on the template 30, feedback worked on the board 25, rubric self-check 15,
  individual craft, ledger & closeout 20, carry-forward 10) inside Milestone
  Deliverables, and the **poster rubric**, now generated into M11 by
  `build_poster_kit.py`, as the 70% poster part of Poster Presentation.
- **Course-only instructions.** `milestone_course_additions.yml` gains
  `instructions: course-only` (M11). For such a milestone the brief's bridge says
  the instructions are complete on their own, the brief and PDF carry no book
  milestone page and no Colab how-to, the PDF's course section is titled *What to
  do*, and the schedule shows "M11 ✚" with no book link. The crosswalk still
  records the revisit of Book Milestone 10 (labels now "the final poster" for M11
  and M12). Machinery: `milestone_map.course_only()`, read by
  `build_milestone_anchors.py`, `build_handout_pdfs.py`,
  `milestone_carry_forward.pdf_block` and `update_schedule_badges.py`.
- **M10** (brief, PDF, workbench `ms09`): every M13 pointer now names M11 (draft
  until M11; do-not-know agenda for M11; the rubric grades the final poster at M11;
  Next: M11). It opens by saying it collects two things, the Studio 10 milestone
  and the poster draft.
- **M13** becomes the print lock of the M11 poster with only the M12 repairs (and
  any number the cold run corrects); its poster-quality rubric section is removed,
  its penalties turn a non-reproducing number or a missing source into a blocking-gate
  return, and Instructor/TA Evaluation still reads the locked poster (unchanged).
- **The rubric itself** stays eight criteria and 100 points. Two lines that assumed
  M13's package now fit M11's timing: criterion 4's verification status line says
  honestly what has been rerun and what is pending, and the reproduction cap reruns
  the traced notebook cell. The template guide says the draft tag is deleted in the
  M11 final poster and names M11 as the graded poster.
- **Propagated:** M12 (links, "final poster", rubric at M11), M15 (`0.70 ×` M11
  final-poster score), `final_project_grading_and_project_modes.md`,
  `ASSESSMENT_ARCHITECTURE.md`, `PROJECT_MILESTONES.md`, `course_config.yaml`
  scoring rule, `build_brightspace_kit.py`, `INSTRUCTOR_IMPLEMENTATION_GUIDE.md`,
  `project/poster/*` pointers and protocols, `handout_rewrites.yml` key,
  `schedule_data/part3.py` (meeting schedule, session guides, schedule page). A
  generator grammar slip ("the artifact … travel") was fixed on the way.
- ⚠ **For Davi:** on Brightspace, replace the M10, M11, M12, M13 and M15 instructions
  and PDFs, and update the gradebook so the Poster Presentation poster part is
  entered from M11. The 2026-10-21 announcement draft still says the rubric grades
  the poster at M13 and that nothing on the poster may be new; it was revised to
  match. Make sure the M10 feedback reaches students at least 48 hours before the
  M11 class, or its numbered requests cannot count (D80).

## D91 — The conference block rebuilt on QM 47400's post-lock sequence: M11 is the print file, M12–M16 follow the Expo, M17 is Studio 11 (2026-10-26)

**Ruling (Davi, 2026-10-26).** After reviewing what QM 47400 students submit after
their Nov 8 poster deadline, Davi rebuilt every HONR 46400 milestone after M10:

| M | Milestone | Due | Grading |
|---|---|---|---|
| **M11** | Final poster — **the print file** | Sun Nov 8, 11:59 PM, terminal | poster rubric (70% of Poster Presentation) + process score; Instructor/TA Evaluation reads it |
| **M12** | Presentation planning: audience, pitches, questions (QM 47400's M11) + Round 02 mentor-meeting confirmation | Wed Nov 11, 11:59 PM | 100-pt rubric |
| **M13** | Peer review: constructive, tangible feedback and questions for every other poster, from a shared folder of PDFs | Thu Nov 12, 11:59 PM | process score + the Peer Review component rubric |
| **M14** | LinkedIn invitation (QM 47400's M12) | Sun Nov 15, 11:59 PM | completion (100 / 50 / 0) |
| **M15** | Expo presentation confirmation: photo in front of the poster | Tue Nov 17, 11:59 PM | completion; the live presentation is scored at the Expo |
| **M16** | Conference reflection: survey in the first async session after the Expo, written plan to improve and complete the research in the second | Mon Nov 23 | short 100-pt rubric |
| **M17** | Reproducible package and the peer cold run = Book Milestone 11 | Sun Dec 6, 11:59 PM | 100-pt rubric + two blocking gates |

Davi's choices when asked: the old M13 lock's package, solo cold run and two
blocking gates **move to M17**; the old reflection becomes M16 (the conference,
the audience, and the plan; an optional updated poster at an honors symposium if
budget allows printing); M14 and M15 are graded **on completion**; the Round 02
confirmation goes **into M12**; the photo and the reflection are separate
milestones, so the chain is **M1–M17** (this supersedes D54's "there is no M17",
which concerned the Studio 12 milestone; Week 16 still carries none). He asked
that M12 mention the Fri Nov 13 in-class practice presentations **without a
date**, that M13 say classmates ask their prepared questions there, and that the
M16 brief carry **no dates**. M16 is graded with a short rubric; M17 presents Book
Milestone 11 only, so the research-note revision (Book Milestone 9 v2) left the
chain.

Defaults taken in implementation (recorded for review):

- **Carry-forward record (D80/D82) exempts M12–M16.** Their one-to-three-day
  cadence makes the 48-hour rule unmeetable, and M14/M15 are completion-graded;
  requests issued in those weeks are answered at M17 (`EXEMPT` in
  `scripts/milestone_carry_forward.py`).
- **One file per milestone** (`lastname_mNN.pdf`), the course's PDF rule, so the
  Round 02 confirmation is a section of `lastname_m12.pdf` rather than a second
  file.
- ~~Wed Nov 4 keeps an ungraded in-class reading round~~ — **withdrawn the next
  day; see "D91 amended" below.**
- **M13 forbids uploading a classmate's poster to an AI tool** (unpublished work
  carrying a name); AI may only tighten wording the student wrote.
- **M12, M13 (process score) and M16 are revision-eligible**; M11 is terminal;
  M14 and M15 have no revision window.
- **M17 requires the cold-run report each student writes on a colleague's
  package**, closing the gap an earlier audit note flagged in the old M16.
- The duplicated D80 adjustment block in the M11 brief (a D90 leftover) was
  removed, and M11 gained a Penalties section (late rule; a late file risks the
  print run).

**What changed.** Briefs: M11 edited; new `milestone_12_presentation_planning.md`,
`milestone_13_peer_review.md`, `milestone_14_linkedin_invitation.md`,
`milestone_15_expo_presentation.md`, `milestone_16_conference_reflection.md`,
`milestone_17_package_and_cold_run.md`; the five D50/D90 briefs moved under
`_research_project/2026Fall/_retired_d91/` with a status banner (DELETE NOTHING).
`course_config.yaml` (milestones, weeks, events, mentor Round 02 → M12, scoring
rules, GenAI touchpoint → M17); `planning/COURSE_BOOK_CROSSWALK.yml` (rows
M11–M17, gates moved to M17 with `before_event: package-freeze`);
`_research_project/milestone_course_additions.yml` (new course-only M12–M16
entries, M17 pure; the old entries kept under `retired:` with `retired_by: D91`);
validators (`validate_milestones.py` anchors, `validate_book_architecture.py`
M1..M17, `validate_calendar.py` Nov 8 label); generators
(`build_brightspace_kit.py` lists every milestone due in a week via `also_due`,
`build_schedule_docx.py`, `build_syllabus_docx.py`, `update_schedule_badges.py`,
`build_poster_kit.py` guide text); schedule data Weeks 11–16; notebooks nb10b,
nb11–nb16 and the ms09/ms10/ms12/ms13/ms14 workbenches (ms10 and ms12 retired in
place); protocols, GenAI role files and planning docs; new instrument
`surveys/conference_reflection_survey.md` with its Qualtrics import
`surveys/qualtrics_conference_reflection.txt`; announcements (new
`2026-10-26_conference_block_new_milestones.md`; the Nov 20 and Nov 23 async
announcements rewritten for M16).

**Unchanged.** Weights (Final Project 75: Milestone Deliverables 33 · Peer
Evaluation 12 · Peer Review 6 · Poster Presentation 12 · Instructor/TA 12),
Participation 9, IYT Practice 15, the poster rubric, the Nov 8 print run shared
with QM 47400, the Expo, Week 16 and the Dec 11 course reflection.

⚠ **For Davi, outside the repository:** (1) Brightspace — replace the M11
instructions and due date (Wed Nov 4 → Sun Nov 8), delete or hide the old M12–M16
assignments, create M12–M17 with the new dates, and add the Conference Reflection
Survey link to M16; the Milestone Deliverables mean now has seventeen items.
(2) Build the survey in Qualtrics from `surveys/qualtrics_conference_reflection.txt`
and set Force Response by hand. (3) Share the folder of final-poster PDFs with the
students by Wed Nov 11 for M13. (4) Post
`_announcements/2026-10-26_conference_block_new_milestones.md`. (5) The
honors-symposium reprint in M16 depends on budget; nothing is promised to
students.

**D91 amended (Davi, 2026-10-27) — every session from Oct 28 to Nov 6 is a poster
production lab.** Davi rejected the ungraded Wed Nov 4 reading round. All five
sessions from Wed Oct 28 to Fri Nov 6 (M27–M31) are dedicated to poster
development, as "Poster production lab": Wed Oct 28 and Fri Oct 30 build the M10
poster draft (M10 due Sun Nov 1); Mon Nov 2, Wed Nov 4 and Fri Nov 6 turn it, from
the M10 feedback, into the M11 final poster (the print file, due Sun Nov 8). The
Wednesday blocks keep the 50-minute frame and run as lab work plus one-on-one
instructor consultations at the boards. The book readings and their IYT due dates
for Oct 28 (research pitches, difficult questions) are unchanged; students read
them on their own, and the pitches are practised in Week 12 (M12). Structured peer
criticism now happens once, after the print file, at M13.
`project/poster/redteam_review_protocol.md` is bannered as not run this edition.
Changed: `scripts/schedule_data/part3.py` (M27–M31), nb10 and nb11 Lecture 2,
`PROJECT_MILESTONES.md`, `MILESTONE_PRESENTATION_MAP.md`, the implementation guide,
the poster production checklist, storyboard protocol and Poster Critic role, the
schedule page and both Word documents.

## D92 — The dress rehearsal is dropped: practice presentations move to Mon Nov 16, Fri Nov 13 becomes studio work time, and M12/M13 move to Sun Nov 15 (2026-11-09)

**Ruling (Davi, 2026-11-09).** The Mon Nov 16 dress rehearsal (meeting 35, nb13) is
dropped. The **practice presentations at the printed poster** move from Fri Nov 13
(meeting 34) to **Mon Nov 16 (meeting 35)**: each student presents the printed board
with the M12 pitches while classmates ask the questions from their M13 peer reviews,
then routes the questions asked (claims / communication / noise) and sets the capture
line for the Expo. **Fri Nov 13 becomes a studio work session on M12, M13 and M14**
(standard 5 / 40 / 5 frame). So that Friday is a real chance to work on all three,
**M12 (was Wed Nov 11) and M13 (was Thu Nov 12) move to Sun Nov 15, 11:59 PM**, the
same deadline as M14 (Davi chose this over keeping the dates).

**Consequences.**
- `course_config.yaml`: M12/M13 `due: 2026-11-15`; `events.practice_presentations:
  2026-11-16`; Week 13 topic "practice presentations and the Expo".
- `scripts/validate_milestones.py`: anchors M12/M13 → Nov 15; the unique-due-date rule
  now exempts the trio M12/M13/M14 (`SHARED_DUE`).
- `scripts/schedule_data/part4.py`: meetings 34 and 35 rewritten, 32 and 33 re-dated;
  Monday Nov 16 keeps the Monday 10 / 21 / 12 / 7 frame (lab meeting stays).
- nb13 retitled "Public Test: Practice Presentations and the Expo"; its required path
  is the practice presentations. **DELETE NOTHING (the sixth time):** the dress-rehearsal
  material (dress rotation, stale-run recheck on the locked lapop board, the three
  dispositions, the colleague rehearsal record) moves below the ⏸ as optional depth;
  `project/conference/dress_rehearsal_protocol.md` is kept behind a retirement banner.
- M12 and M13 briefs: only their Due lines change (the bodies already said "in class"
  without a date). Both PDFs regenerated.
- Schedule, material page, Brightspace kit, gradebook spec, protocols, planning docs and
  both Word documents regenerated or patched.

**Outside the repository (Brightspace, 2026-11-09).** Done: the M12 assignment's due
and end dates moved to Sun Nov 15, 11:59 PM (the calendar follows); the two scheduled
"Important Dates" announcements were corrected (Nov 9, which also gained a one-line
schedule-change notice, and Nov 16), and both stay scheduled for 10:00 AM; the Nov 30
and Dec 7 ones carried nothing affected. M13's assignment, date included, is owned by
the parallel M13-form session. **Owed by Davi:** replace the course file
`milestone_12_presentation_planning.pdf` with the regenerated PDF (only its Due line
changed); the browser could not upload a local file.

## D93 — M17 is split: M17 keeps the package, and a new M18 is the peer reproduction of a colleague's results (2026-11-30)

**Ruling (Davi, 2026-11-30).** Course milestone M17 is split in two.

- **M17 — Reproducible Package and Your Own Cold Run** (due Sun Dec 6, 11:59 PM,
  unchanged) keeps the requirement to submit the reproducible package, with the
  student's own cold run ("solo proxy; external cold run pending"), the repairs
  against that run, the two blocking gates and the second clean run. It is Book
  Milestone 11 on the book's own working-alone route. The **in-class package
  exchange on Wed Dec 2 is withdrawn**, together with the colleague's cold-run
  report and the response to it. Components renumber 1–9; the rubric row *Cold runs
  and the exchange (20)* becomes *Your cold run and its repairs (20)*; nothing else
  in the rubric, the gates, the carry-forward record or the revision rule moves.
- **M18 — Peer Reproduction: Rerun a Colleague's Results** (NEW, due **Fri Dec 11,
  11:59 PM**, Week 16). After the M17 deadline the instructor assigns each student
  one colleague's submitted M17 package (Mon Dec 7), in a rotation so nobody
  reproduces their own or, where the roster allows, the person reproducing them.
  The student reproduces it cold from the written instructions alone. **AI help is
  optional**; every AI-assisted step gets a ledger row, and a run without AI gets
  one row saying so. Deliverable `lastname_m18.pdf`: setup record, a number-by-number
  reproduction table (every poster number and its uncertainty), stalls and
  workarounds ranked by threat, a verdict (reproduced / after documented
  workarounds / partly / not reproduced) with a claim-boundary note, ledger rows,
  dossier line, and the printed rerun as an appendix. 100-point rubric (25/25/20/15/15).
  Scored on how well the package was tested, never on whether it reproduces. The
  report goes to the author as feedback and does not set the author's M17 grade.
  Course-only instructions; no carry-forward record (exempt like M12–M16); **not
  revision-eligible** (it closes the term).

**Consequences.**
- The chain is **M1–M18**; Milestone Deliverables is the equal-weight mean of
  **eighteen** scores. **No weight changes** anywhere (33 / 12 / 6 / 12 / 12 stand).
- D54's "Week 16 collects nothing as a milestone" is amended: Week 16 collects M18.
  Fri Dec 11's class is still the course-closing reflection (participation), and
  Lessons 38–40 remain IYT-only anchors: the Week 16 crosswalk row keeps
  `milestone: null`. M18 has **no crosswalk row**, because it presents no Book
  Milestone of its own; `scripts/milestone_map.py` now admits a live milestone
  without a row only when it is course-only and has a brief.
- `course_config.yaml`: M17 retitled, M18 added (`kind: peer`), Week 16 `milestone:
  M18`, Final Project includes/scoring rule M1–M18, Reproducibility Auditor optional
  at M18. `milestone_carry_forward.EXEMPT` gains 18. `validate_milestones.py`:
  N = 18, anchor M18 = Dec 11. `validate_book_architecture.py` skips rows with no
  milestone in the schedule check (it had passed only because Week 16 printed
  "None — …"). Schedule/docx/Brightspace-kit generators say eighteen.
- Briefs: M17 rewritten; M18 new; M13–M16 say eighteen / M1–M18. PDFs M17 and M18
  regenerated (M18's from its course-only additions entry, rubric band by band).
- `scripts/schedule_data/part4.py`: meetings 38–43 rewritten (no Wednesday exchange;
  Friday repairs against the student's own run; M18 developed Mon/Wed, due Fri).
  nb15 and nb16 rebuilt from their sources. Planning docs, GenAI Studio role docs,
  reproducibility templates and the For Instructors appendix updated.
- The ms13 "peer cold run" studio notebook (not linked from any live surface) is
  left as it is.

**Outside the repository (Brightspace, 2026-11-30, done in Chrome).** The course
file `milestone_17_package_and_cold_run.pdf` overwritten with the regenerated PDF
(the M17 assignment links to it; hash verified, no duplicate); the new
`milestone_18_peer_reproduction.pdf` uploaded; a **Milestone 18** grade item
(5231293, 100 points) added to *Final Project: Milestones*, whose even weight
distribution now gives all eighteen items 5.5556; a **Milestone 18** assignment
(folder 1693387) created on M17's pattern: due and end Fri Dec 11, 11:59 PM ET, PDF
only, instructions linking the PDF. The Schedule module only links the website.
**Announcements (posted on Davi's go-ahead, 2026-11-30):** "A change to Milestone 17,
and a new Milestone 18" published (2080994); the published Nov 30 "Important Dates"
post (2056045) edited as a minor edit (Dec 2 exchange removed, M17 line reworded, M18
assigned Dec 7 and due Dec 11 added); the scheduled Dec 7 post (2056046) gained the
same two M18 lines and stays scheduled for Dec 7, 10:00 AM. Both assignments
verified open for submission: visible, available since Aug 24, no release
restrictions, grade items visible and counted. As with every milestone, each
closes at its due time (end date = due date), so a late submission under the
−10/day rule needs special access.
The auto-commit's full-site render (fb53661) pruned 111 deck assets under
`docs/site_libs/revealjs` and `quarto-diagram`; they were restored from 6749a5b.
**Check before Mon Dec 7:** each package's permission determination before it
travels (an IRB-governed dataset may not be shareable with a classmate, and then the
reproducer runs what the access recipe and code allow).

---

## D94 — Issues reported in a studio feedback survey count for the materials extra credit (2026-12-01)

**Context.** The syllabus extra credit for issues in the course materials (0.25% each,
added to final Participation points) counts only issues reported by email and confirmed
in Davi's reply. A student pointed out that several of her error reports went into the
studio feedback surveys, whose open question asks for the first place the author should
revise. The survey record confirms it: five of her answers report specific errors
(Chapters 15, 22, 25, 29, 32) besides the Chapter 4 issue she also emailed.

**Ruling (Davi, 2026-12-01).** An issue described in a studio feedback survey answer
counts the same way as an emailed one, for every student. Davi checks it against the
survey record and confirms whether it is valid under the assignment's existing
definition (typos, factual errors, ambiguities, inconsistencies; unique and substantial
enough to warrant a revision). An issue reported in both places counts once. The
student adds a list to the same PDF (studio, chapter and section, what was reported).
Only the studio feedback surveys qualify, because they are submitted under a Purdue
username; the anonymous course evaluation and the no-name course reflection do not.
The deadline is unchanged: Fri Dec 4, 11:59 PM.

**No course rule is touched.** The survey's completion credit (Participation, D57) and
the issue's extra credit are separate credits, so nothing is counted twice. No weight,
deadline, or other extra-credit rule changes.

**Applied.** Brightspace assignment 1612830 "Extra Credit: Issues in Course Materials":
two paragraphs added to its instructions (one after *Reporting Process*, one under
*Submission Instructions*), all existing text kept; due date, end date, grade item,
category and visibility verified unchanged after the PUT. The syllabus `.docx` still
says "report via email" and was not regenerated (the term's last week; D62 applies if it
is ever rebuilt). The published Nov 30 announcement (2080486) still says "by email";
on Davi's go-ahead a short update announcement was published the same day
(2082373, 3:48 PM ET; text in `_announcements/2026-12-01_extra_credit_survey_issues.md`),
so all four students hear the rule, not only the one who asked.

## D95 — M18 becomes the evaluation of every other package, through a form; Mon/Wed of Week 16 are M18 work sessions and Fri Dec 11 is asynchronous (2026-12-04)

**Context.** The QM 47400 showcase runs on Friday, December 11, at 2 PM, so the last
HONR 46400 Friday cannot meet in person. D93 had made M18 one instructor-assigned
colleague's package, reported in `lastname_m18.pdf`, with Week 16's Monday and
Wednesday still teaching Studio 12's lessons.

**Ruling (Davi, 2026-12-04).**

1. **Mon Dec 7 and Wed Dec 9 are in-class M18 work sessions.** Monday opens with the
   instructor presenting the M18 instructions; there is no in-class review of anyone's
   work on either day. The Studio 12 lessons are not taught in class: Lessons 38–40
   stay assigned reading, their *It is your turn* sections stay due Mon Dec 7 and Wed
   Dec 9 under IYT Practice, and nb16 stays available as optional depth. The ten-minute
   lab meeting, Wednesday's colleague release-audit and round 2 of the Evidence
   Defences are not held; none carries a grade.
2. **M18 is the evaluation of every package other than the student's own**, three per
   student at n = 4, one response per package to the **M18 Peer Reproduction**
   Qualtrics form (`SV_1Oi2KdIpxA6X2bY`; instrument
   `surveys/m18_peer_reproduction_survey.md`; import file
   `surveys/qualtrics_m18_peer_reproduction.txt`). The form replaces
   `lastname_m18.pdf`. On Brightspace the student uploads a screenshot of each
   response's summary page, as a record (Davi's M13 practice).
3. **The M18 grade is the result of the student's evaluations.** Each response is
   scored out of 100 with the brief's new six-row rubric (cold run 20, reproduction
   table 25, stalls and threat ranking 20, verdict and claim boundary 15, feedback for
   the author 10, AI Research Ledger 10) and per-response hard caps; the M18 score is
   the mean of the per-response scores, a missing expected response scoring 0. A
   package absent from the folder by Wednesday leaves the mean over those present.
   The ratings and feedback go to each package's author as feedback and enter no
   one's grade. Late responses lose 10 points a day each, for up to three days.
4. **Fri Dec 11 is asynchronous** (the third async meeting: 43 = 40 in-person + 3
   async). The work listed for the day: the Course Reflection Survey with its
   confirmation screenshot, the Studio 12 feedback survey, the Final Project Peer
   Evaluation, the nb16 next-study agenda and the semester's last ledger row, and the
   third M18 response. Every due date stays where it was.

**No weight, due date or other activity changes.** M18 is still one of eighteen
equally weighted milestone scores, due Fri Dec 11, 11:59 PM, course-only, with no
carry-forward record, not revision-eligible. Participation, IYT Practice and the
Final Project shares are untouched.

**Applied.**

- `_research_project/2026Fall/milestone_18_peer_reproduction.md` rewritten (the
  assignment, six components, Definition of Done, the per-response rubric, hard caps,
  penalties, pitfalls); `milestone_course_additions.yml` M18 gains `submit_markdown`
  and new `additions_markdown`; PDF and the generated M18 rubric files rebuilt.
- `scripts/schedule_data/part4.py` meetings 41–43 rewritten (43 now `async-online`);
  `course_config.yaml` calendar (`in_person: 40`, Dec 11 async) and the M18 note;
  `scripts/validate_calendar.py` (label, 40 + 3); backbone, meeting schedule, session
  guides and `schedule.qmd` regenerated; `INSTRUCTOR_IMPLEMENTATION_GUIDE.md` §7–8.
- Qualtrics: survey built and published, force response everywhere but the optional
  box, self-review guard verified in preview, open Mon Dec 7 to Tue Dec 15 12:00 AM
  (the deadline plus three late days), response summary at the end.
- Dropbox: the view-only shared folder `HONR46400_M18_Packages` (under
  `_adm/student_research/2026Fall/peer_reproduction/`, gitignored), anyone with the
  link, downloads allowed, no expiry (the plan does not offer one).
- Brightspace: M18 assignment 1693387 instructions rewritten with the folder and form
  links, the grade rule and the screenshot step (due date, end date, grade item and
  score out of 100 verified unchanged after the PUT); the M18 PDF replaced in Manage
  Files; an UNPUBLISHED announcement (2085446, text in
  `_announcements/2026-12-04_m18_peer_reproduction_and_week16.md`) for Davi to review
  and publish, which presents the Friday asynchronous work.

**Left for Davi.** Publish the announcement; put the four M17 packages in the folder
after the Sun Dec 6 deadline; consider editing the scheduled Dec 7 "Important Dates"
post (2056046), which still says M18 is a colleague's package and Dec 11 is the last
class (suggested lines in the announcement file); the Brightspace M18 end date equals
the due date, so a late response's screenshot cannot be uploaded there (the form
itself stays open three more days). The syllabus `.docx` and the schedule `.docx` were
not rebuilt (D62); nb16's notebook text still describes the Friday reflection as
written in the room.

**Applied 2026-12-07 (morning of the first work session).** The announcement was
published (2085446). The M17 submissions were copied into the private student
folders, and every package was read before sharing; each package's data was checked
for anything about people (none was). The packages folder now holds each
complete package as submitted, plus the author's final printed poster so evaluators
can check its numbers. M17 reports that carry instructor requests or an action plan
were kept out, because those are personal (D82). Where the README exists only inside
the M17 report, that report went in with the package. Packages that reached Brightspace
without their runnable parts stay out until the author uploads them. The folder README
now says more packages arrive during the week. The form (Active, 0 responses), the
M18 assignment links and the public view-only link were verified. Per-author detail is
private: `_adm/student_research/2026Fall/peer_reproduction/2026-12-07_folder_fill_log.md`.
Post 2056046 is still an unpublished draft with the old wording.

## D96 — Participation's ±0.9 contribution adjustment is retired for this edition (2026-12-04)

**Context.** D57 made "other constructive contributions to the course" a documented
adjustment of at most ±0.9 points on the Participation ledger result, carried in the
Brightspace gradebook as the *Contribution adj. (Bonus)* column.

**Ruling (Davi, 2026-12-04).** He does not want the adjustment and deleted the
column from the gradebook. Participation is the ledger result,
`9.0 × (sum of the highest 12 credits) / 12`, plus the two syllabus bonuses (the
course-evaluation screenshot and the course-materials issue reports). No other weight,
credit, drop or formula changes, and IYT Practice is untouched.

**Retired in place, nothing deleted.** `course_config.yaml` keeps
`contribution_adjustment: 0.9` and gains `contribution_adjustment_retired_this_edition:
true` (no script reads either). Banners or notes in `surveys/participation_grading.md`,
`planning/ASSESSMENT_ARCHITECTURE.md`, `_project_docs/INSTRUCTOR_IMPLEMENTATION_GUIDE.md`
and `CLAUDE.md`. Statements elsewhere that the adjustment "never touches IYT Practice"
remain true and were left as written.

**Not changed, for Davi to decide.** The syllabus Participation paragraph (`syllabus.qmd`
and the `.docx`), nb01's weights table, `brightspace/gradebook_spec.md` and the
generator strings in `scripts/build_brightspace_kit.py` still list "other constructive
contributions" among what Participation covers. With the adjustment retired, that
clause has no mechanism.

**Applied 2026-12-07 (Davi: "Yes, remove it").** "Other constructive contributions"
is removed from what Participation covers: `syllabus.qmd` (rendered), the syllabus
`.docx` generator and the regenerated `.docx` (D62 check first: Davi's Nov 30 file held
no hand edits, only the D95 Week 16 titles differed; his copy was kept aside), nb01's
weights table (source edited, notebook rebuilt; the one cell line is the only content
change), the Brightspace kit label and the regenerated `brightspace/gradebook_spec.md`,
and the Participation rows of `planning/ASSESSMENT_ARCHITECTURE.md` and
`planning/COURSE_MASTER_PLAN.md`. The rule text describing the retired adjustment stays
behind its banners.

## D97 — The course reflection survey is revised and opens in Wednesday's class (2026-12-09)

**Context.** D95 made Fri Dec 11 asynchronous, so the course reflection the
instrument said was "answered in our last class" could no longer be answered in the
room on Friday. Davi asked (2026-12-09) for students to start it in class that day at
1:20 PM, and for the survey to cover what the course did, the student experience,
the level of learning before and after the course, whether they would recommend it,
and how to improve it.

**What changed (live in Qualtrics `SV_e9SBBr3EWozGLmS`, published 2026-12-09).**
- New block *What you learned: before and now*: two 11-row matrices (`level_before`,
  `level_now`) on one five-point behavioural scale, mapped to the seven syllabus
  learning outcomes, plus `learning_change`. They replace the after-only `readiness`
  matrix. The before column is a retrospective self-report, read as a lead, never
  as a measured gain.
- New block *Your experience in the course*: `overall`, an eight-statement agreement
  matrix `experience`, and `experience_why`.
- `components` gains *Presenting at the Expo* and *Reproducing your colleagues'
  packages (M18)*; `hardest_stretch` names M17–18; `recommend` and `advice_next`
  say "friend or colleague".
- Intro: about thirty minutes, started in the last class meeting, finish later on the
  same device. A custom end-of-survey message now names the survey and the
  Brightspace item (the live survey had still shown Qualtrics' default).
- Availability: opens **Wed Dec 9, 1:00 PM** (was Fri Dec 11, 12:00 AM); still closes
  Sat Dec 19, 12:00 AM. 19 of 21 items forced; anonymized; 0 responses existed when
  the old blocks were removed (they sit in the Qualtrics trash).

**Unchanged.** Due Fri Dec 11, 11:59 PM; one participation credit for completion; the
promise to read answers only after final grades. Brightspace *Participation:
Reflection Survey* (folder 1612833) keeps its dates; only its instructions were
updated (Wednesday start, thirty minutes, the new confirmation wording).

**Open for Davi.** The folder's end date equals its due date, so the seven-day
half-credit window of the participation rule cannot be used through it unless the end
date is extended.

## D98 — The student-reported EDR|AI errors credited on 2026-12-14 are fixed in the English book (2026-12-14)

**Context.** On 2026-12-14 Davi credited the materials extra credit (D94) from a
validation pass that ran every reported chapter's code (SEED = 464) and checked the
text as it stood at report time (private record:
`_adm/student_research/2026Fall/reviews/2026-12-14_extra_credit_issue_validation.md`).
Ch. 4 (`7a14d6d`) and Ch. 1 step 8 (`f824f9d`) were already fixed. Eight items were
still in the book at HEAD. All eight are fixed here, in the English edition only (the
PT/ES translations stay frozen, D36, and the items join their resync backlog).

**Fixed.**
1. **Ch. 22 §22.3** said "at most one in six municipalities is *confirmed* to post on
   time" and "for most of the state you simply do not know". The chapter's own code
   gives 102 of 240 confirmed (printed 42%), a 42% to 76% range, and 80 of 240
   unretrieved (a third). The prose now states those numbers, and the block prints the
   confirmed count. The data were not touched: the text moved to the evidence, as in
   `7a14d6d`.
2. **Ch. 25 §25.3** decided PASS/FAIL with cutoffs it never explained (vehicle < 1 mm,
   antibiotic > 5 mm), against its own "never a pass line" and its warning that an
   assay which detects a strong antibiotic can still miss a 1 mm shift. The block now
   fixes the size of solvent effect that would matter *before* any plate is read, adds
   a blank disk, and reports every condition as a difference from the blank with a 95%
   interval (t multiplier, ten plates), then says whether the declared 1 mm lies above
   the vehicle's interval. No PASS/FAIL is printed. The block was kept to 33 lines so
   its Studio 8 code slide stays legible.
3. **Ch. 25 measurement scale.** The worked example read a no-effect disk as 0.0 mm
   (ring width); the simulation read 6.3 mm (zone diameter, disk included). Both now use
   the diameter with the 6 mm disk included, stated in the prose; the clip at zero and
   the 1.2 mm noise (wider than the simulation's) are gone. The simulation and its
   figure are unchanged.
4. **Ch. 32 §32.3** used overlapping 95% intervals on two means as the reason a gap
   "might be noise", and the code's only test was `intervals overlap`. The prose now says
   overlap does not settle it and gives the interval on the gap itself (3.2 points,
   95% interval -2.2 to +8.6); the code prints it; the honest headline quotes it.
5. **Ch. 1 §1.5 step 5** said "scope it the same way" with no antecedent, then gave a
   prompt for five candidates after asking the reader to choose between two. The step
   now names steps 2 to 4 as the checks, and the prompt is offered as a pool from which
   at most one row becomes the second candidate.
6. **Ch. 16 §16.3** justified the forbidden sentence as a "causal, deployable claim the
   design never tested", mixing identification with reach. It now says the random slot
   identifies the effect for one probe track in these sessions, and the sentence fails
   on reach, not on identification.
7. **Ch. 24 §24.2** said people mix up robustness and sensitivity checks but never gave
   the dividing line. One paragraph now does: a robustness check swaps one defensible
   choice for another; a sensitivity check asks how wrong an unverifiable assumption
   must be before the conclusion changes.
8. **Ch. 37.** (a) §37.3's code set missing values in `turnout` while the comment,
   output and text spoke of missing registrations: a comment now says turnout is
   ballots over registered voters, so a missing registration count leaves turnout
   undefined, and the printed label says so. (b) Milestone 11 asks for a package
   "licence" the chapter never explained: §37.2 now defines **licence** and separates the
   data's licence (recorded in the provenance note; decides whether the file may be
   shared) from the package's own `LICENSE`. (c) The code comment that called the pinned
   seed "sin four" now says "sin two", matching the chapter's list (found during
   validation, not a student report).

**Propagated.** The seven affected slide plans were reread, revised where their text
repeated the old claims (ai-as-programmer, negative-tests, research-posters,
experimental-descriptive, robustness-sensitivity, research-packages; curiosity-to-problem
needed no change because step 5 sits in the builder-owned "It is your turn"), and
restamped. Studio decks 01, 05, 07, 08, 10 and 11 rebuilt from the book; companion
notebooks and `_iyt-rubrics.qmd` regenerated. No course notebook, milestone brief, weight
or date changes.

**Left open (validation findings, not student reports).** Ch. 17 says the contract runs
"in fixed order" but gives two orders; the Ch. 1 companion notebook asks for seven log
fields where the chapter asks for four.
