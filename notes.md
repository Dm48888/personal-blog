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

延伸阅读：[RAG 分块大小如何影响检索？](/rag-chunk-size)（文献阅读与分析）

技术梳理：[RAG 技术链路：从资料到可核对的回答](/rag-pipeline)（文献阅读与分析）

## Agent 入门：从回答到行动

以下是对 Lilian Weng《LLM Powered Autonomous Agents》的概念整理，并非实验结论。Agent 可将语言模型与规划、记忆和工具连接起来，在任务过程中根据观察调整下一步；这不意味着它总能自主可靠地完成任务。

### 三个组成部分

规划：把较大的目标拆成可执行的子任务，并在执行后检查结果、必要时调整计划。分解和反思可以帮助组织步骤，但生成的计划仍可能遗漏约束或沿错误方向继续。

记忆：上下文窗口可承载当前对话和中间信息；外部存储与检索可以在更长时间尺度上提供相关记录。能否找回正确、及时的信息仍取决于写入、索引与检索的设计。

工具：模型可以请求调用搜索、代码或其他接口，再根据返回结果继续推理。工具扩展了能力，也引入调用失败、结果不可信和权限控制等问题；需要明确允许什么操作以及何时由人确认。

### 与 RAG 的关系

RAG 关注如何把检索到的资料提供给生成过程；Agent 关注围绕目标进行多步决策与行动。两者可以组合：检索可作为 Agent 的一种工具或记忆访问方式，但使用 RAG 本身并不自动构成 Agent。

### 值得继续追问

评估时不只看最终答案：任务是否完成，关键步骤能否追溯，工具错误后能否恢复，成本与延迟是否可接受？长任务中的错误可能累积；对重要操作设置边界和人工检查，比假设每一步都正确更稳妥。

[参考：Lilian Weng — LLM Powered Autonomous Agents（2023）](https://lilianweng.github.io/posts/2023-06-23-agent/)

[返回首页](/)

</div>

<style>
.field-notes{--ink:#24362f;--muted:#536b60;--line:#cedbd4;--accent:#267455;box-sizing:border-box;max-width:800px;margin:0 auto;padding:72px 24px 100px;color:var(--ink);overflow-wrap:anywhere}.dark .field-notes{--ink:#e1ebe5;--muted:#a8beb2;--line:#395147;--accent:#8bd4ad}
.field-notes h1{font-size:clamp(36px,6vw,60px);line-height:1.1;letter-spacing:-.04em;margin:0 0 24px}.field-notes h1:before{content:"FIELD NOTES / LEARNING";display:block;font:600 12px/1.5 monospace;letter-spacing:.12em;color:var(--accent);margin-bottom:24px}
.field-notes h1,.field-notes h2{font-weight:700}.field-notes h2{font-size:28px;line-height:1.3;margin:64px 0 24px;padding-top:28px;border-top:1px solid var(--line);scroll-margin-top:80px}.field-notes p{font-size:17px;line-height:1.85;margin:0 0 1.2em}.field-notes h1+p,.field-notes h1+p+p{color:var(--muted)}
.field-notes a{color:var(--accent);text-underline-offset:3px}.field-notes p a{text-decoration:underline}.field-notes a:focus-visible{outline:2px solid var(--accent);outline-offset:4px}.field-notes .header-anchor{opacity:0}.field-notes .header-anchor:before{content:"#";font-size:.5em;margin-left:.4em}.field-notes :hover>.header-anchor,.field-notes .header-anchor:focus-visible{opacity:1}
.field-notes p:last-child{margin-top:40px;padding-top:24px;border-top:1px solid var(--line)}@media(max-width:600px){.field-notes{padding:48px 20px 72px}.field-notes h2{margin-top:48px}}
.field-notes h3{margin:36px 0 12px;font-size:20px;line-height:1.4;font-weight:700;scroll-margin-top:80px}
</style>
