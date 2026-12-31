---
layout: post
lang: en
ai_disclosure: ai-assisted
title: "Notes from the Zhixuetang LLM Challenge"
description: "A record of the Tianchi–Zhihu Zhixuetang LLM Challenge, covering the task, a reads-plus-rules architecture, and the measured results."
tags: [table-qa, document-understanding, qwen, ensemble]
translation_key: table-qa-reads-and-rules
permalink: /2026/12/31/table-qa-reads-and-rules/en.html
summary: >-
  This note records a reads-plus-rules architecture iterated with codex
  (gpt-6.3-astra) on top of two Qwen models. The pure-model first version is
  the unscored reference baseline; later submitted versions reach a platform
  score of 81.8.
---

I recently took part in this year's final quarterly Tianchi–Zhihu Zhixuetang LLM Challenge. This post is a record of that attempt.

## Task

> The competition asks participants to recognize complex tables from images or **`PDF`** files and, according to the question requirements, perform table-structure recovery, table-content extraction, or inference and calculation over table content.

## Architecture

I mainly used codex (gpt-6.3-astra) to iterate on the following architecture. The models are `qwen3.8-fp8-125BA6B-256K` and `qwen4-BF16-35B-A3B-1M`; the former handles six read routes and the latter handles the other three.

The first answer starts as a candidate. A replacement requires independent evidence from table geometry, the source text layer, or other model reads. Models supply candidates and agreement signals. Deterministic rules make every change and record which evidence supported it.

<figure>
  <a href="{{ '/assets/images/blog/table-qa-method-en.webp' | relative_url }}" aria-label="Open the reads-and-rules architecture figure at full size">
    <img src="{{ '/assets/images/blog/table-qa-method-en.webp' | relative_url }}" alt="Side-by-side diagram contrasting one model call with nine reads, ten deterministic rules, output contracts, and evidence-backed rewrites" width="1720" height="640">
  </a>
  <figcaption>Figure 1. Reads, adjudication, and output contracts. The single-call panel on the left is a conceptual comparison; the right panel is the system described here. Nine reads from two Qwen vision-language endpoints supply candidates and agreement signals, deterministic checks demand evidence before rewriting, and output contracts fix how the accepted answer is serialized. Select the figure to view it at full size.</figcaption>
</figure>

### Nine reads

Two Qwen vision-language endpoints are paired with six input constructions to give nine routes. The primary model contributes six routes and the second model contributes three. Coverage varies by construction, producing 3,108 valid readings in total and 1,180 distinct values after normalizing within each question.

| Construction | Endpoints | Valid readings | Purpose |
| --- | --- | ---: | --- |
| All-image reread, up to 3,200 px | Both | 1,310 | Reread every image question at another scale |
| Image reread, up to 2,200 px | Primary | 660 | Add a second image scale for agreement checks |
| PDF text-layer review | Both | 477 | Combine the native text layer with page evidence |
| Verbatim string transcription | Primary | 391 | Read all string questions character by character |
| Medium-resolution images, 701–1000 px | Primary | 258 | Give originals in this size band a dedicated reread |
| Targeted PDF follow-ups | Both | 12 | Reread six difficult PDF questions item by item |

Multiple routes often cover the same question. Agreement between routes, especially between the two endpoints, is stronger evidence than a single return. When reads disagree, the rules consult the original instead of accepting a simple vote.

### Evidence rules and output contracts

Reads widen the candidate set. The rule layer decides what survives. Some rules compare candidates: multiple passes or both endpoints must support a different value before it replaces the first answer. Other rules read the source directly through string rendering, field boundaries, table grids, and relations between questions in the same document.

| Rule family | Rewrites | Evidence or operation |
| --- | ---: | --- |
| String normalization | 36 | Verbatim text, punctuation, ranges, units, and number spelling |
| Agreeing-read replacement | 30 | Multiple reads or both endpoints support a value different from the first answer |
| Array field alignment | 27 | Field order, blanks, types, units, and headers matched item by item |
| Language names | 24 | Write determined language labels with full names |
| Structure checks | 23 | Ruled lines, header spans, and grid coverage against the logical table |
| Document consistency | 17 | Shared headers, rows, counts, and totals across questions |
| Image field checks | 4 | Group counts, bilingual labels, linked rows, and grouped headers |
| Shared-header forms | 4 | Forms with matching header text cross-check each other's edge labels |
| Colored-tag attribution | 2 | Pixel positions assign schedule items to the correct colored column |
| Scan amount balancing | 1 | Intact rows supply glyph shapes for clipped digits, then amounts are balanced |

Across the final configuration these ten rule families made 168 value-changing rewrites on 150 distinct questions. Each decision records the rule that fired and the new value. Rewrites backed by readings or geometry also store the matching reads, coordinates, or supporting question IDs. The model's free-form answers therefore stay separate from the evidence used to accept them.

Output contracts are enforced in the same layer. JSON arrays follow the requested field order and keep empty strings in missing slots. Structure answers use a fixed schema for logical dimensions, coordinates, and spans. Numbers are serialized in a canonical short decimal form, and language labels use full names. For example, the labels 英文, 中英文, and 英文和阿拉伯文 were rewritten as 英语, 中文和英语, and 英语和阿拉伯语. This language-name rule touched 24 questions and raised the measured score from 80.0 to 81.8.

## Results

<figure>
  <a href="{{ '/assets/images/blog/table-qa-scores-en.webp' | relative_url }}" aria-label="Open the score progression figure at full size">
    <img src="{{ '/assets/images/blog/table-qa-scores-en.webp' | relative_url }}" alt="Line chart of measured platform scores 79.7, 80.0, and 81.8, with a note that the pure-model baseline was not separately scored and two hollow orange ablation points below 80.0" width="1380" height="720">
  </a>
  <figcaption>Figure 2. Platform scores for the three later configurations, with an ablation view. The pure-model first version is the reference baseline: it consists of the first answers returned by direct model calls, was not submitted on its own, and therefore has no plotted score. The three filled points are measured scores. Each shows the percentage and the implied number of correct answers out of 908, and grey annotations above the lines give gains between consecutive measured points. The hollow orange points below 80.0 split the content changes at that step: keeping only single-value checks scored 78.7 in a separate submission, while keeping only array and structure checks is estimated at 78.0 from the paired totals. Select the figure to view it at full size.</figcaption>
</figure>

## By the way

Some questions in the competition dataset are themselves erroneous. I really did not want to spend effort overfitting those cases, so I stopped here.
