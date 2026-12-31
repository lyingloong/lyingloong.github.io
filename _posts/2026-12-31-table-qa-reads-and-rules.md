---
layout: post
lang: zh-CN
ai_disclosure: ai-assisted
title: "知学堂大模型挑战赛记录"
description: "用两个千问模型解答 89 份文档里的 908 道表格题。"
tags: [table-qa, document-understanding, qwen, ensemble]
translation_key: table-qa-reads-and-rules
toc: false
---

最近试着参加了今年最后一个季度的天池-知乎知学堂大模型挑战赛，本文权作记录。

## 任务

> 赛题要求参赛者从图片或 **`PDF`** 文件中识别复杂表格，并根据题目要求完成表格结构恢复、表格内容提取或表格内容推理计算。

## 架构

我主要用 Codex（`gpt-6.3-astra`）迭代这套方案。最初，我把整页表格和问题一起发给模型，直接采用它的答案。后来发现，即使模型找对了单元格，也可能把金额的正负号读错。

于是我让两个千问模型换几种方式重新读表。处理图片时，可以换个分辨率再读。处理 PDF 时，可以让模型同时看页面和文字层。这样一共设计了九路复读，`qwen3.8-fp8-125BA6B-256K` 负责六路，`qwen4-BF16-35B-A3B-1M` 负责三路，具体用哪几路取决于文档和题型。

程序会对照原表的文字、行列位置和各路读数，判断要不要修改初答。比如图 1 中的财务报表用括号表示负数，初答却把 `(100)` 读成了 `100`。两款模型在复读时都给出过 `−100`，程序便据此修正了符号。

<figure>
  <a href="{{ '/assets/images/blog/table-qa-method-zh.webp' | relative_url }}" aria-label="放大金额复核示例">
    <picture>
      <source media="(max-width: 580px)" srcset="{{ '/assets/images/blog/table-qa-method-zh-mobile.webp' | relative_url }}" width="1080" height="576">
      <img src="{{ '/assets/images/blog/table-qa-method-zh.webp' | relative_url }}" alt="表中金额为 (100)。初答为 100，Qwen3.8 两次读出 100 和 −100，Qwen4 读出 −100，复核后取 −100。" width="2160" height="576">
    </picture>
  </a>
  <figcaption>图 1｜用三次复读核对金额的正负号。</figcaption>
</figure>

## 结果

纯模型基线未单独评测。首个复核版得了 **76.8** 分，最终版得了 **81.8** 分。

<figure>
  <a href="{{ '/assets/images/blog/table-qa-scores-zh.webp' | relative_url }}" aria-label="放大线上得分图">
    <picture>
      <source media="(max-width: 580px)" srcset="{{ '/assets/images/blog/table-qa-scores-zh-mobile.webp' | relative_url }}" width="1080" height="678">
      <img src="{{ '/assets/images/blog/table-qa-scores-zh.webp' | relative_url }}" alt="纯模型基线留空。初步复核 76.8 分，加入九路复读后 79.7 分，增加版面校验后 80.0 分，统一语言名称后 81.8 分。" width="2160" height="816">
    </picture>
  </a>
  <figcaption>图 2｜线上得分演进。</figcaption>
</figure>

## By the way

赛题数据集里还是有一些错题的，实在不愿花精力过拟合，故止步于此。
