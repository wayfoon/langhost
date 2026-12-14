<h1 align="center">langhost</h1>

<p align="center">  
  **开源、自托管的 LangGraph Agent Server。**  
  
  生产级 Postgres + Redis 持久化，沿用官方 SDK 与 Studio，业务代码零改动。  
</p>

> 英文原版 → [README.md](README.md)；版本兼容矩阵 → [docs/compatibility.md](docs/compatibility.md)。

---

## 一、一句话定位

langhost 让你在**自己的 Postgres + Redis** 上，以 **MIT 许可**运行官方 LangGraph Agent Server：保留官方 HTTP API、SDK、Studio 以及 MCP / A2A / Generative UI / webhooks，只把**闭源的持久化运行时**替换为开源实现 `langgraph-runtime-pg`。

**核心判断**：它不是另一个 Agent 框架，也不是 API 的复刻，而是「官方 Agent Server + 开源持久化后端」的拼装层。已有 LangGraph 项目保留 `langgraph.json` 与图代码，`uv add langhost` 后用 `langhost serve` 启动即可。

## 二、为什么需要它

官方 `langgraph dev` 只适合本地内存开发；LangSmith Deployments 的托管/自托管方案需要许可密钥；Aegra 用自研 FastAPI 重实现了服务层。langhost 选择第三条路：**API 层不动，只换运行时**。

| 维度           | `langgraph dev`  | LangSmith Deployments | Aegra             | **langhost**                       |
| :----------- | :--------------- | :-------------------- | :---------------- | :--------------------------------- |
| 适用场景         | 本地快速迭代           | 托管云 / 商业自托管           | 开放 FastAPI 栈自托管   | 官方 Agent Server 自托管                |
| 持久化后端        | 内存 + 本地磁盘        | Postgres + Redis      | Postgres + Redis  | Postgres + Redis                   |
| 持久化运行时       | 闭源（Elastic-2.0）  | 闭源商业授权                | 开源（Apache-2.0）    | **开源（MIT，`langgraph-runtime-pg`）** |
| HTTP / API 栈 | 官方 Agent Server  | 官方 Agent Server       | 自研 FastAPI        | 官方 Agent Server                    |
| 官方协议与扩展      | 完整               | 完整                    | 核心协议，MCP / A2A 待补 | **完整继承（MCP、A2A、生成式 UI、webhooks）**  |
| 配置文件         | `langgraph.json` | `langgraph.json`      | `aegra.json`      | `langgraph.json`                   |
| 项目许可         | Elastic-2.0（运行时） | 专有 / 商业               | Apache-2.0        | **MIT**                            |
| 自托管许可密钥      | 不需要（仅开发）         | 需要                    | 无需                | **无需**                             |

## 三、整体架构

```text
  Studio / SDK / Chat UI / MCP / A2A / AG-UI
                    │
                    ▼
             langhost serve          ← CLI 封装层（MIT）
                    │
                    ▼
             langgraph-api           ← 官方 Agent Server（原样运行）
                    │
                    ▼
        langgraph-runtime-pg         ← 开源持久化运行时（MIT）
                    │
            ┌───────┴───────┐
            ▼               ▼
        Postgres          Redis
    （业务状态/队列）   （事件扇出/唤醒/心跳）
```

关键约束：**不做 API 分叉，不引入第二套协议**。客户端始终对接官方 Agent Server，兼容面由上游决定，langhost 只负责把 `LANGGRAPH_RUNTIME_EDITION` 设为 `pg`，并把 ASGI 入口指向自己的 server 模块。

## 四、两个可发布包及源码职责

| 包                      | 版本             | 作用                                             |
| :--------------------- | :------------- | :--------------------------------------------- |
| `langhost`             | `0.11.1.post1` | 命令行入口 `langhost serve`，官方 CLI 的薄封装             |
| `langgraph-runtime-pg` | `0.11.1.post1` | 核心骨架：Postgres + Redis 运行时，提供状态存储、任务队列、事件流、定时任务 |

### 4.1 `libs/langhost`（CLI 层）

| 文件                   | 职责                                                                                                                                                                                             |
| :------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `cli.py`             | Click 命令 `serve`；校验参数互斥；加载 `.env`；强制 `LANGGRAPH_RUNTIME_EDITION=pg`；解析 `langgraph.json`；改写官方欢迎横幅；把 uvicorn 启动目标从 `langgraph_api.server:app` 换为 `langhost.server:app`；透传数据库 / Redis URI 与各类上游参数 |
| `server.py`          | ASGI 入口：先打生命周期兼容补丁，再导入官方 `langgraph_api.server.app`                                                                                                                                            |
| `lifespan_compat.py` | 让 `EnsureStoreAccessible` 中间件跳过 ASGI `lifespan` 阶段，避免与自定义 app 的启动顺序冲突                                                                                                                          |

默认端口 **31296**，默认配置 `langgraph.json`，默认绑定 `127.0.0.1`。CLI 明确拒绝带 `node_version` 的配置（不支持 JS 图）。

### 4.2 `libs/langgraph-runtime-pg`（运行时层）

| 模块                                          | 职责                                                                                                                                                |
| :------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------ |
| `database.py`                               | SQLAlchemy 异步引擎与会话工厂；URI 归一化（asyncpg / psycopg）；libpq `sslmode` 转 asyncpg SSL 参数；连接池启停；事务连接封装（提交后 / 回滚后回调）；原子重试计数器；自动迁移开关                         |
| `ops.py`                                    | **最核心（约 4000 行）**。按 SQL 原生实现 `Assistants`、`Threads`（含 `State` / `Stream` 子类）、`Runs`（含 `Stream`）、`Crons` 全部数据操作；元数据 JSONB 过滤、排序分页、鉴权事件钩子；任务领取与状态推进 |
| `queue.py`                                  | 后台任务调度循环：按 `N_JOBS_PER_WORKER` 并发领取待执行 run，派发到 worker；可选独立事件循环隔离；webhook 回调；队列统计与僵死任务清扫；优雅关停宽限期 5 秒                                               |
| `redis_stream.py`                           | Redis Streams + Pub/Sub：运行级事件扇出（`lg:run-fanout:*`）、线程级扇出（`lg:thread-fanout:*`）、可重放流（`lg:run-stream:*`）、队列唤醒频道、运行心跳与线程去重、断线重连背压                    |
| `checkpoint.py`                             | 基于 `langgraph-checkpoint-postgres` 的 `AsyncPostgresSaver` 工厂，独占 psycopg 自动提交连接池（建索引需要 `CREATE INDEX CONCURRENTLY`）                                |
| `store.py`                                  | `AsyncPostgresStore` 工厂与 TTL 清扫；测试用轻量 `PgStore`                                                                                                   |
| `models.py`                                 | SQLAlchemy ORM：`assistants`、`assistant_versions`、`threads`、`runs`、`crons`、`store_items`、`retry_counters`                                          |
| `lifespan.py`                               | Starlette 生命周期：启动 HTTP 客户端、数据库连接池、checkpointer、UI 打包器、图加载、队列任务、cron 调度器；逆序容错关停                                                                    |
| `migrate.py`                                | Alembic 命令行 `langgraph-runtime-pg-migrate`（upgrade / stamp / current / history / downgrade）                                                       |
| `migrations/versions/001_initial_schema.py` | 初始表结构与索引（含 JSONB GIN 索引、每线程仅一条 running run 的部分唯一索引）                                                                                               |
| `retry.py`                                  | 与官方 inmem 运行时对齐的可重试异常与装饰器（最多 3 次）                                                                                                                 |
| `routes.py` / `metrics.py`                  | 预留桩，当前返回空列表 / 空字典                                                                                                                                 |

## 五、核心机制

### 5.1 任务领取与多副本安全

`Runs.next()` 用 `SELECT ... FOR UPDATE SKIP LOCKED` 从 `runs` 表原子领取 `pending` 任务，天然支持多 uvicorn worker / 多副本并发而不重复消费。新 run 提交后通过 Redis Pub/Sub 广播 `langgraph:run_queue` 唤醒所有副本，队列循环用「代数计数器 + Event」避免丢唤醒。

### 5.2 心跳与故障回收

执行中的 run 周期性地在 Redis 写 `lg:run-heartbeat:<run_id>`（键 TTL 约为心跳间隔的 2 倍）。`Runs.sweep()` 定期扫描 `running` 状态但心跳已过期的 run，按 `retry_counters` 计数重新入队（默认最多重试 3 次），并顺带把孤立 busy 线程置空。worker 崩溃或网络分区后任务可被重新认领。

### 5.3 事件流与断线续传

运行事件经 Redis Pub/Sub 扇出到各副本的本地队列，可重放事件另写 Redis Stream。SSE 订阅支持 `since` 游标恢复，并对消息 ID 去重、按 `ms-seq` 排序，解决「晚到的观察者」与重连后的缺口、重复、乱序问题。取消指令走独立的 control 通道，可跨副本在订阅建立前下发。

### 5.4 状态与鉴权

线程状态来自 `AsyncPostgresSaver` 的 checkpoint，业务元数据落在 `threads` / `runs` 等表。所有操作经 `Authenticated.handle_event()` 接入官方 `langgraph_sdk.Auth` 的自定义鉴权钩子；元数据过滤优先下推为 JSONB `@>` 查询，复杂 `$or` / `$and` 等操作符回退到 Python 侧过滤。

### 5.5 数据库迁移

Schema 由 Alembic 管理。开发环境默认自动升级到 head；生产建议部署前单独执行迁移并关闭自动迁移：

```bash
export DATABASE_URI=postgresql+asyncpg://postgres:postgres@localhost:5432/langgraph
uv run langgraph-runtime-pg-migrate upgrade
uv run langgraph-runtime-pg-migrate current
```

关闭自动迁移：`LG_RUNTIME_PG_AUTO_MIGRATE=false`。

## 六、版本兼容矩阵（实测组合）

版本强绑定，不可随意升级。当前 CI 环境：Python 3.11、Postgres 16、Redis 7。

| 组件                              | 测试版本               | 角色                          |
| :------------------------------ | :----------------- | :-------------------------- |
| `langhost`                      | `0.11.1.post1`     | CLI                         |
| `langgraph-runtime-pg`          | `0.11.1.post1`     | Postgres + Redis 运行时        |
| `langgraph-api`                 | `0.11.1`           | Agent Server（精确依赖）          |
| `langgraph-sdk`                 | `0.4.4`            | Python 客户端与上游集成套件           |
| `langgraph`                     | `1.2.11`           | 图执行                         |
| `langgraph-checkpoint`          | `4.1.1`            | checkpoint 接口               |
| `langgraph-checkpoint-postgres` | `3.1.0`            | Postgres checkpointer（精确依赖） |
| `langchain-core` / `langchain`  | `1.6.1` / `1.3.18` | 消息接口 / 上游集成图依赖              |
| `deepagents`                    | `0.7.11`           | 上游嵌套 Agent 测试夹具             |

协议覆盖：SDK `runs.stream(version="v2")`（含 `stream_subgraphs`）、线程事件命令 `run.start` / `input.respond`、线程 SSE `values` / `messages` / `tools` / `lifecycle`、`since` 断线续传、远程工具与子图、WebSocket 中断恢复，均在 CI 中针对 Postgres + Redis 实测。完整边界见 → [docs/compatibility.md](docs/compatibility.md)。

## 七、快速开始

**前置条件**：Python 3.11+ → uv → Docker（仅本地没有 Postgres / Redis 时需要）。

### 步骤 1：创建 LangGraph 项目

```bash
uvx --from langgraph-cli@latest langgraph new
cd <your-project>
uv sync
```

已有 LangGraph 项目可跳过。

### 步骤 2：安装 langhost

```bash
uv add langhost
```

会自动带入 `langgraph-runtime-pg`。

### 步骤 3：启动依赖服务

```bash
docker compose -f https://github.com/langhost/langhost.git#main:docker-compose.yml up -d
```

### 步骤 4：配置 `.env`

```bash
DATABASE_URI=postgresql+asyncpg://postgres:postgres@localhost:5432/langgraph?sslmode=disable
REDIS_URI=redis://localhost:6379/0
```

### 步骤 5：启动服务

```bash
# 开发：热重载
uv run langhost serve --reload

# 生产：多进程
uv run langhost serve --host 0.0.0.0 --workers 4
```

启动横幅会打印以下地址：API `http://127.0.0.1:31296`、Studio（带 `baseUrl`）、API 文档 `/docs`、Agent Chat UI。Safari 访问本地 Studio 常被拦截，可加 `--tunnel`。

### 步骤 6：像调用官方 Agent Server 一样调用

```python
from langgraph_sdk import get_client
import asyncio

client = get_client(url="http://127.0.0.1:31296")

async def main():
    async for chunk in client.runs.stream(
        None,  # 无 thread 运行
        "agent",  # langgraph.json 中的图名
        input={"messages": [{"role": "human", "content": "What is LangGraph?"}]},
    ):
        print(chunk.event, chunk.data)

asyncio.run(main())
```

## 八、配置参考

| 变量                                        | 默认值             | 说明                                               |
| :---------------------------------------- | :-------------- | :----------------------------------------------- |
| `LANGGRAPH_RUNTIME_EDITION`               | CLI 强制设为 `pg`   | 选择开源运行时                                          |
| `DATABASE_URI`                            | 无（**必需**）       | 支持 `postgresql+asyncpg://` / `postgresql://` 等前缀 |
| `REDIS_URI`                               | 无（**必需**）       | Redis 连接串                                        |
| `LG_RUNTIME_PG_AUTO_MIGRATE`              | `true`          | 启动时自动执行 Alembic 迁移；生产建议 `false`                  |
| `PG_POOL_SIZE` / `PG_MAX_OVERFLOW`        | `20` / `20`     | SQLAlchemy 连接池大小与溢出上限                            |
| `REDIS_MAX_CONNECTIONS`                   | `64`            | redis-py 连接池上限（最小 8）                             |
| `LG_BG_JOB_HEARTBEAT`                     | 跟随上游配置，兜底 120 秒 | run 心跳间隔（最小 1 秒）                                 |
| `N_JOBS_PER_WORKER`                       | 上游默认 1          | 每进程并发后台任务数                                       |
| `MOUNT_PREFIX` / `LANGGRAPH_MOUNT_PREFIX` | 空               | 反代挂载前缀，影响横幅 URL                                  |
| `LG_RUNTIME_PG_TEST`                      | 空               | 测试模式，跳过图存在性校验                                    |

`langhost serve` 主要选项：`--host` / `--port` / `--config` / `--env-file` / `--database-uri` / `--redis-uri` / `--reload` / `--workers` / `--n-jobs-per-worker` / `--tunnel` / `--studio-url` / `--ssl-certfile` + `--ssl-keyfile` / `--debug-port` / `--allow-blocking` 等。互斥约束：`--reload` 不能与 `--workers > 1` 同用；TLS 两个证书参数须成对；`--tunnel` 不能与 TLS 同用；`--wait-for-client` 需配合 `--debug-port`。

## 九、开发、测试与 CI

```bash
git clone https://github.com/langhost/langhost.git
cd langhost
uv sync --group dev
cp .env.example .env
docker compose up -d
./scripts/test.sh
```

`scripts/test.sh` 分阶段执行：Compose 起基础设施 → 稀疏检出上游 SDK → 单元 / 队列测试 → 启动 API Server → 自有 E2E → 上游 SDK 集成测试 → 清理；整体墙钟超时默认 300 秒。单元 / 队列测试必须在 API Server 之前跑，否则双方对同一库的连接会让 `TRUNCATE` 死锁。CI 通过 `scripts/check_versions.py` 校验兼容矩阵与 `uv.lock` 一致。


## 十、已知边界与风险（上线前必读）

| 项 | 说明 | 建议 |
|:--|:--|:--|
| 上游许可 | 本项目为 MIT，但 `langgraph-api` 本体仍为 **Elastic License 2.0**；本项目替换的是闭源运行时，不改变 API 包许可 | 商用 / 对外提供服务前由法务确认 ELv2 约束 |
| 版本耦合 | `langgraph-api==0.11.1` 为精确依赖，内部运行时接口可能随版本破坏性变化 | 升级须在独立分支按官方升级策略全量回归，不要放宽约束「先装上再说」 |
| JS 图不支持 | CLI 直接拒绝含 `node_version` 的配置 | 仅使用 Python 图 |
| 协议验证范围 | MCP、A2A、Studio、第三方 UI 属继承上游能力，矩阵未做专门 E2E | 依赖这些能力时自行补集成测试 |
| 续传边界 | `since` 游标测试只覆盖短时断连、历史仍在的情况；不覆盖历史过期、Redis / Server 重启、故障切换、跨 worker 切换 | 关键业务不要假设事件可无限期重放 |
| Thread TTL | `sweep_ttl()` 当前为空实现，返回 `(0, 0)` | 不要依赖线程 TTL 自动清理 |
| 指标与内部路由 | `metrics.py`、`routes.py`、`pool_stats()` 均为桩实现 | 监控需自建，别指望现成指标 |
| 未实装能力 | `keep_latest` 修剪策略在 checkpointer 不支持时返回 422 | 使用前先验证目标环境 |

## 十一、许可证

[MIT](LICENSE) © Mohankumar Ramachandran。运行时与 CLI 均可审计、可修改、可自托管。上游 `langgraph-api` 的许可见其自身声明（Elastic License 2.0），两者需分别评估。

## 十二、仓库结构

```text
libs/langhost/                 # CLI：langhost serve
libs/langgraph-runtime-pg/     # 开源 Postgres + Redis 运行时（核心）
docs/compatibility.md          # 版本与协议兼容矩阵
docs/demo/                     # 交互式快速演示
docker-compose.yml             # 本地 Postgres 16 + Redis 7
scripts/test.sh                # 本地全链路 E2E 入口
scripts/check_versions.py      # 兼容矩阵与锁文件一致性校验
```

## 十三、联系

联系方式：wayfoon
