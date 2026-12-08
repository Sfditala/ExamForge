# ExamForge components

Everything here already exists in `assets/template.html`, with its CSS and behaviour. Use these blocks as they are; do not invent new styles.
Every component that teaches something carries a source chip: `<span class="src">Lec 3 · s12</span>`.

## Page setup

| Placeholder | Fill with |
|---|---|
| `{{LANG}}` / `{{DIR}}` | `ar` / `rtl` or `en` / `ltr`. All interface text (buttons, mock exam, search) switches automatically. |
| `{{COURSE}}` | Course name as in the files |
| `{{SCOPE}}`, `{{SCOPE_LINE}}` | Chapters/lectures covered, e.g. "Chapters 4–6 · Midterm review" |
| `{{N_TOPICS}}`, `{{N_MOCK}}`, `{{EXAM_FORMAT}}`, `{{SOURCES_SHORT}}` | Hero chips. Remove a chip you cannot fill truthfully. Write chip text in the page language. |
| `{{HOW_TO_USE}}` | One line: "Study each section, test yourself with the questions at its end, then take the mock exam without looking." |
| `{{T_*}}` | Section titles in the page language (Exam map, Self-check, Flashcards, Last 10 minutes, Mock exam, Coverage map). |
| `{{FOOTER_NOTE}}` | "Made from your files only · <date>" |

Keep the footer signature line exactly as it is.

**Sections**: each is `<section class="sec" id="…" data-title="…">` with a `.sec-head`. The navigation, numbering, search and active-section highlight are built automatically from them. Add `break` to the class to start that section on a new printed page (used for quick sheet and mock exam). Use stable, readable ids: `ch-2`, `c-binary-search`, `cmp-tcp-udp`: the mock exam and coverage map link to them.

**Arabic pages**: wrap English terms, code and formulas inside Arabic sentences in `<span class="ltr">…</span>` or `<code>…</code>` so they don't reverse. `<pre>` and `.formula` are already left-to-right.

## Teaching components

### Concept card (always)
`article.card.concept` with `id`. Inside: `.card-top` (h3 + `.tags`), then:
- `p.def` with `<span class="label">Definition</span>`: exact, in the files' words.
- `p.plain`, label "In plain words": the meaning.
- `div.example`, label "Example".
- optional `.formula` block, `ul` of key points, callouts.
High-yield: add class `is-hy` and `<span class="hy">HIGH-YIELD</span>` (Arabic: `مهم للامتحان`).

### Callouts
| Class | Use |
|---|---|
| `callout tip` | Memory trick or shortcut |
| `callout trap` | A mistake students make, or a trick the exam uses |
| `callout missing` | The files reference or need something they don't explain. Always say "check with your instructor". |
| `callout outside` | Content from outside the files, only when the student allowed it. Start with "Outside the material:". |

### Comparison table
`div.tbl-wrap` with `id` → `.tbl-cap` (h3 + source) → `table`: first column `tbody th` holds the criteria, one column per concept. Criteria that the exam would ask about: definition, how it works, when to use, advantages, disadvantages, example, complexity/cost. Keep cells short. Use `<span class="yes">✓</span>` / `<span class="no">✕</span>` for yes/no rows.

### Concept map
`figure.map` with `figcaption` and source.
- Linear process or chain: `.flow` with `.node` (add `key` for the central node, `<small>` for a detail line) and `<span class="arrow">→</span>`. It wraps on small screens and flips arrows in RTL.
- Trees, graphs, hierarchies, branches: `<pre class="mermaid">` with Mermaid syntax (`flowchart TD/LR`, `mindmap`, `stateDiagram-v2`). The library loads only if a `.mermaid` block exists. Keep node text short; write node labels in the page language.

### Problem & fix
`article.card.problem` → `dl.rows` with `dt`/`dd` pairs: **When** (symptom or trigger), **Why** (cause), **Fix** (an `ol.steps` list), optional **Prevent**. Arabic labels: متى، ليش/السبب، الحل، الوقاية.

### Code lab
`article.card.code-lab`:
- `<pre data-lang="python">`, with optional highlight spans: `.k` keyword, `.f` function name, `.s` string, `.n` number, `.c` comment. Escape `<` and `>` in code as `&lt;` `&gt;`.
- Tracing: `table.trace` inside `.tbl-wrap`, one row per step, columns for each variable.
- Output: `<pre class="output">`.
- `callout trap` for common errors (off-by-one, wrong base case…).
Every program must be correct and every traced value verified.

### Self-quiz (end of every chapter section)
`div.quiz` → `.quiz-head` → several `<details><summary>Question</summary><div class="ans">Answer <a href="#id">→ section</a></div></details>`. 3 to 6 questions, in the exam's style, answers short. "Open all answers" in the side bar toggles them; printing opens them.

### Exam map table
Columns: question type, share of marks, topics it tested, where to prepare (links). After it, a short list of high-yield topics with links. Without a past exam, build it from the format the student described and say so in the intro.

### Quick sheet (last 10 minutes)
`div.sheet` → several `div.blk` (h4 + ul). Only the facts most likely to be asked: definitions in a few words, formulas, rules, key differences, traps. It prints in two columns on one page; aim for one printed page.

### Coverage map (always, last)
One row per topic of the Phase 1 inventory: topic, source chip, link to its section, mock question ids (or "—"). The intro line states "N of N topics from your files are covered."

## Data components

### Flashcards
In `<script type="application/json" id="flash-data">`, an array:
```json
[{"front": "Term or question", "back": "Short answer", "source": "Lec 3 · s12"}]
```
`front` and `back` accept simple inline HTML (`<b>`, `<code>`, `<br>`). Keep backs under ~30 words. Flip, shuffle, flip all and a "known" counter are built in.

### Mock exam
In `<script type="application/json" id="mock-data">`:
```json
{
  "title": "Mock exam",
  "duration": "60 min",
  "questions": [
    {"id":"q1","type":"mcq","topic":"Sorting","marks":2,
     "prompt":"Which sort is stable?","options":["Quick sort","Merge sort","Heap sort","Selection sort"],"answer":1,
     "explanation":"Merge sort keeps equal keys in order; the other three can swap them.","ref":"c-merge-sort","source":"Lec 5 · s7"},
    {"id":"q2","type":"tf","topic":"…","marks":1,"prompt":"…","answer":false,"explanation":"…","ref":"…","source":"…"},
    {"id":"q3","type":"multi","topic":"…","marks":2,"prompt":"…","options":["…","…","…","…"],"answer":[0,2],"explanation":"…","ref":"…","source":"…"},
    {"id":"q4","type":"code","topic":"…","marks":5,"lang":"python","prompt":"Write a function that …",
     "code":"optional starter or code to trace","modelAnswerCode":"def f(x):\n    return x","modelAnswer":"optional prose",
     "rubric":["Correct base case (1)","Correct recursion (2)","Returns the right type (1)"],"explanation":"…","ref":"…","source":"…"},
    {"id":"q5","type":"short","topic":"…","marks":3,"prompt":"Explain …","modelAnswer":"…","rubric":["…"],"explanation":"…","ref":"…","source":"…"}
  ]
}
```
- Types: `mcq` (one answer, index from 0), `tf` (`answer` true/false), `multi` (array of indexes), `short`, `code`, `problem` (written; graded by the student against `modelAnswer` + `rubric`).
- `topic` groups the score-by-topic table, so reuse the same topic names.
- `ref` is the id of the section or card that teaches the answer: the "review this section" link.
- `prompt`, `options`, `explanation`, `modelAnswer` accept inline HTML. `code` and `modelAnswerCode` are plain text (escaped automatically; use `\n` for new lines).
- Write explanations that teach: why the answer is right and why the tempting wrong option is wrong.
- A printable answer key is generated automatically.
