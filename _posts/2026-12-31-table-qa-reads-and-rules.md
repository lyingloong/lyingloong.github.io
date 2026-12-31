---
layout: post
lang: zh-CN
ai_disclosure: ai-assisted
title: "知学堂大模型挑战赛记录"
description: "参加天池-知乎知学堂大模型挑战赛的记录，包括任务、简短架构和结果。"
tags: [table-qa, document-understanding, qwen, ensemble]
translation_key: table-qa-reads-and-rules
summary: "本次记录使用 codex（gpt-6.3-astra）迭代出的多路复读与规则复核架构，线上得分达到 81.8。纯模型初版作为对照基线，未单独评测。"
---

最近试着参加了今年最后一个季度的天池-知乎知学堂大模型挑战赛，本文权作记录。

## 任务

> 赛题要求参赛者从图片或 **`PDF`** 文件中识别复杂表格，并根据题目要求完成表格结构恢复、表格内容提取或表格内容推理计算

## 架构

我主要使用 codex（gpt-6.3-astra）迭代出如下架构，模型使用 `qwen3.8-fp8-125BA6B-256K` 和 `qwen4-BF16-35B-A3B-1M`。两个千问模型以九路复读产生候选，规则层只依据原表、版面或多路一致性改写首答，最后按题目要求整理输出。

<figure>
  <a href="{{ '/assets/images/blog/table-qa-method-zh.webp' | relative_url }}" aria-label="查看九路复读与规则复核架构原图">
    <img src="{{ '/assets/images/blog/table-qa-method-zh.webp' | relative_url }}" alt="左右对比示意图，左侧为单次调用直接提交，右侧为两个千问模型的九路复读、证据复核和格式化输出" width="1720" height="630">
  </a>
  <figcaption>图 1｜首答与多路复读加规则复核的对照。左侧为纯模型初版直接提交的对照基线，右侧为本文使用的流程，两个千问模型给出九路读数，规则层依据原表、版面与多路一致性复核并整理输出。</figcaption>
</figure>

## 结果

最终线上得分为 **81.8**。

<figure>
  <a href="{{ '/assets/images/blog/table-qa-scores-zh.webp' | relative_url }}" aria-label="查看分数演进图原图">
    <img src="{{ '/assets/images/blog/table-qa-scores-zh.webp' | relative_url }}" alt="折线图展示平台实测得分 79.7、80.0 和 81.8，左上角说明纯模型初版基线未单独评测" width="1380" height="640">
  </a>
  <figcaption>图 2｜线上得分演进。三个实心点为平台实测，点上方为百分制得分，下方为 908 题中等价答对数，线段上方为相邻版本增量。纯模型初版作为对照基线，未单独评测，因此不赋线上分数。</figcaption>
</figure>

## By the way

赛题数据集里还是有一些错题的，实在不愿花精力过拟合，故止步于此。
