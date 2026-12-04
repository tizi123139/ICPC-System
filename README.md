# ICPC-System

中南民族大学计算机学院 ICPC 协会管理系统，覆盖会员档案、题库训练、组队集训、赛事报名与榜单、MBTI 测评、个性化推荐和数据统计等业务。

## 功能概览

- **账号与权限**：JWT 无状态登录，7 类角色，方法级权限校验
- **会员管理**：会员档案、入会 / 退会审批、奖励与处分
- **题库**：知识点树、题目增删改查、题解、OJ 批量导入
- **训练**：训练发布、代码提交、提交记录、ICPC 榜单、能力雷达
- **组队**：创建队伍、邀请成员、教练确认
- **集训**：寒暑假集训、报名审核、集训任务、考勤打卡
- **赛事**：校赛 / XCPC / 非 XCPC 赛事、报名审核、实时榜单、成绩与电子证书
- **扩展模块**：MBTI 测评与建议、个性化推荐、数据统计、系统管理

## 技术栈

| 端 | 技术 |
|----|------|
| 后端 | Java 17+（实测 JDK 25）、Spring Boot 3.5.6、Spring Security + JWT、MyBatis-Plus、MySQL 8、Redis 7、springdoc-openapi、Maven |
| 前端 | Vue 3、TypeScript、Vite、Element Plus、Pinia、Vue Router、ECharts、Axios |
| 测试 | Vitest + Testing Library（前端） |

## 目录结构

```
ICPC-System/
├─ backend/          # Spring Boot 后端（默认端口 8080）
├─ icpc_frontend/    # Vue 3 前端（默认端口 5173）
└─ docs/             # 项目计划书、接口手册、OpenAPI 规范、需求规格
```

## 快速开始

### 1. 环境要求

- JDK 17 及以上、Maven 3.9+
- Node.js 20+、npm
- MySQL 8.0、Redis 7（可用 Docker 启动）

### 2. 启动数据库与 Redis

```bash
cd backend
docker compose up -d
```

会启动 MySQL（`localhost:3306`，root / root，库 `icpc_system`）和 Redis（`localhost:6379`）。也可以直接使用本机已安装的 MySQL / Redis。

> 后端开发配置默认连接 `tizi1234 / Tizi6666`。若使用上面的 docker compose 账号，启动后端时覆盖环境变量：
>
> Windows PowerShell：`$env:DB_USERNAME='root'; $env:DB_PASSWORD='root'`
>
> macOS / Linux：`DB_USERNAME=root DB_PASSWORD=root mvn spring-boot:run`

首次启动后端会自动执行 `db/schema.sql` 与 `db/data.sql`：建表并写入演示数据。脚本全部使用 `IF NOT EXISTS` / `INSERT IGNORE`，可重复执行。

### 3. 启动后端

```bash
cd backend
mvn spring-boot:run
```

| 服务 | 地址 |
|------|------|
| API | http://localhost:8080/api/v1 |
| Swagger UI | http://localhost:8080/swagger-ui.html |
| OpenAPI JSON | http://localhost:8080/v3/api-docs |

### 4. 启动前端

```bash
cd icpc_frontend
npm install
npm run dev
```

前端地址 http://localhost:5173，`/api` 请求由 Vite 代理到 `http://localhost:8080`。`icpc_frontend/.env.development` 中 `VITE_USE_MOCK=false`，即直接使用真实后端数据。

### 5. 演示账号

密码统一为 `123456`，账号定义见 [backend/src/main/resources/db/data.sql](backend/src/main/resources/db/data.sql)。

| 学号 | 姓名 | 角色 |
|------|------|------|
| `1001` | 陈昊 | 观察会员 |
| `1002` | 李知远 | 正式会员 |
| `1003` | 周雨桐 | 队长 |
| `1004` | 黄启帆 | 干事 |
| `1005` | 徐清越 | 助理教练 |
| `1006` | 赵子轩 | 会长 / 副会长 |
| `1007` | 顾明 | 指导老师 |

### 6. 常用命令

```bash
# 后端
cd backend
mvn -DskipTests compile  # 编译校验
mvn clean package        # 打包

# 前端
cd icpc_frontend
npm run type-check       # vue-tsc 类型检查
npm run test:run         # Vitest 单次运行
npm run build            # 生产构建
```

## Redis 使用

Redis 用于 JWT 登出黑名单与热点数据缓存，键前缀为 `icpc:cache:`，与同实例其他业务隔离：

| 缓存内容 | 缓存名 | TTL | 失效方式 |
|----------|--------|-----|----------|
| 知识点树 | `tagTree` | 24 小时 | 知识点新增 / 修改 / 删除时清除 |
| 会员结构统计 | `statisticsMembers` | 60 秒 | 到期自动刷新 |
| 训练数据汇总 | `statisticsTraining` | 60 秒 | 按日期区间区分，到期自动刷新 |

> 缓存功能依赖 Redis 可用；Redis 不可用时，登出黑名单校验会降级为仅依赖 JWT 过期时间。

## 项目文档

- [项目计划书](docs/ICPC协会管理系统-项目计划书.md)
- [接口手册](docs/ICPC协会管理系统-接口手册.md)
- [OpenAPI 规范](docs/ICPC协会管理系统-接口文档.yaml)
- [软件需求规格说明书](docs/软件需求规格说明书.docx)

后端细节见 [backend/README.md](backend/README.md)，前端细节见 [icpc_frontend/README.md](icpc_frontend/README.md)。
