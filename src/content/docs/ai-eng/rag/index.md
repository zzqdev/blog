---
title: RAG
description: 检索增强生成——索引、检索、评测三篇
---

**RAG（Retrieval-Augmented Generation）**：生成前从外部知识库检索相关片段，再交给大模型作答。

解决：领域知识不足 · 信息过时 · 幻觉 · 私有数据不宜进训练。

## 文章目录

| # | 文章 | 内化重点 |
| --- | --- | --- |
| 01 | [索引](/ai-eng/rag/01-indexing/) | 离线：解析、切分、Embedding、Milvus、更新 |
| 02 | [检索](/ai-eng/rag/02-retrieval/) | 在线：改写 Query → Milvus → 生成；含调用图与举例 |
| 03 | [评测](/ai-eng/rag/03-evaluation/) | 验哪一段、指标差了改哪、框架选型 |
| 04 | [Milvus ANN](/ai-eng/rag/04-milvus-ann/) | ANN 算法清单、适用场景、如何选择 |

阅读顺序：**索引 → 检索 → 评测**；向量索引选型深挖看 **04**。排错口诀：先看检索原文，再怪模型。

## 关键图

### 索引：具体调用（ANN / HNSW / COSINE / load）

![索引全流程 · 具体调用](/ai-eng/rag/indexing-concrete-flow.svg)

### 索引：自然语言举例

![索引举例 · 自然语言](/ai-eng/rag/indexing-example-flow.svg)

详解见 [索引](/ai-eng/rag/01-indexing/)

### 检索：具体调用

![检索全流程 · 具体调用](/ai-eng/rag/retrieval-concrete-flow.svg)

### 检索：自然语言举例

![检索举例 · 自然语言](/ai-eng/rag/retrieval-example-flow.svg)

详解见 [检索](/ai-eng/rag/02-retrieval/)

### Milvus ANN 选型

![Milvus ANN 选型决策](/ai-eng/rag/milvus-ann-decision.svg)

详解见 [Milvus ANN](/ai-eng/rag/04-milvus-ann/)

## 相关

- [AI 工程入门](/ai-eng/)
