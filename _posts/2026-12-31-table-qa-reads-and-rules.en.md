---
layout: post
lang: en
ai_disclosure: ai-assisted
title: "Notes from the Zhixuetang LLM Challenge"
description: "A record of the Tianchi–Zhihu Zhixuetang LLM Challenge, covering the task, a concise architecture, and the measured results."
tags: [table-qa, document-understanding, qwen, ensemble]
translation_key: table-qa-reads-and-rules
permalink: /2026/12/31/table-qa-reads-and-rules/en.html
summary: >-
  This note records a reads-plus-rules architecture iterated with codex
  (gpt-6.3-astra) on top of two Qwen models and reaches a platform score of
  81.8. The pure-model first version is the unscored reference baseline.
---

I recently took part in this year's final quarterly Tianchi–Zhihu Zhixuetang LLM Challenge. This post is a record of that attempt.

## Task

> The competition asks participants to recognize complex tables from images or **`PDF`** files and, according to the question requirements, perform table-structure recovery, table-content extraction, or inference and calculation over table content.

## Architecture

I mainly used codex (gpt-6.3-astra) to iterate on the following architecture, with `qwen3.8-fp8-125BA6B-256K` and `qwen4-BF16-35B-A3B-1M` as the models. The two Qwen models generate candidates through nine read routes. A rule layer changes the first answer only when supported by the source table, layout, or agreement across reads, then formats the result for submission.

<figure>
  <a href="{{ '/assets/images/blog/table-qa-method-en.webp' | relative_url }}" aria-label="Open the reads-and-rules architecture figure at full size">
    <img src="{{ '/assets/images/blog/table-qa-method-en.webp' | relative_url }}" alt="Side-by-side diagram contrasting one model call with nine reads from two Qwen models, evidence review, and formatted output" width="1720" height="630">
  </a>
  <figcaption>Figure 1. First answer as final compared with multi-route rereading and rule review. The left panel is the pure-model first-answer baseline; the right panel is the system described here. Two Qwen models supply nine read routes, and a rule layer checks candidates against the source table, layout, and cross-read agreement before formatting the output.</figcaption>
</figure>

## Results

The final measured score was **81.8**.

<figure>
  <a href="{{ '/assets/images/blog/table-qa-scores-en.webp' | relative_url }}" aria-label="Open the score progression figure at full size">
    <img src="{{ '/assets/images/blog/table-qa-scores-en.webp' | relative_url }}" alt="Line chart of measured platform scores 79.7, 80.0, and 81.8, with a note that the pure-model baseline was not separately scored" width="1380" height="640">
  </a>
  <figcaption>Figure 2. Measured score progression. The three filled points are platform results, labeled with the percentage score and the implied number of correct answers out of 908. Gains between consecutive versions appear above the line segments. The pure-model first version is the reference baseline, was not submitted on its own, and has no plotted score.</figcaption>
</figure>

## By the way

Some questions in the competition dataset are themselves erroneous. I really did not want to spend effort overfitting those cases, so I stopped here.
