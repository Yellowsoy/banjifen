# 班级积分管理系统 — 完整备份与重建指南

> **备份包**：`banjifen`　|　**备份日期**：2026-12-21　|　**在线地址**：https://bj.5166966.xyz
> **Pages 项目**：`makers-w7oagnbkqiwd`　|　**GitHub 仓库**：https://github.com/Yellowsoy/banjifen
> **数据层**：SQLite + EdgeOne Blob (banjifen) + 冷备份 bj-data

本文件是该备份包的**总说明**，配合 `FILE-MANIFEST.md`（逐文件清单）一起阅读。
备份包完整包含：**源码（source/）+ 数据快照（data-snapshot/）+ 本说明文档**。

---

## 目录

1. [项目是什么](#1-项目是什么)
2. [备份包内容](#2-备份包内容)
3. [技术架构](#3-技术架构)
4. [数据说明](#4-数据说明)
5. [Blob 存储说明](#5-blob-存储说明)
6. [如何本地重建与运行](#6-如何本地重建与运行)
7. [如何重新部署到 EdgeOne Pages](#7-如何重新部署到-edgeone-pages)
8. [日常使用指南](#8-日常使用指南)
9. [环境变量清单](#9-环境变量清单)
10. [恢复清单（换机/迁移）](#10-恢复清单换机迁移)
11. [注意事项与已知限制](#11-注意事项与已知限制)

---

## 1. 项目是什么

「班级积分管理」——面向小学班主任的班级积分管理系统：花名册导入 / 实时加减分 / 积分排行 / 积分排座 / 积分商城 / 成绩分析与学习建议，配套「超级管理员 · 班主任 · 老师 · 班干部」四级角色权限。

v2.1+ 新增：学生档案（含家长联系方式）、数据备份与恢复、全量操作日志、家长免登录成绩查询口令。整套系统可完全私有部署：一个 Node.js 进程 + 一个 SQLite 文件；也可部署到 EdgeOne Pages（静态前端 + Node 云函数 + Blob 数据存储）。

## 2. 备份包内容

- `source/` — 完整仓库（121 个文件），含 `server/`（Node 后端）、`cloud-functions/`（EdgeOne 云函数）、`deploy/`（部署产物）、`public/`（前端）、`scripts/`（运维脚本）、`vendor/`（本地 xlsx 依赖）、`docs/`
- `data-snapshot/data/backup.json.gz` — SQLite 数据库的完整快照（来自 `bj-data` 数据仓库）
- 测试：74 项用例全绿（详见仓库 `server/test/`）

## 3. 技术架构

| 层 | 技术 |
|---|---|
| 服务端 | Node.js ≥18.17 + Express 5 |
| 数据库 | SQLite（本地用 sql.js / better-sqlite3，EdgeOne 用 sql.js + Blob 持久化） |
| 前端 | 原生 JS |
| 鉴权 | JWT（access + refresh token）+ 统一身份认证 SSO |
| 部署 | 本地 Node 进程 / EdgeOne Pages |
| 成本 | $0/月 |

## 4. 数据说明

`data-snapshot/data/backup.json.gz` 解开后是一个 SQLite 快照封装：

```json
{ "kind": "sqlite-snapshot", "version": 96, "backedUpAt": "...",
  "snapshotBase64": "<base64 编码的 SQLite 二进制>" }
```

把 `snapshotBase64` 做 base64 解码即可还原为 `.sqlite` 文件。数据库含 19 张表：

| 表 | 用途 |
|---|---|
| `classes` | 班级信息 |
| `accounts` | 账号（四级角色） |
| `students` | 学生档案（学号/生日/住址/家长联系方式） |
| `point_logs` | 加减分流水 |
| `quick_rules` | 快捷加减分规则 |
| `gifts` / `redemptions` | 积分商城礼品 / 兑换记录 |
| `exams` / `scores` | 考试 / 成绩 |
| `seat_plans` | 积分排座方案 |
| `recycle` | 回收站 |
| `admin_audit` / `operation_logs` | 管理审计 / 全量操作日志 |
| `query_tokens` | 家长免登录查成绩口令 |
| `platform_settings` | 平台设置 |
| `visit_daily` / `visit_page` | 访客统计 |
| `auth_sessions` | 会话 |
| `schema_migrations` | 数据库版本迁移 |

> 备份**不含密码明文**：恢复时密码会重置后下发（设计如此）。

## 5. Blob 存储说明

- **命名空间**：`banjifen`（EdgeOne 部署版用它持久化 SQLite 快照）
- 本地版用 `data/banjifen.sqlite` 文件；EdgeOne 版把 SQLite 快照存进 Blob。
- 每日冷备份到 GitHub `bj-data` 仓库（即本包的 `data-snapshot/`）。
- 恢复 Blob：把 `backup.json.gz` 里的 `snapshotBase64` 解码后写回 Blob 对应键。

## 6. 如何本地重建与运行

```bash
cd source
cp .env.example .env
# 编辑 .env：设置 JWT_SECRET（≥32 字符）、DB_FILE、超级管理员账号密码
npm install
npm run seed        # 首次初始化演示数据（可选）
npm start           # 启动，默认 http://localhost:3000
npm test            # 跑 74 项测试
```

## 7. 如何重新部署到 EdgeOne Pages

```bash
cd source
npm run build:edgeone     # 生成 deploy/edgeone-dist
npm run deploy:edgeone    # 需要 EDGEONE_TOKEN 环境变量
```

或关联 GitHub 仓库 `Yellowsoy/banjifen` 后 push `main` 自动部署。绑定域名 `bj.5166966.xyz`，并在控制台注入 `GH_BACKUP_TOKEN`、`BACKUP_SECRET` 等环境变量。

## 8. 日常使用指南

- 超级管理员 `admin`：管理全部班级、账号、密码、手机号与归属关系。
- 班主任/老师/班干部：按角色在各自班级内加减分、排座、管理商城。
- 家长：凭「口令 + 学号」在公开页面免登录查成绩。
- 数据备份：班级级 / 平台级 JSON 全量备份一键导出；上传即恢复。

## 9. 环境变量清单

| 变量 | 用途 |
|---|---|
| `PORT` / `NODE_ENV` | 服务端口 / 环境 |
| `JWT_SECRET` | JWT 签名密钥（≥32 字符，生产必改） |
| `ACCESS_TOKEN_TTL` / `REFRESH_TOKEN_TTL` | 令牌有效期 |
| `DB_FILE` | SQLite 文件路径 |
| `UPLOAD_DIR` | 上传目录 |
| `SUPER_USERNAME` / `SUPER_PASSWORD` | 初始超级管理员 |
| `DEMO_OWNER_USERNAME` / `DEMO_OWNER_PASSWORD` | 演示班主任账号 |
| `GH_BACKUP_TOKEN` / `BACKUP_SECRET` | EdgeOne 部署的备份凭证（敏感） |

## 10. 恢复清单（换机/迁移）

1. `source/` 放到新目录，`npm install`。
2. 还原数据：把 `data-snapshot/data/backup.json.gz` 里的 `snapshotBase64` 解码为 `.sqlite`，放到 `DB_FILE` 指定路径。
3. 配置 `.env`（**务必更换 JWT_SECRET 与默认密码**）。
4. `npm start` 验证登录与数据。
5. 重新部署（本地或 EdgeOne），导入 Blob 数据。

## 11. 注意事项与已知限制

- 开源协议 Apache 2.0，允许商用与闭源二次分发，需保留版权声明。
- 演示数据为虚构（示例学校、化名学生、138xxxx 测试手机号），由 `scripts/seed-demo.js` 生成。
- 恢复备份时密码会重置，需重新下发。
- `vendor/xlsx-0.20.3.tgz` 是本地依赖，勿删（package.json 里是 `file:` 引用）。


---

## 附：备份包通用说明

- **备份生成时间**：2026-12-21
- **数据来源**：GitHub 仓库（源码）+ EdgeOne Pages API（项目配置）+ 数据仓库（数据快照）
- **Blob 直读限制**：EdgeOne Pages Blob 的逐对象读取仅接受项目部署环境注入的凭证，外部 API Token 直读返回 403。因此数据备份采用官方每日冷备份（数据仓库）作为权威快照。
- **敏感信息**：环境变量中可能包含 API Token、密码等敏感项，本备份包以占位说明为主，实际值请以 EdgeOne 控制台为准，并妥善保管、定期轮换。
- **文件完整性**：逐文件清单见 `FILE-MANIFEST.md`；.tar.gz 压缩包为本目录的完整打包。

**恢复优先级**：源码 → 数据快照 → 环境变量 → 部署 → 域名绑定 → 功能验证。
