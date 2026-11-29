# ICPC 协会管理系统 · 前端

基于 Vue 3 + TypeScript + Vite 的单页应用，对接 `backend` 提供的 `/api/v1` 接口。

## 技术栈

| 分层 | 技术 |
|------|------|
| 框架 | Vue 3（Composition API + `<script setup>`） |
| 语言 | TypeScript |
| 构建 | Vite |
| UI | Element Plus |
| 状态 | Pinia |
| 路由 | Vue Router |
| 图表 | ECharts（BaseChart 封装） |
| 请求 | Axios（统一拦截器与错误提示） |
| 测试 | Vitest + Testing Library |

## 目录结构

```
icpc_frontend/
├─ public/
├─ src/
│  ├─ api/            # 按模块拆分的接口封装
│  ├─ components/     # PageHeader、StatusTag、EmptyState、BaseChart 等通用组件
│  ├─ config/         # 导航菜单配置
│  ├─ directives/     # v-permission 权限指令
│  ├─ layouts/        # 应用主框架
│  ├─ router/         # 路由与登录守卫
│  ├─ stores/         # Pinia（登录态、用户信息）
│  ├─ styles/         # 全局样式与设计变量
│  ├─ types/          # 接口与业务类型定义
│  ├─ utils/          # 字典、格式化工具
│  └─ views/          # 各业务页面（会员、题库、训练、集训、赛事、MBTI、统计、系统等）
├─ .env.development
├─ vite.config.ts
└─ package.json
```

## 快速开始

```bash
cd icpc_frontend
npm install
npm run dev
```

开发地址 http://localhost:5173。`vite.config.ts` 已将 `/api` 代理到 `http://localhost:8080`，启动前请确保后端已运行。

## 环境变量

配置位于 `.env.development`：

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `VITE_API_BASE_URL` | `/api/v1` | 接口基础路径，生产可改为完整域名 |
| `VITE_USE_MOCK` | `false` | 是否启用本地 Mock；当前关闭，直接使用真实后端 |

## 常用命令

```bash
npm run dev          # 开发服务器（热更新）
npm run type-check   # vue-tsc 类型检查
npm run test:run     # Vitest 单次运行
npm run build        # 类型检查 + 生产构建
npm run preview      # 预览构建产物
```

## 登录与权限

- 登录使用学号 + 密码，成功后 Token 存入 localStorage，后续请求自动携带 `Authorization: Bearer <token>`。
- 页面与按钮通过 `useAuthStore().hasRole([...])` 及 `v-permission` 指令按角色控制展示。
- 演示账号密码统一为 `123456`：`1001` 观察会员、`1002` 正式会员、`1003` 队长、`1004` 干事、`1005` 助理教练、`1006` 会长、`1007` 指导老师。

## 约定

- 页面统一从 `@/api/*` 调用接口，不在组件内直接使用 Axios。
- 业务枚举文案集中在 `src/utils/dict.ts`，新增后端枚举时需同步补充，避免渲染时取不到字典。
- 列表页统一使用 `PageHeader`、`EmptyState`、`StatusTag` 保持视觉一致。
