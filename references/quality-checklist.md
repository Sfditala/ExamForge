# ExamForge quality gate

Check every item before delivery. Fix each failure, then check again. Report anything you could not fix to the student.

## Structure
- [ ] The page opens with the course map and ends with the mock exam.
- [ ] Every chapter opens with its concept map and ends with its practice block and the "reviewed" tick.
- [ ] Every chapter has: source line, concept map whose steps link to real topics, in brief, numbered topics, common mistakes, 8–15 practice questions.

## Depth
- [ ] Every topic explains, not just lists: definition, meaning, why, when, example, and how it differs from its neighbour where that matters.
- [ ] Every definition the exam could ask is in a `.def` (so the glossary is complete).
- [ ] Every visual idea is drawn in the course's notation (ERD, tree, flow…), and every diagram renders and is legible in a screenshot.
- [ ] Every worked scenario from the files is included and solved.
- [ ] Every applied question type of the exam has a method guide with a worked example.

## Coverage
- [ ] Every item of the Phase 1 topic inventory appears in the page, and in the coverage table with a link to its section.
- [ ] Minor topics are short but present: nothing from the files was dropped.
- [ ] Every topic the past exam tested is covered and marked high-yield.
- [ ] The coverage line "N of N topics" is true.

## Exam alignment
- [ ] The exam map lists each question type of the past exam (or the format the student described) and where the page prepares for it.
- [ ] The mock exam uses the same question types, a similar mark split and similar phrasing.
- [ ] The mock exam covers the whole scope, weighted toward high-yield and the student's weak spots.

## Accuracy
- [ ] Every concept, table row, problem and question has a source chip that points to a real file and slide/page.
- [ ] No statement goes beyond the files, except text labeled `Outside the material` when the student asked for it.
- [ ] Gaps are flagged with a `missing` callout, and listed again in the delivery message.
- [ ] Terminology matches the files exactly.
- [ ] Every code sample and model answer was actually run, and the output shown is the real output (or is labelled as traced by hand); every calculation has been redone.
- [ ] Every mock answer is correct, unambiguous, and its explanation says why the other options are wrong.

## Mock exam mechanics
- [ ] The `mock-data` JSON parses; the mock is organised in parts like the real exam. Each question has `id`, `type`, `topic`, `marks`, `prompt`, `explanation`, `ref`, `source`, and either `answer` or `modelAnswer` + `rubric`.
- [ ] Every practice `data-a` index points at the right option.
- [ ] Every `ref` and every `href="#…"` matches an existing id.
- [ ] MCQ `answer` indexes are within range; options are similar in length so the answer isn't guessable.

## Page
- [ ] `{{...}}` placeholders are all replaced; unused example blocks from the template are removed.
- [ ] `lang` and `dir` match the chosen language; code, formulas and English terms inside Arabic text are wrapped so they stay left-to-right.
- [ ] One idea per card; no wall of text; headings say what the section teaches.
- [ ] Only the approved sections exist; nothing empty.
- [ ] Opens with no console errors; the mock exam grades; the print preview shows all answers and cuts nothing.
