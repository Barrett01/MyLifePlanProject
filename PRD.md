# MyLifePlanProject 产品需求与技术设计文档（PRD）

> 文档状态：待确认实施  
> 关联仓库说明：[README.md](README.md)（「一句话：人生规划」）  
> 版本：v0.1（MVP 最小可运行骨架）  
> 更新日期：2026-12-30

---

## 1. 项目背景与目标

### 1.1 项目定位
**MyLifePlanProject** 是一款面向个人的**人生规划**工作台，用于管理长期目标、拆解里程碑并沉淀复盘笔记。

### 1.2 本期目标（MVP）
搭建一个**严格前后端分离**、设计清晰、视觉现代的最小可运行骨架，完成以下核心验证：
1. 建立独立 Python 后端工程（FastAPI 分层架构）与独立前端工程（Vite + React + TypeScript）。
2. 定义并落地 **3 张核心业务表**：目标（`goals`）、里程碑（`milestones`）、笔记（`notes`）。
3. 打通完整读写与缓存持久化链路：**前端 UI → FastAPI API → Redis 缓存 → MySQL 持久化**。
4. 提供美观、可读写、支持状态观测的最小工作台界面，直观验证数据落盘、刷新恢复、重启恢复及缓存命中/失效行为。

### 1.3 非目标（本期不做）
- 登录注册、多用户与权限系统
- 复杂全文检索、数据分析图表、导出与备份
- 定时提醒、消息队列、云端同步
- 容器化（Docker）与生产环境部署脚本

---

## 2. 本地环境与实测约束

以下信息已于 2026-12-30 在本机只读实测确认：

| 组件 | 实测版本 / 地址 | 关键兼容与工程约束 |
|---|---|---|
| 操作系统 | Windows | 后端避免强依赖需本地 C++ 编译的 Python 包 |
| Python 工具链 | Python `3.14.2` / `uv 0.11.31` | 使用 `uv` 管理独立 `.venv` 与 `pyproject.toml`（若某依赖暂无 3.14 wheel，可通过 `uv` 指定兼容解释器版本） |
| Node 工具链 | Node `v26.15.1` / `pnpm 10.33.2` | 前端使用 `pnpm` 管理依赖与构建 |
| MySQL | `127.0.0.1:3306` / **`5.7.19`**（用户：`root`） | 1. 服务端默认字符集为 `utf8 / utf8_general_ci`，建库建表**必须显式指定 `utf8mb4 / utf8mb4_unicode_ci`**<br>2. 避免 MySQL 8 专属特性（`utf8mb4_0900_ai_ci`、CTE `WITH`、依赖 `CHECK` 约束）<br>3. 当前尚未创建 `mylifeplan` 数据库 |
| Redis | `127.0.0.1:6379` / **`5.0.14.1`**（Windows standalone） | **重要**：实测该版本**不支持 Redis 6+ 双参数 ACL 认证（`AUTH default <password>` 会报 `ERR wrong number of arguments for 'auth' command`）**。客户端连接时必须仅传递密码（留空 `REDIS_USERNAME`，采用单参数 `AUTH <password>`） |

> **安全规范**：本地密码**不写入**代码仓库、`PRD.md` 或任何受 Git 跟踪的文件。实际连接凭据统一配置在已加入 `.gitignore` 的 `backend/.env` 中；仓库仅提交带占位符的 `backend/.env.example` 与 `frontend/.env.example`。

---

## 3. 系统架构与目录结构

### 3.1 总体架构

```mermaid
flowchart LR
    UI["Frontend (Vite + React + TS)<br/>Tailwind CSS + shadcn/ui"] -->|REST JSON /api/v1| API["FastAPI Router<br/>api/v1"]
    API --> SVC["Service Layer<br/>业务逻辑 + Cache-Aside"]
    SVC <-->|读缓存 / 写失效<br/>TTL + mlp:*| REDIS[("Redis 5.0.14.1<br/>127.0.0.1:6379")]
    SVC --> REPO["Repository Layer<br/>SQLAlchemy 2.0 CRUD"]
    REPO --> MYSQL[("MySQL 5.7.19<br/>127.0.0.1:3306 / mylifeplan")]
```

### 3.2 仓库目录（严格前后端分离）

前后端作为两个完全独立的工程目录，拥有各自独立的依赖、环境变量、启动与构建流程：

```text
MyLifePlanProject/
├─ README.md                 # 项目简介与前后端分别启动说明
├─ PRD.md                    # 本文档
├─ .gitignore                # 忽略 .venv、node_modules、.env、dist、__pycache__ 等
├─ backend/                  # 【独立 Python 后端工程】
│  ├─ pyproject.toml         # uv 依赖与 ruff / pytest 配置
│  ├─ uv.lock
│  ├─ .env.example           # 环境变量模板（无真实密码）
│  ├─ .env                   # 本地环境变量（gitignore，不入库）
│  ├─ alembic.ini
│  ├─ alembic/
│  │  ├─ env.py
│  │  └─ versions/           # 数据库迁移脚本
│  ├─ app/
│  │  ├─ main.py             # FastAPI 应用入口、CORS、异常处理、lifespan
│  │  ├─ core/
│  │  │  ├─ config.py        # pydantic-settings 配置读取
│  │  │  ├─ exceptions.py    # 业务异常与统一错误响应
│  │  │  ├─ response.py      # 统一响应信封 { code, message, data, meta }
│  │  │  └─ logging.py       # 结构化日志配置
│  │  ├─ db/
│  │  │  ├─ mysql.py         # SQLAlchemy Engine、SessionLocal、Base
│  │  │  └─ redis.py         # redis-py 连接池封装（兼容 Redis 5.x 无用户名认证）
│  │  ├─ models/             # ORM 实体（goal.py / milestone.py / note.py）
│  │  ├─ schemas/            # Pydantic v2 DTO（请求/响应/枚举）
│  │  ├─ repositories/       # 纯数据访问层（只负责 SQL 读写）
│  │  ├─ services/           # 业务逻辑 + Redis 缓存策略
│  │  └─ api/
│  │     └─ v1/              # 薄路由层（health / dashboard / goals / milestones / notes）
│  └─ tests/                 # pytest 冒烟与链路测试
└─ frontend/                 # 【独立 React 前端工程】
   ├─ package.json           # pnpm 依赖与脚本
   ├─ pnpm-lock.yaml
   ├─ .env.example           # VITE_API_BASE_URL 模板
   ├─ .env                   # 本地环境变量（gitignore，不入库）
   ├─ index.html
   ├─ vite.config.ts
   ├─ tsconfig.json
   ├─ components.json        # shadcn/ui 配置
   └─ src/
      ├─ main.tsx
      ├─ app/                # 路由、QueryClientProvider、ThemeProvider
      ├─ components/
      │  ├─ ui/              # shadcn/ui 组件库
      │  └─ layout/          # 侧边栏、顶栏、MySQL/Redis 状态徽章
      ├─ lib/                # API 客户端封装、日期/样式工具函数
      ├─ features/
      │  ├─ dashboard/       # 总览页与链路观测卡片
      │  ├─ goals/           # 目标管理（列表、筛选、弹窗表单、详情抽屉）
      │  ├─ milestones/      # 里程碑清单与进度联动
      │  └─ notes/           # 笔记分栏编辑
      └─ styles/             # Tailwind CSS 与浅/深色主题变量
```

---

## 4. 技术栈选型

### 4.1 后端（Python）
- **Web 框架**：FastAPI（自动生成 `/docs` OpenAPI 文档）
- **包与环境管理**：`uv`
- **ORM 与迁移**：SQLAlchemy 2.0 + Alembic
- **MySQL 驱动**：`PyMySQL`（纯 Python，兼容 MySQL 5.7.19）
- **Redis 客户端**：`redis-py`
- **配置与数据校验**：`pydantic-settings` + Pydantic v2
- **质量与测试**：`pytest`、`httpx`、`ruff`

### 4.2 前端（现代工作台 UI）
- **核心框架**：Vite + React + TypeScript
- **UI 与视觉**：**Tailwind CSS + shadcn/ui**（基于 Radix UI，清爽克制的 Notion / Linear 风格）+ **Lucide React** 图标
- **路由**：React Router
- **服务端状态**：TanStack Query（自动缓存、加载/错误态、写后刷新）
- **表单与校验**：React Hook Form + Zod
- **消息通知**：Sonner（Toast 提示）
- **主题**：浅色 / 深色模式切换

---

## 5. 数据库设计（MySQL 5.7.19）

### 5.1 建库规范
目标数据库名：`mylifeplan`

```sql
CREATE DATABASE IF NOT EXISTS `mylifeplan`
  DEFAULT CHARACTER SET utf8mb4
  DEFAULT COLLATE utf8mb4_unicode_ci;
```

通用规则：
- 存储引擎：`InnoDB`
- 字符集与排序规则：`utf8mb4` / `utf8mb4_unicode_ci`
- 枚举字段采用 `VARCHAR(20)` 存储，由后端 Pydantic 与 Service 层强校验（不依赖 MySQL 5.7 中无效的 `CHECK` 约束）
- 目标进度百分比由所属 `milestones` 实时聚合计算，不在 `goals` 表冗余存储，保持单一数据源

### 5.2 实体关系图

```mermaid
erDiagram
    goals ||--o{ milestones : "contains (ON DELETE CASCADE)"
    goals ||--o{ notes : "relates (ON DELETE SET NULL)"

    goals {
        bigint_unsigned id PK
        varchar_200 title
        text description
        varchar_20 status "active | done | archived"
        varchar_20 priority "low | medium | high"
        date target_date "nullable"
        datetime created_at
        datetime updated_at
    }

    milestones {
        bigint_unsigned id PK
        bigint_unsigned goal_id FK
        varchar_200 title
        date due_date "nullable"
        tinyint_1 is_done "0 | 1"
        int sort_order
        datetime created_at
        datetime updated_at
    }

    notes {
        bigint_unsigned id PK
        bigint_unsigned goal_id FK "nullable"
        varchar_200 title
        text content
        datetime created_at
        datetime updated_at
    }
```

### 5.3 表结构明细

#### 表 1：`goals`（目标）
| 字段名 | 类型 | 约束 | 默认值 | 说明 |
|---|---|---|---|---|
| `id` | `BIGINT UNSIGNED` | PK, AUTO_INCREMENT | — | 主键 |
| `title` | `VARCHAR(200)` | NOT NULL | — | 目标标题 |
| `description` | `TEXT` | NULL | NULL | 目标说明 |
| `status` | `VARCHAR(20)` | NOT NULL, INDEX(`idx_goals_status`) | `'active'` | 状态：`active` / `done` / `archived` |
| `priority` | `VARCHAR(20)` | NOT NULL | `'medium'` | 优先级：`low` / `medium` / `high` |
| `target_date` | `DATE` | NULL | NULL | 期望完成日期 |
| `created_at` | `DATETIME` | NOT NULL | `CURRENT_TIMESTAMP` | 创建时间 |
| `updated_at` | `DATETIME` | NOT NULL | `CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` | 更新时间 |

#### 表 2：`milestones`（里程碑）
| 字段名 | 类型 | 约束 | 默认值 | 说明 |
|---|---|---|---|---|
| `id` | `BIGINT UNSIGNED` | PK, AUTO_INCREMENT | — | 主键 |
| `goal_id` | `BIGINT UNSIGNED` | NOT NULL, FK → `goals(id)` `ON DELETE CASCADE`, INDEX(`idx_milestones_goal_id`) | — | 所属目标 ID |
| `title` | `VARCHAR(200)` | NOT NULL | — | 里程碑标题 |
| `due_date` | `DATE` | NULL | NULL | 截止日期 |
| `is_done` | `TINYINT(1)` | NOT NULL | `0` | 是否完成：`0` 未完成 / `1` 已完成 |
| `sort_order` | `INT` | NOT NULL | `0` | 展示排序权重 |
| `created_at` | `DATETIME` | NOT NULL | `CURRENT_TIMESTAMP` | 创建时间 |
| `updated_at` | `DATETIME` | NOT NULL | `CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` | 更新时间 |

#### 表 3：`notes`（笔记）
| 字段名 | 类型 | 约束 | 默认值 | 说明 |
|---|---|---|---|---|
| `id` | `BIGINT UNSIGNED` | PK, AUTO_INCREMENT | — | 主键 |
| `goal_id` | `BIGINT UNSIGNED` | NULL, FK → `goals(id)` `ON DELETE SET NULL`, INDEX(`idx_notes_goal_id`) | NULL | 关联目标 ID（可空，支持独立随手记） |
| `title` | `VARCHAR(200)` | NOT NULL | `''` | 笔记标题 |
| `content` | `TEXT` | NOT NULL | — | 笔记正文 |
| `created_at` | `DATETIME` | NOT NULL, INDEX(`idx_notes_created_at`) | `CURRENT_TIMESTAMP` | 创建时间 |
| `updated_at` | `DATETIME` | NOT NULL | `CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` | 更新时间 |

> 扩展备注：若后续需要把笔记细化挂载到具体里程碑，可在迭代中通过 Alembic 新增可空列 `milestone_id`。

---

## 6. Redis 缓存设计（Cache-Aside）

### 6.1 连接与兼容策略
- 统一 Key 前缀：`mlp:`，默认逻辑库：`DB 0`。
- 由于本机 Redis 为 **`5.0.14.1`**，连接池配置约定：
  - 当 `REDIS_USERNAME` 为空字符串或 `default`（且检测到单参数认证模式）时，**不向 `redis-py` 传入 `username`**，确保发送单参数 `AUTH <password>`。
  - 默认 `REDIS_USERNAME=` 留空；未来升级到 Redis 6+ 并启用多用户 ACL 时再填写用户名即可。
- 设置合理超时（如 `socket_connect_timeout=2`, `socket_timeout=2`），避免数据库异常拖死请求。

### 6.2 Key 命名与失效矩阵
| Key 模式 | 数据内容 | TTL | 触发失效的写操作 |
|---|---|---|---|
| `mlp:dashboard:summary` | 总览统计、活跃目标进度与最近笔记 | `60s` | `goals` / `milestones` / `notes` 任意增删改 |
| `mlp:goals:list:{status}` | 目标列表（`status` 为 `all` / `active` / `done` / `archived`，含里程碑统计进度） | `120s` | `goals` 增删改、`milestones` 增删改 |
| `mlp:goals:detail:{id}` | 单个目标详情 | `120s` | 该目标的更新/删除、所属里程碑增删改 |

**一致性和降级策略**：
- **先写 MySQL、提交事务成功后再 `DEL` 对应 Redis Key**，防止脏数据写回缓存。
- 读接口统一在响应 `meta.cache` 中返回 `"hit"`（命中 Redis）、`"miss"`（回源 MySQL 并回填 Redis）或 `"bypass"`（非缓存接口或 Redis 临时不可用时回源 MySQL）。
- Redis 临时断开时：`/api/v1/health` 必须如实返回 `redis.status = "down"`（绝不伪装正常），业务接口记录告警日志并允许降级直读 MySQL，保证研发排查清晰。

---

## 7. API 接口契约（`/api/v1`）

### 7.1 统一响应格式
成功响应：
```json
{
  "code": 0,
  "message": "ok",
  "data": {},
  "meta": {
    "cache": "miss"
  }
}
```

错误响应（配合标准 HTTP 状态码 `400 / 404 / 422 / 500`）：
```json
{
  "code": 40401,
  "message": "Goal not found",
  "data": null,
  "meta": {}
}
```

### 7.2 接口清单

| 模块 | 方法与路径 | 查询/请求要点 | 响应与行为 |
|---|---|---|---|
| 健康检查 | `GET /api/v1/health` | 无 | 执行 MySQL `SELECT 1` 与 Redis `PING`，返回版本、连接状态、3 张表行数 |
| 总览 | `GET /api/v1/dashboard` | 无 | 统计卡片、活跃目标进度、最近 5 条笔记（走 Redis 缓存） |
| 目标 | `GET /api/v1/goals` | `?status=`（可选） | 目标列表，附带 `milestone_total` / `milestone_done` / `progress`（走缓存） |
| | `POST /api/v1/goals` | `{ title, description?, status?, priority?, target_date? }` | 创建目标并失效相关缓存 |
| | `GET /api/v1/goals/{id}` | 路径参数 `id` | 目标详情（走缓存） |
| | `PATCH /api/v1/goals/{id}` | 局部更新字段 | 更新目标并失效相关缓存 |
| | `DELETE /api/v1/goals/{id}` | 路径参数 `id` | 删除目标（级联删里程碑、关联笔记 `goal_id` 置空）并失效缓存 |
| 里程碑 | `GET /api/v1/milestones` | `?goal_id=`（可选） | 里程碑列表（按 `sort_order`, `id` 排序） |
| | `POST /api/v1/milestones` | `{ goal_id, title, due_date?, sort_order? }` | 创建里程碑（校验目标存在）并失效目标与总览缓存 |
| | `PATCH /api/v1/milestones/{id}` | `{ title?, due_date?, is_done?, sort_order? }` | 更新/勾选完成并失效目标与总览缓存 |
| | `DELETE /api/v1/milestones/{id}` | 路径参数 `id` | 删除里程碑并失效目标与总览缓存 |
| 笔记 | `GET /api/v1/notes` | `?goal_id=`（可选，传 `unlinked` 查独立笔记） | 笔记列表（按 `updated_at` 倒序） |
| | `POST /api/v1/notes` | `{ goal_id?, title?, content }` | 创建笔记并失效总览缓存 |
| | `PATCH /api/v1/notes/{id}` | `{ goal_id?, title?, content? }` | 更新笔记并失效总览缓存 |
| | `DELETE /api/v1/notes/{id}` | 路径参数 `id` | 删除笔记并失效总览缓存 |

### 7.3 CORS 与本地联调
- 后端默认端口：`8000`（`http://127.0.0.1:8000`，Swagger 文档位于 `/docs`）
- 前端默认端口：`5173`（`http://localhost:5173`）
- 通过 `backend/.env` 中的 `CORS_ORIGINS` 显式放行前端开发源。

---

## 8. 前端页面与 UI/UX 设计

### 8.1 视觉风格
- 整体定位：**清爽、克制的现代个人规划工作台**（类似 Linear / Notion 的留白、微边框与层次感）。
- 主题能力：内置 **浅色 / 深色模式** 一键切换。
- 色彩与排版：中性灰底色 + 柔和主色强调进度与重点状态；优先使用清晰无衬线字体（中文兼容系统黑体 / PingFang SC / Microsoft YaHei）。

### 8.2 全局布局
- **左侧可折叠导航栏**：品牌标识（MyLifePlan）+ 总览 / 目标 / 里程碑 / 笔记 4 个导航项。
- **顶部栏**：当前页面标题、**MySQL / Redis 实时状态徽章**（点击可查看 `/health` 详情与延迟）、快捷新建按钮、主题切换开关。

### 8.3 页面功能清单
1. **总览 `/`**
   - 4 张指标卡：进行中目标数、已完成里程碑数、笔记总数、最近缓存状态（`hit/miss`）
   - 活跃目标进度列表（带可视化进度条，点击进入对应目标）
   - 最近笔记卡片列表
   - 链路健康状态面板（MySQL 版本与状态、Redis 版本与状态）
2. **目标 `/goals`**
   - 状态筛选 Tab（全部 / 进行中 / 已完成 / 已归档）
   - 卡片网格展示（标题、优先级徽章、目标日期、里程碑进度条）
   - 弹窗表单新建 / 编辑目标，支持删除确认
   - 详情抽屉：联动展示该目标下的里程碑与笔记，可直接新增、勾选或跳转
3. **里程碑 `/milestones`**
   - 按目标筛选或分组清单视图
   - 一键勾选完成/取消完成（即时持久化并触发目标进度刷新）
   - 新增、编辑截止日期、删除里程碑
4. **笔记 `/notes`**
   - 左右分栏布局：左侧笔记列表（支持筛选全部 / 仅独立 / 指定目标），右侧编辑区
   - 支持标题、关联目标选择、正文编辑保存与删除（带未保存提醒）

### 8.4 交互质量要求
- 统一加载态（骨架屏 / Spinner）、空状态提示与错误重试按钮
- 所有写操作完成后通过 Sonner Toast 给予清晰反馈
- 前端表单与后端 Pydantic 使用一致的必填与长度约束

---

## 9. 环境变量模板

### 9.1 `backend/.env.example`
```env
APP_ENV=development
APP_HOST=127.0.0.1
APP_PORT=8000
CORS_ORIGINS=["http://localhost:5173","http://127.0.0.1:5173"]

# MySQL 5.7.19
MYSQL_HOST=127.0.0.1
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASSWORD=your_mysql_password
MYSQL_DATABASE=mylifeplan

# Redis 5.0.14.1（注意：Redis 5.x 不支持 ACL 用户名，请保持 REDIS_USERNAME 为空）
REDIS_HOST=127.0.0.1
REDIS_PORT=6379
REDIS_USERNAME=
REDIS_PASSWORD=your_redis_password
REDIS_DB=0
REDIS_KEY_PREFIX=mlp:
REDIS_DEFAULT_TTL=120
```

### 9.2 `frontend/.env.example`
```env
VITE_API_BASE_URL=http://127.0.0.1:8000
```

---

## 10. 实施计划与验收标准（DoD）

### 10.1 实施阶段
1. **阶段一：仓库与数据库准备** — 完善 `.gitignore`，在本地 MySQL 5.7.19 创建 `mylifeplan` 库（`utf8mb4`）。
2. **阶段二：后端骨架** — 用 `uv` 初始化 `backend/`，完成分层代码、SQLAlchemy 模型、Alembic 初始迁移、Redis 5.x 兼容封装及 `/api/v1` 路由与 `pytest` 冒烟测试。
3. **阶段三：前端骨架** — 用 `pnpm` 初始化 `frontend/`，接入 Tailwind CSS + shadcn/ui + React Router + TanStack Query + RHF/Zod + Sonner，实现 4 个页面与深浅色主题。
4. **阶段四：全链路联调与验收** — 逐条核对以下验收标准，更新根目录 `README.md` 启动文档。

### 10.2 验收标准
- [ ] 前后端目录完全独立，可分别通过命令启动与构建，互不依赖彼此的运行时。
- [ ] `alembic upgrade head` 成功在 MySQL `mylifeplan` 库中创建 `goals`、`milestones`、`notes` 3 张表（`InnoDB`、`utf8mb4_unicode_ci`、外键与索引完整）。
- [ ] `GET /api/v1/health` 返回 MySQL（`5.7.19`）与 Redis（`5.0.14.1`）均为 `up`，前端顶栏徽章显示双绿。
- [ ] 缓存闭环验证：连续请求 `GET /api/v1/goals` 观察 `meta.cache` 从 `miss` 变为 `hit`；新增/修改目标或里程碑后再次请求变为 `miss` 并刷新数据。
- [ ] 持久化验证：在前端完成目标 → 里程碑 → 笔记增删改后，**刷新浏览器**与**重启后端服务**，数据依然完整从 MySQL 恢复。
- [ ] 外键行为验证：删除某目标后，其名下里程碑被级联删除，关联笔记被保留且 `goal_id` 置为 `NULL`。
- [ ] 质量检查通过：后端 `pytest` 与 `ruff check` 通过；前端 `tsc --noEmit` 与 `pnpm build` 通过。
- [ ] 安全检查通过：Git 工作区中不包含任何真实密码或 `.env` 文件。
