# 马健文 / Evans Owen

**Java 后端工程师** · Spring Boot · Spring AI · 支付 / 风控

我做 Java 服务。Agent 是接到已有接口上的：退款、对账、知识库问答，模型只决定要不要调工具。下面这些仓库记录接入时碰到的问题，以及为什么这样改。LangChain 那一套是对照用的 Python 实验，不是我的主栈。

*Java backend engineer. Agents sit on existing Spring services. The Python labs are there to compare, not as the production stack.*

## 最近在写 · 2026-12

客服说答得不对，或者第二句就不记得订单号，我写在 [第 09 篇](https://github.com/jianwen049-hub/spring-ai-lab/blob/main/docs/blog/09-bad-answers-and-memory.md)。先看这次请求里有没有检索结果、历史消息还在不在，最后才换模型。

想从头看我怎么接到退款接口上的，看 [第 08 篇](https://github.com/jianwen049-hub/spring-ai-lab/blob/main/docs/blog/08-how-i-wired-the-refund-assistant.md)。里面从一次普通调用讲到检索、退款工具和那几句固定问法。

退款还是在原来的 Java 服务里做。模型只能决定调不调 `refund_order`，真正扣款的代码没挪走。同一个订单号打两次，`IdempotentToolGuard` 会把第一次的结果再返回去，避免退两次。工具要是只给这一个 Spring 进程用，我就没再拆成 MCP。

提示词一改，线上很难看出是模型、检索还是提示词的问题。我留了几句固定的问法，放在 `EvalGate` 里，改完先跑一遍。这件事写在 [spring-ai-lab 第 05 篇](https://github.com/jianwen049-hub/spring-ai-lab/blob/main/docs/blog/05-tool-boundary-and-eval-gate.md)，和幂等检查在同一次 smoke 里。

还有一种情况：知识库里根本没有这段，模型还是回答得像内部规定。Java 里我改了 `RagAdvisor`，没查到就明确告诉它别编，见 [spring-ai-lab 第 06 篇](https://github.com/jianwen049-hub/spring-ai-lab/blob/main/docs/blog/06-empty-retrieval-on-java-side.md)。Python 那边的 [rag-agent-lab 第 05 篇](https://github.com/jianwen049-hub/rag-agent-lab/blob/main/docs/blog/05-hallucination-empty-retrieval.md) 更严，回答没带来源就直接丢掉，那个是用来对照的。向量库怎么选、LangChain 怎么串，看 rag-agent-lab 的第 03、04 篇就行。

## Featured Labs

| Repo | What |
|------|------|
| [spring-ai-lab](https://github.com/jianwen049-hub/spring-ai-lab) | 主线。Java 服务里的 ChatClient、Advisor、退款工具幂等、空检索拒答、固定问句 · The service-side lab |
| [rag-agent-lab](https://github.com/jianwen049-hub/rag-agent-lab) | 对照。同一类检索和幻觉问题用 LangChain 写了一遍，方便和 Java 实现对着看 · LangChain comparison lab |
| [ai-eval-lab](https://github.com/jianwen049-hub/ai-eval-lab) | AI 评测：golden sets、回归评测、badcase 收集 · Evals: golden sets, regression suites, and bad-case mining |
| [agent-observability](https://github.com/jianwen049-hub/agent-observability) | Agent 可观测性：traces/spans、脱敏、成本×延迟 · Observability: traces/spans, PII scrubbing, cost × latency |
| [llm-cost-latency](https://github.com/jianwen049-hub/llm-cost-latency) | LLM 成本与延迟：token 记账、缓存、路由、压缩 · Token accounting, caching, routing, and compression |
| [context-engineering](https://github.com/jianwen049-hub/context-engineering) | Context engineering：窗口预算、消息打包、记忆摘要 · Window budgeting, message packing, memory summarization |
| [hybrid-retrieval](https://github.com/jianwen049-hub/hybrid-retrieval) | 混合检索：稀疏 + 稠密 + RRF/线性融合重排 · Hybrid retrieval: sparse + dense + RRF/linear fusion |
| [multi-agent-orchestration](https://github.com/jianwen049-hub/multi-agent-orchestration) | 多 Agent 编排：planner/worker/critic、总线、黑板、重试 · Multi-agent orchestration: roles, bus, blackboard, retry |
| [mcp-lab](https://github.com/jianwen049-hub/mcp-lab) | MCP：Tools/Resources、传输、权限边界与失败演练 · Model Context Protocol lab |
| [ai-stack-landscape](https://github.com/jianwen049-hub/ai-stack-landscape) | AI 技术栈全景对比：框架/Agent/检索/MCP/服务观测成本 · Stack landscape & trade-offs |

## Stack

按问题分层，记录我实际在用的东西：什么时候选它、代价是什么、想深挖去哪个 lab。不是清单，是踩过坑之后的取舍笔记。

### Application Frameworks · 应用框架

- **Spring AI** — 服务是 Boot 我就用这个。Boot 3 配 1.1，Boot 4 才用 2.x。怎么选写在 [第 07 篇](https://github.com/jianwen049-hub/spring-ai-lab/blob/main/docs/blog/07-java-stack-choice.md)
- **LangChain4j** — Java 里另一个能用的。这边已经是 Boot，就没再加进来
- **LangChain / LangGraph** — Python 那边的对照，不放进 Java 服务 → [rag-agent-lab](https://github.com/jianwen049-hub/rag-agent-lab)
- **Bare SDK** — demo 一过、框架抽象开始挡路，就退回裸调用：可控、可调试，代价是 retry、结构化输出这些都得自己造一遍 → 对照实现见 [rag-agent-lab](https://github.com/jianwen049-hub/rag-agent-lab)

### Retrieval · 检索

- **RAG** — 制度问答接在现有查询旁边。难的是切块、过滤和没查到时不许编，不是把向量库依赖加进 pom → [spring-ai-lab](https://github.com/jianwen049-hub/spring-ai-lab) 的 `RagAdvisor`，切块和 Chroma 的对照在 [rag-agent-lab](https://github.com/jianwen049-hub/rag-agent-lab)
- **Hybrid（sparse + dense + RRF）** — 术语/关键词靠 sparse、语义靠 dense，RRF 融合几乎白拿一段精度；代价是两路索引都要养 → [hybrid-retrieval](https://github.com/jianwen049-hub/hybrid-retrieval)
- **Chroma / FAISS / pgvector** — 库已经是 PostgreSQL，文档又不多，我就用 pgvector。这个 Java 仓库里的检索只是内存里按词打分，不是这三样。怎么区分写在 [第 07 篇](https://github.com/jianwen049-hub/spring-ai-lab/blob/main/docs/blog/07-java-stack-choice.md)

### Agents & Tools · 智能体与工具

- **Tool-calling** — 退款这种动作让模型选工具、Java 来执行。时间花在参数 schema 和失败重试，不花在把 HTTP 客户端换一种写法 → [spring-ai-lab](https://github.com/jianwen049-hub/spring-ai-lab)
- **Multi-agent（planner / worker / critic）** — 单 Agent 提示词堆不动时才上多角色编排；收益是职责隔离，代价是延迟 ×N、调试面变宽 → [multi-agent-orchestration](https://github.com/jianwen049-hub/multi-agent-orchestration)
- **MCP vs OpenAI tools** — 工具要跨模型、跨应用复用就选 MCP，锁单一供应商图省事就选 OpenAI tools；MCP 的传输、权限边界和失败模式值得单独演练一遍 → [mcp-lab](https://github.com/jianwen049-hub/mcp-lab)

### Evals & Observability · 评测与可观测性

- **Golden sets / 回归评测** — 没有 golden set 之前，一切"变好了"都只是感觉；维护成本持续存在，但不付这个钱就没有迭代资格 → [ai-eval-lab](https://github.com/jianwen049-hub/ai-eval-lab)
- **Traces / Spans** — Agent 出了问题不看 trace 等于盲调；把一次请求拆成 span，才分得清是检索烂还是提示词烂 → [agent-observability](https://github.com/jianwen049-hub/agent-observability)
- **Cost × Latency** — token 记账、缓存、模型路由三件事一起做，才谈得上"这个功能能不能上线"；只压延迟，常常把成本压没了 → [llm-cost-latency](https://github.com/jianwen049-hub/llm-cost-latency)

### Context & Serving · 上下文与服务化

- **窗口预算 / 消息打包 / 记忆摘要** — 上下文不是塞得越多越好：预算化 + 打包策略 + 滚动摘要，是长会话不崩的前提 → [context-engineering](https://github.com/jianwen049-hub/context-engineering)
- **Streaming / SSE** — 生成式接口的默认形态，首 token 体感延迟决定产品生死；Java 侧 SSE 管道的坑记在 → [spring-ai-lab](https://github.com/jianwen049-hub/spring-ai-lab)

### Languages / Runtime · 语言与运行时

- **Java / Spring Boot** — 我每天写的。退款工具、幂等、SSE、空检索拒答都落在这里。
- **Python** — 只用来对照。同一条拒答规则在 `grounding.py` 里能离线断言，方便和 Java 的 Advisor 对行为，不负责线上请求。

完整的选型对比矩阵（框架 / Agent / 检索 / MCP / 观测成本）另开一仓慢慢养：**[ai-stack-landscape](https://github.com/jianwen049-hub/ai-stack-landscape)**。

扫一眼就够的话：`Java` / `Spring Boot` · `Spring AI` · `RAG` · `Tool-calling` · `MCP` · `Evals` · `SSE` · `Chroma` / `pgvector` · `LangChain`（对照）

---
从这里看起 → **[spring-ai-lab](https://github.com/jianwen049-hub/spring-ai-lab)**。Python 的 rag-agent-lab 只在要和 LangChain 的写法对照时再打开。
