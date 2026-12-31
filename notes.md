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
