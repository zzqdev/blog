---
title: 检索
description: RAG 检索：改写 Query、Embedding、Milvus、融合精排到生成；含调用图与自然语言举例
---

**检索（Retrieval）**：在线按问题从索引中取出相关片段，再交给 LLM 生成有据回答。

前置：先跑通 [索引](/ai-eng/rag/01-indexing/)。

---

## 1. 是什么、为什么需要

| | |
|--|--|
| **是什么** | Query →（改写）→ 向量/关键词召回 →（精排）→ 拼上下文 → LLM 生成 |
| **为什么** | 不能把整库塞进 Prompt；要少量高相关上下文 |
| **解决什么** | 捞得到、捞得对，再生成；答错时先看命中原文 |
| **总原则** | **先看检索原文，再怪模型** |

---

## 2. 全流程：具体调谁（LLM / Embedding / Milvus）

![检索全流程 · 具体调用](/ai-eng/rag/retrieval-concrete-flow.svg)

```text
0 输入：question + history + acl
1 调 LLM ×1：指代消解 + 改写 → rewrite_query（通常不是 Agent）
2 调 Embedding ×1：q_vec = encode(rewrite_query)  ← 同一套入库模型
3a 调 Milvus.search(q_vec, limit≈20, filter=acl) → dense_hits
3b 可选 关键词检索(rewrite_query) → sparse_hits
4 应用代码 RRF 融合（k=60）
5 可选 Rerank 模型 → Top-3～5
6 应用代码拼 Prompt（规则 + 资料[1][2]… + 原问题）
7 再调 LLM ×1：生成 answer
8 返回 + 日志（original / rewrite / hits / answer）
```

**这一趟通常：** LLM×2 · Embedding×1 · Milvus×1 ·（可选关键词 / Rerank）。  
**不是 Agent：** 没有多步 plan 循环。

---

## 3. 自然语言举例

场景：上轮问过「差旅报销怎么填？」→ 这轮问「它的附件要交什么？」

![检索举例 · 自然语言](/ai-eng/rag/retrieval-example-flow.svg)

| 步 | 人话 | 调用 |
|----|------|------|
| 改写 | 「它」→ 差旅报销；改成检索句 | LLM |
| 向量化 | 嵌改写后的句，不嵌带「它」的原句 | Embedding |
| 召回 | 用 q_vec 找相近段 + 可选「附件」字面搜 | Milvus / BM25 |
| 精排 | 留下最相关 3～5 段 | Rerank（可选） |
| 生成 | 根据资料组织答案并可贴角标 | LLM |

---

## 4. 指代消解 ≠ 改写（但常一次做完）

| | 指代消解 | 改写 Query |
|--|----------|------------|
| 解决 | 「它/上面那个」指谁 | 口语短、缺实体，不适合直接检索 |
| 例 | 「它的附件…」→「差旅报销的附件…」 | →「差旅报销需要提交哪些附件材料」 |

**实现：** 默认 **1 次 LLM** 同时消解+改写；不是 Agent。无多轮指代时可只改写或跳过。

```text
def rewrite_for_retrieve(question, history):
    return llm.chat("""
结合历史：1) 消解指代 2) 改成适合检索的简洁问句
保留编号与专名；禁止编造未出现实体；只输出问句。
历史：{history}
问题：{question}
""")

query = rewrite_for_retrieve(user_q, history)
q_vec = embedding.encode(query)          # 用改写后的 query
hits = milvus.search(data=[q_vec], limit=20, filter=acl_filter, ...)
```

---

## 5. 召回、融合、精排：怎么选

| 模块 | 是什么 | 默认 | 何时上 | 权衡 |
|------|--------|------|--------|------|
| 稠密检索 | 语义近邻 | Milvus + 改写后 q_vec | 必做 | 弱字面编号 |
| 稀疏/BM25 | 关键词 | 与向量同 acl | 专名/编号多 | 弱同义改写 |
| 混检+RRF | 两路合成 | 各 20，RRF k=60 | 要兼顾语义与字面 | 多一路维护 |
| Filter | 权限/标签收窄 | **检索时** filter | 有 acl/模块 | 勿先全库后丢 |
| Top-K | 取多少 | 粗 20 → 进 Prompt **3～5** | — | K 加大变差多半噪声 |
| Rerank | 精排 | 候选 20～50→留 3～5 | 能召回但排序差 | 召回空救不回；换延迟费用 |
| Parent-Child | 小检大生 | 命中 child 取 parent | 碎而缺上下文 | 易超窗 |
| 压缩 | 减噪减长 | 先减 K/Rerank 再压 | 仍超窗 | 摘要贵，可能丢依据 |

**默认主链：**

```text
改写 → (向量 + BM25) + acl → RRF → Rerank 留 3～5 → 带编号 Prompt → 生成
```

链路总览图：![检索链路](/ai-eng/rag/retrieval-pipeline.svg)

---

## 6. 生成侧约束（检索之后）

```text
[系统] 只根据参考资料回答；不足则明确无法确定；禁止编造；有据打角标[1]。
[资料] [1] title/source/doc_id + text …
[问题] {original_question}
```

温度 **0～0.3**。角标必须 ∈ 本轮召回编号。

---

## 7. 进阶（按需，Advanced 不够再上）

| 能力 | 解决什么 | 默认姿态 | 不要上，若… |
|------|----------|----------|-------------|
| 多查询 / HyDE | 漏召回 / 语义极空 | 多查询可试；HyDE 非第一招 | 成本敏感且单次改写已够 |
| 子查询分解 | 轻量多跳 | 先于满 Agent | — |
| Agentic | 多步补查/工具 | 步数≤3、白名单、acl 透传 | 简单 FAQ |
| Graph | 关系/全局归纳 | 轻量三元组+向量 | 关系题少 |
| 路由 | 成本折中 | 规则+小模型；记 route | 题型单一 |

---

## 8. 观察字段

每次请求至少：`original` · `rewrite_query` · `hit_doc_ids` · `scores` · `answer` · `refused` · `latency`。

---

## 下一篇

效果怎么验、指标差了改哪：见 **[评测](/ai-eng/rag/03-evaluation/)**。
