---
title: Milvus 与 ANN 算法
description: Milvus 向量索引有哪些、适用场景、如何选择；ANN / HNSW / IVF / DiskANN 等
---

前置：[索引](/ai-eng/rag/01-indexing/) 里已用默认 **HNSW + COSINE + load**。  
本文展开：**ANN 是什么、Milvus 里有哪些算法、怎么选**。

![ANN 选型决策](/ai-eng/rag/milvus-ann-decision.svg)

---

## 1. 先分清：暴力 vs ANN

| | 精确检索（如 FLAT） | ANN（近似最近邻） |
|--|---------------------|-------------------|
| **是什么** | 问题向量和库里每条都算距离 | 用索引结构走捷径，只精比一小撮候选 |
| **结果** | 理论召回 100% | **近似**近邻：用一点精度换速度/容量 |
| **何时** | 数据很少、必须绝对精确 | 真实 RAG / 生产默认都走 ANN |

人话：书少可以一本本翻；书多了要目录和书架布局——**建索引 = 搭 ANN 结构**。

Milvus 里常见说法：

```text
create_index(index_type=..., metric_type=...)   # 选算法 + 相似度尺子
load_collection(...)                            # 载入可查询状态
search(..., search_params={...})                # 查询期再调精度/速度旋钮
```

---

## 2. 选型决策（先看这张表）

| 你的情况 | 优先选 | 为什么 |
|----------|--------|--------|
| 没特殊要求、想省心 | **AUTOINDEX** | 交给 Milvus 选；上手最快 |
| 数据能进内存、要高召回低延迟（多数中小 RAG） | **HNSW** | 图索引，效果与延迟均衡好 |
| 要 HNSW 但内存紧一点 | **HNSW_SQ** / **HNSW_PQ** | 量化压内存，召回略降 |
| 原始向量已经塞不满内存 | **DiskANN** | 图在盘、向量可压缩；吃高速盘 |
| 内存紧、可接受调参、中等召回 | **IVF_FLAT** | 先分桶再桶内找 |
| 内存很紧、可再降召回 | **IVF_SQ8** / **IVF_PQ** | 标量/乘积量化，更省 |
| 向量很少（如 &lt; 百万级演示）、要精确 | **FLAT** | 暴力；数据一大就慢 |
| 稀疏向量（BM25 / SPLADE 等） | **SPARSE_INVERTED_INDEX** | 稠密 ANN 不适用 |
| 有 GPU、要吞吐 | **GPU_CAGRA**（首选）等 | 见 GPU 一节 |
| 文本语义起步 metric | **COSINE**（或归一化后 IP） | 与 [索引篇](/ai-eng/rag/01-indexing/) 一致 |

**本站 RAG 默认路径：** 中小语料 → `HNSW` + `COSINE` → `load` → `search(ef=...)`。

---

## 3. 算法清单：是什么 / 场景 / 参数 / 权衡

### 3.1 FLAT（暴力精确）

| | |
|--|--|
| **是什么** | 不建近似结构，查询时与全集逐条比 |
| **适用** | 小数据、评测基线、必须近似 100% 召回 |
| **不适用** | 数据一大，延迟线性炸掉 |
| **参数** | 几乎无建索参数；选好 `metric_type` |
| **权衡** | 最准 · 最慢（规模大时）· 内存≈原始向量 |

### 3.2 HNSW 族（图索引，RAG 常用默认）

| | |
|--|--|
| **是什么** | Hierarchical NSW：多层近邻图，查询沿边「爬」到近邻 |
| **适用** | 数据适合常驻内存；要**高召回 + 低延迟** |
| **不适用** | 内存远不够装图+向量（考虑量化版或 DiskANN） |

| 变体 | 特点 | 何时 |
|------|------|------|
| **HNSW** | 原向量 + 图 | 默认首选 |
| **HNSW_SQ** | + 标量量化 | 约省到原 HNSW 内存七成量级，召回略损 |
| **HNSW_PQ** / **HNSW_PRQ** | + 乘积量化等 | 更省内存，召回再降一档 |

| 关键参数 | 含义 | 起步直觉 |
|----------|------|----------|
| `M` | 每点连边数 | 常见 16～32；越大越准越占内存 |
| `efConstruction` | 建图搜索宽度 | 常见 200～360；越大建越慢、图越密 |
| 查询 `ef` | 搜索宽度 | 常见 64+；**越大越准越慢**（在线旋钮） |

```text
client.create_index(
  field_name="embedding",
  index_type="HNSW",
  metric_type="COSINE",
  params={ M: 16, efConstruction: 200 }
)
client.load_collection("rag_chunks")

hits = client.search(
  data=[q_vec],
  anns_field="embedding",
  limit=10,
  search_params={ params: { ef: 64 } }  # 与建索 metric 一致
)
```

### 3.3 IVF 族（分桶 / 倒排类）

| | |
|--|--|
| **是什么** | 先把空间划成许多桶（聚类）；查询只进若干桶再精比 |
| **适用** | 内存比 HNSW 紧、可接受调 `nlist/nprobe`、规模更大 |
| **不适用** | 极致低延迟高召回且内存充足时（往往不如 HNSW 省心） |

| 变体 | 桶内存什么 | 内存 | 召回 |
|------|------------|------|------|
| **IVF_FLAT** | 原始向量 | 高 | 较好 |
| **IVF_SQ8** | 标量量化 | 更低 | 中等 |
| **IVF_PQ** | 乘积量化 | 更低 | 更低 |

| 关键参数 | 含义 | 直觉 |
|----------|------|------|
| 建索 `nlist` | 桶数量 | 常见数百～数千；与数据规模相关 |
| 查询 `nprobe` | 查几个桶 | **越大越准越慢**；须 ≤ nlist |

```text
create_index(..., index_type="IVF_FLAT", metric_type="COSINE",
             params={ nlist: 1024 })
search(..., search_params={ params: { nprobe: 16 } })
```

人话：`nlist` 是书架分了多少区；`nprobe` 是每次准许翻几个区。

### 3.4 SCANN

| | |
|--|--|
| **是什么** | 聚类 + 量化类 ANN，实现侧重 SIMD 加速 |
| **适用** | CPU 上要高速度、仍要较高召回的场景（视版本与部署） |
| **权衡** | 与 IVF_PQ 同属「量化加速」一族，选型时对比延迟/召回曲线 |

### 3.5 DiskANN（数据大于内存）

| | |
|--|--|
| **是什么** | 基于 Vamana 等图结构，**图可落盘**，常配合量化 |
| **适用** | 原始数据远超内存；有较好 SSD；可接受比纯内存 HNSW 更高延迟 |
| **不适用** | 小数据硬上（徒增复杂度）；盘很慢时体验差 |
| **权衡** | 换容量；延迟通常高于内存 HNSW；依赖磁盘性能 |
| 查询参数 | 如 `search_list`（常见经验区间数百级，按官方调） |

人话：图书馆大到书架进不了阅览室，把导航图放硬盘上，现场只留工作集。

### 3.6 稀疏索引（和稠密 ANN 分开）

| | |
|--|--|
| **类型** | 如 **SPARSE_INVERTED_INDEX** |
| **适用** | BM25 / 学习稀疏向量等；关键词、编号友好 |
| **和 HNSW 关系** | 不是二选一：RAG 常 **稠密 HNSW + 稀疏倒排** 混检（见 [检索](/ai-eng/rag/02-retrieval/)） |

### 3.7 GPU 索引（可选）

| 类型 | 定位 |
|------|------|
| **GPU_CAGRA** | GPU 图索引，GPU 场景常优先 |
| **GPU_IVF_FLAT** / **GPU_IVF_PQ** | GPU 版 IVF；PQ 更省显存 |
| **GPU_BRUTE_FORCE** | GPU 暴力，冲极致召回 |

注意（以官方约束为准，版本可能变）：

- 部分 GPU 索引对 `COSINE` 支持有限 → 常 **向量归一化后改用 IP**
- Top-K / 能力集可能有上限；大数据要防止 GPU OOM
- 适合高并发吞吐；小流量 RAG 未必划算

---

## 4. metric（尺子）怎么选

与「算法」正交：先定算法，再定距离。

| metric | 读法 | 文本 RAG |
|--------|------|----------|
| **COSINE** | 越近 1 越相似 | **默认首选** |
| **IP** | 越大越相似 | 向量已归一化时可近似余弦 |
| **L2** | **越小**越相似 | 别和 COSINE 分数横比 |

**铁律：** `create_index` 的 `metric_type` = `search` 的 metric。  
换 Embedding 模型 → 全量重嵌 + 重建索引 + 再 `load`。

---

## 5. 如何选择：实操流程

```text
1) 语料能否舒适进内存？
   能 → 偏 HNSW（或 AUTOINDEX）
   不能 → DiskANN 或 强量化 IVF_PQ / HNSW_PQ + 评估召回

2) 目标是「效果优先」还是「成本/容量优先」？
   效果 → HNSW，调大 ef
   成本 → IVF_* / *_PQ / DiskANN，用评测集看召回掉多少

3) 是否要混检？
   有专名编号 → 另建稀疏索引，不要指望纯 HNSW 搞定字面

4) 用评测集对比，不要只看官方宣传
   同一组黄金问题：换 index_type / ef / nprobe，看命中率与 P95 延迟
```

| 调参方向 | 做法 |
|----------|------|
| 召回不够 | HNSW 增大查询 `ef`；IVF 增大 `nprobe`；或换更强指数（如从 PQ 回 FLAT/HNSW） |
| 太慢/太贵 | 减小 `ef`/`nprobe`；上量化；或接受 DiskANN 换容量 |
| 内存爆 | HNSW_SQ/PQ、IVF_PQ、DiskANN；砍 dim/条数是产品手段 |

---

## 6. 和「索引 / 检索」两篇的关系

| 步骤 | 落在哪 | 和本文关系 |
|------|--------|------------|
| insert | [索引](/ai-eng/rag/01-indexing/) | 数据进 Collection |
| create_index | 索引篇默认 HNSW；**本文展开全家桶** | 选算法 |
| load | 索引篇强调必做 | 算法无关，都要 load（或按部署模型加载） |
| search | [检索](/ai-eng/rag/02-retrieval/) | 查询期调 `ef`/`nprobe` |

```text
# 选型落地骨架（稠密字段）
index_type = "HNSW"          # 或 IVF_FLAT / DiskANN / AUTOINDEX ...
metric_type = "COSINE"

client.create_index("rag_chunks", "embedding",
  index_type=index_type,
  metric_type=metric_type,
  params=build_params(index_type)   # HNSW→M/efConstruction；IVF→nlist
)
client.load_collection("rag_chunks")
```

---

## 7. 速查卡

| 算法 | 一句话 | 默认会不会用在 RAG |
|------|--------|---------------------|
| FLAT | 精确暴力 | 小 demo |
| HNSW | 内存图索引，又快又准 | **是（推荐默认）** |
| HNSW_SQ/PQ | HNSW 省内存版 | 内存紧时 |
| IVF_FLAT | 分桶精比 | 内存紧、可调参 |
| IVF_SQ8/PQ | 分桶+量化 | 更省、召回换容量 |
| SCANN | 量化+SIMD 加速 | 按版本与基准选 |
| DiskANN | 盘上图，撑超大库 | 数据 ≫ 内存 |
| 稀疏倒排 | 关键词/稀疏向量 | 混检常配 |
| GPU_* | GPU 吞吐 | 有卡且 QPS 高 |

**记住一句：** 多数中文 RAG 起步 **HNSW + COSINE + load**；慢了再调 `ef`，大了再量化或 DiskANN，专名再加稀疏——用评测集说话。

## 相关

- [索引](/ai-eng/rag/01-indexing/) · [检索](/ai-eng/rag/02-retrieval/) · [评测](/ai-eng/rag/03-evaluation/)
- 官方：[Index selection](https://milvus.io/docs/index_selection.md) · [In-memory Index](https://milvus.io/docs/index.md)
