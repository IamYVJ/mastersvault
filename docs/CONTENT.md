# Writing content

All exam content lives in `content/<exam>/` as Markdown and YAML files. The content is kept in its own repository: clone it into `content/`, or next to this project as `mastersvault-content`. `npm run validate` checks everything, and the build fails if anything is broken. `npm run dev` then `/mastersvault/preview/` shows every question with its answer, and the page reloads when you save.

```
content/gmat/
  exam.yaml                       sections, timing, rules, topic list
  questions/<section>/<id>.md     one question per file
  passages/<id>.md                Reading Comprehension passages
  sources/<id>.yaml               Multi-Source Reasoning tab sets
  tests/mocks/<id>.yaml           full-length mocks
  tests/practice/<id>.yaml        section practice sets
  revision/<section>/<slug>.md    revision notes (revision/general/ for whole-exam notes)
```

## Ground rules

1. **Every question is original.** Don't copy, adapt or paraphrase official questions (official guides, official practice exams) or other prep providers' material. `origin: original` is required, and it's your assertion that this is true.
2. **One defensible answer.** Every wrong choice must be clearly wrong for a reason you can state in the explanation.
3. **Explain every choice** for verbal questions, and give the method plus any trap for quant and DI.
4. New questions start as `status: draft`. A second person solves each one cold, then checks the answer and explanation, and only then sets `status: reviewed`.

## Question files

The file name is the question id and must start with the type prefix: `ps-`, `cr-`, `rc-`, `ds-`, `msr-`, `ta-`, `gi-` or `tpa-`, followed by a number (`ps-0042.md`). The folder is the section id from `exam.yaml`.

Every question has YAML front matter, then the **stem**, then a `## Explanation` heading, then the explanation:

```markdown
---
type: problem-solving
difficulty: 3              # 1 (easiest) to 5 (hardest)
topics: [percents]         # ids from the section's topics in exam.yaml
targetSeconds: 120         # optional; expected solve time, default 120
origin: original
status: draft              # draft | reviewed
notes: Optional reviewer notes (never shown on the site)
choices: ["90%", "92%", "95%", "98%", "100%"]
answer: A
---

The question stem, in Markdown.

## Explanation

The worked solution, in Markdown.
```

### Type-specific fields

**Problem Solving** (`problem-solving`) and **Critical Reasoning** (`critical-reasoning`): exactly five `choices` and an `answer` letter from A to E. For CR, put the argument and the question prompt in the stem.

**Reading Comprehension** (`reading-comprehension`): the same as above, plus `passage: rc-p001`, which points to `passages/rc-p001.md`. The passage file has front matter (`title`, `status`) and the passage text as its body. Questions that share a passage must sit next to each other in a test.

**Data Sufficiency** (`data-sufficiency`): the stem is the question. Add two `statements` and an `answer` from A to E. The five standard answer choices are added automatically.

```yaml
statements:
  - "$n$ is divisible by 3."
  - "$n^2$ is divisible by 4."
answer: C
```

**Multi-Source Reasoning** (`multi-source-reasoning`): `source: msr-s001` points to `sources/msr-s001.yaml`. Set `format: mcq` (with `choices` and `answer`) or `format: dichotomous` (with `labels` and `statements`, as in Table Analysis below). A source set has one to three tabs, and each has a `title` and a Markdown `body` (GFM tables are allowed), an optional `chart`, or both.

**Table Analysis** (`table-analysis`): a sortable table plus statements, each answered with one of two labels.

```yaml
table:
  caption: Sales by product line
  columns:
    - { label: Product line }                              # text column
    - { label: "Revenue ($ thousands)", type: number }     # sorts numerically
    - { label: Return rate, type: number, suffix: "%" }    # prefix/suffix only affect display
  rows:
    - [Apparel, "1,890", 8.5]                              # commas are fine in number cells
labels: ["True", "False"]        # or ["Yes", "No"], ["Consistent", "Inconsistent"], ...
statements:
  - { text: "Statement one.", answer: "True" }
```

**Graphics Interpretation** (`graphics-interpretation`): a `chart` plus one to three statements. Each statement contains exactly one `___` blank, which becomes a drop-down. Options are plain text, and the answer must match one option exactly.

```yaml
chart:
  kind: bar                 # bar | line | scatter
  title: Subscribers by plan
  categories: [Jan, Feb, Mar]
  x: { label: Month }
  y: { label: Subscribers (thousands), min: 0, max: 70, step: 5, suffix: "" }
  series:
    - { name: Basic, values: [40, 45, 45] }
    - { name: Premium, values: [25, 25, 30] }
# scatter charts use points instead: series: [{ name: A, points: [[1, 2], [3, 4]] }]
statements:
  - text: The number of Basic subscribers increased by ___ .
    options: ["20%", "50%"]
    answer: "50%"
```

Charts deliberately show no data labels. Set `y.step` so that every value a question depends on can be read off a gridline.

**Two-Part Analysis** (`two-part-analysis`): two column headings, a shared list of options, and one answer per column (both can be the same option).

```yaml
columns: ["Fixed fee (\\$)", "Charge per guest (\\$)"]
options: ["40", "50", "57.5", "600", "700", "1,000"]
answer: ["700", "40"]
```

## Math, money and YAML gotchas

- **Math** uses KaTeX: `$x^2$` inline and `$$ ... $$` for display. Use `{,}` for thousands separators inside math: `$48{,}000$`.
- **Dollar amounts** must be escaped as `\$48,000`, or the renderer will treat the text between two dollar signs as math. The validator warns when it spots this.
- **Never put `\$` inside math.** It ends the math early. Write `$54{,}000 \times 0.14 = 7{,}560$, so \$7,560`.
- **YAML quoting:** backslashes are escape characters inside `"double quotes"`, so `"\frac"` breaks. For values containing LaTeX or `\$`, use `'single quotes'` (or plain unquoted text): `- '$\frac{10}{3}$'`, `- '\$6,360'`.
- **Numbers** are kept exactly as written. `1.50` stays `1.50`, but quote anything that could be misread, such as `"007"`. Chart values must be plain numbers without commas.

## Tests

**Mock** (`tests/mocks/01.yaml`): every section, with exactly the number of questions `exam.yaml` requires, in delivery order.

```yaml
title: Mock Test 1
description: Optional one-liner.
sections:
  quant: [ps-0001, ps-0002, ...]          # 21
  verbal: [cr-0001, rc-0001, rc-0002, ...] # 23
  data-insights: [ds-0001, ...]            # 20
```

A question may appear in only one mock. Reusing a mock question in a practice set produces a warning, because the test taker will have seen it.

**Practice set** (`tests/practice/quant-algebra-01.yaml`): one section, any number of questions. `timeMinutes` is optional and defaults to the section's pace (for example, 45 min / 21 questions). `order` sets the position in the section's list (lowest first, default 100).

```yaml
title: Algebra set 1
section: quant
timeMinutes: 20
order: 2
questions: [ps-0003, ps-0007, ...]
```

### The mock recipe

Mocks 1–12, 15, 16, 23 and 24 all follow the same recipe, so that scores are comparable from one mock to the next. A new mock should match it.

Mocks 13, 14, 17, 18, 21 and 22 are **hard mocks**: the same recipe in every respect except difficulty, with each question one level harder than its slot in the table below (capped at 5). Their titles say "(hard)", and their scores will read lower than on the standard mocks. Mocks 19 and 20 are **very hard mocks**, with each question two levels harder than its slot (capped at 5), so almost every question is at difficulty 5; their titles say "(very hard)".

| Section | Questions | Difficulty 1 | 2 | 3 | 4 | 5 |
|---|---|---:|---:|---:|---:|---:|
| Quant (21) | 21 Problem Solving, with every one of the 14 topics at least once | 2 | 4–5 | 7–8 | 5 | 2 |
| Verbal (23) | 10 Critical Reasoning + 13 Reading Comprehension | 0 | 4 | 8–9 | 8–9 | 2 |
| Data Insights (20) | 7 Data Sufficiency, 3 Multi-Source, 3 Table, 3 Graphics, 4 Two-Part | 0 | 1 | 9–10 | 7–8 | 2 |

- **Quant:** start with easier questions and end with harder ones, but don't sort strictly by difficulty.
- **Verbal:** the 10 Critical Reasoning questions cover all 8 argument tasks (two tasks appear twice). The 13 Reading Comprehension questions sit on 4 new passages, three with 3 questions and one with 4. Alternate blocks: one to three Critical Reasoning questions, then a passage.
- **Data Insights:** the 3 Multi-Source questions share one new source set and sit together in positions 7–9. One of the 4 Two-Part questions is verbal (logic), not numerical. The usual order of types is DS, TA, GI, DS, TPA, DS, MSR ×3, GI, DS, TPA, TA, DS, TPA, GI, DS, TA, TPA, DS.
- **Answer letters:** in Quant and Verbal each of A–E is the answer 4 or 5 times. Across the Data Sufficiency and multiple-choice Multi-Source questions, no letter is the answer more than 3 times.
- **No reuse:** every question, passage and source set in a mock is new, and appears in no other mock or practice set.

Check a finished mock with `npm run verify -- --balance`, which prints each section's answer-letter and difficulty counts, and run `npm run coverage` to find topic gaps and unused questions. The answer checks that `npm run verify` runs are kept with the content, in `<exam>/verify/`; add a check there for every new question whose answer can be calculated.

### Adaptive mocks

An **adaptive mock** (`tests/adaptive/01.yaml` to `05.yaml`, shown on the site as `adaptive-01` to `adaptive-05`) works like the real exam: instead of a fixed list, each section has a **pool**, and the test engine chooses each question from the pool as the test goes, based on the answers so far. A test taker still answers the section's usual number of questions (21, 23 and 20) in the usual time.

```yaml
title: Adaptive Mock 1
description: Optional one-liner.
sections:
  quant: [ps-0636, ps-0637, ...]          # the pool
  verbal: [cr-0322, ..., rc-0344, ...]    # a passage's questions listed together
  data-insights: [ds-0214, ...]
```

**The plan.** The order of question types in an adaptive section is fixed in `exam.yaml`, under each section's `adaptive.slots`: `{ type: problem-solving, count: 21 }` is 21 single questions; `{ passage: 3 }` is a Reading Comprehension passage with 3 questions; `{ sources: 3 }` is a Multi-Source set with 3 questions. The slots must add up to the section's `questionCount`. The plans follow the mock recipe: Quant is 21 Problem Solving; Verbal is CR, a 3-question passage, CR ×2, a 4-question passage, CR ×3, a 3-question passage, CR ×2, a 3-question passage, CR ×2; Data Insights is DS, TA, GI, DS, TPA, DS, a 3-question source set, GI, DS, TPA, TA, DS, TPA, GI, DS, TA, TPA, DS.

**How a question is chosen** (`src/lib/engine/adaptive.ts`). Before each slot, the engine estimates ability from the answers so far, with the same model as the score estimate, and turns it into a target difficulty: 3 at the start, rising after right answers and falling after wrong ones. A single slot gets the unused pool question of that type whose difficulty is closest to the target, preferring one whose topic the section hasn't shown yet. A passage or source-set slot gets the whole unused block whose questions' average difficulty is closest, with its questions in the order the pool lists them. Near-ties are broken by a number seeded from the attempt, so two attempts see different questions, but reopening an attempt always shows the same ones. Every question must be answered before the next, there is no going back, and review & edit at the end of a section changes answers (and so the score) but not which questions were served. If time runs out, the questions not reached are served unanswered and count as incorrect.

**The pool.** A pool must be able to fill every slot of its section's plan. The more questions it has at each difficulty, the closer each served question can be to the target; when a difficulty runs out, the engine takes the nearest one.

`npm run validate` checks that a pool can fill its section's plan: enough single questions of each type, and enough passages or source sets of each block size. Every question of a passage or source set that is in the pool counts toward one block, so the pool must hold all of a block's questions and no others. It warns when a type has fewer than twice as many questions as slots, which leaves the engine little choice. As with fixed mocks, no pool question may appear in any other mock, adaptive or not.

### Practice set levels

Besides the samplers and the topic sets, each section has three level sets: a **Foundation** set (difficulty 1–2, for building accuracy before speed), an **Intermediate** set (mostly difficulty 3, with a few questions at 2 and 4, like the middle of a mock) and **Challenge** sets (difficulty 4–5; challenge sets 2 and 3 are harder on average than the first, and sets 4 to 9 are mostly difficulty 5). Their questions aren't used in any mock. In each section's list they are ordered sampler, foundation, topic sets, intermediate, challenge.

Each section also has **mixed sets**, numbered 1, 2 and so on. A mixed set covers every topic or question type in the section and runs from easy to hard in about the proportions of a mock section, so it works as a short timed section. Mixed sets come last in each section's list, and their questions aren't used in any mock.

## GRE content

`content/gre/` uses the same layout, with one more folder, `figures/`, and formats of its own. Its `exam.yaml` describes the GRE General Test as given since September 2023 (the Analytical Writing task is not emulated), and has `published: false` until there is enough material: an unpublished exam is left out of production builds, still appears in `npm run dev`, and is still validated. `MV_INCLUDE_UNPUBLISHED=1 npm run build` builds it anyway, to test it in a real build. When an exam is published, rerun `node scripts/make-images.mjs` so that the link-preview image (`public/og.png`) names it; `npm test` fails until then.

### Two-part measures

Verbal and Quant each have `parts` in `exam.yaml`: a first section of 12 questions and a second of 15, separately timed. On the real test the second section is easier or harder depending on how the first went. A GRE mock lists the first section and three versions of the second, each of the part's length:

```yaml
title: Mock Test 1
sections:
  quant:
    first: [qc-0001, ...]          # 12, of middling difficulty (average about 3)
    second:
      easier: [...]                # 15 each; average difficulty must rise from easier to harder
      medium: [...]
      harder: [...]
  verbal: { first: [...], second: { easier: [...], medium: [...], harder: [...] } }
```

When the second section begins, the engine estimates ability from the first section's answers (the same model as the score estimate) and serves the version whose average difficulty is closest to the target difficulty. Under this model the choice depends only on how many first-section answers were right. `npm run validate` checks the lengths, that no question appears twice, that the versions get harder in order, and warns if the first section is not of middling difficulty. Results and score estimates (130–170 per measure, 260–340 in all) are reported for each measure as a whole. The four sections come in a random order for each attempt (`sectionOrder: random`), always with a measure's first section before its second. Within a section, questions can be skipped, revisited and changed, and a review screen shows which are answered, incomplete or bookmarked.

Practice sets work as for the GMAT: one section, any number of questions, timed by default at the measure's pace.

### The GRE mock recipe

ETS publishes the section lengths and times but not how many questions of each type a section has. The recipe below follows the proportions of ETS's own practice test (Practice General Test #1, the 2023 large-print edition, whose sections have 15 and 20 questions rather than 12 and 15), which across the two sections of each measure has, for Quant, 34% Quantitative Comparison, 49% single-answer multiple-choice, 11% multiple-answer and 6% Numeric Entry, with one Data Interpretation set, and, for Verbal, 49% Reading Comprehension, 31% Text Completion and 20% Sentence Equivalence. It also follows ETS's description of Verbal: about half the questions on passages, most passages one paragraph long and one or two of several paragraphs. Every one of a measure's four sections (the first, and each version of the second) follows the recipe on its own, since each is a whole section to the person who gets it.

| Section | Quant | Verbal |
|---|---|---|
| First (12) | 4 Quantitative Comparison, then 6 multiple-choice, 1 multiple-answer, 1 Numeric Entry | Text Completion with 1, 2 and 3 blanks; a passage; 3 Sentence Equivalence; two more passages. Passages: a long one (2 paragraphs, 3 questions, one of them multiple-answer), a short one (2 questions, one multiple-answer) and an argument paragraph (1 question) |
| Second (15, each version) | 5 Quantitative Comparison, then 7 multiple-choice, 2 multiple-answer, 1 Numeric Entry; 3 of these form a Data Interpretation set | Text Completion with 1, 1 and 2 blanks; a passage; 3 Sentence Equivalence; a passage; Text Completion with 2 and 3 blanks; a passage. Passages: a long one (3 or more paragraphs, 4 questions including a multiple-answer and a select-sentence), a short one (2 questions, one multiple-answer) and an argument paragraph (1 question) |

- **Content areas (Quant):** arithmetic 4, algebra 3, geometry 2, data analysis 3 in the first section; 4, 4, 3 and 4 in the second (the Data Interpretation set counts as data analysis).
- **Difficulty:** the first section has 1, 3, 4, 3 and 1 questions at levels 1 to 5 (average 3.00); the versions of the second have averages of 2.07 (easier: 5, 5, 4, 1, 0), 3.00 (medium: 1, 3, 7, 3, 1) and 3.93 (harder: 0, 1, 4, 5, 5). With these, the engine serves the easier version after 0–4 right answers in the first section, the medium after 5–7, and the harder after 8–12.
- **Answers:** balanced within each section: each Quantitative Comparison letter at least once, no five-choice letter more than twice in Quant, Sentence Equivalence pairs using each of A–F once, and so on. Each measure has at least one fraction Numeric Entry and one multiple-answer question with a single correct choice.
- **Timing:** the questions' `targetSeconds` add up to 85–100% of the section's time.
- **No reuse:** nothing in a mock (question, passage, source set or figure) appears in any other test.

The authoring tools in the content repository print a blueprint for each new mock from this recipe, and refuse a finished mock that doesn't follow it.

### GRE question types

| Type | Prefix | Fields |
|---|---|---|
| `quantitative-comparison` | `qc-` | `quantityA`, `quantityB` (Markdown), `answer` A–D. The four choices are fixed. The stem holds any centred information and may be empty. |
| `multiple-choice` | `mc-` | Five `choices` and an `answer` letter, as for Problem Solving. |
| `multiple-answer` | `ma-` | 3 to 8 `choices`, and `answer` as a list of letters, e.g. `[A, C]`. Say "Indicate all such ..." in the stem. Credit only for exactly the right set. |
| `numeric-entry` | `ne-` | `answer` as written: `"12.5"` for one box, or `entry: fraction` with `answer: 3/8` for two boxes. Optional `before` and `after` labels (`after: "%"`). Any equal entry is accepted (2.50 for 2.5, 6/16 for 3/8), compared exactly, so a question that needs rounding must say so and key the rounded value. |
| `text-completion` | `tc-` | One `___` in the stem per blank (1 to 3), and `blanks: [{ options: [...], answer: ... }]` in order. One blank has 5 options; two or three blanks have 3 each. |
| `sentence-equivalence` | `se-` | One `___` in the stem, six `choices`, and `answer` as exactly two letters. |
| `reading-comprehension` | `rc-` | As for the GMAT, plus `format`: `mcq` (the default), `multiple-answer` (three `choices`, `answer` a list of letters), or `select-sentence` (`answer` is the sentence exactly as written in the passage; optional `paragraphs: [2]` limits which paragraphs can be selected). Short "argument" passages with one question are Reading Comprehension on the GRE. |

`multiple-choice`, `multiple-answer` and `numeric-entry` questions can have `source: di-s001`, a source set in `sources/`, which makes them a **Data Interpretation set**: questions on the same tables or graphs, shown beside them and kept together in a test.

A section's `readingFormats` in `exam.yaml` lists the Reading Comprehension formats it allows; the GMAT allows only `mcq`.

**Select-sentence passages** must be plain paragraphs (no headings, lists or tables). The passage is split into sentences at ".", "?" or "!" followed by a space and a capital letter, a digit or an opening quote; abbreviations such as "Dr." and initials such as "J." don't end a sentence. The validator lists the sentences it found if an answer doesn't match one exactly.

### Figures

Any question can have a diagram under its stem:

```yaml
figure:
  file: fig-0001          # figures/fig-0001.svg
  alt: Triangle ABC, with vertex A at the top ... Sides AB and AC are each labelled 10, and the base BC is labelled 12.
```

The SVG is put into the page as it is, so the validator refuses scripts, event handlers, links, `url()`, images and `foreignObject`. Give the `<svg>` a `viewBox` but no `width` or `height`, and draw with `currentColor` so the figure works in dark mode. The `alt` text must state everything the figure shows: it is what screen readers read and what reviewers solve from. As on the real test, figures are not necessarily drawn to scale, but what they show about order and position holds.

### The calculator

`calculator: precedence` in a section gives the GRE's calculator: order of operations (1 + 2 × 4 = 9), parentheses, an 8-digit display, one memory (M+, MR, MC), and **Transfer Display**, which copies the display into a one-box Numeric Entry answer. The default, `entry`, is the GMAT's calculator, which works in the order keys are pressed.

## Revision notes

A note is a Markdown file in `revision/<section>/` (or `revision/general/` for advice about the whole exam). The file name becomes the URL: `revision/quant/percents.md` is served at `/gmat/revision/quant/percents/`.

```markdown
---
title: Percents
summary: One sentence shown on the revision index and in search results.
kind: topic                    # topic | formulas | strategy
topics: [percents]             # topic ids from exam.yaml (required for kind: topic)
questionTypes: []              # e.g. [data-sufficiency] for a strategy guide
order: 10                      # position within the section, lowest first
status: draft                  # draft | reviewed
---

## First heading

Body in Markdown, with the same maths, money and YAML rules as questions.
```

- **Topics and question types link things together.** The revision index links each topic to its note, the dashboard's "Where to focus" table links weak topics to their notes, and each note lists the practice sets with matching questions.
- Use `##` headings. Notes with three or more of them get an "On this page" contents list.
- A `> **Tip:** …` blockquote renders as a highlighted callout.
- `npm run coverage` shows which topics still have no note.

## Review checklist

- [ ] Solved it cold, without looking at the answer, and got the keyed answer
- [ ] Exactly one defensible answer, and each distractor is wrong for a nameable reason
- [ ] The stem is unambiguous: units stated, "integer" or "positive" where needed
- [ ] The explanation shows the method, and the verbal explanations cover every choice
- [ ] Difficulty and topics are accurate
- [ ] Renders correctly in the preview, in light and dark mode
- [ ] Original, and not modelled closely on any published question
