# Modular RAG MCP Server

一个面向私有知识库检索的模块化 RAG（Retrieval-Augmented Generation）服务框架。项目将文档摄取、混合检索、多模态内容处理、可观测性与评估能力封装为独立模块，并通过 [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) 对外提供标准工具接口。

## 核心能力

| 模块 | 能力 | 实现说明 |
| --- | --- | --- |
| 文档摄取 | PDF 解析、分块、内容增强、向量化与索引构建 | 支持幂等处理、批量编码和持久化存储 |
| 多模态处理 | 图片提取与 Image Captioning | 将图片描述写入关联 Chunk，复用文本检索链路 |
| 混合检索 | Dense Retrieval + BM25 + RRF Fusion | 兼顾语义相似度与关键词精确匹配 |
| 精排 | LLM Rerank / Cross-Encoder Rerank | 可按配置启用或关闭 |
| MCP 服务 | 标准 MCP stdio transport | 可被支持 MCP 的 AI 客户端调用 |
| 可观测性 | 摄取与查询阶段 Trace、结构化日志 | 提供中间结果和耗时的可视化追踪 |
| 质量评估 | Ragas 与自定义评估器接口 | 支持以 Golden Set 驱动检索质量回归 |

## 架构概览

```text
                              ┌─────────────────────────┐
                              │ MCP Client / AI Agent   │
                              └───────────┬─────────────┘
                                          │ stdio / MCP
                              ┌───────────▼─────────────┐
                              │      MCP Server         │
                              │ query / collections /   │
                              │ document summary        │
                              └───────────┬─────────────┘
                                          │
                         ┌────────────────▼────────────────┐
                         │          Query Engine            │
                         │ Dense + BM25 → RRF → Rerank      │
                         └───────┬───────────────┬──────────┘
                                 │               │
                       ┌─────────▼──────┐ ┌──────▼──────────┐
                       │ Chroma Vector  │ │    BM25 Index   │
                       │     Store      │ │                 │
                       └─────────▲──────┘ └──────▲──────────┘
                                 │               │
                         ┌───────┴───────────────┴──────────┐
                         │        Ingestion Pipeline         │
                         │ PDF → Chunk → Transform → Embed   │
                         │ → Vector / Sparse Index Upsert    │
                         └──────────────────────────────────┘
```

## 设计原则

- **可插拔依赖**：LLM、Vision LLM、Embedding、Reranker、Splitter、Vector Store 与 Evaluator 均以抽象接口和工厂类解耦；切换已支持的后端只需调整配置。
- **两阶段检索**：Dense 检索处理语义近似，BM25 处理术语和关键词匹配，RRF 融合候选结果；可选 Reranker 完成精排。
- **多模态文本化**：图片通过 Vision LLM 生成描述并与文本 Chunk 建立关联，避免为图片检索维护一条独立的查询链路。
- **可追踪执行**：摄取和查询阶段均记录 Trace，便于排查数据处理、召回、融合与重排的行为。
- **协议优先集成**：MCP 服务采用 stdio 传输，日志输出至 stderr，避免污染 JSON-RPC 通信流。

## 项目结构

```text
.
├── config/
│   ├── settings.yaml              # Provider、检索、摄取与可观测配置
│   └── prompts/                   # Chunk 增强、图片描述等 Prompt 模板
├── src/
│   ├── core/                      # 查询编排、响应构建、Trace 与领域模型
│   ├── ingestion/                 # 文档加载、分块、增强、编码与索引写入
│   ├── libs/                      # Provider 抽象、工厂与后端实现
│   ├── mcp_server/                # MCP 协议处理、服务入口与工具定义
│   └── observability/             # Dashboard、日志与评估模块
├── tests/                         # Unit / Integration / E2E 测试
├── main.py                        # 配置校验入口
└── pyproject.toml
```

## 快速开始

### 环境要求

- Python 3.10+
- 可用的 LLM 与 Embedding Provider 凭证
- 可选：本地 Ollama 服务（使用 Ollama Provider 时）

### 安装

```bash
git clone <repository-url>
cd RAG
python -m venv .venv
```

激活虚拟环境后安装依赖：

```bash
pip install -e ".[dev]"
```

### 配置

编辑 [config/settings.yaml](config/settings.yaml)，至少配置以下内容：

- `llm`：生成、LLM 重排和可选的内容增强
- `embedding`：文本向量化
- `vision_llm`：图片描述；不需要多模态处理时可设置 `enabled: false`
- `vector_store`：向量库目录和默认 Collection
- `retrieval` / `rerank`：召回与精排参数

当前配置层已提供以下 Provider 适配：

| 能力 | 已实现 Provider |
| --- | --- |
| LLM | OpenAI、Azure OpenAI、DeepSeek、Ollama |
| Embedding | OpenAI、Azure OpenAI、Ollama |
| Vision LLM | OpenAI、Azure OpenAI |
| Vector Store | ChromaDB |
| Reranker | LLM、Cross-Encoder |

配置完成后可先验证配置文件：

```bash
python main.py
```

## 使用方式

### 摄取文档

当前默认 Loader 支持 PDF。可通过 Python API 将文档写入指定 Collection：

```python
from src.ingestion.pipeline import run_pipeline

result = run_pipeline(
    file_path="./documents/architecture.pdf",
    collection="knowledge_hub",
)

print(result.success, result.chunk_count)
```

摄取链路依次执行：文件完整性校验、PDF 解析、文本分块、Chunk 优化、Metadata 增强、图片描述、Dense / Sparse 编码，以及 ChromaDB 与 BM25 索引写入。

### 启动 MCP Server

```bash
python -m src.mcp_server.server
```

服务通过 stdio 运行，适合由 MCP Client 作为子进程启动。请勿在 stdio 中输出额外日志；项目会将服务日志写入 stderr。

服务注册以下工具：

| 工具 | 用途 |
| --- | --- |
| `query_knowledge_hub` | 对指定 Collection 执行混合检索与可选精排，返回附引用的结果 |
| `list_collections` | 获取可用知识库 Collection 列表和统计信息 |
| `get_document_summary` | 获取已摄取文档的摘要与元数据 |

`query_knowledge_hub` 的主要参数：

```json
{
  "query": "如何配置向量数据库？",
  "top_k": 5,
  "collection": "knowledge_hub"
}
```

### 启动管理面板

```bash
streamlit run src/observability/dashboard/app.py
```

Dashboard 提供系统概览、数据浏览、文档摄取、摄取追踪、查询追踪和评估面板，用于管理知识库与诊断链路表现。

## 检索流程

1. Query Processor 对输入查询进行标准化处理。
2. Dense Retriever 使用 Embedding 在 ChromaDB 中召回语义相近的 Chunk。
3. Sparse Retriever 使用 BM25 召回关键词相关的 Chunk。
4. Fusion 模块使用 Reciprocal Rank Fusion（RRF）融合候选列表。
5. Reranker（如启用）对 Top-K 候选进行精排。
6. Response Builder 输出包含来源引用和关联图片信息的标准化响应。

检索参数集中维护在 `config/settings.yaml`：

```yaml
retrieval:
  dense_top_k: 20
  sparse_top_k: 20
  fusion_top_k: 10
  rrf_k: 60

rerank:
  enabled: false
  provider: "none"
  top_k: 5
```

## 评估与可观测性

- **Trace**：查询与摄取过程会记录阶段输入、输出及耗时，Trace 文件位置由 `observability.trace_file` 控制。
- **日志**：支持标准日志等级和结构化日志配置。
- **评估**：评估模块提供 Ragas 和 Custom Evaluator 接口，可将业务 Golden Set 接入回归流程，关注 Hit Rate、MRR、Faithfulness 等指标。

## 测试

```bash
pytest
```

按测试层级执行：

```bash
pytest -m unit
pytest -m integration
pytest -m e2e
```

涉及真实模型或外部服务的测试会带有 `llm` 标记：

```bash
pytest -m "not llm"
```

## 扩展方式

新增后端通常遵循相同模式：实现对应 `Base*` 抽象接口，在 Factory 中注册，并在 `config/settings.yaml` 增加配置项。

| 扩展点 | 抽象接口目录 |
| --- | --- |
| LLM / Vision LLM | `src/libs/llm/` |
| Embedding | `src/libs/embedding/` |
| 文档 Loader | `src/libs/loader/` |
| 文本 Splitter | `src/libs/splitter/` |
| Reranker | `src/libs/reranker/` |
| Vector Store | `src/libs/vector_store/` |
| Evaluator | `src/libs/evaluator/` |

详细模块职责和设计约束参见 [DEV_SPEC.md](DEV_SPEC.md)。

## License

MIT
