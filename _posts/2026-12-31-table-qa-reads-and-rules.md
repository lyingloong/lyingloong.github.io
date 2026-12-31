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

我主要用 Codex（`gpt-6.3-astra`）实现了这套表格问答系统。图 1 展示了最终版的处理流程。

1. **初步复核**。模型读取整页表格，批量回答同一份文档里的问题。对于需要推理或提取多个字段的题目，模型会独立再答一次。两次答案不一致时，再单独复核这道题。
2. **九路复读**。两款千问模型分担九种读表方式，`qwen3.8-fp8-125BA6B-256K` 负责六路，`qwen4-BF16-35B-A3B-1M` 负责三路。每道题按文档和题型选用其中几路，例如换分辨率读图，或结合 PDF 文字层读表。程序对照原表，从初步复核和各路复读的结果中选出答案。
3. **版面校验**。程序根据列名和分组线定位字段。遇到扫描件中被截断的金额，还会查找同页其他位置出现的完整数字来补全。
4. **统一语言名称**。对于询问表格使用了哪些语言的题目，统一用“英语”“中文和英语”等名称作答。

<figure>
  <a href="{{ '/assets/images/blog/table-qa-method-zh.webp' | relative_url }}" aria-label="放大表格问答流程图">
    <picture>
      <source media="(max-width: 580px)" srcset="{{ '/assets/images/blog/table-qa-method-zh-mobile.webp' | relative_url }}" width="1080" height="900">
      <img src="{{ '/assets/images/blog/table-qa-method-zh.webp' | relative_url }}" alt="输入图片或 PDF 和问题。程序汇总初步复核结果、Qwen3.8 的六路复读和 Qwen4 的三路复读，对照原表选出最终答案。" width="2160" height="600">
    </picture>
  </a>
  <figcaption class="centered">图 1｜表格问答流程。</figcaption>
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
  <figcaption class="centered">图 2｜线上得分演进。</figcaption>
</figure>

## By the way

赛题数据集里还是有一些错题的，实在不愿花精力过拟合，故止步于此。
