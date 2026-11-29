---
title: 索引
description: RAG 索引：解析切分、Embedding、Milvus；ANN / HNSW / COSINE / load 讲解与举例
---

**索引（Indexing）**：离线把文档变成可检索知识——解析、切分、向量化、入库，供在线检索使用。

![索引链路总览](/ai-eng/rag/indexing-pipeline.svg)

---

## 1. 是什么、为什么需要

| | |
|--|--|
| **是什么** | 文档 → 可检索单元（Chunk + 向量 + 元数据）写入向量库 |
| **为什么** | LLM 缺领域知识、易过时、会幻觉；私有数据不宜进训练 |
| **解决什么** | 提供高质量、可过滤、可更新、可溯源的知识面 |
| **一句话** | 索引质量 = 检索上限；瓶颈多在解析与切分 |

---

## 2. 端到端链路（先总览）

```text
文档 → 解析/清洗 → Chunk + 元数据 → Embedding
     → Milvus insert → create_index(HNSW + COSINE) → load
     →（在线才能稳定 search）
```

| 阶段 | 默认怎么做 | 权衡 |
|------|------------|------|
| 解析/清洗 | 抽查后再嵌；表结构化；差 OCR 不入库 | 解析差=全链路上限 |
| Chunk | 512～800 字，重叠 10%～15%，按标题段落 | 碎准缺上下文 / 大全难命中 |
| 元数据 | `doc_id/text/source/acl/chunk_index` | 多为过滤与更新服务 |
| Embedding | 入库=查询同一模型 | 换模型全量重嵌 |
| 入库+ANN | **HNSW + COSINE + 必须 load** | 见下文重点 |
| 更新 | 按 `doc_id` 先删后写 | 只 insert → 答旧内容 |

![Collection 字段](/ai-eng/rag/01-collection-schema.svg)

---

## 3. 全流程：具体调谁（重点 ANN / HNSW / COSINE / load）

![索引全流程 · 具体调用](/ai-eng/rag/indexing-concrete-flow.svg)

### 3.1 四个词先用人话钉死

| 词 | 是什么 | 解决什么 | 你在代码里哪里碰到 |
|----|--------|----------|---------------------|
| **ANN** | Approximate Nearest Neighbor，近似最近邻 | 向量多了不能每次暴力扫全表比远近 | `create_index(...)` 就是在建 ANN 加速结构 |
| **HNSW** | 一种 ANN 实现：多层近邻**图**索引 | 中小规模召回好、查询快 | `index_type="HNSW"` |
| **COSINE** | 余弦相似度：看向量**方向**是否接近 | 文本语义「像不像」的尺子 | `metric_type="COSINE"`（建索与查询都要一致） |
| **load** | 把 Collection 载入可查询状态（常进内存） | 让 search 稳定可用 | `load_collection(...)`；**漏了会翻车** |

### 3.2 调用顺序（必须按这个）

```text
create_collection(schema)     # 建表，dim 与 Embedding 一致
insert(entities)              # 写入 embedding + text + 元数据
create_index(                 # 搭 ANN
  index_type = "HNSW",
  metric_type = "COSINE",
  params = { M: 16, efConstruction: 200 }
)
load_collection(...)          # 端上桌，才能点菜
# ——— 以上离线索引；以下在线检索 ———
search(data=[q_vec], metric 仍为 COSINE, search_params={ ef: 64 })
```

**只 insert、或只 create_index 都不算完事；没有 load，search 会失败或不稳定。**

### 3.3 ANN：为什么需要

| | 暴力扫全表 | ANN（如 HNSW） |
|--|------------|----------------|
| 做法 | 问题向量和库里每条都算距离 | 先沿索引结构走捷径，只精比一小撮 |
| 结果 | 理论上最准 | **近似**最近邻：用一点精度换速度 |
| 何时 | 数据极少可演示 | 真实 RAG 默认都要 ANN |

人话：图书馆书多了不能每本翻完再找最像的；要先有目录/书架布局（索引），再快速定位。

### 3.4 HNSW：怎么配、如何选

| 点 | 说明 |
|----|------|
| 直觉 | 向量当点，按相似度连成多层图；查询时从图上「爬」到近邻 |
| 建索参数 `M` | 每个点连多少边；常见起步 **16**（更大更准更占内存） |
| 建索 `efConstruction` | 建图时搜索宽度；常见起步 **200**（更大建得慢、图更密） |
| 查询 `ef` | 搜索宽度；起步 **64**（更大越准越慢） |
| 何时选 HNSW | **中小规模、要效果 → 默认** |
| 何时改 IVF | 数据很大、内存紧，可改 IVF_FLAT 等，再调 `nlist` |

```text
client.create_index(
  collection_name = "rag_chunks",
  field_name = "embedding",
  index_params = {
    index_type: "HNSW",
    metric_type: "COSINE",
    params: { M: 16, efConstruction: 200 }
  }
)
```

### 3.5 COSINE：分数怎么读、为何要和查询一致

| metric | 怎么读「更相似」 | 文本 RAG |
|--------|------------------|----------|
| **COSINE** | 越接近 **1** 越相似 | **起步首选** |
| IP（内积） | 越大越相似 | 向量常需归一化 |
| L2 | **越小**越相似 | 方向与 COSINE 相反，别混读 |

```text
# 建索
metric_type = "COSINE"

# 查询必须同一把尺子
results = client.search(
  data = [q_vec],
  anns_field = "embedding",
  limit = 5,
  search_params = { metric_type: "COSINE", params: { ef: 64 } },
  output_fields = ["text", "doc_id", "title", "source"]
)
# 先看排序是否合理、原文是否相关，别死磕「0.82 算不算高」
```

**铁律：** 建索引的 metric = 查询的 metric。换 Embedding 模型后旧向量作废，要全量重嵌并重建索引。

### 3.6 load：最容易漏的一步

| | |
|--|--|
| **是什么** | `load_collection`：把数据/索引加载到可查询状态 |
| **为什么** | Milvus 里 insert、建索之后，不 load 就不能稳定 search |
| **何时再 load** | 服务重启、新 Collection、release 之后 |
| **人话** | 菜谱写好了（insert）、导航图印好了（HNSW），还要把图摊开铺到柜台上（load）才能按图找菜 |

```text
client.load_collection("rag_chunks")
# 可选：确认已加载后再对外提供检索
```

### 3.7 伪代码：建库到可搜（完整）

```text
# 1) 建表（dim 必须 = Embedding 输出维度，例如 1024）
schema = {
  id: INT64 PK,
  embedding: FLOAT_VECTOR(dim=1024),
  text: VARCHAR,           # 必存，否则拼不出 Prompt
  doc_id, title, source, acl, chunk_index: ...
}
client.create_collection("rag_chunks", schema)

# 2) 文档 → Chunk → 向量 → 写入
chunks = split(clean(parse(pdf)))
entities = []
for i, c in enumerate(chunks):
  entities.append({
    id: new_id(),
    embedding: embedding_model.encode(c.text),  # 同一套模型
    text: c.text,
    doc_id: "travel_policy",
    acl: "employee",
    chunk_index: i,
    ...
  })
client.insert("rag_chunks", entities)

# 3) ANN：HNSW + COSINE
client.create_index(
  "rag_chunks",
  field_name="embedding",
  index_type="HNSW",
  metric_type="COSINE",
  params={ M: 16, efConstruction: 200 }
)

# 4) load —— 不能省
client.load_collection("rag_chunks")

# 5) 联调探路（在线检索会正式用）
q_vec = embedding_model.encode("差旅报销附件要交什么")
hits = client.search(
  collection_name="rag_chunks",
  data=[q_vec],
  anns_field="embedding",
  limit=5,
  search_params={ metric_type: "COSINE", params: { ef: 64 } },
  filter='acl == "employee"',
  output_fields=["text", "doc_id", "title"]
)
```

---

## 4. 自然语言举例

场景：把《差旅报销管理制度.pdf》变成可检索知识。

![索引举例 · 自然语言](/ai-eng/rag/indexing-example-flow.svg)

| 步 | 人话 | 调用 |
|----|------|------|
| ① 解析切分 | PDF→干净文字，切出「附件清单」等段，挂 doc_id/acl | 应用本地 |
| ② Embedding | 每段变成 1024 维向量；相近语义会靠近 | Embedding 模型 |
| ③ insert | 一行=一段：向量+原文进表；此时还不便近邻搜 | `Milvus.insert` |
| ④ create_index | 搭 ANN 捷径网（HNSW），尺子用 COSINE | `create_index(HNSW, COSINE)` |
| ⑤ load | 把索引端上桌，才能稳定 search | `load_collection` |
| ⑥ 可检索 | 提问也 embed，按 COSINE 在图上找近邻，拿回 text | `search` |

**对照记忆：**

```text
ANN     = 不暴力扫全表，用近似结构加速
HNSW    = ANN 的一种（近邻图）→ index_type
COSINE  = 「像不像」的尺子     → metric_type
load    = 载入可查询状态       → load_collection
顺序    = insert → create_index → load → search
```

---

## 5. 更新、批量、验收

![文档更新](/ai-eng/rag/01-doc-update.svg)

| 项 | 答案 |
|----|------|
| 更新 | 按 `doc_id` **先删后写**；禁止只 insert |
| 批量 | 按文件推进；失败记 path/stage/error；限次重试 |
| 验收 | 随机 Chunk 可读；一篇一问联调：先看 Top-K **原文** |

![批量入库](/ai-eng/rag/01-batch-ingest.svg)

换 Embedding 模型：全量重嵌 → 重建 HNSW 索引 → 再 load。

---

## 6. 默认参数速查

| 旋钮 | 起点 |
|------|------|
| Chunk / Overlap | 512～800 字 / 10%～15% |
| Embedding | 入库=查询；dim 与 Collection 一致 |
| ANN | **HNSW**，`M=16`，`efConstruction=200` |
| metric | **COSINE**（建索=查询） |
| 查询 ef | 64（可再调） |
| load | **create_index 之后必须 load** |
| 更新 | doc_id 先删后写 |

---

## 下一篇

- 索引算法全家桶与选型： **[Milvus ANN](/ai-eng/rag/04-milvus-ann/)**
- 索引 `load` 就绪后走在线链路： **[检索](/ai-eng/rag/02-retrieval/)**
