# RAG 检索增强 (v2.0.3+)

> ⚠️ `agentscope.rag` 是 v2.0.3 发布后新增的模块,API 可能随版本调整,使用前请以源码为准。

RAG 让 Agent 能基于外部知识库回答问题。模块组成:

- **`KnowledgeBase`** —— 运行时句柄,绑定 (embedding 模型 + 向量库 + collection),暴露 search/insert/delete/list 四个操作
- **`QdrantStore`** —— 内置向量库后端(基于 Qdrant)
- **`MilvusLiteStore`**（v2.0.4+）—— 嵌入式向量库后端(基于 Milvus Lite,无需独立服务)
- **`MongoDBStore`**（v2.0.4+）—— MongoDB Atlas 向量库后端(基于 `$vectorSearch`)
- **`ElasticsearchStore`**（v2.0.5+）—— Elasticsearch 向量库后端(基于 dense_vector + HNSW kNN)
- **`VectorStoreBase`** —— 向量库抽象基类,可子类化扩展其它后端
- **Parser / Chunker** —— 文档解析与切分管线(`bytes → Section[] → Chunk[]`)
  - 文本 `TextParser`、PDF `PDFParser`、PPT `PPTParser`、图像 `ImageParser`
  - Word `WordParser`（v2.0.4+）、Excel `ExcelParser`（v2.0.4+）
- **`RAGMiddleware`** —— 把知识库接入 Agent,两种模式:static(自动注入)/ agentic(工具驱动)

## 安装

```bash
# RAG 依赖(含 qdrant-client + python-docx + pandas 等)
uv pip install "agentscope[rag]"

# MilvusLiteStore 另需（pymilvus[milvus-lite]>=3.1.0）
uv pip install "agentscope[milvuslite]"

# MongoDBStore 另需（pymongo>=4.7）
uv pip install "agentscope[mongodb]"

# ElasticsearchStore 另需（elasticsearch[async]>=8.12）
uv pip install "agentscope[elasticsearch]"

# 若 RAGMiddleware 与 Mem0Middleware 混用,另装
uv pip install "agentscope[mem0]"
```

> ℹ️ v2.0.5 起 optional dependencies 重组，引入 `model-`/`storage-`/`workspace-`/`vdb-`/`memory-`
> 前缀命名。上方旧名（`milvuslite`/`mongodb`/`elasticsearch`/`mem0`）仍作为 deprecated alias 可用，
> 新代码推荐用 `vdb-milvus`/`vdb-mongodb`/`vdb-elasticsearch`/`memory-mem0`。

## 索引管线

数据流:

```
文件 bytes ── Parser.parse ──► Section[] ── Chunker.chunk ──► Chunk[]
                                                                │
                                                                ▼
                                            kb.insert_document(chunks)
                                                                │
                                                                ▼
                                                  embed → 存入向量库 collection
```

检索镜像同一条链路:把 query 交给 `kb.search(...)`,返回 `list[VectorSearchResult]`。

### Parser —— 按格式解析为 Section

`ParserBase` 子类各管一种文件格式,**不做切分**,只保留文档的自然结构边界(一页 PDF、一张幻灯片、一个 Markdown 标题段)。6 个内置实现:

| Parser | 支持格式 | Section 粒度 |
|---|---|---|
| `TextParser` | text/markdown 等 | 整个文件为 1 个 Section（不按标题切分）；`supported_media_types` 含标准 `application/yaml` 与旧别名 `application/x-yaml`（v2.0.12+，服务模式上传 yaml 不再匹配不到 parser）与 `text/xml`（v2.0.13+，与 `application/xml` 同路由到文本解析），解码后剥离开头 BOM（U+FEFF，v2.0.12+） |
| `PDFParser` | `application/pdf` | 每页 1 个 Section（仅文本，不提取图片；pypdf 惰性读取失败同样抛文档化 `ValueError`，v2.0.10+） |
| `PPTParser` | PPTX | 每张幻灯片 1 个 Section（组合形状内的文本同样读取，v2.0.8+；插入占位符的图片保留其内容，未填充占位符不算图片，v2.0.9+；文本框软换行规范化、延迟 XML 读取错误统一抛文档化 `ValueError`，v2.0.10+；`slide_prefix`/`slide_suffix` 只装饰真实文本块——无文本的幻灯片不再产出 wrapper-only Section，纯文本 embedding 模型也能索引 PPTX，v2.0.13+；`mc:AlternateContent` 包裹的形状（如含公式的文本框——python-pptx 会跳过它们）改为按文档顺序遍历 XML 读取：Choice/Fallback 分支依次尝试直到一个产出内容、组内同样递归，v2.0.13+） |
| `ImageParser` | 图像 | 整个文件为 1 个 Section(多模态) |
| `WordParser`（v2.0.4+） | `.docx` | 按文档顺序,`separate_table=True` 时表格独立成 Section（单元格内嵌套表格的文本同样提取，v2.0.8+；缺路径/无效文档抛文档化错误，v2.0.9+；表格省略的首尾单元格以空串补齐，`w:gridBefore`/`w:gridAfter` 缺省列的网格位置不错位、表格单元格内嵌图片提取，v2.0.10+；文本框文本独立成行且只读一次——不再拼进所在句子中间、也不经 mc:Fallback 重复读取，块级内容控件 `w:sdt`（如自动目录）内的段落/表格不再漏读，空行判定修正——仅含空格/软换行的段落才算空行，v2.0.11+；段落内 `w:tab` 保留为 `\t`、`w:br`（默认/textWrapping）与 `w:cr` 保留为 `\n`（分页/分栏符不产出文本），`w:del` 修订删除的内容跳过，文本框内多个段落各自换行，v2.0.12+；文本框内图片只读一次——`mc:AlternateContent` 的 DrawingML/VML 双分支是同一内容的副本，只取首个含图片的分支，不再重复产出，v2.0.13+；修订跟踪删除/移走的内容全面跳过——表格单元格内的删除文本与换行、被删除的图片均不计入，段落标记被删除的段落不算空行（修订接受后它与下一段合并），v2.0.13+） |
| `ExcelParser`（v2.0.4+） | `.xlsx` / `.xls` | `separate_sheet=True` 时每个 sheet 一个 Section(含 `metadata={"sheet": name}`);默认合并为一个 Section。仅图片/仅表头的 sheet 也保留(图片成 DataBlock Section、表头成表格文本,v2.0.8+)；单元格文本保留原样（`"00123"`/`"NA"` 不被 pandas 类型推断与 NA 置换，v2.0.9+）；以 `header=None` 读表,首行按数据保留（重复表头不被 pandas 改名、空表头不变 "Unnamed: ..."，v2.0.10+）；原生错误单元格（`#N/A`/`#REF!` 等）保留原样不被清空（v2.0.10+）；worksheet 解析失败抛 `ValueError`（此前记 warning 跳过该 sheet，v2.0.11+） |

Word/Excel Parser 针对表格场景增加配置:

```python
from agentscope.rag import WordParser, ExcelParser

word = WordParser(
    include_image=True,               # 是否提取内嵌图片(默认 True)
    separate_table=False,             # True: 每个表格独立 Section;False: 内联在正文中
    table_format="markdown",          # "markdown" | "json"
)
sections = await word.parse(file=b"<docx bytes>", filename="spec.docx")  # file 也可传路径 str

excel = ExcelParser(
    include_sheet_names=True,         # 文本里带 sheet 名(默认 True)
    include_cell_coordinates=False,   # JSON 输出里带 [A1] 坐标(默认 False)
    include_image=False,              # 提取内嵌图片(需 openpyxl,默认 False)
    separate_sheet=False,             # True: 每 sheet 一个 Section;False: 合并
    table_format="markdown",          # "markdown" | "json"
)
sections = await excel.parse(file="/path/sales.xlsx", filename="sales.xlsx")
```

- WordParser 依赖 `python-docx`,ExcelParser 依赖 `pandas`(图片提取另需 `openpyxl`),均延迟导入,缺失时抛指向 `pip install agentscope[rag]` 的 `ImportError`。
- 表格统一渲染为 markdown 管道表或 JSON 行(由 `table_format` 控制),`invalid` 值会抛 `ValueError`。
- 没有专门的「表格分块器」——表格先被 parser 转成文本,再由同一个 `ApproxTokenChunker` 按近似 token 切;要保留表格/sheet 边界,设 `separate_table=True` / `separate_sheet=True`(Section 是硬边界,Chunker 不会跨 Section 合并)。

```python
from agentscope.rag import TextParser

parser = TextParser()
# file 可传 bytes(原始内容),也可传 str(路径;TextParser 则按存在性区分路径/纯文本)
sections = await parser.parse(file=b"# 标题\n正文...", filename="policy.md")
```

- 子类需声明类属性 `supported_media_types: list[str]`(IANA media type),服务端据此路由上传文件。
- `parse(file, filename)` 的 `file` 对二进制解析器(PDF/PPT/Image)可传**文件路径 str**(解析器自己读);`TextParser` 的 str 路径若指向已存在文件则按文件解码,否则视为纯文本。

### Section 与 Chunk(数据结构)

两个管线中间产物,**不落库**,只在内存中流转:

```python
from agentscope.rag import Section, Chunk
```

**`Section`** —— parser 输出的自然边界单元:
- `content: TextBlock | DataBlock`(文本用 TextBlock,多模态用 DataBlock)
- `source: str`(源文件名,带到最后用于引用)
- `metadata: dict`(格式特定,如 PDF `{"page": 3}`、PPT `{"slide": 2}`)

**`Chunk`** —— chunker 输出的最终索引单元(每条对应向量库一条记录):
- `content: TextBlock | DataBlock`
- `source: str`(继承自父 Section)
- `chunk_index: int` / `total_chunks: int`(文档内序号/总数,用于检索时「展开命中点上下文」)
- `metadata: dict`(继承自父 Section)

> 关键约束:Chunk **永不跨 Section**——Section 是硬边界,防止格式结构泄露到下游切分。

### ApproxTokenChunker —— 近似 token 切分

```python
from agentscope.rag import ApproxTokenChunker

chunker = ApproxTokenChunker(
    chunk_size=512,   # 每块最大近似 token 数(默认 512)
    overlap=50,       # 相邻块重叠的近似 token 数(默认 50)
)
chunks = await chunker.chunk(sections)
```

- token 数近似为 `len(text.encode("utf-8")) // 4`——**无需任何 tokenizer 依赖**,数量级对大多数 LLM tokenizer 足够。
- 携带 `DataBlock` 的 Section(图片/视频等)原样作为单条 Chunk 透传。
- 空白文本(空 Section / 空白扫描页)不产生 Chunk,不会进入 embedding 步骤(v2.0.8+)。
- 约束:`chunk_size > 0`,且 `0 <= overlap < chunk_size`,否则抛 `ValueError`。

## QdrantStore —— 向量库后端

`QdrantStore` 是内置实现之一(基于 [Qdrant](https://qdrant.tech));自定义后端继承 `VectorStoreBase` 实现抽象方法即可。

```python
from agentscope.rag import QdrantStore

# 三种部署形态(三选一)
store = QdrantStore(location=":memory:")          # 内存(测试/原型)
store = QdrantStore(url="http://localhost:6333")  # 远程 Qdrant 服务
store = QdrantStore(path="./qdrant_data")         # 本地磁盘持久化
# QdrantStore(url=..., api_key="...",             # Qdrant Cloud / 受保护服务
#             distance="Cosine")                   # 默认 Cosine,可选 Dot/Euclid/Manhattan
```

> v2.0.8+:`metadata_filter` 支持 float 值——Qdrant 的 MatchValue 仅接受 str/int/bool,
> float 自动改用 Range(`gte`/`lte` 同值)精确匹配;NaN/inf 等非有限浮点值抛 `ValueError`。
> v2.0.12+ 起 `QdrantStore` 的 `metadata_filter` 支持 `None` 值——映射为 IsNull 条件，
> 匹配**显式为 null** 的字段（不匹配缺失该键的记录），可与其它谓词 AND 组合；其余后端
> 无法区分显式 null 与缺失键，v2.0.13+ 起 MilvusLite/MongoDB/Elasticsearch 遇 `None`
> 值直接抛错拒绝，不再静默错配。
> v2.0.12+ 起 `search()` 的 score 符号按 collection 的**实际** metric 归一——每次检索先
> `get_collection()` 读 schema：`Cosine`/`Dot` 原样返回相似度，`Euclid`/`Manhattan` 取负
> （维持 higher-is-better）；构造参数 `distance` 只影响**新建** collection 的 schema，外部重建
> collection 换 metric 后分数符号不再错（此前按构造参数判断）。命名向量或非 dense
> `VectorParams` 的 collection 检索抛 `ValueError`（仅支持未命名 dense 向量）。

## MilvusLiteStore —— 嵌入式向量库后端（v2.0.4+）

`MilvusLiteStore` 基于 [Milvus Lite](https://milvus.io/docs/milvus_lite.md),**无需独立服务**,
数据存在单个本地文件,适合本地开发与轻量部署:

```python
from agentscope.rag import MilvusLiteStore

store = MilvusLiteStore(
    uri="./milvus_data.db",       # 本地 .db 文件路径（Milvus Lite 据此启动嵌入式服务）
    metric_type="COSINE",          # 距离度量：COSINE / IP / L2
    index_type="AUTOINDEX",        # 索引类型，默认 AUTOINDEX
    client_kwargs=None,            # 透传给 pymilvus.MilvusClient 的额外参数
    batch_size=256,                # 插入分批与 list_documents 分页大小（须 >0，v2.0.12+ 起 <=0 构造即抛 ValueError）
)
# 同样需用 async with 进出
```

> 两种后端都需用 `async with` 进出:`__aenter__` 打开连接,`__aexit__` 关闭。collection 在首次操作时
> 惰性创建(`ensure_collection` 幂等且记忆化),无需手动建。v2.0.12+ 起 `MilvusLiteStore`
> 读取前自动 `load_collection`（幂等），Milvus 服务/进程重启后 collection 处于 released
> 状态不再报错。
>
> ℹ️ v2.0.4.post1 起 `MilvusLiteStore` 要求 `milvus-lite>=3.1.0`（COSINE 度量下
> `distance` 字段语义变化，新版本 `distance` 即余弦相似度，框架不再做 `1.0 - distance` 转换）。

**如何选择**:
- `QdrantStore(location=":memory:")` —— 纯内存,最快,适合单元测试。
- `QdrantStore(url=...)` —— 生产部署,需要独立 Qdrant 服务。
- `MilvusLiteStore(uri="./x.db")` —— 嵌入式,无需服务,适合单机轻量场景。
- `MongoDBStore(uri=..., database=...)` —— 已有 MongoDB Atlas/副本集时复用,过滤字段需在建索引前声明。
- `ElasticsearchStore(hosts=...)` —— 已有 ES 集群（8.12+）时复用,适合与全文检索/日志分析共栈（v2.0.5+）。

## MongoDBStore —— MongoDB 向量库后端（v2.0.4+）

`MongoDBStore` 基于 [MongoDB Atlas Vector Search](https://www.mongodb.com/docs/atlas/atlas-vector-search/)
（或自托管副本集,7.0+）。底层用 `pymongo.AsyncMongoClient`(`pymongo>=4.7`),全异步非阻塞:

```bash
uv pip install "agentscope[mongodb]"   # 装 pymongo>=4.7
```

```python
from agentscope.rag import MongoDBStore

store = MongoDBStore(
    uri="mongodb+srv://user:pass@cluster.mongodb.net",  # 或副本集 mongodb://host:27017
    database="agentscope_rag",          # MongoDB 数据库名(必填)
    distance="cosine",                  # "cosine"(默认) | "euclidean" | "dotProduct"
    index_name="vector_index",          # 向量索引名,默认 "vector_index"
    filter_fields=None,                 # 预声明可过滤字段,详见下文
    client_kwargs=None,                 # 透传给 AsyncMongoClient 的额外参数
)
# 需用 async with 进出
```

> **`filter_fields`（MongoDB 独有）**:MongoDB 的 `$vectorSearch` 要求用于预过滤的字段
> **必须提前在索引定义中声明**,不能像 Qdrant 那样运行时动态过滤。构造时传入
> `filter_fields=["document_id", "tenant_id"]` 后,`KnowledgeBase` 的 `metadata_filter`
> 和 `search(metadata_filter=...)` 才能按这些字段过滤。这三个 Store 中,只有 `MongoDBStore`
> 需要预先声明过滤字段。
>
> ℹ️ 检索的 `top_k` 上限为 10,000（MongoDB ANN 候选数硬限制,超出抛 `ValueError`）;
> 内部 `numCandidates` 按 `min(10000, max(100, top_k × 20))` 计算并封顶（v2.0.11+
> 起不再无上限增长）。
>
> ℹ️ v2.0.12+ `list_documents` / `list_chunks` 的 `metadata_filter` 值统一包成 `{"$eq": value}`
> 按字面匹配（与 search/delete 一致）——dict 值如 `{"$ne": "alpha"}` 不再被当作查询操作符，
> 列举接口无法借此绕过多租户过滤。

三个 Store 的度量/过滤对比:

| 维度 | `QdrantStore` | `MilvusLiteStore` | `MongoDBStore` | `ElasticsearchStore`（v2.0.5+） |
|---|---|---|---|---|
| 度量类型 | `Cosine`/`Dot`/`Euclid`/`Manhattan` | `COSINE`/`IP`/`L2` | `cosine`/`euclidean`/`dotProduct` | cosine（dense_vector + HNSW kNN） |
| 动态 metadata 过滤 | ✅ 运行时 | ✅ 运行时 | ❌ 需 `filter_fields` 预声明 | ✅ 运行时（复合 bool 聚合） |
| 额外参数 | — | `batch_size` | `database` / `index_name` / `filter_fields` | `num_candidates` / `refresh` |

## ElasticsearchStore —— Elasticsearch 向量库后端（v2.0.5+）

`ElasticsearchStore` 基于 [Elasticsearch](https://www.elastic.co/) 的 dense_vector 字段 +
HNSW 近似 kNN 检索。底层用 `elasticsearch.AsyncElasticsearch`（`elasticsearch[async]>=8.12`），
全异步非阻塞：

```bash
uv pip install "agentscope[elasticsearch]"   # 装 elasticsearch[async]>=8.12
```

```python
from agentscope.rag import ElasticsearchStore

store = ElasticsearchStore(
    hosts="http://localhost:9200",    # ES URL 或 URL 列表
    num_candidates=100,               # kNN 候选数（1..10000，默认 100）
    refresh="wait_for",               # 索引刷新策略：True / False / "wait_for"（默认 wait_for）
    client_kwargs=None,               # 透传给 AsyncElasticsearch（如 api_key、ssl 配置）
)
# 需用 async with 进出
```

- record id 用内容 sha256 稳定生成（幂等插入）。
- v2.0.13+ 删除操作校验 `delete_by_query` 的执行结果：响应含 `timed_out`、`version_conflicts`
  或 `failures`（HTTP 200 但部分记录未删成）时抛 `RuntimeError`——此前不完整删除被静默当作成功。
- 与 `QdrantStore`/`MilvusLiteStore`/`MongoDBStore` 实现同一 `VectorStoreBase` 接口，
  `KnowledgeBase` 用法完全一致。

## KnowledgeBase —— 运行时句柄

`KnowledgeBase` 把 (embedding 模型, 向量库, collection) 三元组绑在一起,免去每次重复接线:

```python
from agentscope.rag import KnowledgeBase

kb = KnowledgeBase(
    name="company-handbook",        # 面向 Agent/前端的名称
    description="公司 HR 与制度文档",  # 面向 Agent 的说明:LLM 据此判断是否检索
    embedding_model=embedding_model,
    vector_store=store,
    collection="handbook",          # 物理 collection 名(惰性创建)
    # metadata_filter={"tenant_id": "acme"},  # 可选:多租户隔离(见下文)
)
```

五个方法:

| 方法 | 作用 |
|---|---|
| `search(queries, top_k=5, score_threshold=None)` | 批量 embed 查询 → 并发检索 → 去重(按 `document_id, chunk_index`)→ 按 score 降序截 top_k；`top_k` 须 ≥1 否则抛 `ValueError`（v2.0.12+） |
| `insert_document(chunks, document_id=None, document_metadata=None)` | 批量 embed 并插入为同一文档,返回 `document_id` |
| `delete_document(document_id)` | 按文档 id 删除其全部记录（`metadata_filter` 设定时同时按过滤键限定作用域，v2.0.11+） |
| `list_documents()` | 列出当前知识库内所有文档摘要（返回 `list[DocumentSummary]`） |
| `list_chunks(document_id, offset=0, limit=30)` | v2.0.7+：按 `chunk_index` 升序列出单个文档的 chunk（分页），受 `metadata_filter` 约束 |

`DocumentSummary` 字段（`from agentscope.rag import DocumentSummary`）：
`document_id: str` / `source: str` / `chunk_count: int` / `metadata: dict`

关键点:
- **索引与检索必须用同一个 embedding 模型**,否则向量不可比。
- `insert_document` 时 chunk 元数据合并优先级(高者覆盖低者):`metadata_filter` 键(安全边界) > chunk 自身 metadata(解析器写入) > `document_metadata`(文档级,如 filename)。合并写入 chunk 的**副本**,调用方传入的 chunks 不被原地修改（v2.0.11+）。
- `metadata_filter`(多租户隔离):检索/列出/删除**强制**按该过滤;插入**强制**写入这些键——防止解析器 bug 或恶意内容把记录塞进别的租户作用域。`None`(默认)表示该知识库独占 collection。
- v2.0.11+ 起删除同样受作用域保护:底层 `VectorStoreBase.delete` 新增 `metadata_filter` 参数,内置 Qdrant/MilvusLite/MongoDB/Elasticsearch 后端均已实现;自定义后端需适配新签名,带过滤删除时不支持会报错而**不会**回退到无作用域删除。
- 检索返回的 `VectorSearchResult`:`score`(相关性,统一 **higher-is-better**——距离度量的后端如 L2 返回取负后的距离,v2.0.8)+ `document_id` + `chunk`。分数仅在同一 store 的同一度量内可比。
- `list_chunks` 底层对应 `VectorStoreBase.list_chunks`——特意**非抽象方法**(避免破坏既有第三方子类),未实现的后端抛 `NotImplementedError`;内置 Qdrant/MilvusLite/MongoDB/Elasticsearch 四个后端均已支持。

### 完整索引 + 检索示例

```python
import asyncio
from agentscope.credential import DashScopeCredential
from agentscope.embedding import DashScopeEmbeddingModel
from agentscope.rag import (
    ApproxTokenChunker,
    KnowledgeBase,
    QdrantStore,
    TextParser,
)


async def main():
    credential = DashScopeCredential(api_key="sk-xxx")
    embedding_model = DashScopeEmbeddingModel(
        credential=credential,
        model="text-embedding-v4",
        dimensions=1024,
    )

    store = QdrantStore(location=":memory:")
    async with store:  # 必须:开/关 client 连接
        kb = KnowledgeBase(
            name="demo-kb",
            description="演示语料。",
            embedding_model=embedding_model,
            vector_store=store,
            collection="demo-kb",
        )

        # 1. 索引:bytes → parse → chunk → insert
        parser = TextParser()
        chunker = ApproxTokenChunker(chunk_size=256, overlap=32)
        for filename, content in {"policy.md": b"...", "faq.md": b"..."}.items():
            sections = await parser.parse(file=content, filename=filename)
            chunks = await chunker.chunk(sections)
            doc_id = await kb.insert_document(
                chunks,
                document_metadata={"filename": filename},
            )

        # 2. 检索
        results = await kb.search(queries=["年假多少天?"], top_k=3)
        for r in results:
            print(r.score, r.chunk.source, r.chunk.content)


asyncio.run(main())
```

## RAGMiddleware —— 接入 Agent

`RAGMiddleware` 接收一个或多个 `KnowledgeBase` 句柄(可绑定**不同** embedding 模型),挂到 Agent 的 `middlewares` 列表上即可。两种模式:

| `mode` | 行为 | 暴露工具 | 适用 |
|---|---|---|---|
| `"agentic"`(默认) | 模型自主决定何时搜、搜什么 | `search_knowledge` 工具 | 通用,模型按需检索 |
| `"static"` | 每轮 reply 首次推理时自动检索,命中片段作为**一次性** `HintBlock` 注入上下文 | 无 | 强制每轮都带检索上下文 |

### 构造与参数

```python
from agentscope.middleware import RAGMiddleware

mw = RAGMiddleware(
    knowledge_bases=[kb1, kb2],
    parameters=RAGMiddleware.Parameters(  # None 用默认(agentic, top_k=5)
        mode="agentic",            # "agentic" | "static"
        top_k=5,                   # 1-50,跨所有 KB 合并后的最大返回数
        score_threshold=None,      # 最低相关性,None 不过滤(距离度量下为负值)
        emit_hint_event=True,      # static 模式:发 HintBlockEvent 供前端展示
        persist_hint=False,        # static 模式:True 则注入的 hint 保留在上下文中
        # hint_template="...{context}...",  # 必须含且仅含一个 {context}(默认有内置模板)
        # rerank_candidate_k=10,   # v2.0.8：供 rerank 模型评判的候选数
        # rerank_prompt="...",     # v2.0.8：rerank 指令模板({query}/{top_k} 占位符)
    ),
    # rerank_model=llm,            # v2.0.8：LLM 重排序模型(ChatModelBase 实例)
)

agent = Agent(
    name="Assistant",
    system_prompt="...",
    model=model,
    toolkit=Toolkit(),
    middlewares=[mw],
)
```

| Parameters 字段 | 默认 | 说明 |
|---|---|---|
| `mode` | `"agentic"` | 检索触发方式 |
| `top_k` | `5` | 每次检索返回的最大 chunk 数(跨所有 KB 合并后),范围 1-50 |
| `score_threshold` | `None` | 最低 score 过滤阈值,尺度随 store 度量(距离度量下为负值,v2.0.8 语义统一) |
| `emit_hint_event` | `True` | static 模式下发 `HintBlockEvent`,前端可展示命中片段 |
| `persist_hint` | `False` | static 模式下是否保留注入的 hint(默认模型调用后即移除,避免污染下一轮) |
| `hint_template` | 内置 | 包裹检索结果的模板,须含**且仅含一个** `{context}` 占位符且不得含其它未定义占位符（如 `{doc_id}`）,否则构造时抛 `ValueError`（未知占位符检查 v2.0.12+，此前运行期才报错） |
| `rerank_candidate_k` | `None` | v2.0.8：供 rerank 模型评判的候选 chunk 数(≥top_k,默认 2×top_k,上限 50);未配置 rerank 模型时忽略 |
| `rerank_prompt` | 内置 | v2.0.8：rerank 指令模板,含 `{query}` 与可选 `{top_k}` 占位符,候选内容由中间件追加 |

### LLM 重排序（v2.0.8）

构造时传 `rerank_model`(任意 `ChatModelBase` 实例)即启用:检索扩宽到
`rerank_candidate_k`(默认 2×`top_k`,上限 50)条候选,由 LLM 从中挑出最终 `top_k` 条,
对 static/agentic 两种模式同时生效。要点:

- 模型通过 `generate_structured_output` 只返回候选 id(c1/c2/…),chunk 内容/分数/元数据
  原样保留;遗漏、重复或杜撰的 id 被忽略,剩余候选按向量序补位,部分有效输出也能优雅降级。
- 多模态 chunk(如图片)与文本一起参与排序——无法渲染该模态的 rerank 模型会看到候选来源
  标签但读不到内容,默认提示词要求把读不到的候选排在最后。
- **best-effort**:rerank 模型调用失败时回退向量检索顺序,只记 warning 不中断。

### static 模式工作流

- `on_reply`:缓存本轮输入(因 `on_reasoning` 运行时输入可能已不在 `state.context`)
- `on_reasoning`:仅当 `agent.state.cur_iter == 0`(每轮首次推理)触发检索 → 命中片段包装成 `HintBlock` 注入 `state.context` → 可选发 `HintBlockEvent`
- 默认 `persist_hint=False`:该 hint 仅参与本次推理,模型调用后按 block id 移除(其它中间件可往同一载体消息追加自己的 block,互不干扰)

> 「一次性」设计避免了每轮迭代都重新 embed/注入,也避免 hint 堆积污染上下文。

### agentic 模式工具

`list_tools()` 在 agentic 模式下返回单个 `search_knowledge` 工具:
- **单工具 fan-out 多个 KB**:并发检索所有绑定的知识库,结果按 score 合并截 top_k。
- 模型可通过参数 `knowledge_bases=["kb1"]` 按**名称**缩小检索范围(schema 的 enum 被收窄为已装备的 KB 名,LLM 无法杜撰未知名称)。
- 只读操作,`check_permissions` 自动返回 ALLOW。
- 工具描述会列出每个 KB 的 `name: description`,LLM 据此决定是否调用。

### 多 KB(不同 embedding 模型)注意事项

一个 `RAGMiddleware` 可绑定用不同 embedding 模型的 KB,各 KB 独立 embed、独立检索。但**不同 embedding 模型的分数不可严格比较**——当前实现按原始 score 排序合并。若部署中这种差异很重要,建议改用 rank-based 融合(如 RRF);每个 `kb.search` 本身已返回有序结果。配置 `rerank_model`(v2.0.8)后由 LLM 评判相关性,不再依赖跨 KB 分数可比,也可缓解该问题。

### 接入 Agent 完整示例(static + agentic)

```python
from agentscope.agent import Agent
from agentscope.credential import DashScopeCredential
from agentscope.embedding import DashScopeEmbeddingModel
from agentscope.message import UserMsg
from agentscope.middleware import RAGMiddleware
from agentscope.model import DashScopeChatModel
from agentscope.rag import KnowledgeBase, QdrantStore
from agentscope.tool import Toolkit


def build_agent(name, model, rag_mw):
    """RAG 中间件只是 middlewares 列表的一项,可与其它中间件组合。"""
    return Agent(
        name=name,
        system_prompt="你是一个简洁的助手。有检索上下文时优先使用;不知道就说不知道。",
        model=model,
        toolkit=Toolkit(),
        middlewares=[rag_mw],
    )


async def demo(kb, model):
    # static:首轮推理自动检索并注入 HintBlock
    static_mw = RAGMiddleware(
        knowledge_bases=[kb],
        parameters=RAGMiddleware.Parameters(
            mode="static", top_k=3, emit_hint_event=False,
        ),
    )
    static_agent = build_agent("rag-static", model, static_mw)
    reply = await static_agent.reply(UserMsg("user", "公司每周允许几天远程办公?"))
    print(reply.get_text_content())

    # agentic(默认):暴露 search_knowledge 工具,模型自主调用
    agentic_mw = RAGMiddleware(
        knowledge_bases=[kb],
        parameters=RAGMiddleware.Parameters(mode="agentic", top_k=3),
    )
    agentic_agent = build_agent("rag-agentic", model, agentic_mw)
    reply = await agentic_agent.reply(UserMsg("user", "总结一下发版说明。"))
    print(reply.get_text_content())


async def main():
    credential = DashScopeCredential(api_key="sk-xxx")
    model = DashScopeChatModel(credential=credential, model="qwen-plus", stream=False)
    embedding_model = DashScopeEmbeddingModel(
        credential=credential, model="text-embedding-v4", dimensions=1024,
    )

    store = QdrantStore(location=":memory:")
    async with store:
        kb = KnowledgeBase(
            name="handbook",
            description="公司制度与发版说明。",
            embedding_model=embedding_model,
            vector_store=store,
            collection="handbook",
        )
        # ...此处省略索引步骤(parse → chunk → insert_document)
        await demo(kb, model)
```

## 服务模式(简述)

上述都是**库模式**——你在单进程里自己驱动管线。完整服务模式由 `create_app(knowledge_base_manager=...)` 托管:提供知识库 CRUD、文档上传、后台索引 worker、检索等 REST 接口,并通过消息总线分发索引任务(支持嵌入式 worker 或独立 worker 部署)。

服务端细节见 `examples/agent_service`(后端)与 `examples/web_ui`(聊天式 UI,含知识库管理面板)。本 skill 聚焦库模式 API;若走服务模式,库模式里的 `KnowledgeBase`/Parser/Chunker/embedding 概念完全一致,只是改由服务层调度。

v2.0.10 服务化索引 worker 修复:查 Parser 前先规范化文档 content-type(剥掉 `;charset=` 等参数并转小写,`application/pdf; charset=utf-8` 不再因匹配不到 parser 而失败);`LOG_LEVEL` 环境变量先 strip+大写归一再配置 worker logger,空值回退 `INFO`(小写 `debug` 等配置不再导致启动崩溃)。原生 Excel 错误单元格同步修复:错误值(`#N/A`/`#DIV/0!` 等)被 openpyxl 读成 NaN 后从工作簿恢复回原位,仅 `.xlsx`(`.xls` 不适用)。
v2.0.13 索引 worker 租约修复:续期间隔不再设 5s 下限——短 TTL 租约的下限会把续期推到过期点或之后,sweeper 在该窗口回收文档会让活 worker 显得已死;`lease_ttl<=0` 构造直接抛 `ValueError`。
