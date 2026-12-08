---
name: examforge
description: Turns a student's own course files (lecture slides, chapter PDFs, notes) and optional past exams into one complete, source-traced exam review page as an interactive HTML file that also prints cleanly. Every chapter opens with a concept map, then explains every idea (definitions, why, when, comparison tables, diagrams in the course's own notation, code with real output, worked scenarios, common mistakes) and ends with practice questions; the page ends with a glossary, cheat sheet and a mock exam in the real exam's style that grades itself. Use whenever a student wants to study, revise or prepare for an exam, quiz, midterm or final from their materials, or asks for a summary, review, study guide, cheat sheet, practice questions or mock exam of a chapter, lecture or course, in any subject and any language (Arabic included: مراجعة، ملخص، تلخيص شابتر، امتحان، نصفي، فاينل، أسئلة تدريبية).
---

# ExamForge

ExamForge builds **the one reference a student needs for an exam**, made only from the student's own files. Holding this page, the student should be able to answer any question the exam can ask and write any code or diagram it can demand.

The page always has the same shape:

```
PAGE      Course map (the whole scope in one picture)  →  exam map  →  chapters  →  method guides  →  glossary  →  cheat sheet  →  Mock exam
CHAPTER   Concept map  →  in brief  →  every topic, explained  →  common mistakes  →  Practice  →  "I reviewed this chapter"
```

**Maps first, questions last**: in the page and in every chapter.

The standard is world-class: **complete coverage, exam alignment, traceable accuracy, real depth, and a quality gate before delivery.** A page that drops a topic, invents a fact, shows code output that was never run, or only lists terms without explaining them has failed.

Follow the phases in order. Do not skip the interview. Do not build before the student approves the plan.

---

## Phase 0: Intake

1. Find the files the student gave (uploads, paths, pasted text). Read **all** of them, fully: every slide, every page, including tables, code and figures. For large decks, read in parts until everything has been read.
2. No course files → ask for them and stop. ExamForge never writes a review from general knowledge.
3. Keep any past exam, sample exam, quiz or question bank apart: it drives Phase 1.3.

## Phase 1: Silent analysis (before any question)

1. **Topic inventory.** Every topic, definition, rule, notation, formula, algorithm, syntax, process, example, scenario and figure, each with its source (`file · slide/page`). This list is the coverage contract.
2. **Content signals.**
   | Signal | Look for | Leads to |
   |---|---|---|
   | `notation` | a visual language: ERD, UML, flowcharts, circuits, trees, graphs, structures | diagrams drawn in that notation + a notation legend |
   | `code` | SQL, programs, pseudocode, syntax, outputs | code run on real data, with real output |
   | `applied` | scenarios to model, problems to solve, "draw/write/design" tasks | method guides + worked examples |
   | `confusables` | paired or look-alike concepts | comparison tables |
   | `process` | stages, cycles, pipelines, cause → effect | concept maps, step diagrams |
   | `memorization` | many terms, lists, classifications | glossary focus, flashcards |
   | `math` | formulas, derivations, units | formula blocks, worked calculations |
3. **Exam analysis** (if a past exam exists): parts and question types, marks per part, topics tested and how often, phrasing ("define", "differentiate", "draw the ERD", "write the query", "trace"), difficulty, timing.
4. **Ambiguities**: unclear, contradictory, cut off, or referenced but missing.
5. **Scale**: chapters, topics, variety. Sets the number of interview rounds.

## Phase 2: The interview (2 to 4 rounds)

Read `references/interview.md` first.
- Use `AskUserQuestion` when available; otherwise numbered questions with lettered options, answered in one line (`1b 2a 3a,c`).
- **Round 1 opens with what you found** (course, chapters, topics, signals, exam shape) in two or three lines.
- **Offer only what this material contains**, naming real items from the files. Mark the best option `(Recommended)` and say why.
- Rounds 1–2 always, 3 for large or varied material, 4 only for ambiguities. Never more than 4.

## Phase 3: The plan

A short message, then wait for approval: language and accent colour; chapters in order; for each, the diagrams, code and method guides it will contain; the extra sections; the mock exam (parts, question count, marks); anything missing from the files that will be flagged.

## Phase 4: Build the page

1. Copy `assets/template.html` to the student's folder as `ExamForge_<Course>_<Scope>.html`. Read `references/components.md` fully before writing.
2. **Write in passes**, not in one go: a full page is large. Build the head, hero and course map; then each chapter in turn (appending or editing section by section); then method guides, cheat sheet, mock exam; then the exam map and coverage table last, from what you actually wrote.
3. **Course map** (first thing in the page): one step per chapter in learning order with its one-line contribution, framed as the course's story ("how a database is born"). Add the notation legend when the subject has a visual notation.
4. **Each chapter**, always in this order:
   1. **Head** with its exact source.
   2. **Concept map**: 4–7 linked steps showing how the chapter's ideas build on each other; high-yield steps highlighted.
   3. **In brief**: the big idea in 2–4 sentences.
   4. **Topics**, numbered like the course (3.1, 3.2…). For every topic, as it applies: the exact **definition** (`.def`, which also feeds the glossary); **why** it exists and **when** to use it or spot it; how it relates to its neighbours; a **comparison table** for anything that pairs or contrasts; a **diagram in the course's own notation** (ERD, tree, flow, state machine…) whenever the idea is visual; **code with its real output**; the course's **worked scenarios**, quoted then solved; an **Arabic note** after hard ideas when the student chose bilingual.
   5. **Common mistakes**: the specific slips that cost marks in this chapter.
   6. **Practice**: 8–15 questions in the exam's style. Instant-check MCQ and true/false first, then reveal-answer essay, scenario, draw and code questions with full model answers (diagrams drawn, code run). Every explanation says why and links to its topic.
   7. **"I reviewed this chapter"** tick.
5. **Method guides**: one per applied question type in the exam (draw an ERD from a scenario, write a query from a request, solve a problem type): the full procedure as steps, then one worked example from start to finish.
6. **Glossary** builds itself from the `.def` blocks. **Cheat sheet**: the night-before page. **Flashcards** only if chosen.
7. **Mock exam** (the last section): parts that mirror the real exam (same question types, order, mark split, phrasing, and difficulty); without a past exam, the format the student described. Weight high-yield topics and the student's weak spots. Every question: topic, marks, answer or model answer with rubric, explanation, `ref` to the topic that teaches it, source.
8. **Exam map + coverage table**: question types → marks → where to prepare; every inventory topic → where it is taught → which questions test it.

### Writing rules
- **Never invent.** Only what the files support. Gaps get a `missing` callout ("Not in the material: check with your instructor"). Outside knowledge only if the student allowed it, labelled `Outside the material`.
- **Source every topic** with a chip (`DD 3-2 · s7`) and every chapter with its full source line.
- **Keep the files' terminology** and notation exactly: these are the exam's words.
- **Explain, don't list.** Definition → meaning → why → when → example → how it differs from its neighbour. Depth is the point.
- **Run every piece of code** (see components.md → "Running code"): sample tables, queries, programs, model answers. Show the real output. If it cannot run, trace it by hand and say so.
- **Draw, don't describe**, whenever the course draws: an ERD question gets an ERD, a tree question gets a tree.
- **Redo every calculation and check every answer** before writing it.
- One idea per block. Short sentences. No filler, no decoration.

## Phase 5: Quality gate

Read `references/quality-checklist.md` and check every item; fix every failure. Then open the page in a browser if one is available (Playwright is often installed): no console errors, every diagram drawn and legible (look at a screenshot), practice and mock grade correctly, search works, print preview cuts nothing.

## Phase 6: Deliver

Give: the file path (or link); one line on what it holds (chapters, topics, diagrams, practice questions, mock size); "Coverage: N of N topics from your files"; every gap flagged as missing, so they can ask their instructor; how to use it: "each chapter: map → read → practice → tick it. Then the mock exam without looking, and follow the links under your wrong answers."

Do not paste the page into the chat.
