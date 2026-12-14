# TRANSLATION_BACKLOG.md — deferred PT/ES work under the D36 freeze

**Status: FROZEN (D36, 2026-07-31).** PT/ES are not edited or rendered during
Phases 1–4 of the D35 build. Every PT/ES page carries a development notice
(injected by `book-pt/_lang-switcher.html` / `book-es/_lang-switcher.html`)
naming the English edition as the version of reference. This file is the
complete ledger of what the end-of-project translation pass must cover; an
item missing here is a defect. The 6.2 release blocker lives on: translations
may not ship *as current* before this backlog is worked and cleared.

**Freeze baseline:** commit `50f6ce9` (2026-07-31). The authoritative diff for
"what changed in English during the freeze" is
`git diff 50f6ce9..<end> -- book/` — this list annotates it, it does not
replace it.

## A. Already stale at the freeze (pre-existing debt)

1. **ch14 (PT/ES)** — round-4 verdict §6 (T1), exact fixes:
   - PT "o modelo **acerta** os coeficientes" → "ajusta"/"estima" (training
     fits coefficients; it does not get them right by definition).
   - PT `distância` / ES `distancia` for model-selection bias → "diferença
     com sinal entre..." / "diferencia con signo entre..." (the code computes
     a SIGNED gap; 36.4% of worlds are negative).
   - The noise-extension sentence (EN's old "raise the noise and watch all
     three grow") → the corrected EN wording: rerun several noise levels and
     compare mean, median, frequency, and maximum separately; a single seeded
     extreme need not move monotonically (verified: max FALLS at noise 0.70).
   - Then re-verify the whole chapter sentence-by-sentence against settled EN.
2. **ch21, ch22 (PT/ES)** — NEVER crossed. Both hold pre-correction text
   (spec-curve/estimand and null-spread content). Translate from settled EN
   only; round 4 explicitly gated their crossing.
3. **Preface bounded-claim fix** — applied to EN `book/index.qmd` on
   2026-07-31 (A1 mitigation: "guided path" phrasing, hard-coded "37"
   removed). `book-es/index.qmd` (~line with "37 secciones") and
   `book-pt/index.qmd` (lines ~79–86, "as 37 seções … caminho completo")
   still make the retired claim.
4. **ch25 grammar + emphasis (PT/ES)** — round-4 T2: `status é não
   identificada` / `estado es no identificada` attach a feminine participle
   to a masculine noun → `não identificado` / `no identificado` (or make
   resposta/respuesta the explicit noun). Also remove the repeated bold card
   labels and italicized status phrase (BOOK_VOICE_POLICY: bold at first
   definition only).

## B. Structural changes accumulating during the freeze (Phases 2–4)

5. **Two new lessons** (uncertainty foundations; ethics & data governance) —
   full translation, including seeded-simulation labels localized via
   `scripts/build_book_sim_figures.py`.
6. **Spine reorganization** — manifest-generated `_quarto.yml` order, any
   chapter renumbering, hard-coded chapter-number prose references swept to
   links. PT/ES `_quarto.yml` must be regenerated to mirror the EN manifest.
7. **Station workbooks (12) + versioned Research Contract** — new files,
   full translation.
8. **De-coursing edits** — Part VI retitle, ch33 dossier→note, ch37
   medium-neutral release audit, course-lab paragraphs moved out of chapter
   bodies, F10 reframing, preface updated to the stations spine.
9. **Authored rubrics** (`planning/BOOK_ASSESSMENTS.yml`) — localized rubric
   cells replace the auto-derived IYT rubrics in PT/ES companions.
10. **References apparatus** — `references.bib` shared; any in-prose citation
   sentences translated.
11. **PT/ES companion notebooks** (`notebooks/book/pt/`, `notebooks/book/es/`)
    — regenerate with `scripts/build_book_notebooks.py` ONLY after the PT/ES
    chapters are resynchronized (the generator skips PT/ES during the freeze).
12. **D40 milestone restructure (2026-08-03)** — each studio now has TWO
    generated pages: the opener (milestone anticipation, `#checkpoint` legacy
    anchor, lessons with per-lesson contribution lines) and a **Milestone
    chapter** closing the part (practice steps, versioned record, rails,
    rubric, workbook badge). PT/ES must regenerate both page sets from
    `build_station_pages.py` + localized `BOOK_STATIONS.yml` milestone fields
    (`milestone_title`, `milestone_reason`, `hands_forward`, `contributions`),
    regenerate their TOCs (milestone chapter last in each part), and replay
    the reworded rubric texts in `BOOK_ASSESSMENTS.yml` (station/checkpoint →
    studio/milestone), the preface and "How this book is organized" milestone
    prose, the studio-continue pointer blocks in the last lesson of every
    studio, and the For Instructors milestone-disambiguation note.
13. **D40/D42 page behaviors** — `book/_page-behavior.html` (body links open
    in a new tab; References heading demoted to h2) and the `_quarto.yml`
    lines `reference-section-title: References` (D42 renamed it from
    Bibliography) + `include-after-body: _page-behavior.html` must be
    mirrored into `book-pt/` and `book-es/` (localized section title:
    "Referências" / "Referencias") when the freeze lifts.
14. **D43 research-first on-ramp** — localize: the Studio 1 `opening_move`
    (four lines, no-AI stop) + retitle ("Begin the research and govern the
    work"), the ch1 bridge and widened step 2, the preface's research-first
    paragraphs and the narrowed RDSS sentence (MIDA, companion-not-
    substitute), the road-and-rails figure (labels already staged in
    `build_book_part1_figure.py` L dicts — rerun with the freeze lifted),
    the *Optional depth* labels on eight Studio 1 prompts, and the
    Studio 1–4 `practice_kit` blocks (worked example / faded task /
    starter / verification).

19. **Lesson title de-coursed (2026-08-05).** "The Student as Research
    Director" → **"You as a Research Director"**, matching the book's
    second-person voice rule and the CRC proposal's ToC. EN only; PT/ES
    still carry the third-person title. Identity is unchanged and must
    stay so: the file
    `part1-research-with-ai/02-the-student-as-research-director.qmd` and the
    `url_path` keep the old slug (D35 P9 — a rename or URL move fails the
    build). Translate the display title only. (The companion notebook was
    renumbered to `ch03_the_student_as_research_director.ipynb` by the
    2026-08-27 display-order pass; `companion` is outside the A10 identity
    gate, which covers `id` and `url_path` only.)

20. **D48 attribution pass (2026-08-05).** The plagiarism-risk audit's
    corrections were applied to ENGLISH ONLY; PT/ES still carry the
    uncredited text and must replay every item when the freeze lifts:
    - **Point-of-use framework credit** where each pathway is first
      taught: ch11, ch12, ch13, ch15 gained an opening sentence naming
      RDSS's design library; ch14 gained the sentence saying prediction
      is EDR|AI's own fifth pathway, extending rather than adapting it.
    - **MIDA credited to its authors** at first teaching in ch9 and
      ch16 (Blair, Cooper, Coppock & Humphreys), and **diagnosand**
      credited as their coined term in ch10.
    - **Two definitions widened for fidelity** in ch9: the data strategy
      now includes measurement, the answer strategy now includes
      uncertainty and interpretation. ch16's one-line MIDA gloss matches.
    - **ch11's four groups are no longer "nested"** — the frame can miss
      eligible units and carry ineligible ones and duplicates, with the
      Groves citation moved up to the definitions.
    - **ch5**: the surprise definition reworded away from the *Science*
      essay's own phrasing, and an adaptation credit added under the
      Einstein/Zahavy cycle diagram.
    - **ch27** cites WCAG 2.2 for the accessibility standard (Crameri
      keeps the color-vision evidence); **ch31** separates what ICMJE
      requires (tool + purpose) from the book's own verification column;
      **uncertainty-foundations** gained the RDSS inquiry/estimand
      lineage sentence.
    - **Generated pages** (from `planning/BOOK_STATIONS.yml`): Studio 1's
      milestone reason names Tom Zahavy and cites the position paper;
      Studio 4's milestone reason credits MIDA and the
      declare-and-diagnose loop; the MIDA step carries a parenthetical
      credit; "diagnosands" was replaced by plain language in the
      produces line and the Milestone 4 rubric
      (`planning/BOOK_ASSESSMENTS.yml`).
    - **New bibliography records** to localize: `blair2019declaring`
      (APSR, CC BY 4.0) and `w3c2024wcag22`; the `blair2023rdss` note no
      longer says EDR|AI "translates" RDSS.
    - **Three new generated figures** (`scripts/build_book_concept_figures.py`):
      `mida_map.png` (ch9), `diagnose_loop.png` (ch10),
      `sampling_groups.png` (ch11). PT and ES label dictionaries are
      already written in the script; rerun it with the freeze lifted and
      the localized figures build themselves.

## C. Verification required before the freeze lifts

12. **Human PT/ES methods review** — required by round 4: an English
    substring scanner cannot certify translated meaning; a human methods
    reader per language signs off on ch06/09/10/12/13/14/15/18/21/22/25/32 at
    minimum. Davi schedules this.
13. **Misconception gate over PT/ES** — extend/verify
    `planning/MISCONCEPTION_MANIFEST.yml` translated `rejects` families
    against the resynchronized text; `validate_misconceptions.py` green.
    Round-4 G4 addition: the `numbers:` evaluator must gain PER-EDITION
    claims — PT/ES numeric prose AND localized alt text for ch14/ch15/ch22
    (and any new seeded figure) — so a decimal-rendering drift in one
    language fails on its own.
14. **Sync validator over all three editions** — `validate_book_sync.py`
    restored to three-edition scope (EN-only scope during the freeze).
15. **Remove the freeze apparatus** — delete the development notices from
    both `_lang-switcher.html` files, restore any EN-page language buttons
    repointed to the PT/ES index (Phase 3) back to per-page counterparts,
    restore CLAUDE.md §6 to the resynchronize-on-every-edit rule, and mark
    this file CLEARED with the closing commit hash.

---

## D. Verification queue (not translation — logged here for visibility)

**Regulatory anchors for the ethics lesson, UNVERIFIED by the assistant.** A
partner run retrieved and quoted primary sources (US Common Rule §46.101/.102/
.116 on eCFR; EU GDPR Arts. 3–6, 9, 28, 32, 89 + Recitals 26/159 on EUR-Lex;
Canada TCPS 2 Introduction and Chapters 2–3) supporting four claims: that
course-based student research is expressly in scope in at least one national
framework; that intent to publish is not the test; that a public-information
exemption can require BOTH public availability and no reasonable expectation
of privacy; and that "processing" includes disclosure by transmission.

The assistant could NOT independently retrieve these (ethics.gc.ca returned a
certificate error; ecfr.gov redirected to an unblock page), so **no regulatory
text or citation was added to the chapter**. The chapter teaches the
principles jurisdiction-generally instead, which is correct either way.

If Davi wants the chapter to name and cite frameworks — which would strengthen
it — the sources must be retrieved and read first. The partner transcript with
its quotes and URLs is at
`_adm/codex_collab/2026-07-31_ethics-lesson/partner_raw.txt`.

**Review round (2026-08-05).** Codex reviewed the D48 pass: 12 findings applied (see DECISIONS D48 review round). New EN-only items to replay in PT/ES beyond item 20 above: the corrected MIDA figure row labels ("what you want to learn" / "how you will learn it" — PT/ES strings already in the figure script), the redrawn sampling figure with undercoverage / overcoverage / duplicate (PT/ES strings also in the script), ch11's three coverage terms, ch5's audience-level surprise framing, ch10's corrected RDSS subtitle, ch27's WCAG web-scope qualification, Studio 5's route-table credit, and the ch9/ch10/ch16 "It is your turn" credit sentences.

**Dataset bundle renamed (2026-08-23).** The student dataset bundle is now
`notebooks/data/data.zip` (was `honr46400_datasets.zip`), and its members are
stored under `notebooks/data/` inside the archive so the offline fallback in
`load_course_data()` resolves. The English `book/for-instructors.qmd:51` link
was repointed; the frozen translations still name the old file and must be
updated when the D36 freeze lifts:

- `book-pt/for-instructors.qmd:52`
- `book-es/for-instructors.qmd:54`

21. **Companion notebooks renumbered to display order (2026-08-27).** The
    D45 flip and the D50 conference block left every companion carrying its
    authoring-time number, so Chapter 1's badge opened `ch05_*.ipynb`. All
    39 stale companions were renumbered to their current display position in
    all three editions, and the PT/ES chapter badges were repointed to match.
    This is an identity-only change: no PT/ES prose was touched, and the
    freeze still holds. Nothing to translate; listed so the resync does not
    treat the new filenames as drift.

22. **Nine new concept figures, seven of them with NO PT/ES strings
    (2026-09-04).** `scripts/build_book_concept_figures.py` grew from three
    builders to twelve. The file's own convention is that frozen editions stay
    current so the translation pass can simply rerun the script, and two of the
    nine hold to it while seven deliberately do not:

    - **`inquiry_compass.png` (ch06) and `declaration_anatomy.png` (ch07)** —
      EN, PT and ES strings all present. Nothing outstanding; rerunning the
      script with the freeze lifted emits all three editions.
    - **Seven builders are `L["book"]` only.** Both `L["book-pt"]` and
      `L["book-es"]` hold five keys where `L["book"]` holds twelve. The seven
      missing from each (dict key → the PNG it draws), verified by importing
      the module and diffing the edition dicts:

      | key | figure |
      |---|---|
      | `leadloop` | `retrieval_verification_loop.png` |
      | `provenance` | `provenance_chain.png` |
      | `codeloop` | `ai_coding_loop.png` |
      | `verbgate` | `claim_boundary_verb.png` |
      | `capsule` | `reproducibility_capsule.png` |
      | `uln` | `uln_move.png` |
      | `criticalpath` | `critical_path.png` |

      Fourteen blocks in all (seven per edition). They must be authored before
      the freeze lifts: `main()` skips inactive editions before it reads any
      strings, so the gap is invisible today, but the moment `ACTIVE_EDITIONS`
      includes a translated edition the per-builder `strings[key]` lookup
      raises `KeyError`.

    This was a deliberate, declared choice by the authoring session, not an
    oversight: it declined to commit figure text it could not check in PT/ES.
    Recorded here because this file's header is explicit that an item missing
    from it is a defect.

    **Two things the translation pass must do, not one.** Authoring the
    fourteen missing blocks is the obvious half. The other half is that these
    are FIGURES: every string is baked into a PNG at build time, so a
    translated string that overflows its box silently produces an unreadable
    diagram. PT and ES both run longer than English for the same content.
    After authoring, rerun the script for all three editions and **open every
    generated PNG** — the script cannot detect collision or clipping, and no
    validator checks rendered figure text.

23. **Chapter defects logged separately (2026-09-04).** Three verified
    chapter inconsistencies now live in `planning/CHAPTER_DEFECTS.md` (D-01 and
    D-02 in ch32, D-03 in ch37). They are ENGLISH defects, so they are not
    translation debt — but if any is fixed while the freeze holds, the fix
    becomes an EN-only change that this backlog must replay. Check that file
    when the freeze lifts.


24. **CORRECTNESS divergence — ch04 checkout worked example (2026-09-08).**
    This is the first item here that is a **correctness** divergence rather than
    a stylistic or structural one, and it therefore **hard-gates** the
    end-of-freeze sync: PT and ES currently ship a chapter whose prose states a
    number its own code does not produce, and a defended claim the constructed
    log cannot support. Both were reported by a student, verified, and fixed in
    ENGLISH ONLY on 2026-09-08 (D36 forbids touching the frozen editions).

    `book-pt/part1-research-with-ai/03-specify-delegate-interrogate-inspect-verify-document-defend.qmd`
    and its ES sibling still carry, and must be replayed against the settled
    English text:

    - the AI failure case's headline number: **50 percent → 39 percent**, in
      both the report sentence and the "collapses the … to about 6" sentence.
      The chapter's own block prints `+39.02%`, never 50;
    - the Defend sentence: the unbounded "converted about 6 percent better …
      among shoppers … during the five days both were live" → the bounded
      version that names both scales (0.24 percentage points, 6 percent
      relative, twelve purchases) and states plainly that the log records
      neither how visits reached each version nor whether shoppers returned, so
      it does not establish better performance;
    - the two new bolded definitions, **percentage-point difference** and
      **relative increase**, which must be translated as terms, not paraphrased
      (the confusion between them is what the student hit);
    - the new `> **A question that often comes up here:**` block;
    - "same days" → "same weeks" and "a single day" → the week-2 hand check,
      everywhere: the constructed log has columns `version`, `week`, `bought`
      and no day field at all, so the old instruction cannot be carried out in
      any language;
    - "A lift I cannot reproduce is a rumor" → "A result I cannot reproduce is
      a rumor" in the epigraph ("lift" is undefined at that point), plus the
      matching `quote:` in `planning/BOOK_SLIDE_PLANS/sdiivdd.yml`;
    - the red-team prompt, now carrying the bounded claim;
    - the **one code fence became two** (log construction, then a `report()`
      helper printing counts and both scales). Regenerate
      `notebooks/book/pt/ch04_*.ipynb` and `notebooks/book/es/ch04_*.ipynb`
      after the sync: their cell COUNT changes, not just their text.

    The counts in `cells` were deliberately **not** changed. Three independent
    reviewers (two workflow judges and the Codex partner run) rejected tuning
    the constructed data to make the wrong sentence true; the record is in
    `planning/CHAPTER_DEFECTS.md` D-04.

## D83 — Further Research Routes (2026-09-25), EN only

Everything below exists in English only and must be translated at the
end-of-freeze pass:

- **Six new lessons.** The chapters `book/part7-further-routes/{natural-experiments,
  survey-experiments,audit-studies,text-as-data,qualitative-inquiry,
  evidence-synthesis}.qmd`, the opener `further-routes-overview.qmd`, and the
  appendix `book/further-designs.qmd`. Each needs its PT/ES file and its PT/ES
  companion notebook: `notebooks/book/{pt,es}/ch41…ch46`.
- **The new sections in ten existing chapters.** git diff 3324345 over:
  - ch10, the declare-diagnose file
  - ch11, 12, 14, 15 and 16
  - ch17 and 18
  - ch25 and 32

  Also sync ch12's repointed IYT step 4 and the part1-overview "Choose your
  path" paragraph.
- **Preface.** The paragraph on Further Research Routes and the field guide in
  `book/index.qmd`.
- **Five new sim figures.** Their label keys in `L["book"]` in
  `scripts/build_book_sim_figures.py`: `ne_*`, `se_*`, `aud_*`, `tad_*` and
  `es_*`. The functions fall back to EN labels, so `--editions all` works
  today but renders English text.
- **Generator strings, EN only.** The Studio 5 "Beyond the five pathways"
  section (`further_routes_intro` in BOOK_STATIONS.yml and the generator
  heading), the further-route station pointer, and the notebook generator's
  further-routes closing line and rubric sub-heading.
- **New PT/ES registry and TOC entries**, when those editions unfreeze:
  - the `sections:` registry entries;
  - BOOK_REVIEW_STATUS keys;
  - the TOC section.

## D98 — Student-reported errata (2026-12-14), EN only

Carry each into `book-pt/` and `book-es/` at the resync. See
`_project_docs/DECISIONS.md` D98 for the reasoning.

- **Ch. 22 §22.3** (`19-ai-as-programmer`): the "one in six" sentence becomes
  102 of 240 confirmed, 42% to 76%, a third unknown; the block gains the
  `confirmed on time` print line.
- **Ch. 25 §25.1 and §25.3** (`22-diagnostics-and-negative-tests`): the
  measurement-scale sentence (diameter, disk included, blank reference), the
  new lead-in, and the rewritten worked-example block (blank disk, pre-declared
  1 mm, differences with t intervals, no PASS/FAIL).
- **Ch. 32 §32.3** (`27-research-posters`): overlap is not the test; the gap's
  interval (-2 to +9) in the prose, the code and the honest headline.
- **Ch. 1 §1.5 step 5** (`05-from-curiosity-to-a-research-problem`): steps 2-4
  named as the checks; the prompt is a pool for one second candidate.
- **Ch. 16 §16.3** (`13-experimental-descriptive-research`): fails on reach,
  not on identification.
- **Ch. 24 §24.2** (`21-robustness-and-sensitivity`): the dividing-line
  paragraph.
- **Ch. 37 §37.2-§37.3** (`34-open-and-reusable-research-packages`): the
  licence paragraph, the missing-registration comment and print label, and
  "sin two" in the seed comment.
