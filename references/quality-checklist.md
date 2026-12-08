# ExamForge quality gate

Check every item before delivery. Fix each failure, then check again. Report anything you could not fix to the student.

## Coverage
- [ ] Every item of the Phase 1 topic inventory appears in the page, and in the coverage map with a link to its section.
- [ ] Minor topics are short but present: nothing from the files was dropped.
- [ ] Every topic the past exam tested is covered and marked high-yield.
- [ ] The coverage map line "N of N topics" is true.

## Exam alignment
- [ ] The exam map lists each question type of the past exam (or the format the student described) and where the page prepares for it.
- [ ] The mock exam uses the same question types, a similar mark split and similar phrasing.
- [ ] The mock exam covers the whole scope, weighted toward high-yield and the student's weak spots.

## Accuracy
- [ ] Every concept, table row, problem and question has a source chip that points to a real file and slide/page.
- [ ] No statement goes beyond the files, except text labeled `Outside the material` when the student asked for it.
- [ ] Gaps are flagged with a `missing` callout, and listed again in the delivery message.
- [ ] Terminology matches the files exactly.
- [ ] Every code sample runs as written (or is clearly marked pseudocode); every traced output and every calculation has been redone and is correct.
- [ ] Every mock answer is correct, unambiguous, and its explanation says why the other options are wrong.

## Mock exam mechanics
- [ ] The `mock-data` JSON parses. Each question has `id`, `type`, `topic`, `marks`, `prompt`, `explanation`, `ref`, `source`, and either `answer` or `modelAnswer` + `rubric`.
- [ ] Every `ref` matches an existing section or card `id`.
- [ ] MCQ `answer` indexes are within range; options are similar in length so the answer isn't guessable.

## Page
- [ ] `{{...}}` placeholders are all replaced; unused example blocks from the template are removed.
- [ ] `lang` and `dir` match the chosen language; code, formulas and English terms inside Arabic text are wrapped so they stay left-to-right.
- [ ] One idea per card; no wall of text; headings say what the section teaches.
- [ ] Only the approved sections exist; nothing empty.
- [ ] Opens with no console errors; the mock exam grades; the print preview shows all answers and cuts nothing.
