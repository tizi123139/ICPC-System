# ICPC 协会管理系统 · 后端

基于 `docs/ICPC协会管理系统-项目计划书.md` 与 `docs/ICPC协会管理系统-接口文档.yaml` 实现的 Spring Boot 后端，包含认证、会员、题库、训练、组队、集训、赛事、MBTI、推荐、统计与系统管理模块。

## 技术栈

| 分层 | 技术 |
|------|------|
| 运行时 | Java 17+（实测 JDK 25）、Spring Boot 3.5.6 |
| Web | Spring MVC、Bean Validation |
| 安全 | Spring Security + JWT（jjwt 0.12）+ BCrypt |
| 持久层 | MyBatis-Plus 3.5（分页、逻辑删除、自动填充） |
| 数据库 | MySQL 8.0 |
| 缓存 | Redis 7（JWT 登出黑名单 + Spring Cache 热点缓存） |
| 文档 | springdoc-openapi（Swagger UI） |
| 构建 | Maven |

## 目录结构

```
backend/
├─ pom.xml
├─ docker-compose.yml                 # 本地 MySQL + Redis
└─ src/main/
   ├─ java/com/scuec/icpc/
   │  ├─ IcpcSystemApplication.java
   │  ├─ common/
   │  │  ├─ api/                      # ApiResponse / PageResult / PageQuery
   │  │  ├─ config/                   # Security、MyBatis-Plus、Redis 缓存、OpenAPI、初始化数据
   │  │  ├─ constant/                 # 角色编码与权限层级
   │  │  ├─ entity/                   # BaseEntity 审计字段
   │  │  ├─ enums/                    # 全部业务状态枚举
   │  │  ├─ exception/                # BusinessException + 全局异常处理
   │  │  ├─ log/                      # @AuditLog 操作审计切面
   │  │  └─ security/                 # JWT、UserPrincipal、SecurityUtils
   │  └─ module/
   │     ├─ auth/                     # 登录 / 登出 / 当前用户
   │     ├─ member/                   # 会员 CRUD、入会退会审批、档案
   │     ├─ tag/ problem/             # 知识点、题库、题解、OJ 导入
   │     ├─ training/                 # 训练、提交、榜单、能力雷达
   │     ├─ team/                     # 组队
   │     ├─ camp/                     # 寒假/暑假集训、报名、任务、考勤
   │     ├─ contest/                  # 校赛/XCPC/非 XCPC、报名、榜单、成绩
   │     ├─ reward/ assessment/       # 奖惩、考核
   │     ├─ mbti/ recommendation/     # MBTI 与个性化推荐
   │     ├─ statistics/ export/       # 统计与导出
   │     ├─ system/                   # 系统配置、角色、操作日志、文件记录
   │     ├─ file/                     # 文件上传
   │     └─ log/                      # 审计日志实体与 Mapper
   └─ resources/
      ├─ application.yml              # 公共配置
      ├─ application-dev.yml          # 开发环境（自动建表并导入演示数据）
      ├─ application-prod.yml         # 生产环境
      └─ db/schema.sql, db/data.sql   # 数据库 DDL 与演示数据
```

## 快速开始

### 1. 启动依赖

```bash
cd backend
docker compose up -d
```

启动 MySQL `localhost:3306`（root / root，库 `icpc_system`）与 Redis `localhost:6379`。也可以使用本机已安装的 MySQL / Redis。

### 2. 启动应用

```bash
mvn spring-boot:run
```

开发环境默认连接 `tizi1234 / Tizi6666`；使用 docker compose 的 root 账号时通过环境变量覆盖：

```bash
# Windows PowerShell
$env:DB_USERNAME='root'; $env:DB_PASSWORD='root'; mvn spring-boot:run

# macOS / Linux
DB_USERNAME=root DB_PASSWORD=root mvn spring-boot:run
```

开发配置 `spring.sql.init.mode=always`，每次启动都会执行 `db/schema.sql` 与 `db/data.sql`。脚本使用 `IF NOT EXISTS` / `INSERT IGNORE`，可重复执行，不会重复插入演示数据。`DataInitializer`（`app.init-data=true`）额外补齐角色字典与 MBTI 题目，生产环境请保持 `app.init-data=false`。

### 3. 访问

| 服务 | 地址 |
|------|------|
| 后端 API | http://localhost:8080/api/v1 |
| Swagger UI | http://localhost:8080/swagger-ui.html |
| OpenAPI JSON | http://localhost:8080/v3/api-docs |
| 上传文件 | http://localhost:8080/uploads/... |

### 4. 测试账号

演示账号由 `src/main/resources/db/data.sql` 导入，密码统一为 `123456`。

| 学号 | 姓名 | 角色 | 说明 |
|------|------|------|------|
| `1001` | 陈昊 | `OBSERVE_MEMBER` | 观察会员 |
| `1002` | 李知远 | `MEMBER` | 正式会员 |
| `1003` | 周雨桐 | `TEAM_LEADER` | 队长 |
| `1004` | 黄启帆 | `OFFICER` | 干事 |
| `1005` | 徐清越 | `ASSISTANT_COACH` | 助理教练 |
| `1006` | 赵子轩 | `PRESIDENT` | 会长 / 副会长 |
| `1007` | 顾明 | `ADVISOR` | 指导老师 |

另有学号 `2026201` ~ `2026210`（密码 `123456`）用于队伍与赛事演示。

登录示例：

```bash
curl -X POST http://localhost:8080/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"studentId":"1006","password":"123456"}'
```

后续请求携带 `Authorization: Bearer <token>`。

## 权限模型

当前业务使用 7 类角色，权限层级从高到低：

```
指导老师 ADVISOR > 会长/副会长 PRESIDENT > 助理教练 ASSISTANT_COACH
> 干事 OFFICER > 队长 TEAM_LEADER > 正式会员 MEMBER > 观察会员 OBSERVE_MEMBER
```

- 接口层使用 `@PreAuthorize("hasRole('...')")` 做层级校验（高角色自动继承低角色权限）。
- 需要“仅限某些角色”的场景（如组队仅正式会员/队长、入会审批仅干事/会长/指导老师、会员删除仅会长）使用 `SecurityUtils.hasAnyExactRole` / `requireAnyExactRole` 做精确校验。
- 历史角色 `MINISTER`、`LAB_MEMBER` 已合并进会长 / 正式会员，仅保留编码兼容。

## 配置项

开发环境（`application-dev.yml`）：

| 配置 | 默认值 | 说明 |
|------|--------|------|
| `DB_URL` | `jdbc:mysql://localhost:3306/icpc_system?...` | JDBC 连接串 |
| `DB_USERNAME` / `DB_PASSWORD` | `tizi1234` / `Tizi6666` | 数据库账号 |
| `spring.data.redis.host` / `port` | `localhost` / `6379` | Redis 连接（无密码） |
| `APP_JWT_SECRET` | 开发默认值 | 生产必须覆盖，≥32 字符 |
| `APP_JWT_EXPIRATION_SECONDS` | `43200` | Token 有效期（秒），默认 12 小时 |
| `CORS_ALLOWED_ORIGINS`（生产） | `https://icpc.scuec.edu.cn` | 允许跨域的前端地址 |

生产环境（`application-prod.yml`）通过环境变量提供 `DB_URL`、`DB_USERNAME`、`DB_PASSWORD`、`REDIS_HOST`、`REDIS_PORT`、`REDIS_PASSWORD`、`CORS_ALLOWED_ORIGINS`。

生产启动：

```bash
mvn clean package -DskipTests
java -jar target/icpc-system-1.0.0.jar --spring.profiles.active=prod
```

## Redis 缓存

| 缓存内容 | 缓存名 | TTL | 失效策略 |
|----------|--------|-----|----------|
| 知识点树 | `tagTree` | 24 小时 | 知识点新增 / 修改 / 删除时 `@CacheEvict` |
| 会员结构统计 | `statisticsMembers` | 60 秒 | TTL 到期自动刷新 |
| 训练数据汇总 | `statisticsTraining` | 60 秒 | key 包含起止日期，TTL 到期自动刷新 |

- 键前缀：`icpc:cache:`，便于在共享 Redis 实例中隔离。
- 序列化：Jackson JSON（开启默认类型信息），支持嵌套 DTO 与集合。
- JWT 登出黑名单使用 `jwt:blacklist:` 前缀，Redis 不可用时降级为仅依赖 Token 过期时间。

## 已实现的横切能力

- **统一响应**：`{ code, message, data }`，分页为 `{ total, page, size, records }`。
- **统一异常**：400 / 401 / 403 / 404 / 409 / 422 / 500。
- **JWT 鉴权**：无状态登录，Token 默认 12 小时；登出写入 Redis 黑名单。
- **参数校验**：`@Valid` + 全局异常处理，返回具体字段错误。
- **审计日志**：`@AuditLog("动作")` 自动记录操作人、路径、IP、耗时、状态。
- **逻辑删除**：MyBatis-Plus `@TableLogic`，业务表统一带 `deleted`。
- **自动填充**：`create_time` / `update_time`。
- **Swagger**：在线接口文档，支持 Bearer Token 调试。
- **文件上传**：按 `yyyy/MM` 分目录存储，返回 URL、原始文件名、大小。

## 接口覆盖

| 模块 | 路径前缀 | 状态 |
|------|----------|------|
| 认证 | `/api/v1/auth` | 登录、登出、当前用户 |
| 会员 | `/api/v1/members` | CRUD、入会/退会申请、审批、完整档案 |
| 知识点 | `/api/v1/tags` | 树查询、增删改（缓存） |
| 题库 | `/api/v1/problems` | 分页、详情、增删改、题解、OJ 导入占位、提交记录 |
| 训练 | `/api/v1/trainings` | CRUD、发布、提交、提交记录、ICPC 榜单、能力评估 |
| 组队 | `/api/v1/teams` | 查询、创建、更新、邀请/移除、教练确认 |
| 集训 | `/api/v1/camps` | 查询、发布、报名、审核、任务、签到、考勤 |
| 赛事 | `/api/v1/contests` | 查询、创建、报名、审核、提交、榜单、成绩、证书 |
| 奖惩 | `/api/v1/rewards`、`/api/v1/punishments` | 奖励与处分记录 |
| 考核 | `/api/v1/assessments` | 考核发布、成绩与审核 |
| MBTI | `/api/v1/mbti` | 题目、提交、结果（含发展建议） |
| 个性化推荐 | `/api/v1/recommendations` | 题目推荐、训练推荐 |
| 统计 | `/api/v1/statistics` | 会员结构、训练汇总（缓存） |
| 系统管理 | `/api/v1/system` | 操作日志、角色、系统配置、文件记录 |
| 导出 | `/api/v1/export` | 训练报表 CSV、证书 ZIP |
| 文件 | `/api/v1/files` | 通用上传 |

## 构建校验

```bash
cd backend
mvn -DskipTests compile   # 编译校验
mvn clean package         # 打包
```

> 后端目前以后端编译与接口联调为主，前端单元测试见 `icpc_frontend`。

## 待接入 / 扩展点

1. **OJ 判题集成**：训练与赛事提交先写入 `PENDING`，需接入 OJ 判题接口并轮询回写结果；`ProblemService#importFromOj` 当前为占位实现。
2. **证书 PDF 模板**：当前导出文本证书，可替换为 PDF 模板渲染。
3. **消息通知**：训练 / 报名结果可接入微信或 QQ 消息推送。
4. **数据权限细化**：当前按角色层级 + 本人 / 创建者校验，后续可按部门、队伍、集训名单细化。
5. **生产部署**：建议补充 Nginx 反向代理、HTTPS、数据库备份、Redis 持久化与日志采集。

## 数据库

- 完整 DDL：`src/main/resources/db/schema.sql`，共 27 张表。
- 演示数据：`src/main/resources/db/data.sql`，每类业务均含 10 条以上示例数据，脚本可重复执行。
- 手工初始化：

```bash
mysql -uroot -p < src/main/resources/db/schema.sql
mysql -uroot -p icpc_system < src/main/resources/db/data.sql
```

## 开发约定

- 包结构：`module/{模块}/controller|service|mapper|entity|dto`。
- DTO 使用嵌套静态类集中管理；Controller 只做参数接收与响应封装，业务写在 Service。
- 写操作加 `@Transactional`，关键操作加 `@AuditLog`。
- 新增接口需同步补充 `@PreAuthorize` 权限声明与 Swagger 注解。
- 修改知识点、统计数据等被缓存的数据时，注意同步失效对应缓存。
