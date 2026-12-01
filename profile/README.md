<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)"
            srcset="https://farfarfun.com/brand/png/lockup-on-dark/funread-256.png">
    <img src="https://farfarfun.com/brand/png/lockup/funread-256.png"
         height="80" alt="farfarfun-read">
  </picture>
</p>

## 📖 farfarfun-read

[farfarfun](https://github.com/farfarfun) 的**阅读与书源产品线（FunRead · 书香随行）**，由主组织孵化成熟后独立为子组织。

本组织围绕「自定义书源解析 + 跨端阅读体验」，提供**两条互补的产品形态**，共享同一套书源生态：

1. **离线独立端（开箱即用）**：直接安装 Android 原生客户端 [funread-app](https://github.com/farfarfun-read/funread-app)，无需部署任何服务器，所有解析、本地电子书读取、朗读听书与 WebDAV 同步均在设备端完成。
2. **自托管全栈（B/C 端分离 · 全端协同）**：部署 [funread-api](https://github.com/farfarfun-read/funread-api)（基于 [funread](https://github.com/farfarfun-read/funread) 核心库）；B 端采集源管理使用 [funread-web](https://github.com/farfarfun-read/funread-web)，C 端全平台阅读器（含 Web 浏览器、移动端与桌面端）统一由 [funread-client](https://github.com/farfarfun-read/funread-client) 承接，解析、书架与阅读进度全部收敛在服务端。

```mermaid
flowchart LR
  subgraph Data["书源数据管线"]
    DAT["funread-dat (私有)<br/>采集 / 清洗 / 校验"] --> CACHE["funread-cache<br/>JSON 快照 / Pages 分发"]
  end

  subgraph Standalone["形态一：独立原生端（离线优先）"]
    APP["funread-app<br/>Android 原生独立阅读器<br/>内嵌规则引擎 + 本地书 + 局域网管理"]
  end

  subgraph SelfHosted["形态二：自托管全栈（B/C 端分离）"]
    CORE["funread<br/>Python 核心领域库"] --> API["funread-api<br/>自托管 REST 服务 :18811"]
    API --> WEB["funread-web（B 端）<br/>Vue 3 书源采集与管理后台 :8811"]
    API --> CLIENT["funread-client（C 端）<br/>Flutter 全端阅读器（含 Web / 移动 / 桌面）"]
  end

  CACHE -. "一键导入书源 / RSS" .-> APP
  CACHE -. "同步采集源" .-> API
  CORE -. "规则解析与校验" .-> DAT
```

---

## 📦 仓库定位总览

### 1. 独立原生客户端（无需服务端）

| 仓库 | 技术栈 | 定位 | 交付 |
|------|--------|------|------|
| <img src="https://farfarfun.com/brand/png/icon/funread-64.png" alt="" width="28"> [funread-app](https://github.com/farfarfun-read/funread-app) | ![Kotlin](https://img.shields.io/badge/Kotlin-Android-7F52FF?style=flat-square) | **Android 原生独立阅读器**（`com.farfarfun.funread`）。内置完整书源引擎（CSS / XPath / JSONPath / 正则 / Rhino JS）、多格式本地电子书（TXT / EPUB / PDF / MOBI / AZW3 / UMD）、RSS 订阅、替换净化、TTS / 听书、WebDAV 同步与内嵌局域网服务 | [![Release](https://img.shields.io/github/v/release/farfarfun-read/funread-app?style=flat-square)](https://github.com/farfarfun-read/funread-app/releases) |

### 2. 自托管全栈服务（B 端管理 + C 端全平台阅读）

| 仓库 | 技术栈 | 定位 | 交付 |
|------|--------|------|------|
| <img src="https://farfarfun.com/brand/png/icon/funread-64.png" alt="" width="28"> [funread](https://github.com/farfarfun-read/funread) | ![Python](https://img.shields.io/badge/Python-Core_Lib-3776AB?style=flat-square) | **核心领域库**。提供书源与 RSS 规则解析引擎、阅读服务层、采集源数据模型、校验与批量处理能力，是 `funread-api` 与数据管线的共同底座 | [![PyPI](https://img.shields.io/pypi/v/funread?style=flat-square)](https://pypi.org/project/funread/) |
| [funread-api](https://github.com/farfarfun-read/funread-api) | ![Python](https://img.shields.io/badge/Python-REST_API-3776AB?style=flat-square) | **自托管后端服务**（默认 `:18811`）。基于 `funread` 暴露统一 `/api/v1` 接口，收敛采集源管理、搜索抓取、正文解析、书架与多设备阅读进度同步 | [![PyPI](https://img.shields.io/pypi/v/funread-api?style=flat-square)](https://pypi.org/project/funread-api/) |
| [funread-web](https://github.com/farfarfun-read/funread-web) | ![Vue](https://img.shields.io/badge/Vue-3-42b883?style=flat-square) ![TS](https://img.shields.io/badge/TypeScript-3178c6?style=flat-square) | **B 端书源采集与管理后台**（默认 `:8811`）。专注于书源 / 订阅源的采集、配置、校验、运维管理与 `/api` 反代，**不再提供 C 端 Web 阅读器** | `funread-web` |
| [funread-client](https://github.com/farfarfun-read/funread-client) | ![Flutter](https://img.shields.io/badge/Flutter-Web_%7C_Mobile_%7C_Desktop-02569B?style=flat-square) | **C 端全平台阅读客户端**（Web / Android / iOS / Windows / macOS / Linux）。统一承接包括 **Web 浏览器阅读器**在内的全端阅读体验，对接 `funread-api` `/api/v1` 契约，业务逻辑收敛在服务端 | GitHub Releases |

### 3. 书源数据生产与快照分发

| 仓库 | 类型 | 定位 | 分发入口 |
|------|------|------|----------|
| [funread-cache](https://github.com/farfarfun-read/funread-cache) | 公开快照 | **书源与 RSS 快照分发仓库**。托管分片书源 JSON、订阅源索引与 HTML 统计报告，经 GitHub Pages 分发并同步至 Gitee，供客户端直接订阅或导入 | [书源快照](https://farfarfun-read.github.io/funread-cache/funread/legado/snapshot/lasted/book/index.html) · [RSS 快照](https://farfarfun-read.github.io/funread-cache/funread/legado/snapshot/lasted/rss/index.html) |
| `funread-dat` | 私有管线 | **内部数据生产与归档仓库**。负责定时抓取、清洗、校验书源与 RSS 订阅源，通过 `fundrive` 自动发布快照至 `funread-cache` | 仅内部维护 |

### 4. 联合开发与组织治理

| 仓库 | 定位 |
|------|------|
| [funread-dev](https://github.com/farfarfun-read/funread-dev) | **联合开发与治理总仓**。通过 Git 子模块锁定各子仓库版本，集中存放跨仓库架构文档、本地联调脚本与工程规范 |
| [.github](https://github.com/farfarfun-read/.github) | 本组织主页（`profile/README.md`）与公共配置 |

---

## 🧭 选型指南：我该用哪个？

| 使用场景 | 推荐组合 |
|----------|----------|
| 只想在 Android 手机上看本地书 / 自定义书源 / 听书，不想折腾服务器 | **[funread-app](https://github.com/farfarfun-read/funread-app)**（按需导入 [funread-cache](https://github.com/farfarfun-read/funread-cache)） |
| 有自己的 NAS / VPS，需要集中管理书源并在 Web、手机、电脑多端同步阅读 | **[funread-api](https://github.com/farfarfun-read/funread-api)**（后端）+ **[funread-web](https://github.com/farfarfun-read/funread-web)**（B 端源管理）+ **[funread-client](https://github.com/farfarfun-read/funread-client)**（Web / 移动 / 桌面阅读器） |
| 只需要用 Python 解析、校验或批量清洗书源 / RSS 规则 | **[funread](https://github.com/farfarfun-read/funread)** |
| 参与跨仓库联调与二次开发 | **[funread-dev](https://github.com/farfarfun-read/funread-dev)** |

---

## 🚀 快速开始

### 方式一：安装 Android 原生阅读器（推荐普通用户）

1. 前往 [funread-app Releases](https://github.com/farfarfun-read/funread-app/releases/latest) 下载对应架构的签名安装包（现代手机选 `arm64-v8a`，不确定选 `universal`）。
2. 安装后导入本地电子书，或打开 [funread-cache 快照页](https://farfarfun-read.github.io/funread-cache/funread/legado/snapshot/lasted/book/index.html) / 通过 `funread://import/{path}?src={url}` 一键导入书源与订阅源。

### 方式二：部署自托管全栈阅读服务

```bash
# 1. 安装并启动后端服务（默认监听 127.0.0.1:18811）
uv tool install funread-api
funread-api server start

# 2. 启动 B 端采集源管理后台 funread-web（默认监听 127.0.0.1:8811，仅用于源采集与运维管理）
# 3. 使用 funread-client（Web 浏览器 / 移动端 / 桌面端）连接 funread-api 进行全端阅读
```

---

## 🔐 隐私与声明

- **不自带任何内容**：本组织所有项目均为开源阅读与规则解析工具，本身不提供、不存储任何书籍正文内容，用户需自行导入本地电子书或配置书源并自行承担合规责任。
- **零第三方遥测**：`funread-app` 已移除第三方统计与性能上报 SDK（无 Firebase），本地运行不收集任何个人数据；自托管服务完全运行在用户自有环境中。
- **本地安全边界**：`funread-app` 默认收紧跨应用 `ContentProvider` 暴露，Web 服务与 WebDAV 同步均由用户主动按需开启。

---

## 🗂️ 其他 farfarfun 组织

farfarfun 的新项目默认在主组织孵化，当某一方向的仓库数量与功能完整度达到一定规模后，即毕业并独立为子组织；规划阶段已确定为独立产品线或基础设施的，则直接建立子组织。

| 组织 | 产物 |
|------|------|
| <img src="https://farfarfun.com/brand/png/icon/farfarfun-64.png" alt="" width="24"> [farfarfun](https://github.com/farfarfun) | 主组织：通用 Python / Rust 工具链、`packages` 统一包源与新项目孵化 |
| <img src="https://farfarfun.com/brand/png/icon/drive-64.png" alt="" width="24"> [farfarfun-drive](https://github.com/farfarfun-drive) | 网盘与云存储：`fundrive` 统一接口框架、5 个独立网盘驱动与蓝奏云客户端 |
| <img src="https://farfarfun.com/brand/png/icon/utools-64.png" alt="" width="24"> [farfarfun-utools](https://github.com/farfarfun-utools) | uTools 插件与启动器：15 款本地优先插件、Orbit 桌面启动器与 FunMobile 伴侣应用 |
| <img src="https://farfarfun.com/brand/png/icon/skill-64.png" alt="" width="24"> [farfarfun-skill](https://github.com/farfarfun-skill) | 自研 AI Agent Skill 源头：项目治理、服务工程与多语言开发规范 |
| <img src="https://farfarfun.com/brand/png/icon/skills-64.png" alt="" width="24"> [farfarfun-skills](https://github.com/farfarfun-skills) | Skill 聚合镜像：社区热门 Skill 与自研 Skill，每小时同步上游并镜像至 Gitee |
| <img src="https://farfarfun.com/brand/png/icon/action-64.png" alt="" width="24"> [farfarfun-action](https://github.com/farfarfun-action) | GitHub Actions 与开发者工具：跨平台镜像、fork 同步与 uTools 打包工具链 |
| <img src="https://farfarfun.com/brand/png/icon/game-64.png" alt="" width="24"> [farfarfun-game](https://github.com/farfarfun-game) | 游戏产品线：FunGame 多端客户端封装壳（iOS / Android / macOS / Linux） |

## 📞 联系

- 🌐 **官网**：[farfarfun.com](https://farfarfun.com)
- 📧 **Email**：farfarfun@qq.com
- 🐙 **GitHub**：[@farfarfun](https://github.com/farfarfun)
