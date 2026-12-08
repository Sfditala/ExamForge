---
name: examforge
description: Turns a student's own course files (lecture slides, chapter PDFs, notes) and optional past exams into a complete, source-traced exam review page with an auto-graded mock exam, as one interactive HTML file that also prints cleanly. Use whenever a student wants to study, revise or prepare for an exam, quiz, midterm or final from their materials, or asks for a summary, review sheet, cheat sheet, study guide, practice exam or mock test of a chapter, lecture or course, in any subject and any language (Arabic included: مراجعة، ملخص، تلخيص شابتر، امتحان، نصفي، فاينل، أسئلة تدريبية).
---

# ExamForge

ExamForge builds **the one reference a student needs for an exam**, made only from the student's own files.
The output is a single HTML page: a review built around the exam, plus a mock exam in the exam's own style, auto-graded, with every wrong answer explained and linked back to its section of the review.

The standard is world-class: **complete coverage, exam alignment, traceable accuracy, and a quality gate before delivery.** A page that misses a topic from the files, or states something the files do not support, has failed.

Follow the phases in order. Do not skip the interview, and do not build before the student approves the plan.

---

## Phase 0: Intake

1. Find the files the student gave (uploads, paths, pasted text). Read **all** of them, fully. For large decks, read in parts until every page or slide has been read.
2. If there are no course files, ask for them and stop. ExamForge never writes a review from general knowledge.
3. Note any past exam, sample exam, quiz or question bank separately: it drives Phase 1.3.

## Phase 1: Silent analysis (before any question)

Do this work before asking anything, so the interview is specific to this course.

1. **Topic inventory.** List every topic, concept, definition, formula, algorithm, process, example and figure in the files, each with its source (`file · slide/page`). This list is the coverage contract: every item must appear in the final page.
2. **Content signals.** Detect what the material contains:
   | Signal | Look for |
   |---|---|
   | `code` | code blocks, pseudocode, algorithms, syntax, program output |
   | `problems` | worked problems, calculations, troubleshooting, "when X happens, do Y", causes and fixes |
   | `confusables` | concepts that are similar, paired or easy to mix up (X vs Y) |
   | `process` | steps, stages, life cycles, pipelines, hierarchies, cause → effect chains |
   | `memorization` | many terms, definitions, lists, classifications, numbers to remember |
   | `math` | formulas, derivations, units |
3. **Exam analysis** (if a past exam exists): question types and their share of marks, topics tested and how often, phrasing style (e.g. "explain", "compare", "trace the output", "write a function"), difficulty, length and timing.
4. **Ambiguities.** Note anything unclear, contradictory, cut off, or referenced but missing from the files.
5. **Scale.** Estimate the size (topics, pages) and how varied the content is. This sets how many interview rounds you need.

## Phase 2: The interview (2 to 4 rounds)

Read `references/interview.md` before the first round. It holds the question bank and the rules.

- Use the `AskUserQuestion` tool when it is available. Otherwise ask in chat as numbered questions, each with lettered options, and let the student answer in one line (e.g. `1b 2a 3a,c`).
- **Round 1 always opens by showing what you understood**: two or three lines naming the course, the number of topics, the content signals found and, if there was a past exam, its shape. This proves the analysis and builds trust.
- **Only offer what this material contains.** No Code Lab for a history course, no comparison tables when nothing is comparable. Every option is backed by something you found in Phase 1.
- Every question has ready options. Mark the best option for this course `(Recommended)` and say why in its description.
- Rounds: 1 and 2 always; 3 when the material is large or varied; 4 only to resolve ambiguities from Phase 1.4. Never more than 4.
- Ask the student their **language** every time (see `references/interview.md`).

## Phase 3: The plan

Show the plan in a short message and wait for approval:
- the sections the page will contain, in order;
- the mock exam: number of questions, types, total marks, which topics it weights;
- the language;
- anything missing from the files that the page will flag.

Change the plan if asked. Build only after the student agrees.

## Phase 4: Build the page

1. Copy `assets/template.html` to the output location as `ExamForge_<Course>_<Chapters>.html` (in the student's working folder; ask if unclear).
2. Read `references/components.md`: it defines every component (concept card, comparison table, concept map, problem card, code lab, self-quiz, flashcards, quick sheet, alignment and coverage tables) and the JSON formats for the mock exam and flashcards.
3. Fill the placeholders (`{{...}}`), then write the sections in this order, keeping only those in the approved plan:
   1. **Exam map**: exam alignment table, high-yield topics. (Always, when exam info exists.)
   2. **Concepts**: one section per chapter/topic group, in the files' order. (Always.)
   3. **Comparison tables**, **concept maps**, **problems & fixes**, **code lab**: placed inside the chapter they belong to, or as their own sections when they span chapters.
   4. **Self-quiz**: a few hidden-answer questions at the end of each chapter section. (Always.)
   5. **Flashcards** and **quick sheet** (last 10 minutes).
   6. **Mock exam**. (Always.)
   7. **Coverage map**. (Always.)
4. Writing rules:
   - **Source every fact**: each concept, row, problem and question carries its source chip (`Lec 3 · s12`). Use the file's own short name.
   - **Never invent.** If the files do not explain something the student needs, write a `missing` callout: "Not in the material: check with your instructor." Do not fill the gap from general knowledge unless the student explicitly asked for it in the interview; if they did, label every such addition `Outside the material`.
   - **Keep the files' terminology** exactly, in its original language and spelling: these are the words the exam will use. In an Arabic page, keep technical terms in English inline.
   - **High-yield**: mark topics the past exam tested, or the files stress ("important", repeated, boxed), with the `hy` badge.
   - **Explain, don't copy.** Definitions are short and exact; then the meaning in plain words; then an example (from the files when there is one).
   - **Code and solutions must be correct.** Trace every code output and redo every calculation before writing it down.
   - One idea per card. Short sentences. No filler.
5. **Mock exam**: write it as JSON in the `mock-data` block. Mirror the past exam's question types, mark split and phrasing; without a past exam, follow the format the student described. Every question has: topic, marks, answer or model answer, an explanation, the `ref` id of the section that teaches it, and its source. Spread questions across the coverage, weighted to high-yield topics. Objective types (MCQ, true/false, multi-select) are auto-graded; written types (short answer, code, problem) show a model answer and a rubric the student marks themselves, so the score stays honest.

## Phase 5: Quality gate

Read `references/quality-checklist.md` and check the page against every item. Fix every failure before delivery. Then, if a browser or Playwright is available, open the page once, confirm there are no console errors, the mock exam grades, and the print preview does not cut content.

## Phase 6: Deliver

Give the student:
- the file path (or the published link if the environment publishes pages);
- one line on what the page contains: sections, number of concepts, mock exam size;
- coverage: "N of N topics from your files covered";
- every gap flagged as missing from the material, so they can ask their instructor;
- how to use it: "study the review, then take the mock exam without looking; after grading, follow the links on your wrong answers."

Do not paste the page content into the chat.
