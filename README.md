# LineGuard MES

LineGuard MES 是面向制造产线的巡检、防错、监控、告警与审核一体化系统。  
技术栈：FastAPI + SQLAlchemy + MySQL + Redis + React + TypeScript + Ant Design。

## 文档导航

- 产品说明：`docs/产品说明.md`
- 培训与使用手册：`docs/培训使用说明.md`

## 核心能力

- 产线管理：维护产线基础信息、分类、车间与客户维度
- 设备管理：维护设备台账、二维码、负责人、状态与备注
- 巡检管理：扫码一致性校验、图片上传、定位打点、记录追溯
- 问题管理：发现、提交、指派、处理、复核、关闭的全流程闭环
- 设备监控：心跳上报、在线离线扫描、异常状态汇总
- 设备拓扑：设备父子关系、画布拖拽定位、告警定位联动
- 防错管理：防错日志记录、拦截统计、实时告警推送
- 审核管理：审计日志查询、审核模式开关、审计视图
- 可视化大屏：设备在线、巡检、问题、防错、响应效率等指标

## 系统架构

```text
前端（React + Vite）
  └─ 通过 /api 调用后端 REST 接口
后端（FastAPI）
  ├─ MySQL：业务数据（用户、产线、设备、巡检、问题、防错、告警）
  └─ Redis：实时事件队列、系统开关（审核模式）
实时能力
  └─ WebSocket /ws/alerts 推送告警与防错事件
```

## 目录结构

```text
.
├─ backend
│  ├─ app
│  │  ├─ api
│  │  ├─ core
│  │  ├─ db
│  │  ├─ models
│  │  ├─ schemas
│  │  └─ services
│  ├─ scripts
│  ├─ sql
│  │  ├─ schema.sql
│  │  └─ seed.sql
│  ├─ .env.example
│  ├─ Dockerfile
│  └─ requirements.txt
├─ frontend
│  ├─ src
│  ├─ vite.config.ts
│  ├─ Dockerfile
│  └─ package.json
├─ docs
│  ├─ 产品说明.md
│  └─ 培训使用说明.md
└─ 、
```

## 角色与权限

- 管理员：全模块管理与配置
- MES工程师：产线、设备、监控、防错等维护
- 巡检工程师：巡检与问题上报
- 质量工程师：问题与防错数据处理、审核协作
- 审核员：审核模式与审计查询

## 本地开发启动（非 Docker）

### 1) 环境要求

- Python 3.11+
- Node.js 18+
- MySQL 8.0+（推荐本机 3306）
- Redis 6.0+

### 2) 后端配置

复制并修改环境变量：

```bash
cd backend
cp .env.example .env
```

推荐配置示例：

```env
SECRET_KEY=change-this-secret-in-production
MYSQL_URL=mysql+pymysql://lineguard:lineguard9090@127.0.0.1:3306/lineguard
REDIS_URL=redis://127.0.0.1:6379/0
CORS_ORIGINS=http://localhost:5173,http://127.0.0.1:5173
UPLOAD_DIR=/absolute/path/to/mes/backend/uploads
```

### 3) 初始化数据库

创建数据库与账号（示例）：

```sql
CREATE DATABASE IF NOT EXISTS lineguard DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER IF NOT EXISTS 'lineguard'@'127.0.0.1' IDENTIFIED BY 'lineguard9090';
GRANT ALL PRIVILEGES ON lineguard.* TO 'lineguard'@'127.0.0.1';
FLUSH PRIVILEGES;
```

执行后端建表与默认账号初始化：

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -c "from app.db.session import engine; from app.models import Base; Base.metadata.create_all(bind=engine)"
python -m scripts.seed_data
```

### 4) 启动后端

```bash
cd backend
source .venv/bin/activate
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

### 5) 启动前端

```bash
cd frontend
npm install
npm run dev -- --host 0.0.0.0 --port 5173
```

前端开发代理已配置 `/api -> http://127.0.0.1:8000`。

### 6) 访问地址

- 前端：http://localhost:5173
- 后端 OpenAPI：http://localhost:8000/docs
- 健康检查：http://localhost:8000/health

## 默认账号

默认密码均为 `123456`：

- admin（系统管理员）
- mes_engineer（MES工程师）
- inspection_engineer（巡检工程师）
- quality_engineer（质量工程师）
- auditor（客户审核员）

## 演示数据导入

- 基础账号：执行 `python -m scripts.seed_data`
- 完整演示数据：使用 `backend/sql/schema.sql` 与 `backend/sql/seed.sql` 导入

## Docker 启动

```bash
docker compose up --build
```

默认端口：

- mysql: 3306
- redis: 6379
- backend: 8000
- frontend: 5173

## 关键接口清单

- 认证：`POST /api/auth/login`、`GET /api/auth/me`
- 产线：`GET/POST/PATCH/DELETE /api/lines/`
- 设备：`GET/POST/PATCH/DELETE /api/devices/`
- 巡检：`GET/POST /api/inspections/`
- 问题：`GET /api/issues/`、`POST /api/issues/discover`、`PATCH /api/issues/{issue_id}/action`
- 监控：`GET /api/monitor/summary`、`POST /api/monitor/heartbeat`
- 拓扑：`GET /api/topology/`、`POST /api/topology/positions`、`PATCH /api/topology/{topology_id}`
- 防错：`GET /api/pokayoke/`、`POST /api/pokayoke/logs`、`GET /api/pokayoke/stats`
- 告警：`GET /api/alarms/active`、`PATCH /api/alarms/{alarm_id}/ack`、`PATCH /api/alarms/{alarm_id}/resolve`
- 审核：`GET /api/audits/`、`GET/PUT /api/system/audit-mode`
- 文件上传：`POST /api/uploads/`

## 常见问题

- 登录失败：确认后端 `8000` 可访问、前端使用最新 `vite.config.ts` 代理配置
- 401 未授权：检查 token 是否存在于请求头 `Authorization: Bearer <token>`
- 巡检提交失败：需先上传至少一张图片后再提交巡检表单
