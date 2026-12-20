---
title: "72 English essays and an LLM: it gets everything but the red pen"
description: "An essay grader where AI finds and explains mistakes, while code computes the grade, checks every quote and protects minors' data."
date: 2026-11-27
lastmod: 2026-12-20
slug: grading-essays-with-an-llm
tags: [AI architecture, Agentic coding, Local LLM]
keywords: [automated grading, LLM, Ollama, GDPR, education, structured JSON output, AI architecture]
tldr: "AI analyses each essay and returns JSON; code checks that every quoted mistake really exists, computes the grade and lays out the feedback. Next step: swapping the API for a local model, chosen with a measured benchmark."
problem: "A secondary-school English teacher has to return detailed individual feedback to three classes for every assignment, which takes entire evenings."
context: "French secondary school, three Year 10-equivalent classes, a writing assignment (CEFR A1 to B1), typed or handwritten essays by minors."
constraints:
  - "A fair, explainable grade, to the half point, following an existing rubric"
  - "No invented mistakes: every error quoted must exist in the essay"
  - "Feedback in French, using the formal « vous », for 14-15-year-olds"
  - "Minors' data: nothing may be versioned or exposed"
stack: [Python, Jinja2, WeasyPrint, python-docx, Ollama, YAML, Claude Code]
outcome: "All 72 essays of the first assignment graded: a PDF and Word correction per student, an anonymous \"class feedback\" sheet, a per-class report and a grades file. A grade dispute takes about a minute. A week of grading cut to 15 minutes, and a teacher who adopted the tool straight away."
faq:
  - q: "Can you let an LLM grade essays?"
    a: "Not on its own. In this project the model scores criterion by criterion and explains mistakes, but the program computes the total, counts the length criterion mechanically and checks every quoted mistake against the student's text. The teacher reviews and can change a grade with one line in a file."
  - q: "How do you stop an LLM from inventing mistakes?"
    a: "Require the exact excerpt from the essay for each mistake, then check in code that the excerpt exists. A missing excerpt triggers a new request to the model. It's a simple rule that removes most hallucinations a student would see."
  - q: "Why a local model rather than an API?"
    a: "So that minors' essays never leave the school or the house. The architecture is ready for it: only the analysis step changes engine, through an OpenAI-compatible API served by Ollama or vLLM, and a benchmark compares each local model with the reference before any choice."
  - q: "What hardware does a local grading LLM need?"
    a: "A 16 GB M1 Mac can run an 8-to-9-billion-parameter model and process a 75-essay assignment overnight, according to the architecture document's estimates. A more powerful machine is only worth buying if the benchmark shows the quality isn't good enough."
---
For a secondary-school English teacher, I built an essay grader where an LLM analyses each student's text, but code
keeps control of everything that has to be exact: the grade, the quotes, the layout and data protection. The result:
72 essays graded, each with an individual correction, and an architecture ready to move to a local model.

The model suggests points criterion by criterion, with all the confidence of a satnav steering you into a
field. Code does the adding up, because you don't let an AI total a grade unsupervised. And the teacher has the
final say, as always.

## Whole evenings for every assignment

For each writing assignment, the teacher wants to give back far more than a grade: mistakes underlined, corrected and
explained, exercises built from the student's own sentences, and a class report. Across three classes, that level of
detail costs evenings.

The first assignment run through the machine had 72 essays, typed or handwritten, from CEFR level A1 to B1.

## "Correct and grade": the worst possible prompt

**A grade gets challenged.** It has to follow a precise rubric, to the half point, and be explainable criterion by
criterion.

**An LLM makes things up.** Ask it to "correct this essay" and it will sometimes find mistakes that aren't there. For a
14-year-old, a false mistake is worse than a missed one.

**This is minors' data.** Essays carry names and sometimes personal details. Nothing may be versioned, and eventually
nothing should leave the school.

## What couldn't work

| Option | Why I ruled it out |
|---|---|
| A "correct and grade" prompt | Non-reproducible grades, invented mistakes, no control |
| A grammar checker alone (LanguageTool-style) | Catches spelling, but doesn't grade or explain; kept as a possible pre-pass |
| An online grading platform | Students' essays sent to a third party |

## Who does what: AI explains, code decides

```text
.docx/.pdf/photos ─► extract ─► ANALYSIS (LLM) ─► check ─► exercises ─► render
                                 JSON per essay    code      code         PDF, Word,
                                                                          reports, grades.csv
```

**The LLM only writes one JSON file per essay**: mistakes (exact excerpt, correction, category, explanation), points
per criterion, strengths and advice. For now, that JSON comes from an off-the-shelf model that I orchestrate from the
repository: the rubric, the correction rules and the expected format live there, and the model has to stick to them.

**Code does everything that has to be exact.** The length criterion is counted by the program (words excluding the
quotation, fixed thresholds); the total is never copied from the model, it is recomputed. A `check` step verifies that
every quoted excerpt exists in the essay, that grades land on half points, that categories exist and that no text uses
the informal « tu ».

**A mistake taxonomy** links each category to a rule, an example and an exercise. The same categories feed the
individual corrections, the anonymous "class feedback" sheet for projection, and the need-based groups in the
teacher's report.

**A dispute costs one line.** The teacher records the change in a `corrections.yaml` file and re-runs the rendering:
everything is regenerated in about a minute, without redoing the analysis.

**Handwritten essays** are photographed; the model produces a faithful transcription, mistakes included, which the
teacher checks before grading.

## Next: a model that never leaves the house

The architecture document changes a single building block: analysis goes through an OpenAI-compatible gateway (Ollama
on a Mac, vLLM on a PC), with output constrained by a JSON schema. For an 8-to-30-billion-parameter model, the task is
split into digestible pieces: mistakes paragraph by paragraph, checklist, scoring, write-up.

Before choosing, a **benchmark** compares each candidate model with the 72 reference analyses, on a stratified sample
of 16 essays: mistake recall and precision, grade gap (at most 1.5 points on average, never more than 3), CEFR level,
formal address, speed. A model below the threshold on precision or grade gap is eliminated, whatever its overall score.
So that this reference isn't just "another model's opinion", the document plans for the teacher to grade ten essays
herself, to serve as the yardstick for every candidate.

## What it delivered

All 72 essays of the first assignment were graded: a PDF and Word correction per student, every correction for a
class ready to print, an anonymous feedback sheet, a per-class report and a grades file criterion by criterion. The
gateway to local models and the benchmark are in place.

Grading an assignment used to take a week; it now takes 15 minutes. The teacher adopted the tool straight away. The
benchmark on local models hasn't been run yet.
