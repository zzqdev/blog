---
title: 评测
description: RAG 评测：验哪一段、指标差了改哪、框架怎么选；与反馈闭环
---

**评测（Evaluation）**：用固定样本与指标，分别度量检索、生成、端到端是否达标，并指导改哪一段。

前置：[索引](/ai-eng/rag/01-indexing/) · [检索](/ai-eng/rag/02-retrieval/)。

![评测三层](/ai-eng/rag/04-eval-layers.svg)

---

## 1. 是什么、为什么需要

| | |
|--|--|
| **是什么** | 离线/回归地量「捞得对不对、答得忠不忠、端到端可不可用」 |
| **为什么** | 凭感觉调参无法复现；一次改多个开关说不清谁有效 |
| **解决什么** | 定位（检索 vs 生成）、对比实验、CI 门禁、坏例回流 |
| **总原则** | 业务目标 → 指标 → 改技术 → 再测；**指标指向哪段就只动哪段** |

**口诀：先看检索，再看生成。** 检索错了别先怪大模型。

---

## 2. 验哪一段

| 层级 | 在问什么 | 没过 → 改哪里 |
|------|----------|----------------|
| 检索 | 该有的段在不在 Top-K？噪声多不多？ | 切分 / Embedding / 混检 / 改写 / Rerank / 过滤（见 [索引](/ai-eng/rag/01-indexing/)·[检索](/ai-eng/rag/02-retrieval/)） |
| 生成 | 编造了吗？切题吗？ | Prompt / 拒答 / 温度 / 引用校验 / 模型 |
| 端到端 | 用户可用吗？引用成立吗？ | 先拆上面两段再回流 |

---

## 3. 怎么验（顺序）

### 3.1 评测集

| 字段 | 作用 |
|------|------|
| `question` | 输入 |
| `golden_doc_id` / `golden_chunk_id` | 测检索 |
| `ground_truth`（可选） | 测正确性 |
| `type` | `fact` / `multi-hop` / `out_of_scope` |

三类都要有。起步 **10 题**，稳了 **20～50**；无标注可合成后再人工抽检。

### 3.2 落四元组

```text
{ question, contexts, answer, ground_truth? }
```

### 3.3 指标 → 差了怎么改

| 指标 | 含义 | 要 GT？ | 差了怎么改 |
|------|------|--------|------------|
| Context Recall | 真依据是否召回 | 要 golden | 切分、混检、改写、加大粗召回再 Rerank |
| Context Precision | 相关占比/是否靠前 | 标注或 LLM 判 | Rerank、过滤、减小进 Prompt 的 K |
| Faithfulness | 是否忠于资料 | 不要 | 「不足则不编」、强制引用、降温度；上下文错则先修检索 |
| Answer Relevancy | 是否切题 | 不要 | Prompt；或检索跑题先修检索 |
| Answer Correctness | 与参考答案一致 | 要 | 端到端：先看 Recall / Faithfulness |
| 命中率/正确率 | 最小手工指标 | 手填表 | 同上分流 |
| 引用合规率 | 角标合法且支撑句 | — | 校验角标 |
| 拒答率 | 库外是否拒 | — | 系统说明 |

### 3.4 最小环 + 纪律

```text
for case in dataset:
    hits = retrieve(case.q)      # 内部应走改写后的 query
    ans  = generate(case.q, hits)
    record(contexts, answer, hit=golden in hits)

print(命中率, framework.evaluate(rows))
compare(["baseline", "hybrid", "hybrid+rerank"])  # 一次一个开关
```

1. **一次只改一个模块**  
2. LLM 评委要**抽检**  
3. 评测集进 CI  
4. 与线上差评回流打通  

起步手填表：

| 问题 | 期望依据 | 检索命中 | 回答正确 | 备注 |
|------|----------|----------|----------|------|
| Q1 | doc_a / 段 | 是/否 | 是/否 | |

![最小评估分流](/ai-eng/rag/01-mini-eval.svg)

---

## 4. 框架怎么选

| 框架 | 是什么 | 何时用 |
|------|--------|--------|
| **[Ragas](https://github.com/explodinggradients/ragas)** | RAG 指标 + 可合成集 | **默认离线打分** |
| **[DeepEval](https://github.com/confident-ai/deepeval)** | pytest 风格门禁 | **CI：不达标 fail** |
| **[TruLens](https://github.com/truera/trulens)** | 追踪 + RAG Triad | **看单次请求过程** |
| LlamaIndex Eval | 生态内评测 | 已深度绑 LlamaIndex |
| Phoenix / LangSmith | 可观测 / 实验板 | 团队共享与可视化 |

**组合答案：** 离线 Ragas · CI DeepEval · 追踪 TruLens/Phoenix。

| RAG Triad | 含义 | 差了偏向 |
|-----------|------|----------|
| Context Relevance | 上下文与问题相关吗 | 检索 |
| Groundedness | 回答站得住吗 | 生成（或上下文错） |
| Answer Relevance | 答了问题吗 | Prompt / 检索跑题 |

---

## 5. 反馈闭环

![反馈闭环](/ai-eng/rag/03-feedback-loop.svg)

| reason_tag | 动作 |
|------------|------|
| wrong_retrieve | 切分 / 混检 / 改写 / Rerank |
| hallucination | Prompt / 引用 / 拒答 |
| outdated | doc_id 先删后写 |
| permission | acl filter |

差评 **周更** 进评测集；改动能用指标说明涨跌。

---

## 6. 症状 → 先动哪（速查）

| 症状 | 先动 |
|------|------|
| 解析乱 / 表碎 | [索引](/ai-eng/rag/01-indexing/) 解析清洗 |
| 半句 / 缺上下文 | Chunk / Parent-Child |
| 专名编号不准 | 混检 + 元数据 |
| 口语漏召回 | 改写 / 多查询 |
| 排序差 | Rerank |
| 检索对仍幻觉 | Prompt / 引用 / 温度 |
| 多跳差 | 子查询 → Agent → Graph |
| 答旧版 | 先删后写 |
| 黑盒 | 本篇评测集 + 留痕 + 一次一开关 |

---

## 收束

```text
建评测集 → 四元组 → 分检索/生成打分 → 按表改模块 → CI + 坏例回流
框架默认：Ragas · DeepEval · TruLens
```

回到 [RAG 目录](/ai-eng/rag/)。
