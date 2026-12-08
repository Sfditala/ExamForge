<p align="center">
  <img src="docs/banner.png" alt="ExamForge: your course files in, one exam-ready review page and a self-grading mock exam out" width="100%">
</p>

<p align="center">
  <img alt="Claude Skill" src="https://img.shields.io/badge/Claude-Skill-B3122E?style=flat-square">
  <img alt="Any subject" src="https://img.shields.io/badge/subjects-any-121014?style=flat-square">
  <img alt="Arabic and English" src="https://img.shields.io/badge/language-Arabic%20%7C%20English-121014?style=flat-square">
  <img alt="Output" src="https://img.shields.io/badge/output-HTML%20%2B%20PDF-121014?style=flat-square">
  <img alt="Prompt version" src="https://img.shields.io/badge/also%20works%20in-ChatGPT%20%7C%20Gemini-5E575D?style=flat-square">
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-121014?style=flat-square"></a>
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="#what-you-get">What you get</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#use-it-without-claude">Without Claude</a> ·
  <a href="#بالعربي">بالعربي</a>
</p>

---

**ExamForge** is a Claude skill that turns a student's own course files (lecture slides, chapter PDFs, notes) and an optional past exam into **the one reference they need before the exam**: a complete review page built around how the exam is actually written, and a mock exam in the same style that grades itself and sends every wrong answer back to the section that teaches it.

Asking an AI to "summarize the chapter" gives a generic summary that skips topics, invents details and looks nothing like the exam. ExamForge reads everything first, interviews the student, then builds a review that is **complete, sourced and matched to the exam**, and checks itself before handing it over.

## Quick start

**In the Claude apps (claude.ai, desktop)**

1. Download [`ExamForge.zip`](https://github.com/Sfditala/ExamForge/raw/main/ExamForge.zip).
2. Open **Settings → Capabilities**, turn on code execution / file creation.
3. Under **Skills**, choose **Upload skill** and pick the ZIP.
4. Start a new chat, upload your chapter files (and past exam), and write:

```text
Use ExamForge to prepare me for my midterm on chapters 3 and 4.
```

**In Claude Code**

```bash
git clone https://github.com/Sfditala/ExamForge ~/.claude/skills/examforge
```

## What you get

One HTML file that works on any device and prints cleanly as a PDF. It always follows the same shape, so everything connects:

```
Page:     Course map  →  Exam map  →  Chapters  →  Method guides  →  Flashcards  →  Glossary  →  Cheat sheet  →  Mock exam
Chapter:  Concept map  →  In brief  →  Topics  →  Common mistakes  →  Practice
```

| | Section | What it does |
|---|---|---|
| 🗺️ | **Course map, first** | The whole course on one screen: how each chapter leads into the next. |
| 🎯 | **Exam map** | The exam's parts, their marks, the topics they test, and where to prepare for each. High-yield topics flagged. Coverage of every topic. |
| 🧭 | **Concept map per chapter** | Every chapter opens with a map of its ideas before any detail. |
| 📘 | **Deep topics** | Definition, why it exists, when to use it, comparison tables, diagrams drawn in your course's notation (ERDs, flows, trees), code with its real output, worked scenarios. Each fact with its slide or page. |
| ⚠️ | **Common mistakes** | The traps students fall into, per chapter. |
| ✅ | **Practice, last in every chapter** | 8 to 15 instant-check questions with explanations and a live score. |
| 🛠️ | **Method guides, glossary, cheat sheet** | Step-by-step methods for the problems your exam asks, a glossary built automatically from every definition, and a night-before sheet. |
| 📝 | **Mock exam, last** | Same parts, question types and mark split as your real exam. Objective questions grade automatically; written and code answers show a model answer and marking points. Score by topic and a "review these" list linking back to the right topic. |

Plus: progress you can tick per chapter, search across the whole review, mobile layout, right-to-left Arabic with English terms kept intact, and a printable answer key.

## How it works

```mermaid
flowchart LR
    A[Your files<br/>+ past exam] --> B[Silent analysis<br/>topic inventory · exam pattern]
    B --> C[Interview<br/>2 to 4 rounds]
    C --> D[Plan<br/>you approve]
    D --> E[Build the page]
    E --> F{Quality gate}
    F -- fix --> E
    F -- pass --> G[Review page<br/>+ mock exam]
```

1. **Reads first.** Every file, fully. It inventories each topic with its source, detects what the material contains (code, problems, look-alike concepts, processes, formulas, heavy memorization) and studies the past exam: question types, mark split, topics, phrasing.
2. **Interviews you, specifically.** It opens with what it found ("18 concepts, 5 algorithms with code, a midterm that is 60% code tracing…"), then asks 2 to 4 short rounds of questions with ready options and a recommendation. It never offers what your course doesn't need: no code lab for a history course.
3. **Shows the plan** and waits for your OK.
4. **Builds, then checks itself** against a quality gate: full coverage, a source on every fact, every answer and line of code verified, every link working.

## Built to be trusted

- **Your files only.** No filling gaps from general knowledge. When something is missing or unclear, the page says so: *"Not in the material: check with your instructor."*
- **Every fact is traceable** to a file and a slide or page.
- **Your exam's words.** Terminology stays exactly as it appears in your material.
- **Honest scoring.** Written answers are marked by you against marking points, not guessed by a script.

## Screenshots

> From the [demo page](examples/demo.html): a Database midterm with sample data, English with short Arabic notes. Download it and open it in a browser to try the mock exam.

<table>
  <tr>
    <td width="50%"><img src="docs/review.png" alt="Review page: header, ERD legend and course map"><br><sub><b>Course map first</b>: the notation and the whole scope</sub></td>
    <td width="50%"><img src="docs/concepts.png" alt="Topic with definition, formula and ERD drawn in course notation"><br><sub><b>Deep topics</b>: diagrams drawn in your course notation, with sources</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/practice.png" alt="Chapter practice with instant check and live score"><br><sub><b>Practice, last in every chapter</b>: instant check and a live score</sub></td>
    <td width="50%"><img src="docs/mock-feedback.png" alt="Graded mock exam question with explanation and link to review"><br><sub><b>Mock exam feedback</b>: why, and where to review</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/mock-score.png" alt="Mock exam score broken down by topic"><br><sub><b>Score by topic</b>: see exactly what to revisit</sub></td>
  </tr>
</table>

## Use it without Claude

Skills run on Claude. For ChatGPT, Gemini or any other assistant, [`PROMPT.md`](PROMPT.md) holds a copy-paste version of the same method: read first, interview, plan, build, verify. You get the review as text instead of the interactive page.

## Repository structure

```text
ExamForge/
├── SKILL.md                         The workflow Claude follows
├── assets/
│   └── template.html                The page: design, mock exam engine, flashcards, search, print
├── references/
│   ├── interview.md                 Interview rounds, question bank and rules
│   ├── components.md                Every page component and the JSON formats
│   └── quality-checklist.md         The quality gate run before delivery
├── examples/
│   └── demo.html                    A full sample page (demo data)
├── docs/                            README images
├── PROMPT.md                        Prompt version for other assistants
├── LICENSE                          MIT
└── ExamForge.zip                    The skill, packaged for upload to Claude
```

## Limits

- The review is only as complete as the files you give it.
- It is a study tool, not a substitute for attending class or doing the work yourself.
- Diagrams are drawn by the page itself, so it works offline; only the web fonts need a connection.

## License

[MIT](LICENSE). Free to use, change and share, with credit.

## بالعربي

**ExamForge** هي Skill لـ Claude بتحوّل ملفات الشابتر اللي عندك، مع نموذج امتحان إذا موجود، لصفحة مراجعة وحدة جاهزة للامتحان، ومعها امتحان تجريبي بنفس نمط امتحانك الحقيقي وبيصحّح حاله.

- **كل صفحة بتبدأ بخريطة المادة، وكل شابتر بيبدأ بخريطة مفاهيم** وبعدها الشرح والأخطاء الشائعة، وآخر إشي أسئلة تدريب، والامتحان التجريبي بآخر الصفحة.
- **بتقرأ كل ملفاتك أول**، وبعدها بتسألك من 2 لـ 4 جولات أسئلة على قياس مادتك.
- **كل معلومة معها مصدرها** (الملف + رقم السلايد أو الصفحة)، وما بتخترع إشي مش موجود بملفاتك.
- **الامتحان التجريبي** بيصحّح تلقائياً، وكل إجابة غلط معها شرح ورابط للقسم اللي بيشرحها.
- **بتشتغل لأي مادة**، بالعربي أو بالإنجليزي، على الشاشة أو مطبوعة PDF.

**طريقة الاستخدام:** نزّل [`ExamForge.zip`](https://github.com/Sfditala/ExamForge/raw/main/ExamForge.zip)، وارفعه على Claude من *Settings → Capabilities → Skills*، وبعدها ارفع ملفاتك واكتب: *"استخدم ExamForge وجهّزني للامتحان"*.

---

<p align="center">
  Built by <b>Eng.Tala Al Safadi</b> · AI Engineer: AI Agents & Automation<br>
  <sub>If ExamForge helped you, a ⭐ helps other students find it.</sub>
</p>
