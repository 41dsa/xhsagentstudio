# Phase 1：基础工程

| 项目 | 内容 |
|---|---|
| 开发顺序 | 第 1 位（图片推荐顺序 1） |
| 阶段目标 | 搭建 React + FastAPI + PostgreSQL + Docker 的可运行工程骨架，建立统一响应、异常、日志、迁移与基础布局，为后续业务模块提供稳定底座 |
| 前置依赖 | 无 |
| 对应文档 | 技术设计 §1、§2、§3、§5.1、§10、§11 Phase 1；PRD §6、§9、§11 |
| 任务总数 | 45 项 |
| 状态汇总 | 已开发 0 项，未开发 45 项，完成率 0% |
| 阶段状态 | ⬜ 未开发 |

## 阶段验收标准（来自技术设计）

- [ ] 前端正常启动。
- [ ] 后端正常启动。
- [ ] 数据库连接正常。
- [ ] 能够完成一次数据库增删改查。
- [ ] Docker 环境可运行。

---

## A. 工程与仓库初始化

| ID | 任务 | 详细说明 | 交付物 / 验收点 | 依赖 | 状态 |
|---|---|---|---|---|---|
| P1-01 | 初始化 Monorepo 目录结构 | 按技术设计第二章创建 `frontend/`、`backend/`、`rpa/`、`storage/`、`docs/` 及各自子目录，保持与文档结构一致 | 目录树可在仓库中查看，路径命名与文档一致 | 无 | ⬜ 未开发 |
| P1-02 | 配置 `.gitignore` | 忽略 Python `__pycache__`、`.venv`、`.env`、Node `node_modules`、`dist`、`.DS_Store`、`storage` 生成文件、`rpa` 运行态任务文件与日志 | `git status` 不出现环境与运行产物 | P1-01 | ⬜ 未开发 |
| P1-03 | 根 README 骨架 | 编写项目简介、技术栈、目录说明、服务端口、启动方式占位 | README 可指导新成员理解仓库结构 | P1-01 | ⬜ 未开发 |
| P1-04 | 初始化 `docs/` 文档目录 | 建立 `API_SPEC.md`、`DIFY_WORKFLOWS.md`、`RPA_PROTOCOL.md`、`DB_SCHEMA.md` 占位文件，后续阶段逐步补全 | 4 个文档文件存在并有目录结构 | P1-01 | ⬜ 未开发 |

## B. 后端基础工程（FastAPI）

| ID | 任务 | 详细说明 | 交付物 / 验收点 | 依赖 | 状态 |
|---|---|---|---|---|---|
| P1-05 | 创建 FastAPI 项目骨架 | 建立 `app/main.py`、`app/api/v1/`、`app/core/`、`app/db/`、`app/models/`、`app/schemas/`、`app/services/`、`app/utils/`，使用应用工厂模式 | `uvicorn app.main:app` 可启动，`/docs` 可访问 | P1-01 | ⬜ 未开发 |
| P1-06 | 编写 `requirements.txt` | 固定版本：fastapi、uvicorn、SQLAlchemy、alembic、psycopg、pydantic-settings、httpx、pytest、pytest-asyncio 等基础依赖 | 全新虚拟环境可一次安装成功 | P1-05 | ⬜ 未开发 |
| P1-07 | 配置本地启动方式 | 提供 `.venv` 使用说明及 `run.sh` 或 Makefile，统一开发启动命令 | 一条命令启动后端开发服务 | P1-06 | ⬜ 未开发 |
| P1-08 | 实现 Settings 配置模块 | 使用 pydantic-settings 读取环境变量：数据库连接、Dify Base URL、5 个工作流 API Key、storage 路径、CORS 白名单、日志级别；提供单例 | 配置集中读取，代码中无硬编码地址与密钥 | P1-05 | ⬜ 未开发 |
| P1-09 | 编写 `.env.example` | 覆盖全部环境变量并附注释说明，Dify Key 留空；明确 `.env` 不入库 | 新环境复制后可直接启动 | P1-08 | ⬜ 未开发 |
| P1-10 | 数据库连接与会话管理 | 配置 SQLAlchemy Engine（含连接池、`pool_pre_ping`）、SessionLocal、FastAPI `get_db` 依赖 | 启动时能成功连接 PostgreSQL，会话可正常关闭 | P1-08 | ⬜ 未开发 |
| P1-11 | 初始化 Alembic | 创建 `alembic.ini`、`alembic/env.py`，从 Settings 读取数据库地址，配置 models 自动发现 | `alembic revision --autogenerate` 可执行 | P1-10 | ⬜ 未开发 |
| P1-12 | 统一成功响应结构 | 定义 `ApiResponse[T]`（code/message/data）与成功构造函数，所有接口统一使用 | 任意接口返回符合技术设计 §5.1 格式 | P1-05 | ⬜ 未开发 |
| P1-13 | 统一错误码与业务异常 | 定义 `ErrorCode` 常量（覆盖第十章 10 种错误）与 `AppException`，错误码稳定可追踪 | 错误码集中管理，业务代码不散落魔法数字 | P1-12 | ⬜ 未开发 |
| P1-14 | 全局异常处理器 | 统一处理业务异常、请求参数校验失败、HTTP 异常与未捕获异常，返回统一失败结构并记录日志 | 参数错误返回 40001，未捕获异常不泄露堆栈给前端 | P1-13 | ⬜ 未开发 |
| P1-15 | 请求 ID 与结构化日志 | 中间件生成/透传 `X-Request-ID`；日志至少包含时间、级别、模块、请求 ID、业务 ID、任务 ID、错误信息；敏感字段脱敏 | 任一次请求日志可按 request_id 串联 | P1-05 | ⬜ 未开发 |
| P1-16 | 配置 CORS | 允许前端开发地址与部署地址，方法和 Header 白名单化，禁止使用 `*` 暴露敏感接口 | 前端跨域请求成功，未授权源被拒绝 | P1-08 | ⬜ 未开发 |
| P1-17 | 健康检查接口 | 实现 `GET /api/v1/health`，返回应用状态、数据库连通性、Dify 配置是否齐全（不返回 Key） | 返回结构可被前端与 Docker healthcheck 使用 | P1-10、P1-08 | ⬜ 未开发 |
| P1-18 | 建立 `/api/v1` 路由注册框架 | 创建 v1 总路由，为 accounts、topics、contents、reviews、publish-tasks、metrics、workflow-runs、bridge 预留子路由 | 新增模块只需注册 router，不修改散落代码 | P1-05 | ⬜ 未开发 |
| P1-19 | 分页参数与响应工具 | 实现 `page`（默认 1）、`page_size`（默认 20，设置上限）校验及 `PageResult` 结构（items/total/page/page_size） | 分页参数非法时返回统一校验错误 | P1-12 | ⬜ 未开发 |
| P1-20 | 业务状态常量集中定义 | 按技术设计第四章统一定义：选题、内容、审核、发布、自动化任务、工作流全部状态；前后端共享同一套命名 | 状态定义只有一处来源，禁止模块内自定义 | P1-05 | ⬜ 未开发 |
| P1-21 | 时间与时区规范工具 | 数据库统一 `TIMESTAMPTZ`，接口统一 ISO 8601 带时区；提供 UTC 存取与本地展示转换工具 | 存入/返回时间可正确还原时区 | P1-05 | ⬜ 未开发 |
| P1-22 | pytest 测试骨架 | 建立 `backend/tests/`、`conftest.py`、TestClient fixture，提供统一测试命令 | `pytest` 可运行并通过空用例 | P1-05 | ⬜ 未开发 |
| P1-23 | 测试数据库 fixture | 使用独立测试库或独立 schema，每个用例事务回滚，避免污染开发数据 | 连续运行测试不产生脏数据 | P1-22、P1-10 | ⬜ 未开发 |

## C. 前端基础工程（React）

| ID | 任务 | 详细说明 | 交付物 / 验收点 | 依赖 | 状态 |
|---|---|---|---|---|---|
| P1-24 | 初始化 React + TypeScript 工程 | 使用 Vite 创建 React + TS 项目，开启严格模式，配置路径别名 `@/` | `npm run dev` 正常启动 | P1-01 | ⬜ 未开发 |
| P1-25 | 安装前端基础依赖 | react-router-dom、axios、@tanstack/react-query、Ant Design、dayjs，版本锁定 | 依赖安装无冲突，构建通过 | P1-24 | ⬜ 未开发 |
| P1-26 | 建立前端目录结构 | 创建 `api/`、`components/`、`layouts/`、`pages/`、`hooks/`、`stores/`、`types/`、`utils/` | 目录与技术设计第二章一致 | P1-24 | ⬜ 未开发 |
| P1-27 | 封装 axios 请求客户端 | 设置 `VITE_API_BASE_URL`、超时、请求/响应拦截器，自动解析统一响应 `code/message/data` | 业务页面无需重复解析响应结构 | P1-26 | ⬜ 未开发 |
| P1-28 | 统一前端错误提示 | 区分网络错误、HTTP 错误、业务错误码，统一 message 提示；支持按接口关闭全局提示 | 后端异常时用户能看到明确提示 | P1-27、P1-14 | ⬜ 未开发 |
| P1-29 | 配置路由与基础布局 | 侧边栏 + 顶部栏布局，菜单包含：运营总览、账号管理、智能选题、内容生产、内容审核、发布管理、数据分析、自动化中心、工作流配置、系统设置 | 每个菜单可路由跳转，刷新不 404 | P1-25 | ⬜ 未开发 |
| P1-30 | 创建页面占位组件 | 为 9 个业务页面创建占位页，统一页面标题与内容容器 | 页面可访问且布局一致 | P1-29 | ⬜ 未开发 |
| P1-31 | 全局主题与中文语言包 | 配置 Ant Design `ConfigProvider` 中文 locale、主题色、常用间距与全局样式 | 表单校验、日期等组件显示中文 | P1-25 | ⬜ 未开发 |
| P1-32 | 前端环境变量 | 提供 `.env.development` 与 `.env.example`，仅包含 API 地址等非敏感配置 | 前端代码不包含任何密钥 | P1-27 | ⬜ 未开发 |
| P1-33 | 配置 ESLint 与 Prettier | 统一代码风格与检查命令，接入 `npm run lint`、`npm run format` | 全量代码检查通过 | P1-24 | ⬜ 未开发 |
| P1-34 | 定义通用前端类型 | 定义统一响应、分页响应、分页参数等基础类型，供后续模块复用 | 类型与后端响应结构一致 | P1-26 | ⬜ 未开发 |

## D. Docker、数据库与运行环境

| ID | 任务 | 详细说明 | 交付物 / 验收点 | 依赖 | 状态 |
|---|---|---|---|---|---|
| P1-35 | 配置 PostgreSQL 容器 | 在 compose 中定义 PostgreSQL 16 服务，配置数据库名、用户、密码、端口与持久化 volume | 容器启动后可用客户端连接 | P1-01 | ⬜ 未开发 |
| P1-36 | 编写后端 Dockerfile | 基于 Python slim 镜像，安装依赖、复制代码、以 uvicorn 启动，非 root 运行 | `docker build` 成功，容器可启动 | P1-06 | ⬜ 未开发 |
| P1-37 | 编写前端 Dockerfile | 多阶段构建：Node 构建静态资源，Nginx 提供访问并将 `/api` 反向代理到后端 | 构建镜像可访问前端页面 | P1-24 | ⬜ 未开发 |
| P1-38 | 编写 `docker-compose.yml` | 编排 db、backend、frontend 三个服务，统一 `env_file`、端口、网络、重启策略 | `docker compose up` 一次启动全栈 | P1-35、P1-36、P1-37 | ⬜ 未开发 |
| P1-39 | 健康检查与启动依赖 | 为 PostgreSQL 配置 healthcheck，backend `depends_on` 等待数据库健康后启动 | 冷启动不因数据库未就绪而崩溃 | P1-38 | ⬜ 未开发 |
| P1-40 | 容器内数据库迁移执行 | 明确 `alembic upgrade head` 的执行时机与方式（entrypoint 或部署步骤），避免手动遗漏 | 全新环境启动后表结构自动就绪 | P1-11、P1-38 | ⬜ 未开发 |
| P1-41 | 配置存储目录挂载 | 挂载 `storage/`（封面、配图、导入导出）与 `rpa/logs/`；在文档中说明 Windows 本地路径映射 | 容器内外文件路径一致，重启数据不丢 | P1-38 | ⬜ 未开发 |

## E. 联调与阶段验收

| ID | 任务 | 详细说明 | 交付物 / 验收点 | 依赖 | 状态 |
|---|---|---|---|---|---|
| P1-42 | 数据库 CRUD 冒烟验证 | 在测试库中通过一个临时模型或测试表完成一次增、删、改、查，并断言结果 | `pytest` 用例通过，证明 ORM 与迁移可用 | P1-23、P1-11 | ⬜ 未开发 |
| P1-43 | 前后端连通验证 | 前端顶部或首页调用 `/api/v1/health` 并展示后端与数据库状态 | 页面显示后端正常、数据库正常 | P1-17、P1-27、P1-30 | ⬜ 未开发 |
| P1-44 | 编写本地启动文档 | 补充 README：环境要求、安装、数据库、迁移、启动、常见问题、Docker 启动 | 新成员按文档可独立跑通 | P1-03、P1-38 | ⬜ 未开发 |
| P1-45 | Phase 1 验收记录 | 对照本阶段 5 条验收标准逐条执行并记录结果、截图或命令输出 | 验收记录归档到本文件或 docs | P1-42、P1-43、P1-44 | ⬜ 未开发 |

---

## 阶段完成判定

- 所有任务状态为「✅ 已开发」。
- 本地与 Docker 两种方式均能启动前端、后端、数据库。
- `/api/v1/health`、`/docs` 可访问，数据库 CRUD 测试通过。
- 统一响应、异常、日志、状态、分页规范已落地并被后续阶段复用。
