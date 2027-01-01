---
layout: page
title: 学习笔记
---

<div class="field-notes">

# 学习笔记

这里记录 AI Agent、RAG 与工程应用的学习过程。内容会逐步补充。

关注方向：任务拆解与工具调用、文档检索和生成，以及工程问题的分析与复盘。

## RAG 入门：让回答参考资料

以下为基于 Microsoft Learn 的概念梳理，并非项目实测。

RAG（检索增强生成）把检索与生成结合：先从数据中找出与问题相关的内容，再把这些内容提供给模型作为上下文，最后生成回答。回答可以带上来源引用，方便回查。

基本流程：整理并索引资料，按问题检索相关片段，将片段和问题交给模型生成回答，再回看原文核对。

检索结果不相关或不完整时，回答也可能不准确。即使有检索内容，模型仍可能生成错误信息；引用有助于检查，但不能替代核对。

对私有资料，应控制数据源的访问范围，避免不该看到的内容被检索并带入回答。

[参考：Microsoft Learn — Retrieval augmented generation (RAG) and indexes](https://learn.microsoft.com/en-us/azure/foundry/concepts/retrieval-augmented-generation)

[返回首页](/)

</div>

<style>
.field-notes{--ink:#24362f;--muted:#536b60;--line:#cedbd4;--accent:#267455;box-sizing:border-box;max-width:800px;margin:0 auto;padding:72px 24px 100px;color:var(--ink);overflow-wrap:anywhere}.dark .field-notes{--ink:#e1ebe5;--muted:#a8beb2;--line:#395147;--accent:#8bd4ad}
.field-notes h1{font-size:clamp(36px,6vw,60px);line-height:1.1;letter-spacing:-.04em;margin:0 0 24px}.field-notes h1:before{content:"FIELD NOTES / LEARNING";display:block;font:600 12px/1.5 monospace;letter-spacing:.12em;color:var(--accent);margin-bottom:24px}
.field-notes h1,.field-notes h2{font-weight:700}.field-notes h2{font-size:28px;line-height:1.3;margin:64px 0 24px;padding-top:28px;border-top:1px solid var(--line);scroll-margin-top:80px}.field-notes p{font-size:17px;line-height:1.85;margin:0 0 1.2em}.field-notes h1+p,.field-notes h1+p+p{color:var(--muted)}
.field-notes a{color:var(--accent);text-underline-offset:3px}.field-notes p a{text-decoration:underline}.field-notes a:focus-visible{outline:2px solid var(--accent);outline-offset:4px}.field-notes .header-anchor{opacity:0}.field-notes .header-anchor:before{content:"#";font-size:.5em;margin-left:.4em}.field-notes :hover>.header-anchor,.field-notes .header-anchor:focus-visible{opacity:1}
.field-notes p:last-child{margin-top:40px;padding-top:24px;border-top:1px solid var(--line)}@media(max-width:600px){.field-notes{padding:48px 20px 72px}.field-notes h2{margin-top:48px}}
</style>
