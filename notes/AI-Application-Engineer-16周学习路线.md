# Project Phoenix：AI Application Engineer 16 周实战路线（2026）

> 为叶定制：Java / Vue 工程师 → AI 应用开发工程师  
> 开始日期：2026-07-29  
> 学习周期：16 周，建议每周学习 6 天、复盘 1 天  
> 建议投入：每天 8～10 小时；若非脱产，可把“一天”拆成 2～3 天  
> 核心原则：项目驱动、按需补理论、每周必须交付可运行成果

---

## 0. 这份路线怎么用

这不是收藏夹，也不是“看完就算学会”的课程目录。每一天都按以下闭环执行：

1. **先做最小功能**：哪怕不懂原理，也先让代码跑起来。
2. **带着问题补知识**：只补当前功能涉及的理论。
3. **重构一次**：把“能跑”改成“像企业代码”。
4. **写测试和 README**：不会说明、不能复现，就不算完成。
5. **提交 Git**：每天至少一次有意义的提交。
6. **回答必答题**：能用自己的话解释，才算真正掌握。

### 每天的固定时间块

| 时间 | 内容 | 产出 |
|---|---|---|
| 09:00–10:30 | 今日核心概念 | 一页笔记，不抄大段教程 |
| 10:45–12:00 | 最小示例 | 一个可运行 Demo |
| 14:00–18:00 | 主项目开发 | 功能、测试、接口文档 |
| 19:00–20:30 | 原理补课 | 回答“是什么、为什么、企业怎么用” |
| 20:30–21:30 | 复盘与提交 | README、问题清单、Git commit |

### 完成的统一定义（Definition of Done）

一个任务只有同时满足以下条件才可以打勾：

- [ ] 本地能从零按 README 启动
- [ ] 核心接口可以用 Swagger、curl 或前端页面演示
- [ ] 异常情况有明确错误，而不是静默失败
- [ ] 密钥不写死、不提交到 Git
- [ ] 至少有核心路径测试
- [ ] 当天有 Git 提交
- [ ] 能回答当天必答题

### 先不学什么

前 12 周暂不深挖 GAN、CNN、RNN、扩散模型、复杂数学推导、从零训练大模型。它们不是没用，而是对“尽快成为 AI 应用工程师”不是当前关键路径。

---

## 1. 最终能力与作品集

16 周结束时，你应当拥有 4 个可展示项目：

1. **AI Chat**：流式对话、会话管理、模型切换、鉴权、限流、日志。
2. **企业知识库 RAG**：文档解析、切块、向量检索、重排、引用、评测。
3. **业务 Agent + MCP**：工具调用、状态流转、审批确认、失败恢复、MCP Server。
4. **生产级综合项目**：Vue 前端 + FastAPI 后端 + PostgreSQL/Redis + Docker + 监控 + CI。

最终仓库建议：

```text
project-phoenix/
├── README.md
├── notes/
├── labs/
│   ├── python/
│   ├── fastapi/
│   ├── llm/
│   ├── rag/
│   ├── agent/
│   └── mcp/
├── projects/
│   ├── ai-chat/
│   ├── enterprise-rag/
│   ├── business-agent/
│   └── capstone/
├── interview/
└── weekly-reviews/
```

---

## 2. Java / Vue 经验迁移表

你不是从零开始。最有效的方式，是把新概念挂到已有知识上。

| Java / Spring | Python / FastAPI | 需要注意的差异 |
|---|---|---|
| Maven / Gradle | uv 或 pip + `pyproject.toml` | Python 依赖更灵活，也更容易环境漂移 |
| JDK 版本 | Python 解释器版本 | 项目必须固定兼容版本 |
| Spring Boot | FastAPI | FastAPI 更轻，需要自己做更多工程约束 |
| Controller | APIRouter | 路由层不要堆业务逻辑 |
| Service | service 模块 / class | Python 不强制分层，但企业项目仍应分层 |
| DTO / VO | Pydantic Model | 同时承担校验、序列化与文档生成 |
| `@Autowired` | `Depends` | 都是依赖注入，但生命周期和实现不同 |
| `@ConfigurationProperties` | pydantic-settings | 配置从环境变量读取 |
| JPA / MyBatis | SQLAlchemy | Session 生命周期和事务边界是重点 |
| `CompletableFuture` | `async` / `await` | 异步适合 I/O，不会让 CPU 计算自动变快 |
| JUnit | pytest | fixture、参数化测试非常实用 |
| Servlet Filter / Interceptor | Middleware / Dependency | 鉴权常用 dependency，横切逻辑常用 middleware |
| SSE | `StreamingResponse` | LLM 流式输出的基础 |
| Vue 调 REST API | Vue 调 FastAPI | 你原有前端经验几乎可以直接复用 |

---

# Phase 1：从 Python 工程到 AI Web 应用（Week 1–4）

## Week 1：第一个可用的 AI Chat

### 本周目标

- 建好稳定的 Python 工程环境
- 掌握 FastAPI 最小闭环
- 调通一个兼容 OpenAI 风格的模型 API
- 做出 Vue + FastAPI 流式聊天页面
- 建立“每天提交、每天复盘”的节奏

### Day 1：环境、Python 工程与 FastAPI

**为什么今天学这个**

AI 应用首先是软件系统。环境不稳定、依赖不可复现，后面的 RAG 和 Agent 都无法可靠开发。

**上午：环境**

- [ ] 安装 Python 3.11 或 3.12
- [ ] 理解系统 Python、conda 环境、`venv` 的区别
- [ ] 创建项目独立环境
- [ ] 学会 `pip list`、`pip freeze`、安装与卸载依赖
- [ ] 配置 `.gitignore`、`.env.example`

建议第一次亲手做：

```bash
conda create -n phoenix python=3.11
conda activate phoenix
python --version
python -m pip install fastapi uvicorn
```

之后逐渐迁移到 `pyproject.toml` 管理依赖，不把 `requirements.txt` 当成唯一方案。

**下午：FastAPI 最小闭环**

- [ ] `GET /health`
- [ ] `GET /hello?name=叶`
- [ ] `GET /users/{user_id}`
- [ ] `POST /chat`
- [ ] 用 Pydantic 定义请求和响应
- [ ] 在 `/docs` 中完成手工测试

目录：

```text
projects/ai-chat/backend/
├── app/
│   ├── __init__.py
│   └── main.py
├── tests/
├── .env.example
├── .gitignore
├── pyproject.toml
└── README.md
```

**晚上：只补够用理论**

- Python 为什么成为 AI 生态的主语言
- HTTP、REST、JSON、状态码
- ASGI 与 WSGI 只需要理解用途，不背实现

**今日必答**

1. conda 与 `venv` 分别解决什么问题？
2. Pydantic 和 Java DTO 的共同点与差异是什么？
3. FastAPI 的“快”可能指开发效率，也可能指运行性能，二者为什么不能混为一谈？

**验收**

```bash
curl http://localhost:8000/health
curl -X POST http://localhost:8000/chat \
  -H "Content-Type: application/json" \
  -d '{"message":"你好"}'
```

两个请求均成功，并能在 README 中由别人复现。

### Day 2：补齐 Python 核心语法

**今天只学工程中马上会用到的 Python。**

- [ ] 类型：`str`、`int`、`float`、`bool`、`None`
- [ ] 容器：`list`、`dict`、`tuple`、`set`
- [ ] 推导式、切片、解包
- [ ] 函数、默认参数、关键字参数
- [ ] `*args` 与 `**kwargs`
- [ ] 模块、包、导入
- [ ] 异常处理
- [ ] 类型标注与 `Optional`
- [ ] `dataclass` 与 Pydantic 的适用边界

**练习**

实现一个内存版会话服务：

```python
create_conversation()
add_message(conversation_id, role, content)
get_messages(conversation_id)
delete_conversation(conversation_id)
```

要求：

- [ ] 使用类型标注
- [ ] 找不到会话时抛出自定义异常
- [ ] 路由层不直接操作全局字典
- [ ] 至少写 5 个 pytest 测试

**今日必答**

1. Python 的可变对象为什么容易产生副作用？
2. `is` 与 `==` 有什么区别？
3. 为什么不能用可变对象作为函数默认参数？

### Day 3：类、分层与依赖注入

**Java 经验迁移日**

- [ ] 类、实例、类属性、实例属性
- [ ] `__init__`、`__repr__`
- [ ] 组合优先于继承
- [ ] `Protocol` 或 ABC 的基本用途
- [ ] FastAPI `Depends`
- [ ] Router → Service → Repository 分层

**开发任务**

- 把 Day 2 的会话逻辑改造成 `ConversationService`
- 定义 `LLMClient` 抽象
- 实现 `FakeLLMClient`，不调用真实模型也能测试
- 通过 `Depends` 注入 service

**目录升级**

```text
app/
├── main.py
├── api/routes/chat.py
├── core/config.py
├── schemas/chat.py
├── services/conversation_service.py
└── clients/llm_client.py
```

**今日必答**

1. Python 没有强制 `private`，企业代码如何维持边界？
2. 为什么路由函数不应该直接调用模型 SDK？
3. Fake Client 对自动化测试有什么价值？

### Day 4：调用真实 LLM API

- [ ] 用环境变量读取 API Key
- [ ] 创建统一 `LLMClient`
- [ ] 理解 system、user、assistant 消息
- [ ] 配置 timeout
- [ ] 捕获认证失败、限流、超时、服务异常
- [ ] 记录 token 用量（若供应商返回）
- [ ] 禁止日志打印密钥和完整敏感内容

**开发任务**

实现：

```text
POST /api/chat/completions
```

请求至少包含：

- `message`
- `conversation_id`
- `model`（服务端白名单）

响应至少包含：

- `answer`
- `conversation_id`
- `model`
- `usage`（可为空）
- `request_id`

**今日必答**

1. temperature 改变的是什么？为什么它不是“准确度旋钮”？
2. 为什么模型名称不能让前端随便传给供应商？
3. timeout、retry、fallback 各自解决什么问题？

### Day 5：流式响应与异步

**今天解决 AI 应用最明显的体验问题：等待。**

- [ ] 理解同步、异步、并发、并行
- [ ] 理解 I/O 密集与 CPU 密集
- [ ] 使用 `async` / `await`
- [ ] 用 SSE 或流式 HTTP 返回 token
- [ ] 前端逐段渲染内容
- [ ] 用户取消请求后停止后续处理

**开发任务**

- `POST /api/chat/stream`
- Vue 页面展示流式输出
- 发送中禁用重复提交
- 显示加载、失败、重试状态

**今日必答**

1. 为什么把函数写成 `async def` 不等于它自动变快？
2. 阻塞 SDK 放进异步接口会发生什么？
3. SSE 和 WebSocket 各适合什么场景？

### Day 6：把 Demo 改成项目

- [ ] 统一异常响应
- [ ] 配置 CORS
- [ ] 添加 request ID
- [ ] 结构化日志
- [ ] 基础限流
- [ ] 测试正常、超时、模型报错三条路径
- [ ] Dockerfile
- [ ] README：架构、启动、接口、截图、已知问题

**今日项目演示必须包含**

1. 新建会话。
2. 流式提问。
3. 连续追问保留上下文。
4. 模拟模型超时并展示友好错误。
5. 从零启动整个项目。

### Day 7：复盘，不增加新知识

- [ ] 删除无用代码与依赖
- [ ] 重画一次请求链路
- [ ] 补齐测试
- [ ] 录制 3～5 分钟演示
- [ ] 写 Week 1 复盘

复盘模板：

```markdown
# Week 1 Review

## 本周完成
## 最难的三个问题
## 我能独立解释的概念
## 仍依赖教程的部分
## 下周必须改进
## 项目链接与演示
```

**Week 1 验收线**

- [ ] 不看教程能创建 FastAPI 项目
- [ ] 能解释路由、Service、Pydantic、Depends
- [ ] 能调用真实模型并正确处理密钥
- [ ] 能完成一次流式对话
- [ ] 测试不少于 10 个

---

## Week 2：数据库、鉴权与生产级后端

**本周项目**：把 AI Chat 从内存 Demo 升级为多用户系统。

| 天 | 学习与开发任务 | 当日产物 |
|---|---|---|
| Day 1 | PostgreSQL、表设计、SQLAlchemy ORM、迁移 | user/conversation/message 三张表 |
| Day 2 | Session 生命周期、事务、Repository | 会话持久化，事务测试 |
| Day 3 | 注册登录、密码哈希、JWT | `/auth/register`、`/auth/login` |
| Day 4 | 权限边界、用户只能访问自己的会话 | 越权测试 |
| Day 5 | Redis、缓存、限流、会话热点数据 | Redis 接入与降级策略 |
| Day 6 | Docker Compose 编排 API、Postgres、Redis | 一条命令启动 |
| Day 7 | 压测、复盘、演示 | 性能基线报告 |

**本周必须回答**

1. ORM 解决了什么，又带来了什么问题？
2. JWT 为什么不适合存大量会话状态？
3. 缓存穿透、击穿、雪崩分别是什么？
4. 数据库事务边界为什么应放在业务用例附近？

**验收**

- [ ] 两个用户的数据严格隔离
- [ ] 重启服务后聊天记录仍存在
- [ ] Redis 不可用时核心聊天仍可运行
- [ ] 数据库结构通过迁移创建，不依赖手工 SQL

---

## Week 3：Prompt、结构化输出与可靠工具调用

**本周项目**：AI 工单助手。

| 天 | 学习与开发任务 | 当日产物 |
|---|---|---|
| Day 1 | Prompt 角色、约束、上下文、示例 | Prompt 模板与版本记录 |
| Day 2 | Pydantic 结构化输出 | 工单分类 JSON |
| Day 3 | Function/Tool Calling 原理 | 查询订单工具 |
| Day 4 | 参数校验、超时、幂等、防重复执行 | 安全工具执行器 |
| Day 5 | Prompt Injection 与数据边界 | 攻击用例集 |
| Day 6 | 小型评测集与回归测试 | 50 条分类评测 |
| Day 7 | 复盘与失败案例分析 | 错误分类报告 |

**关键认识**

Prompt 不是一句“聪明的话”，而是应用协议的一部分。它需要版本、测试、输入输出约束和回归评测。

**验收**

- [ ] 结构化输出解析失败可重试或降级
- [ ] 工具参数必须经过服务端校验
- [ ] 涉及写操作的工具不能只凭模型一句话直接执行
- [ ] 评测可以重复运行并生成结果

---

## Week 4：LLM 应用工程化

**本周项目**：完成 AI Chat v1.0。

| 天 | 学习与开发任务 | 当日产物 |
|---|---|---|
| Day 1 | 配置分环境、密钥管理、日志脱敏 | dev/test/prod 配置 |
| Day 2 | pytest、fixture、mock、集成测试 | 核心路径测试 |
| Day 3 | Docker 镜像、健康检查、优雅关闭 | 可部署镜像 |
| Day 4 | GitHub Actions：lint、test、build | CI 工作流 |
| Day 5 | 指标：延迟、错误率、token、成本 | 基础监控面板或日志报表 |
| Day 6 | 部署到一台测试服务器或云环境 | 在线 Demo |
| Day 7 | Phase 1 总复盘 | v1.0 Release |

**Phase 1 面试检查**

- [ ] Python 类型系统与 Java 泛型的主要差异
- [ ] FastAPI 请求从进入到返回经历了什么
- [ ] async 的适用边界
- [ ] 如何设计可靠的模型调用层
- [ ] 如何测试一个不稳定、收费且慢的外部模型

---

# Phase 2：RAG 企业知识库（Week 5–8）

## Week 5：Embedding 与向量检索

**本周项目**：从零实现一个小型语义搜索系统。

| 天 | 任务 | 产物 |
|---|---|---|
| Day 1 | 向量、点积、余弦相似度、归一化 | NumPy 相似度 Demo |
| Day 2 | Embedding 的输入、维度、批处理、成本 | 文本向量化脚本 |
| Day 3 | 关键词检索 vs 语义检索 | 对比实验 |
| Day 4 | 向量数据库基本概念、索引、metadata | Qdrant/pgvector 集合 |
| Day 5 | top-k、阈值、过滤条件 | 搜索 API |
| Day 6 | 构建 30 条查询的检索评测集 | Recall@k 报告 |
| Day 7 | 复盘 | 语义搜索 v0.1 |

**必须真正理解**

- Embedding 把什么信息编码进向量，不能编码什么？
- 相似不等于正确，检索相关不等于答案可信。
- 向量数据库不是 MySQL 的“升级版”，两者解决的问题不同。

## Week 6：文档解析、切块与索引管道

**本周项目**：支持上传 PDF、Markdown、TXT 的知识库。

| 天 | 任务 | 产物 |
|---|---|---|
| Day 1 | 文档加载、编码、基础清洗 | Loader 抽象 |
| Day 2 | 固定长度、递归、按标题切块 | 三种 Chunker |
| Day 3 | chunk size、overlap 对召回的影响 | 对照实验 |
| Day 4 | 文档、chunk、索引状态的数据模型 | ingestion 表结构 |
| Day 5 | 后台任务、失败重试、幂等 | 索引任务 |
| Day 6 | 增量更新、删除、重建索引 | 管理 API |
| Day 7 | 复盘 | 可观察的 ingestion pipeline |

**验收**

- [ ] 同一文档重复上传不会产生脏数据
- [ ] 能看到解析、切块、向量化、完成或失败状态
- [ ] 删除文档时数据库记录和向量数据一致
- [ ] 能比较至少三组切块参数

## Week 7：完整 RAG 链路

**本周项目**：有引用来源的知识库问答。

| 天 | 任务 | 产物 |
|---|---|---|
| Day 1 | Query → Retrieve → Context → Generate | 基础 RAG |
| Day 2 | Query Rewrite、多轮问题独立化 | 改写模块 |
| Day 3 | Hybrid Search：关键词 + 向量 | 混合检索 |
| Day 4 | Reranker 与候选集 | 重排实验 |
| Day 5 | 引用、页码、原文片段 | 可追溯回答 |
| Day 6 | 无答案拒答与置信控制 | 拒答策略 |
| Day 7 | 复盘 | enterprise-rag v0.5 |

**本周必答**

1. RAG 幻觉可能发生在哪些环节？
2. top-k 越大为什么不一定越好？
3. Query Rewrite 可能破坏什么？
4. 为什么引用功能不能只让模型“自己写出处”？

## Week 8：RAG 评测、权限与上线

| 天 | 任务 | 产物 |
|---|---|---|
| Day 1 | Ground Truth、检索与生成分开评测 | 评测集 v1 |
| Day 2 | Recall@k、MRR、答案相关性、忠实度 | 自动评测脚本 |
| Day 3 | 人工评审规则和误差分析 | 评审表 |
| Day 4 | 文档级、部门级权限过滤 | ACL 检索 |
| Day 5 | 缓存、批量 Embedding、成本优化 | 成本报告 |
| Day 6 | 部署与演示数据 | 在线 RAG |
| Day 7 | Phase 2 复盘 | v1.0 Release 与技术文章 |

**Phase 2 验收线**

- [ ] 上传、解析、索引、检索、问答、引用全链路
- [ ] 至少 100 条评测问题
- [ ] 权限过滤发生在检索阶段，而不是回答后遮盖
- [ ] 能根据评测结果解释一次真实优化

---

# Phase 3：Agent 与 MCP（Week 9–12）

## Week 9：Agent 基础——不要把循环包装成魔法

**本周项目**：只读业务助理。

| 天 | 任务 | 产物 |
|---|---|---|
| Day 1 | Agent loop：观察、决策、行动、结果 | 手写最小循环 |
| Day 2 | Tool schema 与工具选择 | 3 个只读工具 |
| Day 3 | 多步任务与上下文管理 | 任务轨迹 |
| Day 4 | 最大步数、超时、预算 | 终止策略 |
| Day 5 | 失败分类与重试 | 可恢复执行器 |
| Day 6 | Agent 轨迹测试 | 30 条任务评测 |
| Day 7 | 复盘 | business-agent v0.1 |

**警戒线**

能用固定工作流解决的，不要为了“高级”改成自由 Agent。越自由，越难测试、越难预测、越容易产生副作用。

## Week 10：可控工作流与 Human-in-the-loop

| 天 | 任务 | 产物 |
|---|---|---|
| Day 1 | 状态机、节点、边、条件分支 | 工作流图 |
| Day 2 | 持久化状态与断点恢复 | checkpoint |
| Day 3 | 人工确认节点 | 审批 UI |
| Day 4 | 幂等写操作与补偿 | 安全执行 |
| Day 5 | 并行节点与聚合 | 并行查询 |
| Day 6 | 失败恢复演练 | 故障报告 |
| Day 7 | 复盘 | 可恢复 Agent |

**必须实现的安全规则**

- 查询可以自动执行。
- 修改、发送、删除、付款等动作必须明确确认。
- 同一动作重试不能重复产生副作用。
- 工具返回内容也属于不可信输入。

## Week 11：MCP Server 与 Client

**本周项目**：给业务系统增加标准化 AI 接口。

| 天 | 任务 | 产物 |
|---|---|---|
| Day 1 | MCP Host、Client、Server；tools/resources/prompts | 架构笔记 |
| Day 2 | 构建本地 MCP Server | 2 tools + 1 resource |
| Day 3 | 参数 schema、错误返回、日志 | 稳定工具 |
| Day 4 | stdio 与 Streamable HTTP | 两种运行方式 |
| Day 5 | 鉴权、权限最小化、敏感数据 | 安全清单 |
| Day 6 | 接入一个 MCP Client 测试 | 演示录像 |
| Day 7 | 复盘 | MCP Server v1.0 |

**必须回答**

1. MCP 解决的是“模型连接外部系统”的什么标准化问题？
2. Tool、Resource、Prompt 的职责有什么区别？
3. MCP 不是 Agent；两者为什么经常一起出现？
4. 为什么暴露数据库万能 SQL 工具通常很危险？

## Week 12：多工具综合项目

**业务场景建议**

做一个“旅游/酒店业务 AI 助理”，利用你已有业务经验：

- 查询酒店与库存
- 查询订单状态
- 根据知识库回答规则问题
- 生成操作建议
- 创建变更申请，但必须人工确认后执行

| 天 | 任务 | 产物 |
|---|---|---|
| Day 1 | 需求、用例、风险、架构 | ADR 与架构图 |
| Day 2 | 只读工具与 RAG 接入 | 查询链路 |
| Day 3 | 写操作审批流程 | 申请/确认/执行 |
| Day 4 | 权限、审计、幂等 | 审计日志 |
| Day 5 | E2E 测试与对抗测试 | 测试报告 |
| Day 6 | 部署、演示、README | 在线 Demo |
| Day 7 | Phase 3 复盘 | business-agent v1.0 |

---

# Phase 4：原理、源码、综合项目与求职（Week 13–16）

## Week 13：机器学习与 Transformer——面试够用版

这周不是重新上四年数学课，而是把项目中已遇到的现象连接到底层原理。

| 天 | 主题 | 必须能解释 |
|---|---|---|
| Day 1 | 监督学习、损失函数、梯度下降 | 模型怎样从误差中更新参数 |
| Day 2 | 过拟合、正则化、训练/验证/测试 | 为什么训练集好不代表上线好 |
| Day 3 | 神经网络、激活函数、反向传播 | 非线性和链式法则的直觉 |
| Day 4 | Token、Embedding、位置编码 | 文本怎样进入模型 |
| Day 5 | Attention、Q/K/V、多头注意力 | 模型怎样动态聚合上下文 |
| Day 6 | Transformer、预训练、SFT、偏好优化 | 大模型大致怎样形成 |
| Day 7 | 手写一个极小 Attention Demo | 代码和面试笔记 |

**深度要求**

- 能画出 Transformer 数据流。
- 能解释，不要求手推所有公式。
- 能把 temperature、context window、embedding、RAG 与原理连接起来。
- 不宣称“大模型真正理解”或“只是概率鹦鹉”这类过度简化结论。

## Week 14：源码阅读与架构能力

选择 Dify、RAGFlow、LangChain/LangGraph 中两个，不追求把几十万行全部读完。

| 天 | 任务 | 产物 |
|---|---|---|
| Day 1 | 找入口、启动链路、目录职责 | 导航地图 |
| Day 2 | 跟踪一次 API 请求 | 时序图 |
| Day 3 | 跟踪一次模型调用 | 调用链 |
| Day 4 | 跟踪一次 RAG 或工作流 | 核心流程图 |
| Day 5 | 找插件/扩展点 | 扩展机制笔记 |
| Day 6 | 修改一个小功能或修一个问题 | Patch / PR |
| Day 7 | 输出源码分析文章 | 文章与演示 |

**源码阅读方法**

1. 先运行。
2. 从一个用户动作反向追踪。
3. 只看当前链路。
4. 记录关键对象和边界。
5. 用小改动验证理解。

## Week 15：综合毕业项目

**推荐题目**：企业 AI 知识与业务协作平台。

### 必须包含

- Vue 3 前端
- FastAPI API
- PostgreSQL 与 Redis
- 多模型适配层
- 流式聊天
- 企业知识库 RAG
- 引用与权限
- 至少 5 个业务工具
- 可恢复工作流
- 人工确认
- MCP Server
- 评测、日志、指标
- Docker Compose
- CI

### 7 天冲刺

| 天 | 任务 |
|---|---|
| Day 1 | 冻结范围、写 PRD、架构图、数据模型 |
| Day 2 | 用户、知识库、会话主链路 |
| Day 3 | RAG 与引用 |
| Day 4 | Agent、Tools、MCP |
| Day 5 | 权限、审计、评测 |
| Day 6 | 测试、部署、性能与故障演练 |
| Day 7 | README、演示视频、技术复盘 |

**毕业项目验收**

- [ ] 新人按 README 30 分钟内启动
- [ ] 有明确架构图和技术选型理由
- [ ] 有不少于 100 条 RAG 评测和 30 条 Agent 任务评测
- [ ] 能演示一次外部模型失败后的处理
- [ ] 能演示一次需要人工确认的高风险动作
- [ ] 所有敏感配置来自环境变量
- [ ] 核心功能有自动化测试

## Week 16：简历、面试与投递

| 天 | 任务 | 产物 |
|---|---|---|
| Day 1 | 整理 GitHub 首页与项目 README | 作品集主页 |
| Day 2 | AI 应用工程师简历 | 一页简历 |
| Day 3 | Python/FastAPI/数据库面试 | 题库与口述录像 |
| Day 4 | LLM/RAG/Agent/MCP 面试 | 题库与口述录像 |
| Day 5 | 系统设计：企业知识库/Agent | 两套设计答案 |
| Day 6 | 模拟面试、修补弱项 | 面试复盘 |
| Day 7 | 开始定向投递 | 岗位追踪表 |

### 项目描述不要这样写

> 使用 FastAPI、LangChain、Vue 开发 RAG 系统。

### 应当这样写

> 独立设计并实现多租户企业知识库问答系统，完成文档增量索引、混合检索、重排、来源引用与文档级权限过滤；建立 100 条离线评测集，基于失败案例迭代切块与检索策略；使用 FastAPI、PostgreSQL、Redis 和 Vue 3 完成部署、监控与自动化测试。

数字必须来自你的真实测试，不能编造“提升 80%”。

---

# 3. 每周固定交付物

每周日必须提交：

```text
weekly-reviews/week-XX.md
notes/week-XX-key-concepts.md
projects/<current-project>/README.md
projects/<current-project>/tests/
demo/week-XX.mp4 或可访问演示地址
```

### 每周评分表

| 维度 | 分值 | 判断标准 |
|---|---:|---|
| 可运行 | 25 | 从零可复现，核心链路稳定 |
| 工程质量 | 20 | 分层、配置、错误处理、日志 |
| 测试 | 15 | 核心正常和异常路径 |
| 原理理解 | 15 | 能回答是什么、为什么、怎么用 |
| 文档表达 | 15 | README、架构与取舍清楚 |
| 独立程度 | 10 | 能脱离逐行教程完成 |

- 80 分以上：进入下一周。
- 60～79 分：进入下一周，但安排半天补缺口。
- 60 分以下：不重学整周，只针对失败项重做 1～2 天。

---

# 4. 遇到问题时的学习顺序

```mermaid
flowchart TD
    A["先复现问题"] --> B["缩小到最小示例"]
    B --> C["读错误与官方文档"]
    C --> D["形成自己的原因假设"]
    D --> E["修改一个变量验证"]
    E --> F["写进问题笔记和测试"]
```

禁止一遇到报错就整段交给 AI 改完。可以使用 AI，但至少要追问：

1. 根因是什么？
2. 哪个最小改动能验证根因？
3. 如何写测试防止复发？
4. 这段答案中有哪些内容需要查官方文档确认？

---

# 5. 贯穿 16 周的面试题主线

## Python / FastAPI

- Python GIL 是什么？它不意味着什么？
- async 为什么适合模型 API 调用？
- Pydantic 在请求边界解决什么问题？
- 依赖注入如何帮助测试？
- 如何管理数据库 Session？

## LLM

- token、context window、temperature 分别是什么？
- structured output 和普通 JSON Prompt 的差异是什么？
- 为什么模型调用需要 timeout、retry 和可观测性？
- 如何避免 Prompt Injection 导致工具越权？

## RAG

- RAG 全链路有哪些阶段？
- chunk size 如何影响召回和上下文？
- Hybrid Search 与 Reranker 分别解决什么？
- 检索评测与生成评测为何要拆开？
- 多租户知识库怎样防止数据泄露？

## Agent / MCP

- Workflow 与 Agent 怎样选？
- 怎样避免写操作重复执行？
- Human-in-the-loop 应放在哪些节点？
- MCP 的 Host、Client、Server 是什么关系？
- Tools、Resources、Prompts 各自适合暴露什么？

## 系统设计

- 怎样设计一个支持十万文档的知识库？
- 模型供应商不可用时如何降级？
- 如何记录 token 成本并按用户限额？
- 如何追踪一次回答使用了哪些文档和工具？
- 如何让 AI 系统的错误可复现、可评测？

---

# 6. 今天就开始：Day 1 启动清单

不要再继续收集路线。现在执行：

- [ ] 创建 `project-phoenix` 仓库
- [ ] 创建 Python 3.11 独立环境
- [ ] 创建 `projects/ai-chat/backend`
- [ ] 安装 FastAPI、Uvicorn、pytest
- [ ] 完成 `/health`、`/hello`、`/chat`
- [ ] 用 Pydantic 定义 `ChatRequest` 和 `ChatResponse`
- [ ] 写 3 个最基础的接口测试
- [ ] 写 README 启动步骤
- [ ] 完成第一次 Git 提交：`feat: bootstrap fastapi ai chat`
- [ ] 回答 Day 1 三个必答题

今天的目标不是“学会 Python”，而是亲手建立第一个可持续迭代的 AI 后端。

---

# 7. 官方资料入口

优先使用官方文档解决具体问题，不按顺序通读全部页面：

- [Python 官方教程](https://docs.python.org/3/tutorial/)
- [FastAPI 官方教程](https://fastapi.tiangolo.com/tutorial/)
- [Pydantic 文档](https://docs.pydantic.dev/)
- [pytest 文档](https://docs.pytest.org/)
- [SQLAlchemy 文档](https://docs.sqlalchemy.org/)
- [OpenAI API 文档](https://platform.openai.com/docs/)
- [Model Context Protocol 文档](https://modelcontextprotocol.io/docs/getting-started/intro)
- [Docker 文档](https://docs.docker.com/)
- [PostgreSQL 文档](https://www.postgresql.org/docs/)
- [Redis 文档](https://redis.io/docs/latest/)

> 技术更新很快。涉及模型 API、SDK 方法、MCP 规范和框架版本时，以学习当天的官方文档为准；不要机械照抄旧视频代码。

---

# 8. 给自己的承诺

- 不用“还没学完理论”推迟项目。
- 不用“项目能跑”掩盖无法解释的代码。
- 不追逐每一个新框架。
- 不编造评测数据和项目指标。
- 每周交付，每周复盘，每四周发布一个可展示版本。
- 16 周后，不以“看过多少小时视频”衡量自己，而以“能独立设计、实现、测试、部署和讲清楚什么系统”衡量自己。

---

# 9. B 站视频与学习资料导航

> 本节解决“当天任务知道了，但不知道跟谁学”的问题。  
> 视频负责讲解和演示，官方文档负责校正版本，项目负责把知识变成能力。

## 9.1 使用规则

1. **一阶段只选一套主课**，不要把同类课程全部收藏。
2. **每天看视频不超过学习时间的 30%**，其余时间写代码。
3. 开 1.25～1.5 倍速；已经熟悉的编程基础直接跳过。
4. 不照抄老师的完整项目。看完一个知识点，关闭视频后在自己的项目里重写。
5. 视频代码与当前版本不一致时，以官方文档为准。
6. 标题包含“几天就业、唯一讲透、几百集全套”的课程不因为集数多就更适合你。

### 每节视频的正确看法

```text
看 20～40 分钟
    ↓
暂停视频
    ↓
不看老师代码，自己复现
    ↓
改一个需求或参数
    ↓
写进 Project Phoenix
    ↓
提交 Git
```

---

## 9.2 Week 1：Python 与 FastAPI

### Python 主课

[黑马程序员 Python 零基础全套教程（8 天）](https://www.bilibili.com/video/BV1qW4y1a7fU/)

这套课覆盖 Python 核心语法，适合建立完整目录感。但你有 Java 和前端基础，不需要从头逐集看完。

**只看这些主题：**

- Python 环境与解释器
- 变量和常见数据类型
- list、dict、tuple、set
- 函数和参数
- 模块与包
- 文件操作
- 异常
- 类、对象、继承
- 类型标注相关内容如果课程没有，改看官方文档

**直接跳过或快速扫过：**

- 大量变量、循环基础练习
- 猜数字等初学者小游戏
- 与当前 AI Chat 无关的综合案例
- 重复讲解的安装过程

**使用时间：** Day 1～Day 3，每天最多 2 小时。

**看完必须完成：**

- Day 2 的内存会话服务
- Day 3 的 `ConversationService`
- 5 个 pytest 测试

### Python 进阶选看

[黑马程序员 Python 高级语法、多任务与网络编程](https://www.bilibili.com/video/BV1Ex411x7Xn/)

不要现在看完 200 集。Week 1 只在遇到对应问题时查：

- 多任务、进程、线程：先建立概念
- 网络编程：理解即可
- 闭包、装饰器：FastAPI 项目遇到时再补

### FastAPI 主课

[FastAPI 框架快速学习](https://www.bilibili.com/video/BV1Ya4y1D7et/)

课程约 10 小时、38 个视频，包含框架介绍、HTTP、请求与响应等内容。

**Week 1 必看主题：**

- FastAPI 项目启动
- 路径参数、查询参数、请求体
- Pydantic 数据模型
- Response 与状态码
- APIRouter
- Depends
- 异常处理
- CORS

**Week 2 再看：**

- 数据库
- JWT 鉴权
- 中间件
- 项目结构

**看完必须完成：**

```text
GET  /health
GET  /hello
GET  /users/{id}
POST /chat
POST /chat/stream
```

### FastAPI 查漏选看

[2025 FastAPI 快速入门详细讲解](https://www.bilibili.com/video/BV1bxfVYzE5o/)

这套共 37 个视频，只用于主课没听懂时查漏，不要两套同时完整学习。

### Week 1 官方资料

- [Python 官方教程](https://docs.python.org/3/tutorial/)
- [FastAPI Tutorial](https://fastapi.tiangolo.com/tutorial/)
- [Pydantic Models](https://docs.pydantic.dev/latest/concepts/models/)
- [pytest Getting Started](https://docs.pytest.org/en/stable/getting-started.html)

---

## 9.3 Week 2～4：后端工程化与 LLM 应用

这一阶段 B 站没有必要再追一套“Python 全栈课”。学习材料按照问题拆开：

| 路线任务 | 首选资料 | 学习方法 |
|---|---|---|
| SQLAlchemy | [SQLAlchemy 官方 Tutorial](https://docs.sqlalchemy.org/en/20/tutorial/) | 跟着做 user、conversation、message 三张表 |
| pytest | [pytest 官方文档](https://docs.pytest.org/) | 每写一个接口补正常与异常测试 |
| Redis | B 站搜索“黑马程序员 Redis 入门” | 只学 String、过期、缓存、限流所需内容 |
| Docker | B 站搜索“黑马程序员 Docker 快速入门” | 目标是写 Dockerfile 与 Compose，不通看运维全集 |
| LLM API | 模型供应商当前官方文档 | 完成非流式、流式、结构化输出、工具调用 |

### AI 问答前端参考

[Vue 3 + DeepSeek 从 0 到 1 实现 AI 问答助手](https://www.bilibili.com/video/BV1gtPxesEFn/)

你已经有 Vue 开发经验，只看这些部分：

- 流式内容如何追加
- Markdown 渲染
- 会话 UI 状态
- 中断生成
- 错误和重新生成

不要照搬它的后端和密钥处理；API Key 必须放在你的 FastAPI 服务端。

### Week 3 Prompt 补充

[Datawhale 大模型入门课：大模型应用开发范式](https://www.bilibili.com/video/BV17T421k7vu/)

用它建立 Prompt、API 应用、RAG、Agent 的全局认识，不把它当成项目替代品。

---

## 9.4 Week 5～8：Embedding 与 RAG

### 主学习资料

优先使用 Datawhale 开源资料：

- [Datawhale LLM Cookbook](https://github.com/datawhalechina/llm-cookbook)
- [Datawhale 开源 AI 课程](https://www.datawhale.cn/learn)
- [Google Cloud：RAG 是什么](https://cloud.google.com/use-cases/retrieval-augmented-generation)

### B 站辅助课程

[2025 大模型应用：LLM + RAG + Agent + MCP](https://www.bilibili.com/video/BV1z8efziEze/)

**只选 RAG 相关章节：**

- 垂直领域数据为什么需要 RAG
- 向量知识库
- 文档加载与切块
- Embedding
- 相似度检索
- RAG 完整链路
- 检索优化

课程使用的框架 API 可能更新，因此：

- 原理可以跟视频学。
- 框架代码必须对照当前官方文档。
- Week 5 先用 Python 和向量库手写最小流程，再引入 LangChain。

### 这阶段禁止只做的事情

- 上传 PDF 后能问答，就宣布“RAG 项目完成”。
- 只会调用框架封装，不知道 chunk、embedding、top-k。
- 没有评测集，凭感觉说效果变好。
- 让模型凭空生成引用来源。

### 每周视频与项目对应

| 周 | 视频主题 | 看完立刻做 |
|---|---|---|
| Week 5 | Embedding、向量库、相似度 | NumPy 相似度 Demo + 搜索 API |
| Week 6 | Loader、Splitter、向量化 | PDF/MD/TXT ingestion pipeline |
| Week 7 | RAG、Hybrid Search、Rerank | 带引用的知识库问答 |
| Week 8 | RAG 优化与评测 | 100 条问题评测集 |

---

## 9.5 Week 9～12：Agent 与 MCP

### Agent 主课：Datawhale Hello-Agents

- [Hello-Agents 在线教程](https://datawhalechina.github.io/hello-agents/)
- [Hello-Agents GitHub 仓库](https://github.com/datawhalechina/hello-agents)
- [B 站：Datawhale Hello-Agents 教程介绍](https://www.bilibili.com/video/BV1uj7W6hESS/)

它的优点是开源、结构系统，适合把 Agent 从“框架调用”学到“原理与实践”。

**学习顺序：**

1. Agent 基本概念。
2. ReAct 等典型范式。
3. Memory 与工具使用。
4. 工作流和多 Agent。
5. 项目章节。

**不要一开始做：**

- 多 Agent 辩论。
- 自动写代码并运行任意 Shell。
- 给 Agent 不受限的数据库修改权限。
- 为了使用框架而使用框架。

### Agent 项目辅助视频

[Agent is all you need：动手学 Agent 应用开发](https://www.bilibili.com/video/BV1Vg4y1Z73Q/)

将其作为项目导览，不替代 Hello-Agents 的开源教程和自己的代码。

### LangGraph + MCP 实战选看

[LangGraph + Agent + MCP 智能秘书实战](https://www.bilibili.com/video/BV1rSawzzEPo/)

这套只有 17 节，包含：

- 智能秘书项目
- MCP 通信机制
- SSE / Streamable HTTP
- Agent 调用 MCP 工具
- 认证

适合 Week 10～11 看。视频中将旧版 SSE 作为 MCP 传输方式的内容用于理解历史即可；实际实现要检查学习当天的 MCP 规范。

### MCP 权威主资料

- [MCP 入门](https://modelcontextprotocol.io/docs/getting-started/intro)
- [MCP 架构](https://modelcontextprotocol.io/docs/learn/architecture)
- [MCP Server 概念](https://modelcontextprotocol.io/docs/learn/server-concepts)

MCP 更新快，主资料必须是官方文档，B 站视频只帮助理解。

---

## 9.6 Week 13：机器学习与 Transformer

### 机器学习主课：继续现有课程

[吴恩达 2022 机器学习课程（中英字幕）](https://www.bilibili.com/video/BV1pZ4y1v7Cf/)

你已经看过一部分，不要换课，也不用在前 12 周把 94～99 节全部看完。

**现在的安排：**

- Week 1～12：每天最多 60～90 分钟，慢慢推进。
- Week 13：集中补齐路线涉及的部分。

**必须学：**

- 监督学习
- 线性回归与逻辑回归
- 成本函数
- 梯度下降
- 过拟合、训练集/验证集/测试集
- 神经网络基础

**暂时选学：**

- 决策树
- 聚类
- 推荐系统
- 强化学习

### Transformer 主课：李沐《动手学深度学习》

- [《动手学深度学习》在线教材](https://zh.d2l.ai/)
- [课程代码与教材仓库](https://github.com/d2l-ai/d2l-zh)

只看以下主题：

1. 多层感知机和反向传播的直觉。
2. 词向量/Embedding。
3. 注意力机制。
4. Self-Attention 与 Multi-Head Attention。
5. Transformer。
6. BERT 作为扩展理解。

CNN、计算机视觉网络、目标检测等章节暂时跳过。

---

## 9.7 Week 14～16：源码、项目与面试

这三周不再看成套入门课，学习资料就是源码、Issue、官方文档和你的项目。

### 源码候选

- [Dify](https://github.com/langgenius/dify)
- [RAGFlow](https://github.com/infiniflow/ragflow)
- [LangChain](https://github.com/langchain-ai/langchain)
- [LangGraph](https://github.com/langchain-ai/langgraph)

不要四个都读。选择两个：

- 一个完整 AI 应用平台：Dify 或 RAGFlow。
- 一个开发框架：LangChain 或 LangGraph。

### 面试学习法

不用购买“AI 面试八股全集”。以自己的四个项目为核心，每道题都按以下结构回答：

```text
概念是什么
→ 为什么需要
→ 我在项目哪里用过
→ 当时有哪些方案
→ 为什么这样选
→ 发生过什么问题
→ 如何验证和改进
```

---

## 9.8 最简播放清单

如果上面的资料仍让你觉得多，只执行下面这张表：

| 时间 | 唯一主资料 | 目标 |
|---|---|---|
| Week 1 | 黑马 Python 选看 + FastAPI 系统课 | AI Chat 最小版 |
| Week 2～4 | FastAPI 官方文档 + 模型 API 官方文档 | AI Chat v1.0 |
| Week 5～8 | Datawhale LLM Cookbook + RAG 视频选看 | 企业知识库 |
| Week 9～12 | Datawhale Hello-Agents + MCP 官方文档 | Agent + MCP |
| Week 13 | 吴恩达选看 + 李沐 Attention/Transformer | 面试原理 |
| Week 14～16 | 两个开源项目源码 + 自己的项目 | 作品集与求职 |

### 你今天应该看什么

今天只打开两个视频：

1. [黑马 Python 8 天教程](https://www.bilibili.com/video/BV1qW4y1a7fU/)：找环境、容器、函数、异常、类相关章节。
2. [FastAPI 框架快速学习](https://www.bilibili.com/video/BV1Ya4y1D7et/)：看到能独立完成 GET、POST 和 Pydantic 请求模型为止。

最多看 3 小时。剩余时间完成 Day 1 的五个接口和测试，不能用“还没看完课程”作为不开工的理由。
