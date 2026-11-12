# XHS AutoPilot 小红书 AI 内容运营自动化系统

## V1.0 技术设计与开发任务拆解

| 项目 | 内容 |
|---|---|
| 文档版本 | V1.0 |
| 对应 PRD | XHS AutoPilot PRD V1.0 |
| 技术架构 | React + FastAPI + PostgreSQL + Dify + 影刀 RPA |
| 部署方式 | Docker + Windows 本地 RPA Bridge |
| 开发原则 | 模块化、低耦合、可独立调试、先跑通核心闭环 |

---

## 目录

- [一、技术架构设计](#一技术架构设计)
  - [1.1 整体架构](#11-整体架构)
  - [1.2 模块职责](#12-模块职责)
- [二、项目目录结构](#二项目目录结构)
- [三、数据库详细设计](#三数据库详细设计)
  - [3.1 数据库规范](#31-数据库规范)
  - [3.2 accounts：账号表](#32-accounts账号表)
  - [3.3 account_strategies：账号策略表](#33-account_strategies账号策略表)
  - [3.4 topics：选题表](#34-topics选题表)
  - [3.5 content_items：内容表](#35-content_items内容表)
  - [3.6 content_assets：素材表](#36-content_assets素材表)
  - [3.7 content_reviews：审核表](#37-content_reviews审核表)
  - [3.8 publish_tasks：发布任务表](#38-publish_tasks发布任务表)
  - [3.9 metric_snapshots：运营数据表](#39-metric_snapshots运营数据表)
  - [3.10 automation_jobs：自动化任务表](#310-automation_jobs自动化任务表)
  - [3.11 workflow_runs：工作流记录表](#311-workflow_runs工作流记录表)
  - [3.12 model_usage：模型调用记录表](#312-model_usage模型调用记录表)
- [四、统一业务状态定义](#四统一业务状态定义)
  - [4.1 选题状态](#41-选题状态)
  - [4.2 内容状态](#42-内容状态)
  - [4.3 审核状态](#43-审核状态)
  - [4.4 发布状态](#44-发布状态)
  - [4.5 自动化任务状态](#45-自动化任务状态)
  - [4.6 工作流状态](#46-工作流状态)
- [五、统一 API 设计规范](#五统一-api-设计规范)
  - [5.1 基础规范](#51-基础规范)
  - [5.2 账号接口](#52-账号接口)
  - [5.3 选题接口](#53-选题接口)
  - [5.4 内容生产接口](#54-内容生产接口)
  - [5.5 审核接口](#55-审核接口)
  - [5.6 发布任务接口](#56-发布任务接口)
- [六、Dify 工作流接口规范](#六dify-工作流接口规范)
  - [6.1 WF01：智能选题](#61-wf01智能选题)
  - [6.2 WF02：批量内容生产](#62-wf02批量内容生产)
  - [6.3 WF03：图片生成](#63-wf03图片生成)
  - [6.4 WF04：内容审核](#64-wf04内容审核)
  - [6.5 WF05：数据分析与策略优化](#65-wf05数据分析与策略优化)
- [七、Dify 调用服务设计](#七dify-调用服务设计)
  - [7.1 配置方式](#71-配置方式)
  - [7.2 调用原则](#72-调用原则)
  - [7.3 重要实现说明](#73-重要实现说明)
- [八、影刀 RPA Bridge 协议](#八影刀-rpa-bridge-协议)
  - [8.1 设计目标](#81-设计目标)
  - [8.2 目录结构](#82-目录结构)
  - [8.3 任务 JSON 格式](#83-任务-json-格式)
  - [8.4 任务类型](#84-任务类型)
  - [8.5 结果 JSON 格式](#85-结果-json-格式)
  - [8.6 文件安全写入](#86-文件安全写入)
  - [8.7 重复任务防护](#87-重复任务防护)
- [九、关键业务时序](#九关键业务时序)
  - [9.1 智能选题](#91-智能选题)
  - [9.2 内容生产](#92-内容生产)
  - [9.3 发布准备](#93-发布准备)
- [十、错误处理与日志](#十错误处理与日志)
  - [10.1 错误类型](#101-错误类型)
  - [10.2 日志规范](#102-日志规范)
- [十一、开发阶段与交付标准](#十一开发阶段与交付标准)
  - [Phase 1：项目基础工程](#phase-1项目基础工程)
  - [Phase 2：账号管理](#phase-2账号管理)
  - [Phase 3：WF01 智能选题](#phase-3wf01-智能选题)
  - [Phase 4：WF02 + WF03 内容生产](#phase-4wf02--wf03-内容生产)
  - [Phase 5：WF04 审核](#phase-5wf04-审核)
  - [Phase 6：发布管理](#phase-6发布管理)
  - [Phase 7：影刀 RPA Bridge](#phase-7影刀-rpa-bridge)
  - [Phase 8：数据分析](#phase-8数据分析)
  - [Phase 9：完整验收](#phase-9完整验收)
- [十二、开发约束与 Cursor 协作规范](#十二开发约束与-cursor-协作规范)
  - [12.1 开发原则](#121-开发原则)
  - [12.2 Cursor 开发方式](#122-cursor-开发方式)
  - [12.3 禁止事项](#123-禁止事项)
- [十三、最终交付清单](#十三最终交付清单)
- [附录 A：已定义 API 路由总览](#附录-a已定义-api-路由总览)

---

## 一、技术架构设计

### 1.1 整体架构

系统分为五个部分：

1. 前端管理系统。
2. 后端业务服务。
3. AI 工作流服务。
4. RPA 自动化执行服务。
5. 数据存储服务。

```text
                  ┌──────────────────────┐
                  │    React 管理后台     │
                  │                      │
                  │ 账号 / 选题 / 内容    │
                  │ 审核 / 发布 / 数据    │
                  └──────────┬───────────┘
                             │ HTTP API
                             ▼
                  ┌──────────────────────┐
                  │     FastAPI 后端      │
                  │                      │
                  │ 业务管理 / 任务调度   │
                  │ Dify 调用 / RPA 桥接  │
                  └──────┬────────┬──────┘
                         │        │
                 ┌───────▼───┐  ┌─▼─────────────┐
                 │ Dify 1.14 │  │ PostgreSQL    │
                 │           │  │               │
                 │ WF01      │  │ 业务数据      │
                 │ WF02      │  │ 任务记录      │
                 │ WF03      │  │ 运营数据      │
                 │ WF04      │  │ 工作流记录    │
                 │ WF05      │  │               │
                 └───────────┘  └───────────────┘
                         │
                         │ RPA 任务文件
                         ▼
                  ┌──────────────────────┐
                  │ Windows RPA Bridge   │
                  │                      │
                  │ 文件监听 / 任务分发   │
                  │ 结果回传 / 状态同步   │
                  └──────────┬───────────┘
                             │
                             ▼
                  ┌──────────────────────┐
                  │     影刀 RPA 社区版    │
                  │                      │
                  │ 发布准备 / 数据采集   │
                  └──────────────────────┘
```

### 1.2 模块职责

| 模块 | 主要职责 | 不负责的事情 |
|---|---|---|
| React | 页面展示、用户交互、数据请求 | 不直接调用 Dify |
| FastAPI | 业务逻辑、API、任务管理 | 不承担复杂 AI 推理 |
| PostgreSQL | 持久化业务数据 | 不存储临时执行状态文件 |
| Dify | 选题、创作、审核、分析 | 不直接操作业务数据库 |
| RPA Bridge | 文件触发、任务交互 | 不负责业务决策 |
| 影刀 | 页面自动化、数据采集 | 不负责 AI 内容生成 |

核心原则：

**所有业务数据统一由 FastAPI 管理，Dify 和影刀均通过后端定义的接口或任务协议与业务系统交互。**

---

## 二、项目目录结构

建议采用前后端分离的 Monorepo 结构。

```text
xhs-autopilot/
│
├── frontend/
│   ├── src/
│   │   ├── api/
│   │   ├── components/
│   │   ├── layouts/
│   │   ├── pages/
│   │   │   ├── dashboard/
│   │   │   ├── accounts/
│   │   │   ├── topics/
│   │   │   ├── contents/
│   │   │   ├── reviews/
│   │   │   ├── publishing/
│   │   │   ├── analytics/
│   │   │   ├── automation/
│   │   │   └── settings/
│   │   ├── hooks/
│   │   ├── stores/
│   │   ├── types/
│   │   ├── utils/
│   │   └── App.tsx
│   ├── package.json
│   └── vite.config.ts
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   │   └── v1/
│   │   ├── core/
│   │   ├── db/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── services/
│   │   │   ├── dify/
│   │   │   ├── topics/
│   │   │   ├── contents/
│   │   │   ├── reviews/
│   │   │   ├── publishing/
│   │   │   ├── analytics/
│   │   │   └── automation/
│   │   ├── utils/
│   │   └── main.py
│   ├── alembic/
│   ├── tests/
│   ├── requirements.txt
│   └── .env.example
│
├── rpa/
│   ├── bridge/
│   ├── inbox/
│   ├── processing/
│   ├── completed/
│   ├── failed/
│   └── logs/
│
├── storage/
│   ├── covers/
│   ├── content_images/
│   ├── imports/
│   └── exports/
│
├── docs/
│   ├── PRD.md
│   ├── TECHNICAL_DESIGN.md
│   ├── API_SPEC.md
│   ├── DIFY_WORKFLOWS.md
│   └── RPA_PROTOCOL.md
│
├── docker-compose.yml
├── .gitignore
└── README.md
```

说明：

| 目录 | 说明 |
|---|---|
| `frontend` | React 前端 |
| `backend` | FastAPI 后端 |
| `rpa` | Windows 本地 RPA 桥接程序及任务目录 |
| `storage` | 图片、文件及导入导出文件 |
| `docs` | 项目文档 |

> 影刀流程文件由影刀客户端独立管理，不要求放入后端容器。

---

## 三、数据库详细设计

### 3.1 数据库规范

数据库：PostgreSQL。

建议：

- 主键统一使用 UUID。
- 时间统一使用 TIMESTAMPTZ。
- 结构化扩展数据使用 JSONB。
- 业务状态使用字符串常量。
- 核心业务表增加 created_at、updated_at。
- 删除重要业务数据时优先采用软删除。
- 外键关联必须明确。

### 3.2 accounts：账号表

| 字段 | 类型 | 说明 |
|---|---|---|
| id | UUID | 主键 |
| account_name | VARCHAR(100) | 账号名称 |
| platform | VARCHAR(30) | 平台，默认 xhs |
| industry | VARCHAR(100) | 行业 |
| account_positioning | TEXT | 账号定位 |
| target_audience | TEXT | 目标受众 |
| operation_goal | VARCHAR(100) | 运营目标 |
| content_style | VARCHAR(100) | 内容风格 |
| prohibited_topics | TEXT | 禁止方向 |
| status | VARCHAR(20) | ACTIVE / INACTIVE |
| created_at | TIMESTAMPTZ | 创建时间 |
| updated_at | TIMESTAMPTZ | 更新时间 |

### 3.3 account_strategies：账号策略表

| 字段 | 类型 | 说明 |
|---|---|---|
| id | UUID | 主键 |
| account_id | UUID | 账号 ID |
| strategy_name | VARCHAR(100) | 策略名称 |
| strategy_content | JSONB | 策略详情 |
| effective_from | TIMESTAMPTZ | 生效时间 |
| effective_to | TIMESTAMPTZ | 结束时间 |
| status | VARCHAR(20) | 策略状态 |
| created_at | TIMESTAMPTZ | 创建时间 |

### 3.4 topics：选题表

| 字段 | 类型 | 说明 |
|---|---|---|
| id | UUID | 主键 |
| account_id | UUID | 账号 ID |
| title | VARCHAR(300) | 选题标题 |
| description | TEXT | 选题说明 |
| category | VARCHAR(100) | 内容分类 |
| audience | TEXT | 目标受众 |
| user_pain_point | TEXT | 用户痛点 |
| content_angle | TEXT | 内容切入角度 |
| scores | JSONB | 五维评分 |
| priority_score | NUMERIC(5,2) | 综合评分 |
| reason | TEXT | 推荐理由 |
| fact_check_required | BOOLEAN | 是否需要事实核验 |
| status | VARCHAR(30) | 选题状态 |
| workflow_run_id | UUID | 工作流执行记录 |
| created_at | TIMESTAMPTZ | 创建时间 |
| updated_at | TIMESTAMPTZ | 更新时间 |

### 3.5 content_items：内容表

| 字段 | 类型 | 说明 |
|---|---|---|
| id | UUID | 主键 |
| account_id | UUID | 账号 ID |
| topic_id | UUID | 选题 ID |
| title | VARCHAR(300) | 笔记标题 |
| content | TEXT | 笔记正文 |
| tags | JSONB | 标签数组 |
| content_type | VARCHAR(30) | 图文 / 视频 |
| writing_style | VARCHAR(100) | 写作风格 |
| generation_version | INTEGER | 生成版本 |
| status | VARCHAR(30) | 内容状态 |
| workflow_run_id | UUID | 工作流执行记录 |
| created_at | TIMESTAMPTZ | 创建时间 |
| updated_at | TIMESTAMPTZ | 更新时间 |

### 3.6 content_assets：素材表

| 字段 | 类型 | 说明 |
|---|---|---|
| id | UUID | 主键 |
| content_id | UUID | 内容 ID |
| asset_type | VARCHAR(30) | COVER / IMAGE |
| file_name | VARCHAR(255) | 文件名称 |
| file_path | TEXT | 文件路径 |
| file_url | TEXT | 可访问地址 |
| prompt | TEXT | 图片生成提示词 |
| sort_order | INTEGER | 排序 |
| status | VARCHAR(20) | 素材状态 |
| created_at | TIMESTAMPTZ | 创建时间 |

### 3.7 content_reviews：审核表

| 字段 | 类型 | 说明 |
|---|---|---|
| id | UUID | 主键 |
| content_id | UUID | 内容 ID |
| review_type | VARCHAR(20) | AI / HUMAN |
| overall_score | NUMERIC(5,2) | 综合评分 |
| risk_level | VARCHAR(20) | LOW / MEDIUM / HIGH |
| result | VARCHAR(20) | PASS / WARNING / REJECT |
| review_details | JSONB | 详细审核结果 |
| suggestions | TEXT | 修改建议 |
| reviewer | VARCHAR(100) | 审核人 |
| created_at | TIMESTAMPTZ | 审核时间 |

### 3.8 publish_tasks：发布任务表

| 字段 | 类型 | 说明 |
|---|---|---|
| id | UUID | 主键 |
| content_id | UUID | 内容 ID |
| account_id | UUID | 账号 ID |
| scheduled_at | TIMESTAMPTZ | 计划发布时间 |
| actual_published_at | TIMESTAMPTZ | 实际发布时间 |
| status | VARCHAR(30) | 发布状态 |
| platform_post_url | TEXT | 发布链接 |
| automation_job_id | UUID | RPA 任务 ID |
| remark | TEXT | 备注 |
| created_at | TIMESTAMPTZ | 创建时间 |
| updated_at | TIMESTAMPTZ | 更新时间 |

### 3.9 metric_snapshots：运营数据表

| 字段 | 类型 | 说明 |
|---|---|---|
| id | UUID | 主键 |
| content_id | UUID | 内容 ID |
| views | BIGINT | 浏览量 |
| likes | BIGINT | 点赞量 |
| favorites | BIGINT | 收藏量 |
| comments | BIGINT | 评论量 |
| shares | BIGINT | 分享量 |
| captured_at | TIMESTAMPTZ | 数据采集时间 |
| source | VARCHAR(30) | MANUAL / EXCEL / RPA / API |
| raw_data | JSONB | 原始数据 |
| created_at | TIMESTAMPTZ | 创建时间 |

### 3.10 automation_jobs：自动化任务表

| 字段 | 类型 | 说明 |
|---|---|---|
| id | UUID | 主键 |
| job_type | VARCHAR(50) | 任务类型 |
| business_type | VARCHAR(50) | 关联业务类型 |
| business_id | UUID | 关联业务 ID |
| payload | JSONB | 任务参数 |
| result | JSONB | 执行结果 |
| status | VARCHAR(30) | 任务状态 |
| retry_count | INTEGER | 重试次数 |
| started_at | TIMESTAMPTZ | 开始时间 |
| finished_at | TIMESTAMPTZ | 结束时间 |
| error_message | TEXT | 错误信息 |
| created_at | TIMESTAMPTZ | 创建时间 |
| updated_at | TIMESTAMPTZ | 更新时间 |

### 3.11 workflow_runs：工作流记录表

| 字段 | 类型 | 说明 |
|---|---|---|
| id | UUID | 主键 |
| workflow_code | VARCHAR(30) | 工作流编号 |
| business_type | VARCHAR(50) | 业务类型 |
| business_id | UUID | 业务 ID |
| dify_task_id | VARCHAR(100) | Dify 任务 ID |
| status | VARCHAR(30) | 执行状态 |
| inputs | JSONB | 输入参数 |
| outputs | JSONB | 输出结果 |
| error_message | TEXT | 错误信息 |
| started_at | TIMESTAMPTZ | 开始时间 |
| finished_at | TIMESTAMPTZ | 结束时间 |
| created_at | TIMESTAMPTZ | 创建时间 |

### 3.12 model_usage：模型调用记录表

| 字段 | 类型 | 说明 |
|---|---|---|
| id | UUID | 主键 |
| workflow_run_id | UUID | 工作流记录 |
| provider | VARCHAR(100) | 模型服务商 |
| model_name | VARCHAR(100) | 模型名称 |
| prompt_tokens | INTEGER | 输入 Token |
| completion_tokens | INTEGER | 输出 Token |
| total_tokens | INTEGER | 总 Token |
| cost | NUMERIC(12,6) | 估算成本 |
| created_at | TIMESTAMPTZ | 创建时间 |

---

## 四、统一业务状态定义

状态定义必须集中管理，不允许前后端各自随意定义。

### 4.1 选题状态

```text
PENDING
SELECTED
REJECTED
GENERATED
```

### 4.2 内容状态

```text
GENERATING
GENERATED
REVIEW_PENDING
APPROVED
REJECTED
READY_TO_PUBLISH
PUBLISHED
FAILED
```

### 4.3 审核状态

```text
PASS
WARNING
REJECT
```

### 4.4 发布状态

```text
DRAFT
SCHEDULED
READY
PUBLISHING
PUBLISHED
FAILED
CANCELLED
```

### 4.5 自动化任务状态

```text
PENDING
QUEUED
PROCESSING
SUCCESS
FAILED
CANCELLED
```

### 4.6 工作流状态

```text
PENDING
RUNNING
SUCCEEDED
FAILED
STOPPED
```

> 注意：业务状态和技术任务状态必须分开。
>
> 例如，内容生成工作流成功，只代表 AI 生成任务成功，不代表内容已经通过审核。

---

## 五、统一 API 设计规范

### 5.1 基础规范

统一 API 前缀：

```text
/api/v1
```

统一数据格式：

```text
JSON
```

统一时间格式：

```text
ISO 8601，带时区
```

统一成功响应：

```json
{
  "code": 0,
  "message": "success",
  "data": {}
}
```

统一失败响应：

```json
{
  "code": 40001,
  "message": "参数校验失败",
  "detail": {}
}
```

分页参数：

```text
page=1
page_size=20
```

分页响应：

```json
{
  "items": [],
  "total": 100,
  "page": 1,
  "page_size": 20
}
```

### 5.2 账号接口

#### 创建账号

```text
POST /api/v1/accounts
```

请求：

```json
{
  "account_name": "法律知识科普账号",
  "industry": "法律服务",
  "account_positioning": "面向普通用户的法律知识科普",
  "target_audience": "有法律咨询需求的普通用户",
  "operation_goal": "获取潜在客户咨询",
  "content_style": "专业、通俗、实用",
  "prohibited_topics": "虚构案例、保证胜诉、夸大承诺"
}
```

响应：

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "id": "UUID",
    "account_name": "法律知识科普账号",
    "status": "ACTIVE"
  }
}
```

### 5.3 选题接口

#### 创建选题生成任务

```text
POST /api/v1/topics/generate
```

请求：

```json
{
  "account_id": "UUID",
  "topic_count": 10,
  "historical_topics": [],
  "historical_metrics": {},
  "additional_requirements": ""
}
```

响应：

```json
{
  "code": 0,
  "message": "任务已创建",
  "data": {
    "workflow_run_id": "UUID",
    "status": "RUNNING"
  }
}
```

#### 查询选题

```text
GET /api/v1/topics
```

支持参数：

```text
account_id
status
category
min_score
max_score
page
page_size
```

#### 批量确认选题

```text
POST /api/v1/topics/batch-select
```

请求：

```json
{
  "topic_ids": [
    "UUID",
    "UUID"
  ]
}
```

### 5.4 内容生产接口

```text
POST /api/v1/contents/generate
```

请求：

```json
{
  "account_id": "UUID",
  "topic_ids": [
    "UUID"
  ],
  "content_count": 1,
  "writing_style": "专业、通俗、实用",
  "content_length": "medium",
  "image_count": 3,
  "additional_requirements": ""
}
```

响应：

```json
{
  "code": 0,
  "message": "内容生产任务已创建",
  "data": {
    "workflow_run_id": "UUID",
    "status": "RUNNING"
  }
}
```

### 5.5 审核接口

#### 创建 AI 审核任务

```text
POST /api/v1/reviews/ai
```

请求：

```json
{
  "content_id": "UUID"
}
```

#### 人工审核通过

```text
POST /api/v1/reviews/{review_id}/approve
```

请求：

```json
{
  "remark": "审核通过"
}
```

#### 人工审核驳回

```text
POST /api/v1/reviews/{review_id}/reject
```

请求：

```json
{
  "remark": "需要修改事实依据"
}
```

### 5.6 发布任务接口

#### 创建发布任务

```text
POST /api/v1/publish-tasks
```

请求：

```json
{
  "content_id": "UUID",
  "scheduled_at": "2026-11-15T10:00:00+08:00"
}
```

#### 创建发布准备任务

```text
POST /api/v1/publish-tasks/{id}/prepare
```

响应：

```json
{
  "code": 0,
  "message": "发布准备任务已创建",
  "data": {
    "automation_job_id": "UUID",
    "status": "PENDING"
  }
}
```

#### 人工确认发布

```text
POST /api/v1/publish-tasks/{id}/confirm
```

请求：

```json
{
  "platform_post_url": "https://www.xiaohongshu.com/...",
  "actual_published_at": "2026-11-15T10:10:00+08:00"
}
```

> 以上 URL 仅为格式示例，实际发布链接由用户填写或通过合规方式获取。

---

## 六、Dify 工作流接口规范

所有 Dify 工作流使用后端统一封装的调用服务。

**不允许前端直接调用 Dify API。**

### 6.1 WF01：智能选题

工作流类型：Workflow。

输入：

```json
{
  "account_id": "ACC_TEST_001",
  "industry": "法律服务",
  "account_positioning": "法律知识科普",
  "target_audience": "有法律咨询需求的普通用户",
  "operation_goal": "获取潜在客户咨询",
  "topic_count": 10,
  "historical_topics": "劳动合同解除、离婚财产分割",
  "historical_metrics": "",
  "prohibited_topics": "虚构案例、保证胜诉、夸大承诺"
}
```

输出：

```json
{
  "topics_json": "[{\"title\":\"...\",\"priority_score\":90}]",
  "topic_count": 10,
  "rejected_count": 0,
  "average_score": 86.5
}
```

后端处理：

1. 创建 workflow_runs。
2. 调用 Dify WF01。
3. 等待工作流完成或查询执行结果。
4. 解析 topics_json。
5. 校验选题数据。
6. 写入 topics 表。
7. 更新 workflow_runs 状态。

### 6.2 WF02：批量内容生产

输入：

```json
{
  "account_id": "UUID",
  "account_positioning": "法律知识科普",
  "writing_style": "专业、通俗、实用",
  "content_length": "medium",
  "topics_json": "[{\"topic_id\":\"UUID\",\"title\":\"...\"}]",
  "additional_requirements": ""
}
```

输出：

```json
{
  "contents_json": "[{\"topic_id\":\"UUID\",\"title\":\"...\",\"content\":\"...\",\"tags\":[\"法律知识\"]}]",
  "content_count": 1
}
```

注意：

- 每篇内容必须有明确的 topic_id。
- 内容必须关联 account_id。
- 不允许丢失选题来源。
- JSON 必须通过后端结构校验。

### 6.3 WF03：图片生成

输入：

```json
{
  "content_id": "UUID",
  "image_count": 3,
  "cover_prompt": "小红书封面设计描述",
  "image_prompts": [
    "配图描述一",
    "配图描述二"
  ],
  "image_ratio": "3:4"
}
```

输出：

```json
{
  "status": "SUCCESS",
  "images": [
    {
      "asset_type": "COVER",
      "image_url": "https://example.com/cover.png"
    },
    {
      "asset_type": "IMAGE",
      "image_url": "https://example.com/image1.png"
    }
  ]
}
```

> 实际部署时，图片地址应替换为真实生成服务返回的地址，并由后端下载或持久化到自己的素材存储位置。

### 6.4 WF04：内容审核

输入：

```json
{
  "account_positioning": "法律知识科普",
  "title": "笔记标题",
  "content": "笔记正文",
  "tags": [
    "法律知识",
    "劳动合同"
  ],
  "prohibited_topics": "虚构案例、保证胜诉、夸大承诺"
}
```

输出：

```json
{
  "overall_score": 85,
  "risk_level": "MEDIUM",
  "result": "WARNING",
  "review_details": {
    "positioning_score": 90,
    "quality_score": 85,
    "fact_score": 70,
    "compliance_score": 90,
    "marketing_score": 90
  },
  "issues": [
    "部分法律结论需要专业核验"
  ],
  "suggestions": [
    "补充法律依据及适用条件"
  ],
  "fact_check_required": true
}
```

### 6.5 WF05：数据分析与策略优化

输入：

```json
{
  "account_id": "UUID",
  "account_positioning": "法律知识科普",
  "metrics_json": "[{\"title\":\"...\",\"views\":1000,\"likes\":50,\"favorites\":30,\"comments\":10,\"shares\":5}]",
  "analysis_period": "LAST_30_DAYS"
}
```

输出：

```json
{
  "summary": "账号阶段性运营总结",
  "high_performance_patterns": [
    "用户问题导向内容表现较好"
  ],
  "low_performance_patterns": [
    "部分内容主题不够具体"
  ],
  "strategy_suggestions": [
    "增加实用问题解答型选题"
  ],
  "recommended_topics": [
    "推荐选题一"
  ]
}
```

---

## 七、Dify 调用服务设计

### 7.1 配置方式

后端环境变量：

```env
DIFY_BASE_URL=http://your-dify-host/v1

DIFY_WF01_API_KEY=
DIFY_WF02_API_KEY=
DIFY_WF03_API_KEY=
DIFY_WF04_API_KEY=
DIFY_WF05_API_KEY=
```

- 每个工作流独立配置 API Key。
- API Key 不得提交到 Git 仓库。

### 7.2 调用原则

- 统一封装 Dify Client。
- 统一处理超时和异常。
- 记录 Dify workflow_run_id。
- 业务接口返回本系统 workflow_run_id。
- 支持查询工作流运行状态。
- 工作流失败后保留错误信息。
- 对可重试错误采用有限次数重试。

### 7.3 重要实现说明

Dify Workflow API 的具体请求参数、响应结构和执行状态，应以当前自部署 Dify 1.14.2 实例的 API 文档为准。

后端不得假设所有工作流都能立即同步返回最终结果。

推荐采用：

```text
创建任务 → 后端调用 Dify → 保存执行 ID → 获取执行结果
→ 校验输出 → 保存业务数据
```

对于耗时较长的图片生成任务，应单独管理任务状态，避免阻塞普通 API 请求。

---

## 八、影刀 RPA Bridge 协议

### 8.1 设计目标

使用文件触发方式连接后端与影刀社区版。

不依赖影刀企业版 API。

### 8.2 目录结构

Windows 本地：

```text
D:\XHS_AutoPilot\rpa\
├── inbox\
├── processing\
├── completed\
├── failed\
├── logs\
└── config\
```

### 8.3 任务 JSON 格式

文件名：

```text
{job_id}.json
```

示例：

```json
{
  "job_id": "UUID",
  "job_type": "PUBLISH_PREPARE",
  "business_type": "PUBLISH_TASK",
  "business_id": "UUID",
  "created_at": "2026-11-12T10:00:00+08:00",
  "payload": {
    "account_id": "UUID",
    "title": "笔记标题",
    "content": "笔记正文",
    "tags": [
      "法律知识",
      "劳动合同"
    ],
    "assets": [
      {
        "asset_type": "COVER",
        "file_path": "D:\\XHS_AutoPilot\\storage\\covers\\cover.png"
      }
    ]
  }
}
```

### 8.4 任务类型

V1.0 定义：

```text
PUBLISH_PREPARE
METRICS_COLLECT
ASSET_CHECK
```

### 8.5 结果 JSON 格式

文件名：

```text
{job_id}_result.json
```

成功示例：

```json
{
  "job_id": "UUID",
  "status": "SUCCESS",
  "started_at": "2026-11-12T10:00:00+08:00",
  "finished_at": "2026-11-12T10:02:00+08:00",
  "result": {
    "message": "发布资料准备完成",
    "prepared": true,
    "manual_confirmation_required": true
  },
  "error": null
}
```

失败示例：

```json
{
  "job_id": "UUID",
  "status": "FAILED",
  "started_at": "2026-11-12T10:00:00+08:00",
  "finished_at": "2026-11-12T10:02:00+08:00",
  "result": null,
  "error": {
    "code": "PAGE_LOAD_FAILED",
    "message": "目标页面加载失败"
  }
}
```

### 8.6 文件安全写入

禁止后端直接写入最终任务文件后让影刀立即读取，因为影刀可能在文件尚未写完时触发。

正确方式：

1. 写入临时文件。
2. 完成 JSON 序列化和文件写入。
3. 关闭文件。
4. 原子重命名为 `.json`。
5. 影刀只监听最终 `.json` 文件。

建议的文件流转过程：

```text
UUID.tmp
   ↓
UUID.json
   ↓
影刀读取
   ↓
processing/UUID.json
   ↓
completed/UUID.json
```

### 8.7 重复任务防护

- job_id 必须唯一。
- 同一个 job_id 只能执行一次。
- processing 中的任务不得再次执行。
- 任务完成后保留结果文件。
- 后端根据 job_id 更新数据库。
- 对执行超时的任务进行人工检查后再决定是否重试。

---

## 九、关键业务时序

### 9.1 智能选题

```text
React
  │
  │ POST /topics/generate
  ▼
FastAPI
  │
  ├── 创建 workflow_runs
  │
  ├── 查询账号资料
  │
  └── 调用 Dify WF01
          │
          ▼
       Dify 返回结果
          │
          ▼
       FastAPI 校验 JSON
          │
          ├── 写入 topics
          └── 更新 workflow_runs
                  │
                  ▼
              React 查询结果
```

### 9.2 内容生产

```text
运营人员选择选题
       │
       ▼
创建内容生产任务
       │
       ▼
FastAPI 调用 WF02
       │
       ▼
生成标题、正文、标签
       │
       ▼
FastAPI 保存 content_items
       │
       ▼
调用 WF03
       │
       ▼
生成图片素材
       │
       ▼
保存 content_assets
       │
       ▼
调用 WF04
       │
       ▼
保存 AI 审核结果
       │
       ▼
进入人工审核
```

### 9.3 发布准备

```text
人工审核通过
       │
       ▼
创建 publish_task
       │
       ▼
创建 automation_job
       │
       ▼
生成任务 JSON
       │
       ▼
写入 RPA inbox
       │
       ▼
影刀文件触发器
       │
       ▼
影刀执行发布准备
       │
       ▼
生成结果 JSON
       │
       ▼
Bridge 读取结果
       │
       ▼
FastAPI 更新任务状态
       │
       ▼
人工最终确认发布
```

---

## 十、错误处理与日志

### 10.1 错误类型

| 错误代码 | 说明 | 处理方式 |
|---|---|---|
| ACCOUNT_NOT_FOUND | 账号不存在 | 提示用户检查账号 |
| TOPIC_GENERATION_FAILED | 选题生成失败 | 允许重新执行 |
| INVALID_LLM_OUTPUT | AI 输出格式错误 | 记录原始输出并修复或重试 |
| CONTENT_GENERATION_FAILED | 内容生成失败 | 允许单篇重试 |
| IMAGE_GENERATION_FAILED | 图片生成失败 | 单独重试图片任务 |
| REVIEW_FAILED | 内容审核失败 | 不允许自动通过 |
| RPA_TASK_TIMEOUT | RPA 任务超时 | 标记异常并人工检查 |
| RPA_EXECUTION_FAILED | RPA 执行失败 | 保存失败原因 |
| ASSET_NOT_FOUND | 素材不存在 | 阻止发布准备 |
| DATABASE_ERROR | 数据库异常 | 记录日志并回滚事务 |

### 10.2 日志规范

每条日志至少记录：

- 时间。
- 日志级别。
- 模块。
- 请求 ID。
- 业务 ID。
- 任务 ID。
- 错误信息。

> 不得在日志中打印 API Key、密码或其他敏感信息。

---

## 十一、开发阶段与交付标准

### 阶段总览

| 阶段 | 开发内容 | 核心交付 |
|---|---|---|
| Phase 1 | 项目基础工程 | 可运行的前后端与数据库环境 |
| Phase 2 | 账号管理 | 账号 CRUD 与页面 |
| Phase 3 | WF01 智能选题 | 选题生成闭环 |
| Phase 4 | WF02 + WF03 内容生产 | 内容与图片生产链路 |
| Phase 5 | WF04 审核 | AI + 人工审核 |
| Phase 6 | 发布管理 | 发布任务闭环 |
| Phase 7 | 影刀 RPA Bridge | 文件触发与结果回传 |
| Phase 8 | 数据分析 | 数据录入与 WF05 分析 |
| Phase 9 | 完整验收 | 全流程联调与交付 |

### Phase 1：项目基础工程

开发任务：

- 初始化 React 项目。
- 初始化 FastAPI 项目。
- 配置 PostgreSQL。
- 配置 Docker Compose。
- 配置数据库迁移。
- 建立统一响应结构。
- 建立基础布局和路由。
- 配置环境变量。

验收标准：

- 前端正常启动。
- 后端正常启动。
- 数据库连接正常。
- 能够完成一次数据库增删改查。
- Docker 环境可运行。

### Phase 2：账号管理

开发任务：

- 账号 CRUD。
- 账号列表页面。
- 账号配置表单。
- 账号详情页面。
- 数据库关联。

验收标准：

- 可以创建账号。
- 可以编辑账号。
- 可以查看账号。
- 账号数据可以持久化。

### Phase 3：WF01 智能选题

开发任务：

- Dify Client。
- WF01 API 接入。
- 选题任务管理。
- 工作流运行记录。
- 选题数据解析。
- 选题列表。
- 选题筛选和确认。

验收标准：

- 可以从前端发起选题任务。
- 可以正常调用 Dify。
- 可以保存选题结果。
- 可以确认和放弃选题。
- 支持异常结果处理。

### Phase 4：WF02 + WF03 内容生产

开发任务：

- 内容生产参数表单。
- 批量生产任务。
- WF02 调用。
- 内容数据保存。
- WF03 调用。
- 图片下载和持久化。
- 内容详情页面。

验收标准：

- 可以根据已确认选题生成内容。
- 可以批量生产。
- 可以保存标题、正文和标签。
- 可以关联图片素材。
- 单篇失败不影响其他内容。

### Phase 5：WF04 审核

开发任务：

- AI 审核工作流接入。
- 审核记录。
- 审核报告页面。
- 人工审核功能。
- 内容编辑功能。

验收标准：

- 能够展示 AI 审核报告。
- 人工可以编辑内容。
- 人工可以通过或驳回。
- 未通过人工审核的内容不能进入发布确认流程。

### Phase 6：发布管理

开发任务：

- 发布任务管理。
- 发布排期。
- 发布素材包。
- 发布任务状态管理。
- 人工确认发布。
- 发布记录。

验收标准：

- 可以创建发布任务。
- 可以查看发布任务。
- 可以管理发布时间。
- 可以记录人工确认结果。

### Phase 7：影刀 RPA Bridge

开发任务：

- 文件任务生成。
- 原子写入。
- 影刀文件触发。
- 任务解析。
- 任务结果回传。
- 失败处理。
- 重复任务防护。

验收标准：

- 后端可以生成任务文件。
- 影刀可以读取任务。
- 影刀可以执行测试流程。
- 影刀可以生成结果文件。
- 后端可以同步结果。
- 同一任务不会被重复执行。

### Phase 8：数据分析

开发任务：

- 数据录入。
- Excel 导入。
- 数据列表。
- 指标计算。
- WF05 接入。
- 分析报告页面。

验收标准：

- 可以记录真实运营数据。
- 可以按账号查询。
- 可以按内容查询。
- 可以生成 AI 分析报告。
- 缺失数据有明确标记。

### Phase 9：完整验收

开发任务：

- 全流程联调。
- 错误处理。
- 日志检查。
- 数据持久化验证。
- 重启恢复测试。
- 项目部署文档。
- 演示数据准备。

验收标准：

从账号创建开始，完整跑通：

```text
账号创建 → 选题生成 → 选题确认 → 内容生成
→ 图片生成 → AI 审核 → 人工审核 → 发布准备
→ 人工确认发布 → 数据录入 → AI 分析
```

---

## 十二、开发约束与 Cursor 协作规范

### 12.1 开发原则

1. 严格遵守本技术设计文档。
2. 不擅自增加 PRD 以外的复杂功能。
3. 不一次性生成全部系统。
4. 每次只开发一个明确阶段。
5. 每个阶段完成后必须测试。
6. 前后端接口以统一 API 规范为准。
7. 数据库字段变更必须同步更新模型和迁移文件。
8. Dify API Key 必须通过环境变量配置。
9. RPA Bridge 必须兼容影刀社区版文件触发方式。
10. 所有重要业务操作必须能够追踪。

### 12.2 Cursor 开发方式

每个阶段交给 Cursor 时，必须明确：

- 当前开发阶段。
- 本阶段目标。
- 需要开发的文件。
- 数据库变更。
- API 接口。
- 页面交互。
- 验收标准。
- 不允许修改的已有模块。

开发完成后要求 Cursor 输出：

1. 修改文件清单。
2. 新增功能说明。
3. 数据库变更说明。
4. API 接口说明。
5. 本地运行步骤。
6. 测试结果。
7. 当前已知问题。
8. 下一阶段依赖。

### 12.3 禁止事项

- 禁止用大量 Mock 数据冒充真实功能。
- 禁止将 Dify API Key 暴露给前端。
- 禁止直接从前端访问数据库。
- 禁止将影刀企业版 API 作为项目必要依赖。
- 禁止使用未经确认的接口字段。
- 禁止随意修改数据库状态定义。
- 禁止将 AI 审核通过等同于合规保证。
- 禁止将 RPA 准备完成等同于内容已经发布。

---

## 十三、最终交付清单

V1.0 最终应交付：

| 交付物 | 要求 |
|---|---|
| React 前端 | 完整后台页面及业务交互 |
| FastAPI 后端 | 业务 API 和服务逻辑 |
| PostgreSQL | 完整业务数据库 |
| Dify 工作流 | WF01～WF05 |
| RPA Bridge | Windows 文件触发桥接程序 |
| 影刀流程 | 任务接收、发布准备、数据采集 |
| Docker 配置 | 本地部署和启动 |
| API 文档 | 完整接口说明 |
| 数据库文档 | 表结构及关联说明 |
| 部署文档 | 安装、配置、启动说明 |
| 演示数据 | 多账号、选题、内容、运营数据 |

**项目最终验收目标：**

系统不仅能够展示页面，还必须能够真实调用 Dify、保存业务数据、生成内容和图片、完成审核、创建 RPA 任务，并且能够追踪整个业务流程。

---

## 附录 A：已定义 API 路由总览

本表汇总正文中已明确给出的接口，完整接口以实现时的 `API_SPEC.md` 为准。

| 方法 | 路径 | 说明 | 章节 |
|---|---|---|---|
| POST | /api/v1/accounts | 创建账号 | 5.2 |
| POST | /api/v1/topics/generate | 创建选题生成任务 | 5.3 |
| GET | /api/v1/topics | 查询选题列表 | 5.3 |
| POST | /api/v1/topics/batch-select | 批量确认选题 | 5.3 |
| POST | /api/v1/contents/generate | 创建内容生产任务 | 5.4 |
| POST | /api/v1/reviews/ai | 创建 AI 审核任务 | 5.5 |
| POST | /api/v1/reviews/{review_id}/approve | 人工审核通过 | 5.5 |
| POST | /api/v1/reviews/{review_id}/reject | 人工审核驳回 | 5.5 |
| POST | /api/v1/publish-tasks | 创建发布任务 | 5.6 |
| POST | /api/v1/publish-tasks/{id}/prepare | 创建发布准备任务 | 5.6 |
| POST | /api/v1/publish-tasks/{id}/confirm | 人工确认发布 | 5.6 |

---

**文档结束**
