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

I used Codex (`gpt-6.3-astra`) to develop the system. At first, I sent the model a full page and its questions and took the answers as they came back. I soon noticed that the model could find the right cell and still miss the sign of an amount.

So I had two Qwen models read the tables again in different ways. For images, I varied the resolution. For PDFs, I could give the model both the page image and the embedded text. Of the nine passes, `qwen3.8-fp8-125BA6B-256K` handled six and `qwen4-BF16-35B-A3B-1M` handled three. Each question went through only the passes that applied to it.

The program checked the answers against the text and layout of the table and looked for agreement across models. In Figure 1, parentheses indicate a negative amount, but the first pass read `(100)` as `100`. Both models returned `−100` on a second look, so the program corrected the sign.

<figure>
  <a href="{{ '/assets/images/blog/table-qa-method-en.webp' | relative_url }}" aria-label="Enlarge the sign check example">
    <picture>
      <source media="(max-width: 580px)" srcset="{{ '/assets/images/blog/table-qa-method-en-mobile.webp' | relative_url }}" width="1080" height="576">
      <img src="{{ '/assets/images/blog/table-qa-method-en.webp' | relative_url }}" alt="The cell shows (100). The initial answer was 100. Qwen3.8 returned 100 and −100, and Qwen4 returned −100. The sign check selected −100." width="2160" height="576">
    </picture>
  </a>
  <figcaption>Figure 1. Three more reads to check the sign of an amount.</figcaption>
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
  <figcaption>Figure 2. Score progression.</figcaption>
</figure>

## By the way

Some questions in the dataset had errors. I had little interest in overfitting to those cases, so I stopped here.
