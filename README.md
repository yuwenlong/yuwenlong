<div align="center">

# 于文龙 · Yu Wenlong

[![个人博客](https://img.shields.io/badge/Blog-yuwenlong.cn-blue?style=flat-square&logo=safari&logoColor=white)](https://www.yuwenlong.cn)
[![GitHub](https://img.shields.io/badge/GitHub-yuwenlong-181717?style=flat-square&logo=github)](https://github.com/yuwenlong)
[![Organization](https://img.shields.io/badge/Org-roomasec--dev-red?style=flat-square&logo=github)](https://github.com/roomasec-dev)
![Location](https://img.shields.io/badge/📍-北京-green?style=flat-square)

> **为了生活可以忍，侮辱技术就不行。**
</div>

---

## 🧑‍💻 关于我

北京的一名后端工程师，专注于**网络安全**与**云原生**基础设施建设。深度参与 [roomasec-dev](https://github.com/roomasec-dev) 组织，主导构建零信任网络访问（ZTNA）平台与威胁情报体系。

技术上务实，代码上认真。从 2015 年起持续在 GitHub 耕耘，历经 PHP 框架开发到 Go 微服务，再到 AI Agent 基础设施与安全分析的演进之路。

---

## 🛠️ 技术栈

**后端**

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

**前端**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)

**数据库 & 中间件**

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)

**基础设施 & 协议**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![gRPC](https://img.shields.io/badge/gRPC-244c5a?style=flat-square&logo=grpc&logoColor=white)
![Protobuf](https://img.shields.io/badge/Protobuf-AA344D?style=flat-square&logo=protocolbuffers&logoColor=white)

---

## 🚀 正在构建

在 [@roomasec-dev](https://github.com/roomasec-dev) 参与构建一套面向企业的网络安全平台（96 个仓库）：

| 方向 | 项目 | 简介 |
|------|------|------|
| 🔐 零信任 | `ztna-api` / `ztna-dynamic-control` / `ztna-edge` / `ztna-connector` / `ztna-connector-manager` / `ztna-edge-manager` / `ztna-filter` / `ztna-dns` / `ztna-clientless` / `ztna-iam-api` / `ztna-health` | ZTNA 完整平台：管控面、动态控制引擎、边缘节点、连接器、应用管控、DNS 解析、无客户端代理、统一认证与健康检测 |
| 👤 身份与权限 | `account_service` / `fastabac` / `tenant-service` / `admin-validate` | 统一身份授权服务（RBAC）、ABAC Go 实现、租户中心与管理校验 |
| 📊 XDR 数据 | `xdr-storage` / `xdr-router` / `xdr-search` / `ztna-statistical-center` | XDR 数据存储、路由、检索与统一统计中心 |
| 🛡 安全服务 | `edr-service` / `device-fingerprint` / `file-identifier` | 终端安全服务、设备指纹与文件识别 |
| 🤖 Agent 平台 | `one-agent` / `device-activation` / `app-store` / `content-publish` / `upload-sync` / `self-update` | 客户端 Agent 基础服务：设备激活、应用商店、内容发布、同步与自更新 |
| 🌐 网络基础库 | `net-common` | 从零构建的 Go 网络公共库 |
| ⚙️ 平台支撑 | `common_libs` / `app-builder` / `platform-common` / `platform-paas-deploy` / `sase-indicator-stat` | 公共基础库、应用构建器、平台公共库、PaaS 部署与 SASE 指标统计 |

---

## 📦 个人项目

### 🔒 [jh](https://github.com/yuwenlong/jh) `私有`

> 一个武侠题材的全栈 Web 在线聊天社区，融合江湖 RPG 成长要素与实时聊天

- 基于 Go + Gin + SQLite + WebSocket 的全栈实现，浏览器即可访问，无需客户端
- WebSocket 多房间实时聊天
- 完整武侠角色体系（武学/内力/体力/攻击/防御等属性）× 等级 × 装备 × 武功招式
- 战斗系统：PK 切磋、决斗、点穴/解穴、疗伤复活
- 经济系统：银行存取转账、股票市场、赌场（骰子·赛马）、当铺
- 社交系统：结婚、门派、BBS 论坛、日记、私信、NPC 对话
- 休闲玩法：家园种植、宠物养成、泡点闭关、打工签到
- 完整管理后台：排行榜、防沉迷、脏词过滤

### [jh-build](https://github.com/yuwenlong/jh-build)

> jh 游戏的 CI/CD 构建与部署流水线

- 自动化构建与发布
- Docker 镜像编排

### [glm-sniper](https://github.com/yuwenlong/glm-sniper)

> 🏴‍☠️ 智谱 GLM Coding Plan 自动抢购工具 — 每日 10:00 准时出击

- Playwright 驱动，浏览器自动化
- 支持定时任务、消息通知

### [CopilotLens](https://github.com/yuwenlong/CopilotLens)

> GitHub Copilot 使用情况分析与可视化工具

- 分析 Copilot 的使用数据
- 可视化展示使用趋势

### [longphp](https://github.com/yuwenlong/longphp)

> 一个简单的 PHP 开发框架

- 支持 CLI 与 WEB 双模式
- 遵循驼峰命名的路由约定
- 内置依赖注入（DI）、Model 层自动表名匹配
- 日志模块支持 `info` / `error` / `warn`
- 协议：木兰宽松许可证 v2

### [gfwlist](https://github.com/yuwenlong/gfwlist)

> The one and only one gfwlist here

- 长期维护的 gfwlist 订阅源

---

## 📈 数据统计

> 数据来源：GitHub API（含 @roomasec-dev 企业私有库），数据自动更新

| 指标 | 数值 |
|------|------|
| ⏳ GitHub 年限 | 11 年（2015 ~ 今） |
| 📦 参与组织仓库 | 96 个（@roomasec-dev） |
| 🔥 年度贡献 | 637 次（Commit/Issue/PR 合计） |
| 💬 年度 Commit | 611 次 |
| 🐛 年度 Issue | 23 个 |
| 🚀 年度 PR | 3 个 |

**语言占比（按组织仓库数）**

```
Go           ██████████████████████████████████████░░░░░  80.2%
Shell        ██░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░   4.2%
TypeScript   ██░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░   4.2%
Others       █████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  11.5%
```

<div align="center">

[![GitHub 统计](https://github-readme-stats.vercel.app/api?username=yuwenlong&show_icons=true&theme=dark&count_private=true&hide_title=true)](https://github.com/anuraghazra/github-readme-stats)
</div>

---

## 🏅 成就
- 🦈 **Pull Shark** — 持续通过 Pull Request 推动代码合并
- 🌌 **Arctic Code Vault Contributor** — 代码已存入北极代码保险库
