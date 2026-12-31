---
layout: post
lang: en
ai_disclosure: ai-assisted
title: "Notes from the Zhixuetang LLM Challenge"
description: "Using two Qwen models to answer 908 questions about tables in 89 documents."
tags: [table-qa, document-understanding, qwen, ensemble]
translation_key: table-qa-reads-and-rules
permalink: /2026/12/31/table-qa-reads-and-rules/en.html
toc: false
---

I recently took part in this year's final quarterly Tianchi–Zhihu Zhixuetang LLM Challenge. This post is a record of that attempt.

## Task

> The competition asks participants to recognize complex tables from images or **`PDF`** files and, according to the question requirements, perform table-structure recovery, table-content extraction, or inference and calculation over table content.

## Architecture

I built the table QA system primarily with Codex (`gpt-6.3-astra`). Figure 1 shows how the final version answers a question.

1. **Initial review**. The model reads full pages and answers each document’s questions in batches. It takes a second, independent pass at questions that require reasoning or multiple fields. If the answers disagree, it reviews that question on its own.
2. **Nine passes**. Two Qwen models split nine ways of reading the table. `qwen3.8-fp8-125BA6B-256K` handles six and `qwen4-BF16-35B-A3B-1M` handles three. The system selects passes based on the document and question type, such as reading an image at a different resolution or using a PDF’s text layer alongside the page image. It checks the candidates, including the answer from the initial review, against the original table.
3. **Layout checks**. The system uses column headers and dividing lines to locate fields. If a scan cuts off part of an amount, it looks for the full number elsewhere on the same page.
4. **Language labels**. For questions about the languages in a table, the system uses consistent labels such as “英语” (English) and “中文和英语” (Chinese and English).

<figure>
  <a href="{{ '/assets/images/blog/table-qa-method-en.webp' | relative_url }}" aria-label="Enlarge the table QA diagram">
    <picture>
      <source media="(max-width: 580px)" srcset="{{ '/assets/images/blog/table-qa-method-en-mobile.webp' | relative_url }}" width="1080" height="900">
      <img src="{{ '/assets/images/blog/table-qa-method-en.webp' | relative_url }}" alt="Given an image or PDF and a question, the system checks the answer from the initial review and results from six Qwen3.8 passes and three Qwen4 passes against the table to select the final answer." width="2160" height="600">
    </picture>
  </a>
  <figcaption class="centered">Figure 1. Table QA workflow.</figcaption>
</figure>

## Results

The model-only baseline was never scored separately. The first version with a review step scored **76.8**, and the final version scored **81.8**.

<figure>
  <a href="{{ '/assets/images/blog/table-qa-scores-en.webp' | relative_url }}" aria-label="Enlarge the score chart">
    <picture>
      <source media="(max-width: 580px)" srcset="{{ '/assets/images/blog/table-qa-scores-en-mobile.webp' | relative_url }}" width="1080" height="678">
      <img src="{{ '/assets/images/blog/table-qa-scores-en.webp' | relative_url }}" alt="The baseline is blank. The score rose from 76.8 with initial review to 79.7 with nine passes, 80.0 with layout checks, and 81.8 with standardized language labels." width="2160" height="816">
    </picture>
  </a>
  <figcaption class="centered">Figure 2. Score progression.</figcaption>
</figure>

## By the way

Some questions in the dataset had errors. I had little interest in overfitting to those cases, so I stopped here.
