---
title: "Translating a whole book with a local LLM or any API"
description: "Stridon translates EPUBs, illustrated PDFs, subtitles and web articles with Ollama, Claude, GPT or DeepL, keeping the document's structure and resuming where it left off."
date: 2026-11-27
lastmod: 2026-11-28
slug: translating-a-book-with-a-local-llm
tags: [Local LLM, AI architecture, Agentic coding]
keywords: [machine translation, Ollama, LLM, EPUB, PDF, open source, AI architecture]
tldr: "Translating a book with an LLM isn't a prompt problem but a document problem: splitting without breaking the structure, keeping context, surviving interruptions and being able to switch models. Stridon separates the engine, the cache, the translators and the formats to solve each of these."
problem: "Translating a book or a long illustrated PDF with AI, without losing the layout and without starting over at the slightest interruption."
context: "Personal tool published as open source, used from the command line, with free local models or paid APIs."
constraints:
  - "Keep the structure: chapters, headings, images, notes, timed subtitles"
  - "Work with a free local model as well as with about fifteen services"
  - "Resume an interrupted translation without paying again for what's done"
  - "Keep names and tone consistent from one chapter to the next"
stack: [Python, Ollama, Claude, OpenAI, PyMuPDF, BeautifulSoup, Docker, Claude Code]
outcome: "A tool released as version 1.0 on GitHub, with documentation in French, English and Chinese, automated tests and a Docker image. [TO CONFIRM: volume translated, preferred local model, time for a book]"
faq:
  - q: "Can you translate a book with a free local LLM?"
    a: "Yes. Stridon uses Ollama on the user's machine by default, with no key and no cost. The same command works with Claude, GPT, Gemini, Mistral, DeepL or Google Translate by changing one option, which makes it easy to compare quality on the same text."
  - q: "How do you avoid losing a long translation after an interruption?"
    a: "Each translated passage is saved as soon as it arrives. If the translation stops, you rerun the same command: passages already translated are reused and not sent to the service again. Changing the layout, bilingual or not, costs no new request."
  - q: "How do you keep character names consistent in an AI translation?"
    a: "By sending the model the last translated paragraphs as context. Chapters are then translated in order, and the model sees how a name or a term was rendered just before."
  - q: "What does Stridon do with PDFs that contain images?"
    a: "It rebuilds a new PDF where the translation flows from page to page with the images in place and larger headings. In bilingual mode, each original page becomes a page with the original in black and the translation in blue."
---
Translating a book with an LLM is mostly a document problem: splitting without breaking the structure, staying
consistent from one chapter to the next, surviving interruptions and being able to switch models. I designed Stridon,
an open-source command-line tool that translates EPUBs, illustrated PDFs, Markdown, subtitles and web articles with a
local model through Ollama or about fifteen services, and that resumes where it left off.

## Pasting a chapter into a chat doesn't make a translated book

Reading a DRM-free book, a PDF report full of figures or a web article in a language other than the one it was
published in is still a chore. Online document translators handle one file at a time, often lose the layout and impose
their own engine. [TO CONFIRM: the personal or client need that started the project]

LLMs translate far better than a few years ago, including locally. But between a conversation and a 400-page book,
everything else is missing.

## Four ways to ruin a 400-page translation

**Breaking the structure.** An EPUB mixes paragraphs, headings, footnote references, code and image captions. A PDF
doesn't even have paragraphs, only blocks of text placed on pages. An SRT file requires keeping numbers and timestamps
intact.

**Losing everything at the first interruption.** Over hundreds of pages there will be a network drop, an exceeded
quota or an occasional refusal from the model. Starting over costs time and money.

**Losing the thread.** Each request ignores the previous ones: a proper name or a technical term can change translation
from one chapter to the next.

**Getting locked into one model.** A local model is free and private, an API is often better or faster, a specialised
service like DeepL excels on some language pairs. You need to be able to choose.

## What didn't scale

| Option | Why I ruled it out |
|---|---|
| Copy-pasting into an AI assistant | Doesn't scale to a book, loses the structure |
| An online document translation service | A single engine, layout often degraded, documents sent to a third party |
| A script tied to a single API | Impossible to compare or to switch to a local model |

## Four building blocks that don't step on each other

```text
file ─► format (EPUB, PDF, TXT, MD, SRT, web) ─► passages
                                                   │
                  translation cache ◄─────────────►│ engine: batching, context, parallelism
                                                   │
                     interchangeable translator ◄──┘ Ollama, Claude, OpenAI, Gemini, Mistral, DeepL…
                                                   │
                                     format ─► rebuilt document (translated or bilingual)
```

**The formats** know how to extract translatable passages and rebuild the document: selected tags for EPUB, images put
back in place in the PDF, timestamps kept in SRT, code left untouched in Markdown.

**The engine** groups paragraphs by block or by token count, sends several requests in parallel and can attach the
last translated paragraphs for the model, so tone and names stay consistent.

**The cache** stores each passage as soon as it's translated. Rerunning the same command picks up where it stopped; an
option retranslates a single passage, then rebuilds the whole file from the cache.

**The translators** share a single interface. Ollama is the default service, local and keyless. Any OpenAI-compatible
server (LM Studio, vLLM, a corporate gateway) is declared in a simple JSON file. For large volumes, the OpenAI Batch API
halves the cost.

## What it delivered

Stridon is released as version 1.0 on GitHub, with documentation in French, English and Chinese, an architecture guide
explaining how to add a service or a format, automated tests and a Docker image. I built it with agentic coding.

[TO CONFIRM: volume already translated, preferred local model, typical time for a book.]
