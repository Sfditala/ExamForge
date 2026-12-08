# ExamForge components

Every component below already exists in `assets/template.html` with its CSS and behaviour. Use them as they are; don't invent new styles.
Choose the component that **explains the idea best**, not the one that looks best. A diagram the course itself uses (an ERD, a tree, a circuit, a cycle) beats a paragraph.

## The fixed shape

```
PAGE      hero → notation legend (optional) → COURSE MAP (always first)
          exam map (+ coverage) → chapter 1 … chapter N → method guides → flashcards → glossary → cheat sheet → MOCK EXAM (always last)

CHAPTER   head → CONCEPT MAP (always first) → in brief → topics → common mistakes → PRACTICE (always last) → "I reviewed this chapter"
```

## Page setup

| Placeholder | Fill with |
|---|---|
| `{{LANG}}` / `{{DIR}}` | `en`/`ltr` when the content is in English (also for "English + Arabic notes"), `ar`/`rtl` for a fully Arabic page. Interface text switches automatically. |
| `{{ACCENT}}` | One accent for the course. Vetted, readable on white with white text on it: emerald `#0A7D55`, crimson `#A3122B`, teal `#0E7490`, amber `#B45309`, slate `#334155`. Pick one that fits the subject; the student may name a colour. |
| `{{TITLE}}`, `{{SHORT_TITLE}}`, `{{EXAM_NAME}}` | "Database Midterm Review", "DB Midterm", "Midterm" |
| `{{LEAD}}` | One or two sentences: the scope (chapters, files) and what the page contains. |
| `{{FACT_CHIP}}` | Short true facts: "9 chapters", "120 practice questions". Remove chips you can't fill truthfully. |
| `{{T_*}}` | Section names in the page language: Exam map, How to solve, Glossary, Cheat sheet, Mock exam, Concept map, Common mistakes, Practice, "I reviewed this chapter", Flashcards. |
| `{{FOOTER_NOTE}}` | "Made only from your course files · <date>" |

Keep the footer signature exactly as it is.

**Sections**: `<section class="band" id="…" data-short="…">`. `data-short` is the label in the top bar; keep it to 1–3 words ("3 Relationships", "SQL 1"). Alternate `class="band alt"` on every second section. Add `break` to start a section on a new printed page (cheat sheet, mock exam). The top bar, progress counter and search are built automatically.

**IDs**: chapters `ch1`, `ch2` (or `sql1`); topics `c3-2` (chapter 3, topic 2). The mock exam, practice explanations, course map and coverage table all link to them.

## Opening components

### Notation legend (optional, in the hero)
For subjects with a visual notation (ERDs, UML, circuits, flowcharts, chemical structures). A `.panel.legend-fig` with a diagram (`.erd` or `.dg`) that carries numbered `marks` (`[number, x, y]`), next to an `<ol>` explaining each number in order.

### Course map (always, first thing in the page)
`.panel.course-map` → `ol.cflow`: one `li` per chapter in learning order, each `<a href="#chN"><b>big idea</b><small>Ch N. one line</small></a>`. Mark the chapter carrying the most exam weight with `class="hl"`. Its title states the story of the course ("How a database is born", "From cell to organism"). Optional `.links` below: cross-chapter `.rel` rows, `<a>A</a><span class="verb">leads to</span><a>B</a>`.

### Exam map
A table of question types → marks → what they test → where to prepare, then a `details.ans` holding the **coverage table** (every inventory topic → source → section link → question ids). Its summary line: "Coverage: 42 of 42 topics from your files".

## Chapter components

### Chapter head
`.chhead` → `.chno` (number or symbol) + `h2` + `p.src` naming the exact source ("DBD Chapter 3: DD 3-1 … 3-4").

### Concept map (always the first block of a chapter)
`.cmap` → `h4` + `ol.flow`: 4 to 7 steps that show how the chapter's ideas build on each other, in order. Each step is `<li><a href="#cN-k">Concept</a>one line</li>`; high-yield steps get `class="hl"`. When the chapter is not a sequence (e.g. a set of types), order from general to specific.

### In brief
`p.brief`: the chapter's big idea in 2–4 sentences. The summary a student reads the night before.

### Topic (one per idea)
`article.topic#cN-k` → `h3` with `<span class="n">N.k</span>`, the title, optional `<span class="tag-hy">HIGH-YIELD</span>` and the source `<span class="s">DD 3-2 · s7</span>`. Inside, as needed:

| Block | Markup | Use |
|---|---|---|
| Definition | `<div class="def"><b>Term</b>: definition</div>` | Every definition the exam could ask. The glossary is **built from these automatically**, so put each definition in a `.def`, with the term alone in the first `<b>`. |
| Why / When | `<p class="why">…</p>` `<p class="when">…</p>` | The reason an idea exists; when to use it or how to spot it in a question. |
| Arabic note | `<p class="ar" dir="rtl" lang="ar">…</p>` | With "English + Arabic notes": a plain-Arabic explanation after each hard idea, terms kept in English. Short. |
| Lists side by side | `<div class="grid2"><ul>…</ul><ul>…</ul></div>` | Two related lists. |
| Comparison | `<div class="scroll"><table class="cmp">` | X vs Y. First column holds the criteria: definition, question it answers, how it's drawn/written, when to use, example. |
| Plain table | `<div class="scroll"><table>` | Symbols, rules, matrices. |
| Formula | `<span class="formula">…</span>` | Formulas, rules, syntax patterns. |
| Steps | `<ol class="steps">` | Procedures. |
| Scenario | `<div class="card scenario"><h4>…</h4><p>"text"</p>…</div>` | Worked examples and business scenarios from the files, quoted, then solved. |
| Callouts | `.callout.tip` / `.trap` / `.missing` / `.outside` | Memory trick · exam trap · "Not in the material: check with your instructor" · labelled outside knowledge (only if the student allowed it). |
| Code + real output | `<div class="run"><pre>code</pre><div class="out"><table>…</table></div><p class="rows">N rows returned</p></div>` | See "Running code" below. For text output use `<div class="out"><pre>…</pre></div>`. Null values: `<td class="nul">-</td>` or `(null)` as the course shows them. |
| Trace | `<table class="trace">` | Step-by-step variable values. |

Syntax colours inside `<pre>`: `.k` keyword, `.f` function, `.s` string, `.n` number, `.c` comment. Escape `<` `>` `&`.

### Diagrams
Two built-in renderers draw clean SVG from JSON. Both accept `"marks":[[1,x,y],…]` for numbered callouts and print well. Give coordinates on a canvas `w` wide (700–900 for full width); `h` is computed but can be set. Lay out left-to-right or top-to-bottom with at least 60px between boxes, then check the screenshot.

**ERD** (crow's foot, as taught in Oracle/most DB courses): `<div class="erd fig"><script type="application/json">{…}</script><p class="cap">…</p></div>`
```json
{"w":760,"h":170,
 "ents":[{"id":"E","name":"EMPLOYEE","x":30,"y":30,"w":200,"attrs":[["#","ID"],["*","Name"],["o","Commission"]],
          "subs":[{"name":"FULL-TIME","attrs":[["*","Salary"]]},{"name":"OTHER"}]},
         {"id":"D","name":"DEPARTMENT","x":530,"y":40,"w":200,"attrs":[["#","ID"]]}],
 "rels":[{"a":"E","b":"D","ma":true,"mb":false,"ca":true,"cb":false,"na":"work in","nb":"be responsible for","bar":"a","diamond":"b"}]}
```
`ma`/`mb`: mandatory (solid half) at A/B. `ca`/`cb`: crow's foot (many) at A/B. `na`/`nb`: relationship names read from A / from B. `bar`: barred at `"a"`, `"b"` or `"both"`. `diamond`: nontransferable at `"a"`/`"b"`. `"self":true` (+ `"side":"left"`) for recursive. `ay`/`by`/`ax`/`bx` pin a line end. The two ERDish sentences per relationship are generated under the diagram; add `"noErdish":true` to hide them.

**Generic diagram** (trees, flowcharts, state machines, networks, hierarchies, cycles, layered architectures): `<figure class="dg fig"><script type="application/json">{…}</script><figcaption class="cap">…</figcaption></figure>`
```json
{"w":700,"nodes":[
  {"id":"s0","label":"Start","x":20,"y":40,"shape":"circle"},
  {"id":"q","label":"Is it sorted?","x":200,"y":30,"shape":"diamond"},
  {"id":"b","label":"Binary search","sub":"O(log n)","x":460,"y":10,"tone":"key"},
  {"id":"l","label":"Linear search","sub":"O(n)","x":460,"y":90,"tone":"muted"}],
 "edges":[{"from":"s0","to":"q"},{"from":"q","to":"b","label":"yes"},{"from":"q","to":"l","label":"no","dash":true}]}
```
Node: `label` (use `\n` for a second line), `sub`, `shape` (`box` default, `pill`, `circle`, `diamond`), `double:true` (circle: accepting state), `tone` (`key`, `muted`, `hl`), optional `w`/`h`. Edge: `label`, `dash`, `arrow` (`end` default, `both`, `none`), `bend` (e.g. `0.2` curves the line; use for two edges between the same nodes), `from`=`to` draws a self-loop.

For anything these two can't draw (graphs with axes, circuits, anatomy), write inline `<svg>` inside a `.fig`, using the page's colours.

### Common mistakes (always, near the end of a chapter)
`.warn` → `h4` + `ul`. The mistakes that cost marks: reading notation the wrong way, confusing paired terms, syntax slips, wrong assumptions. Specific, one line each.

### Practice (always the last block of a chapter)
`.prac` → `.prac-head` (`h3` + empty `span.prac-score`), then:
- **Instant-check MCQ**: `<div class="q" data-a="INDEX"><p class="qt"><span class="tag">MCQ</span>…</p><ul class="opts"><li>…</li>…</ul><p class="ex">why + <a href="#cN-k">→ N.k</a></p></div>` (index from 0).
- **Instant-check true/false**: `<div class="q tf" data-a="T|F"><p class="qt"><span class="tag">T/F</span>…</p><p class="ex">…</p></div>` (options are generated).
- **Reveal answer** (essay, define, compare, scenario, draw, write code, trace): `<details class="ans"><summary><span class="tag">Essay</span>question</summary>model answer, diagram or code</details>`.

Answers are checked on click, the score shows in the header, and progress is saved in the browser. Write questions in the exam's style; mix types like the exam does; every explanation says why, and links to its topic.

Then `<label class="done-tick"><input type="checkbox" data-done="chN"> I reviewed this chapter</label>`; the top bar shows ✓ and a progress count.

## Closing components

### Method guide (when the exam has an applied question type)
A band `#method-1` (`#method-2`…): `ol.steps` with the full procedure for solving that question type from scratch (drawing an ERD from a scenario, writing a proof, solving a circuit, tracing recursion), then a worked example from start to finish, then an Arabic note with exam advice if bilingual.

### Flashcards (optional)
`<script type="application/json" id="flash-data">[{"front":"Term","back":"Short answer"}]</script>`. Inline HTML allowed.

### Glossary (always)
Nothing to write: it is built from every `.def` on the page, sorted, linked to its topic, with a filter box. Just write good `.def` blocks.

### Cheat sheet (always)
`.cheat` → several `div` (`h4` + `ul`): the night-before facts. Definitions in a few words, notation, formulas, syntax skeletons (a `<pre>` is fine), key differences, traps. Aim for two printed pages at most.

### Mock exam (always the last section)
JSON in `#mock-data`, organised in **parts that mirror the real exam** ("Part 1: Choose the correct answer", "Part 2: True or false", "Part 3: Essay", "Part 4: Draw the ERD"):
```json
{"duration":"90 min","parts":[
 {"title":"Part 1: Choose the correct answer","intro":"optional HTML","questions":[
   {"id":"M1","type":"mcq","topic":"Relationships","marks":1,"prompt":"…","options":["…","…","…","…"],"answer":2,
    "explanation":"Why C, and why B is tempting but wrong.","ref":"c3-2","source":"DD 3-2"}]},
 {"title":"Part 2: True or false","questions":[{"id":"M11","type":"tf","answer":false,"…":"…"}]},
 {"title":"Part 3: Essay","questions":[{"id":"M21","type":"short","marks":4,"prompt":"…","modelAnswer":"HTML","rubric":["point (1)","point (2)"],"…":"…"}]},
 {"title":"Part 4: Draw the ERD","questions":[{"id":"M25","type":"draw","marks":10,"prompt":"scenario…",
   "modelAnswer":"<div class='erd fig'><script type='application/json'>{…}<\/script></div>","rubric":["…"],"…":"…"}]}
]}
```
**Diagrams inside the JSON**: a `</script>` inside a JSON string ends the block and breaks the whole mock exam. Always write it as `<\/script>` (valid JSON), and use single quotes for HTML attributes inside JSON strings.

Types: `mcq` (index), `tf` (true/false), `multi` (array of indexes) are graded automatically; `short`, `code`, `problem`, `draw` show the model answer and rubric and the student marks themselves. `code` and `modelAnswerCode` are plain text. `figure` adds HTML (e.g. a diagram) under the prompt. Diagrams inside `modelAnswer` and `figure` are rendered. After grading: score, score by topic, and a "review these" list linking each weak topic. A printable answer key is generated.

## Running code
When the course has code (SQL, Python, Java, C…), **run every example and every model answer** in the sandbox before writing its output: e.g. create the course's sample tables in SQLite or the course's database, or run the program. Paste the real result into `.run .out`, formatted as the course's tool shows it (column headings in capitals for Oracle, "N rows returned"). If you cannot run it (unavailable language, dialect differences), trace it by hand step by step and say in the caption that the output was traced, not executed. Note dialect differences that matter for the exam (e.g. Oracle `||` vs other databases).
