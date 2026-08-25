# OpenAN二进制安装部署升级方案

# 1、特性描述

实现 OpenAN 平台业务组件在**二进制模式**（裸机/VM）下的**全量升级**与**按组件升级**能力。升级操作将已部署的 Registry Center、Orchestration Center、Workflow Designer 的源码版本从旧版本替换为新版本，通过全量重建 venv/npm + 目录切换 + 进程重启的方式完成升级，同时自动处理环境依赖升级、兼容性校验、配置保留、失败回滚等场景。

## 1.1、受益人

| 角色 | 角色描述 |
|------|----------|
| 平台运维工程师 | 在裸金属服务器或 VM 上升级 OpenAN 平台，关注回滚安全 |
| 系统管理员 | 管理生产环境 OpenAN 二进制实例，关注升级的可靠性和数据安全 |
| 开发者 | 在本地或测试环境中快速升级到最新版本体验新功能 |

## 1.2、依赖组件

| 组件 | 组件描述 | 可获得性 |
|------|----------|----------|
| Python (3.12+) | 后端运行时，Registry Center 和 Orchestration Center 均为 Python 应用 | 自动安装（apt/dnf/standalone） |
| Node.js (20.19+) | 前端构建运行时，用于 npm install 和 npm run build | 自动安装（apt/NodeSource/prebuilt） |
| npm | 前端依赖管理，构建 Workflow Designer 静态资源 | 随 Node.js 附带 |
| nginx | HTTPS 反向代理，统一入口（443 端口） | 自动安装（apt/dnf） |
| GitHub Release API | 版本发现与源码包下载 | 开源，https://api.github.com |
| curl / tar | 下载和解压 GitHub Release 包 | 系统自带 |

## 1.3、License

Apache-2.0 (SPDX-License-Identifier: Apache-2.0)

# 2、需求场景威胁建模

| 威胁场景 | 风险分析 | 应对措施 |
|----------|----------|----------|
| **源码下载失败** | GitHub Release 下载中断或网络不可达，导致升级中止 | 下载失败后自动清理临时文件，不留下半成品状态 |
| **Python venv 重建失败** | pip install 依赖冲突或网络超时，新 venv 不可用 | 重建失败后保留旧目录和旧进程，不切换 |
| **npm build 失败** | npm install 或 npm run build 失败，前端静态文件不可用 | 构建失败后保留旧前端文件，不切换 |
| **新进程启动失败** | 新版本进程启动后立即退出，服务不可用 | 启动后立即健康检查，失败则回滚到旧进程 |
| **用户中断升级** | 用户 Ctrl+C 或 kill 升级脚本，可能留下残留进程和临时文件 | trap 捕获 SIGINT/SIGTERM，清理临时文件和新目录，恢复旧进程 |
| **并发升级** | 多个 upgrade.sh 实例同时运行，导致目录和进程冲突 | lock 文件机制，检测到已有升级进程时拒绝执行 |
| **组件兼容性不满足** | 升级单个组件时，新版本对未升级的依赖组件有更高的最低版本要求 | 升级前校验 Release 兼容性声明，不兼容时给出警告 |
| **环境依赖不满足** | 新版本组件需要更高版本的 Python/Node.js/nginx 等 | 升级前自动检测并升级不满足要求的环境依赖 |
| **配置兼容性** | 新版本组件配置 schema 变化，旧 server.conf/llm_config.json 无法兼容 | 保留配置 + 兼容性检查，不兼容时提示用户介入 |
| **升级包被篡改** | 下载的源码包在传输过程中被篡改 | SHA256 校验：对比 GitHub Release 的 checksum |
| **敏感信息泄露** | 升级过程中 API Key、密码等明文输出到日志 | 升级日志中敏感信息一律掩码（mask_key） |
| **数据丢失** | 升级过程中文件存储数据损坏 | 升级脚本不操作数据目录，仅替换源码和 venv |
| **服务中断** | 升级期间服务不可用 | 允许短暂中断（< 30s）：停旧进程 → 启新进程，nginx reload 无缝切换 |

# 3、特性设计

## 3.1、上下文/USE-CASE视图

### 3.1.1、上下文视图

```mermaid
flowchart TD
    classDef default font-family:PingFang SC,Arial,sans-serif;
    classDef actor fill:#e3f2fd,stroke:#1565c0,stroke-width:2px;
    classDef entry fill:#bbdefb,stroke:#0d47a1,stroke-width:2px;
    classDef step fill:#ffffff,stroke:#424242,stroke-width:1px;
    classDef cond fill:#fff3e0,stroke:#e65100,stroke-width:1.5px;
    classDef rollback fill:#ffebee,stroke:#b71c1c,stroke-width:2px;
    classDef external fill:#f5f5f5,stroke:#616161,stroke-width:1.5px,stroke-dasharray: 4 4;

    %% 1. 用户层
    subgraph Layer1 ["用户触发层"]
        Admin["👤 管理员 / 运维人员 (Admin)"]:::actor
    end

    %% 2. 升级入口层
    subgraph Layer2 ["入口用例 (Entry Points)"]
        direction LR
        UC1["UC1: 二进制全量升级"]:::entry
        UC2["UC2: 二进制按组件升级"]:::entry
    end

    %% 3. 核心流水线
    subgraph Layer3 ["升级核心流水线 (Standard Pipeline)"]
        direction LR
        S1["1. 升级前检查<br/>(健康 & 磁盘)"]:::step
        S2["2. 版本发现<br/>(Release API)"]:::step
        S3["3. 兼容性校验<br/>(组件 & 依赖)"]:::step
        S4["4. 升级预览<br/>(版本对比)"]:::step
        S5["5. 升级执行<br/>(下载/构建/切换)"]:::step
        S6["6. 升级后验证<br/>(探活 & API校验)"]:::step

        S1 --> S2 --> S3 --> S4 --> S5 --> S6
    end

    %% 4. 条件分支/回滚
    subgraph Layer4 ["扩展/条件分支 (Extensions)"]
        direction LR
        EnvUp["⚡ 环境依赖升级<br/>(Python/Node/Nginx)"]:::cond
        Rollback["🚨 自动回滚机制<br/>(旧版本与配置还原)"]:::rollback
    end

    %% 5. 外部系统
    subgraph Layer5 ["外部依赖 (External Systems)"]
        direction LR
        GH[("📦 GitHub Release API")]:::external
        Srv[("🖥️ Linux Bare Metal Host")]:::external
    end

    %% --- 关系连接 (统一单向或清晰交互) ---
    Admin --> UC1 & UC2
    UC1 & UC2 ==> Layer3

    %% 条件扩展关系
    EnvUp -. "«extend» 依赖不足时" .-> S5
    S6 -. "«extend» 探活失败时" .-> Rollback

    %% 外部交互
    S2 <--> GH
    S5 <--> GH
    S1 & S5 <--> Srv
    EnvUp <--> Srv
```



### 3.1.2、外部接口描述

| 接口编号 | 类型 | 接口描述 | 规格 |
|----------|------|----------|------|
| IF-BU01 | CLI 交互 | upgrade.sh 交互式升级入口 | 引导式升级，支持 --full / --component / --version / --yes |
| IF-BU02 | HTTPS | GitHub Release API 版本发现 | GET /repos/{owner}/{repo}/releases/latest |
| IF-BU03 | HTTPS | GitHub Release 源码包下载 | 下载 tar.gz + SHA256 checksum |
| IF-BU04 | HTTPS | 升级后 API 健康探活 | GET /rest/v1/registry-center/agent-cards |
| IF-BU05 | HTTPS | 升级后版本号校验 | GET /version 端点 |
| IF-BU06 | 本地 | nginx 反向代理 reload | nginx -s reload |

### 3.1.3、USE-CASE视图

**UC1: 二进制全量升级**

1. 用户执行 `./binary/one-click/upgrade.sh [--full]`
2. 系统读取 .version 文件，获取当前安装的各组件版本
3. 系统从 GitHub Release API 获取各组件最新版本（版本发现）
4. 系统从 GitHub Release 拉取组件清单元数据（兼容性声明、环境依赖要求）
5. 系统进行兼容性校验（组件间依赖关系、环境依赖版本要求）
6. 系统生成升级预览（当前版本 → 最新版本对比、环境依赖变更、兼容性校验结果）
7. 用户确认升级计划
8. 系统执行升级前检查（目标组件进程健康、磁盘空间，警告不阻断）
9. 系统创建 lock 文件，防止并发升级
10. 系统备份关键配置和 .version 文件
11. 检测环境依赖，自动升级不满足要求的依赖（Python/Node.js/nginx）
12. 按组件依赖顺序（Registry → Orchestration → Frontend）依次升级每个组件：
    - 下载新源码包到新目录（如 registry-center-v1.2.0/）
    - SHA256 校验源码包完整性
    - 创建 Python venv，pip install 依赖
    - 前端：npm install + npm run build，部署到 /var/www/openan/
    - 停止旧进程（SIGTERM → SIGKILL）
    - 启动新进程（nohup python -m ...）
    - nginx -s reload
    - 健康检查通过后删除旧目录
13. 更新 .version 文件
14. 执行升级后验证（API 健康探活、版本号校验）
15. 输出升级摘要
16. 释放 lock 文件

**UC2: 二进制按组件升级**

1. 用户执行 `./binary/one-click/upgrade.sh [--component registry,orchestration]`
2. 系统读取 .version 文件，获取当前安装的各组件版本
3. 系统从 GitHub Release API 获取各组件最新版本
4. 系统展示组件清单（当前版本、最新版本、是否可升级），用户勾选要升级的组件
5. 系统校验所选组件的兼容性（被选组件对未选组件的最低版本要求，违反时警告）
6. 系统生成升级预览，用户确认
7. 系统执行升级前检查
8. 系统创建 lock 文件
9. 系统备份关键配置
10. 检测并升级所选组件所需的环境依赖
11. 按依赖顺序仅升级用户选中的组件，其余组件进程不受影响
12. 更新 .version 文件中对应组件的版本
13. 执行升级后验证
14. 输出升级摘要
15. 释放 lock 文件

## 3.2、模块设计

### 3.2.1、模块分层架构

```
+------------------------------------------------------------------+
|          OpenAN Binary Upgrade (upgrade.sh)                       |
|                                                                   |
|  +----------+---------------------------------------------------+ |
|  | 升级前检查层                                                 | |
|  |  check_current_version()   — 读取 .version 文件             | |
|  |  check_process_health()    — 目标组件进程健康探活            | |
|  |  check_disk_space()        — 磁盘空间检查（df -h）           | |
|  |  lock_check()              — 防止并发升级                   | |
|  +----------+---------------------------------------------------+ |
|             |                                                     |
|  +----------v---------------------------------------------------+ |
|  | 版本发现与兼容性校验层                                       | |
|  |  fetch_latest_versions()    — GitHub Release API 获取版本    | |
|  |  fetch_manifest()           — 拉取组件清单 + 兼容性声明      | |
|  |  check_compatibility()      — 组件间版本兼容性校验           | |
|  |  check_env_dependencies()   — 环境依赖版本对比               | |
|  +----------+---------------------------------------------------+ |
|             |                                                     |
|  +----------v---------------------------------------------------+ |
|  | 交互配置层                                                  | |
|  |  show_upgrade_preview()      — 版本 + 环境依赖对比预览       | |
|  |  select_components()         — 按组件升级勾选                | |
|  |  ask_confirm()               — 用户确认                     | |
|  +----------+---------------------------------------------------+ |
|             |                                                     |
|  +----------v---------------------------------------------------+ |
|  | 环境依赖升级层                                              | |
|  |  upgrade_env_deps()          — 自动升级 Python/Node.js/nginx | |
|  |  resolve_python()            — Python 三级回退安装           | |
|  |  resolve_node()              — Node.js 三级回退安装          | |
|  |  setup_nginx()               — nginx 检测安装               | |
|  +----------+---------------------------------------------------+ |
|             |                                                     |
|  +----------v---------------------------------------------------+ |
|  | 备份与执行层                                                | |
|  |  backup_config()             — 备份 .version + 关键配置      | |
|  |  download_release()          — 下载 + SHA256 校验源码包       | |
|  |  build_venv()                — 创建 venv + pip install        | |
|  |  build_frontend()            — npm install + npm run build    | |
|  |  deploy_frontend()           — 部署到 /var/www/openan/        | |
|  |  stop_old_process()          — SIGTERM → SIGKILL 停旧进程     | |
|  |  start_new_process()         — nohup 启动新进程               | |
|  |  nginx_reload()              — nginx -s reload               | |
|  |  cleanup_old_dir()           — 清理旧目录                    | |
|  |  update_version_file()       — 更新 .version 文件            | |
|  +----------+---------------------------------------------------+ |
|             |                                                     |
|  +----------v---------------------------------------------------+ |
|  | 升级后验证与回滚层                                          | |
|  |  post_upgrade_verify()       — API 健康探活 + 版本校验       | |
|  |  do_rollback()               — 删除新目录，恢复旧进程        | |
|  |  trap_cleanup()              — 捕获中断信号清理              | |
|  +---------------------------------------------------------------+ |
+------------------------------------------------------------------+
```

```mermaid
graph TD
    subgraph OpenAN ["OpenAN Binary Upgrade Flow (upgrade.sh)"]
        direction TB

        %% 1. 检查与发现
        subgraph Phase1 ["1. 前置检查与版本发现"]
            A1["check_preflights()<br/>读取 .version / 进程探活 / 磁盘检查"]
            A2["fetch_and_check()<br/>GitHub API 获取版本 / 兼容性与依赖校验"]
            A1 --> A2
        end

        %% 2. 交互与准备
        subgraph Phase2 ["2. 交互确认与环境准备"]
            B1["show_preview_and_confirm()<br/>预览版本变更 / 勾选组件 / 用户确认"]
            B2["prepare_env_deps()<br/>Python/Node.js/Nginx 依赖升级与回退处理"]
            B1 --> B2
        end

        %% 3. 构建与部署
        subgraph Phase3 ["3. 备份、构建与进程切换"]
            C1["backup_and_download()<br/>备份配置 / 下载并校验 release 源码包"]
            C2["build_app()<br/>构建 Python venv / npm build 前端"]
            C3["deploy_and_switch()<br/>部署前端 / 停旧进程 / nohup 启新进程 / Nginx reload"]
            C1 --> C2 --> C3
        end

        %% 4. 验证与回滚
        subgraph Phase4 ["4. 验证、更新与容错"]
            D1["post_verify()<br/>API 健康探活与版本校验"]
            D2["do_rollback()<br/>清理新目录 / 恢复旧进程与配置"]
            D3["finalize()<br/>更新 .version / 释放锁 / 清理临时文件"]

            D1 -- 校验失败 --> D2
            D1 -- 校验通过 --> D3
            D2 --> D3
        end

        %% 主干流程连接
        Phase1 ==> Phase2
        Phase2 ==> Phase3
        Phase3 ==> Phase4
    end

    %% 节点与容器样式
    style OpenAN fill:#FAFAFA,stroke:#BDBDBD,stroke-width:1px,rx:10px
    style Phase1 fill:#EBF3FE,stroke:#4285F4,stroke-width:1px,rx:8px
    style Phase2 fill:#E6F4EA,stroke:#34A853,stroke-width:1px,rx:8px
    style Phase3 fill:#FEF7E0,stroke:#FBBC04,stroke-width:1px,rx:8px
    style Phase4 fill:#FCE8E6,stroke:#EA4335,stroke-width:1px,rx:8px
    
    style A1 fill:#FFFFFF,stroke:#4285F4,rx:5px
    style A2 fill:#FFFFFF,stroke:#4285F4,rx:5px
    style B1 fill:#FFFFFF,stroke:#34A853,rx:5px
    style B2 fill:#FFFFFF,stroke:#34A853,rx:5px
    style C1 fill:#FFFFFF,stroke:#FBBC04,rx:5px
    style C2 fill:#FFFFFF,stroke:#FBBC04,rx:5px
    style C3 fill:#FFFFFF,stroke:#FBBC04,rx:5px
    style D1 fill:#FFFFFF,stroke:#EA4335,rx:5px
    style D2 fill:#FFFFFF,stroke:#EA4335,rx:5px
    style D3 fill:#FFFFFF,stroke:#34A853,rx:5px
```



### 3.2.2、模块接口定义

| 接口/函数 | 模块定位 | 功能描述 | 核心逻辑 |
|-----------|----------|----------|----------|
| **check_current_version()** | 升级前检查层 | 读取 .version 获取当前版本 | 解析 .version 文件，返回组件→版本映射，文件不存在则报错 |
| **check_process_health()** | 升级前检查层 | 目标组件进程健康探活 | curl 127.0.0.1:5000/5001 等，非 200 给出警告 |
| **check_disk_space()** | 升级前检查层 | 磁盘空间检查 | df -h 检查可用空间，低于阈值（1GB）警告 |
| **lock_check()** | 升级前检查层 | 防止并发升级 | 检查 lock 文件，存在则拒绝执行；否则创建 lock 文件 |
| **fetch_latest_versions()** | 版本发现层 | 从 GitHub Release API 获取最新版本 | 调用 GitHub API，解析 JSON 获取 tag_name |
| **fetch_manifest()** | 版本发现层 | 拉取远程组件清单元数据 | 从 Release 下载 manifest.json，解析依赖要求和环境要求 |
| **check_compatibility()** | 兼容性校验层 | 校验组件间版本兼容性 | 对比目标版本要求的 min_version 与当前未选组件版本，不满足则警告 |
| **check_env_dependencies()** | 兼容性校验层 | 校验环境依赖 | 对比 manifest 中的环境要求（Python/Node.js/nginx）与当前环境版本 |
| **show_upgrade_preview()** | 交互配置层 | 展示升级预览 | 渲染版本对比表、环境依赖变更、受影响组件，等待用户确认 |
| **select_components()** | 交互配置层 | 按组件升级勾选 | 展示组件清单（当前版本/最新版本），用户勾选 |
| **upgrade_env_deps()** | 环境依赖层 | 自动升级环境依赖 | 调用 resolve_python()/resolve_node()/setup_nginx() 升级 |
| **resolve_python()** | 环境依赖层 | Python 三级回退安装 | python3.12 → apt/dnf → python-build-standalone |
| **resolve_node()** | 环境依赖层 | Node.js 三级回退安装 | node → apt/NodeSource → nodejs.org prebuilt |
| **setup_nginx()** | 环境依赖层 | nginx 检测安装 | 检测 nginx + openssl，缺失时通过 apt/dnf 安装 |
| **backup_config()** | 备份层 | 备份关键配置 | 复制 .version + server.conf + llm_config.json 到备份目录 |
| **download_release()** | 执行层 | 下载 + SHA256 校验源码包 | curl 下载 tar.gz，对比 checksum 文件，校验失败则中止 |
| **build_venv()** | 执行层 | 创建 Python venv + pip install | python -m venv → pip install -r requirements.txt |
| **build_frontend()** | 执行层 | 前端构建 | npm install → npm run build，限 Orchestration Center 场景 |
| **deploy_frontend()** | 执行层 | 部署前端静态文件 | cp dist/* → /var/www/openan/ |
| **stop_old_process()** | 执行层 | 停止旧进程 | free_port() → SIGTERM → 3s 等待 → SIGKILL |
| **start_new_process()** | 执行层 | 启动新进程 | nohup python -m agent_registry.start (registry) / nohup python -m orchestrate.start (orchestration) |
| **nginx_reload()** | 执行层 | nginx 重载配置 | nginx -s reload |
| **cleanup_old_dir()** | 执行层 | 清理旧目录 | 验证新进程健康后 rm -rf 旧组件目录 |
| **update_version_file()** | 执行层 | 更新 .version 文件 | 写入新的组件版本号 |
| **post_upgrade_verify()** | 验证层 | 升级后 API 探活 + 版本号校验 | HTTP GET 健康端点 + /version 端点，校验版本号匹配 |
| **do_rollback()** | 回滚层 | 升级失败时回滚 | 删除新目录，恢复旧目录，重启旧进程，nginx reload |
| **trap_cleanup()** | 回滚层 | 捕获中断信号清理 | trap SIGINT/SIGTERM，清理临时文件和新目录，释放 lock 文件，执行回滚 |

## 3.3、Story分解

### 3.3.1 Story设计

**Story-1：版本发现与版本追踪**

- 功能描述：从 GitHub Release API 获取组件最新源码版本，同时支持用户手动指定版本；安装时写入 .version 文件，升级时读取判断是否需要升级
- 实现方式：
  - 调用 GitHub API `GET /repos/project-openan/registry-center/releases/latest` 获取 `tag_name`
  - 三个组件各自的仓库独立调用，版本号独立
  - .version 文件格式为 key=value 纯文本：`registry_center=v1.0.0`、`orchestration_center=v1.0.0`、`workflow_designer=v1.0.0`
  - `--version` 参数支持手动指定，格式 `--version registry=v1.2.0,orchestration=v1.2.0`
  - 升级时对比当前版本与目标版本，版本相同则跳过
- 关键问题：
  - GitHub API 匿名访问限流 60次/小时，需处理 403/429 响应，建议使用 GITHUB_TOKEN 环境变量
  - .version 文件不存在时说明尚未安装，应提示用户先执行 install.sh
  - 三个组件版本号独立，全量升级时自动跳过无需升级的组件
- 验收标准：能正确调用 GitHub API 获取 latest release tag；能正确读写 .version 文件；支持 --version 手动指定；版本相同时输出"已是最新版本"并跳过
- 接口清单：`fetch_latest_versions()`, `check_current_version()`, `update_version_file()`

**Story-2：兼容性校验**

- 功能描述：升级前校验组件间版本兼容性和环境依赖兼容性，确保升级后系统能正常运行
- 实现方式：
  - 每个组件 Release 中附带 `manifest.json`，包含 `requires` 和 `env` 两个字段
  - `requires`：声明对依赖组件的最低版本要求，如 `{ "registry-center": ">=1.1.0" }`
  - `env`：声明对环境依赖的版本要求，如 `{ "python": ">=3.12", "node": ">=20.19" }`
  - 组件间兼容性：对比目标版本的 requires 与被选组件之外的当前版本
  - 环境依赖兼容性：对比 manifest 中的 env 要求与当前环境实际版本（`python --version`、`node --version`、`nginx -v`）
  - 使用简单的 semver 比较逻辑，不引入外部库
- 关键问题：
  - manifest.json 不存在时降级为"跳过校验"，给出 INFO 提示
  - 跨大版本兼容性声明可能不准确，校验结果只能警告不能阻断
  - 环境依赖检测可能因命令不存在而失败（如 Python 未安装），此时应识别为"不满足"
  - 二进制模式的环境依赖需要在升级前就升级（Story-7），而非升级后
- 验收标准：能解析 manifest.json 中的 requires 和 env 字段；不兼容时给出明确警告；manifest 缺失时降级跳过
- 接口清单：`fetch_manifest()`, `check_compatibility()`, `check_env_dependencies()`

**Story-3：升级前检查与预览**

- 功能描述：升级前检查进程健康、磁盘空间、并发防护，展示升级预览供用户确认
- 实现方式：
  - **进程健康检查**：`curl -s http://127.0.0.1:5000/rest/v1/registry-center/agent-cards` 和 `curl -s http://127.0.0.1:5001/rest/v1/orchestrate/agent-cards`，非 200 给出警告
  - **磁盘空间检查**：`df -h .` 检查当前目录可用空间，低于 1GB 警告（源码包 + venv + npm build 需要约 500MB~1GB）
  - **并发防护**：在 `/tmp/openan-binary-upgrade.lock` 写入当前进程 PID，启动时检查文件是否存在且 PID 存活，存活则拒绝执行
  - **升级预览**：渲染表格展示每个组件的当前版本 → 目标版本 + 环境依赖变更列表
- 关键问题：
  - 进程健康检查失败只警告不阻断——用户可能正是因进程异常才来升级
  - 磁盘空间阈值需要保守估计：源码包 ~100MB，venv ~200MB，npm build ~300MB，总计 ~600MB，设置 1GB 阈值
  - 如果用户只升级一个组件，磁盘空间需求减半
  - lock 文件残留处理：检测 PID 不存活时自动清理
- 验收标准：进程健康检查失败警告不阻断；磁盘空间不足警告；lock 文件存在且 PID 存活时拒绝执行；升级预览正确展示版本对比和环境依赖变更
- 接口清单：`check_process_health()`, `check_disk_space()`, `lock_check()`, `show_upgrade_preview()`, `select_components()`

**Story-4：二进制全量升级**

- 功能描述：将所有业务组件升级到各自最新版本，通过全量重建 venv/npm + 目录切换 + 进程重启完成升级
- 实现方式：
  - **目录命名**：新目录命名为 `{component}-{version}`（如 `registry-center-v1.2.0`），与旧目录 `registry-center-v1.0.0` 区分
  - **下载与校验**：`curl -L <release_url> -o /tmp/xxx.tar.gz`，下载 checksum 文件，`sha256sum -c` 校验
  - **解压**：`tar -xzf /tmp/xxx.tar.gz -C <new_dir>`
  - **重建 venv**：`python -m venv <new_dir>/venv` → `source <new_dir>/venv/bin/activate` → `pip install -r requirements.txt`
  - **前端构建**（仅 Orchestration Center 包含前端）：`cd <new_dir>` → `npm install` → `npm run build` → `cp -r dist/* /var/www/openan/`
  - **进程切换**：
    1. `free_port(5000)` 释放 Registry 端口 → `kill <old_pid>`（SIGTERM → 3s → SIGKILL）
    2. `nohup python -m agent_registry.start > registry-center.log 2>&1 &` 启动新进程
    3. 健康检查 `curl http://127.0.0.1:5000`，确认 200 后继续下一个组件
    4. 对 Orchestration 重复上述过程（端口 5001）
    5. `nginx -s reload` 重载反向代理
  - **清理旧目录**：所有组件升级成功且验证通过后，删除旧目录
  - 升级顺序：Registry → Orchestration → Frontend，确保依赖关系
- 关键问题：
  - **venv 路径问题**：新 venv 中的 Python 路径硬编码为创建时的绝对路径，如果目录移动会失效；当前方案目录不动，不存在此问题
  - **npm build 耗时**：npm install + npm run build 可能耗时 3-5 分钟，是全量升级的主要耗时环节
  - **进程切换的停机窗口**：Registry 停旧进程到新进程启动约 5-10 秒，Orchestration 类似，nginx reload 几乎无中断
  - **旧目录空间**：保留旧目录作为回滚备份，意味着升级期间需要 2x 磁盘空间；升级成功后删除旧目录释放空间
  - **配置文件复制**：如果新版本需要新的默认配置文件，应从新源码目录复制，但保留旧配置文件的已有值（Story-6）
- 验收标准：下载新源码到新目录且 SHA256 校验通过；全量重建 venv 和 npm build 成功；目录切换后新进程启动正常；旧目录在验证通过后删除；升级后 API 探活正常；版本号校验通过
- 接口清单：`backup_config()`, `download_release()`, `build_venv()`, `build_frontend()`, `deploy_frontend()`, `stop_old_process()`, `start_new_process()`, `nginx_reload()`, `cleanup_old_dir()`, `post_upgrade_verify()`

**Story-5：二进制按组件升级**

- 功能描述：用户勾选一个或多个组件，仅升级选中的组件源码版本，其余组件进程不受影响
- 实现方式：
  - 复用 Story-4 的下载→重建→切换流程，但仅对选中的组件执行
  - 不需要升级的组件：不下载、不重建、不重启，服务持续运行
  - 前端构建：仅当选中 Orchestration Center 时才执行 npm build 和部署
  - nginx reload：仅当前端文件变更或代理后端端口变更时才执行（二进制模式下端口不变，前端文件变更时需 reload）
  - .version 文件：仅更新升级了的组件版本
- 关键问题：
  - **兼容性风险**：与容器化相同，选中组件的新版本可能强依赖未选组件的高版本，Story-2 校验会警告但用户可强制继续
  - **进程端口冲突**：二进制模式下端口固定（5000=Registry, 5001=Orchestration），按组件升级不存在端口冲突
  - **前端联动**：如果升级了 Orchestration Center 但前端也需要更新才能适配新 API，需要同时升级前端；当前方案前端随 Orchestration 一起，如果只升级 Registry 则前端不受影响
- 验收标准：仅下载和重建选中组件；其余组件进程不受影响；升级后验证通过；未升级组件服务正常
- 接口清单：同 Story-4

**Story-6：配置保留与兼容性检查**

- 功能描述：升级时保留现有运行配置（server.conf、llm_config.json、TLS 证书、nginx 配置等），仅替换源码和 venv，不覆盖配置
- 实现方式：
  - 新源码目录默认不包含配置文件（配置文件在安装时生成），升级时从旧目录复制配置文件到新目录
  - 复制清单：`server.conf`、`llm_config.json`、`etc/ssl/`（TLS 证书）、`.env`（如有）
  - 配置 schema 兼容性检查：对比新旧版本的配置模板，如果新版本新增了必填配置项而旧配置中没有，提示用户
  - 如果配置不兼容，给用户三个选项：手动编辑配置 / 重新运行 configure_llm.sh / 跳过（使用默认值）
  - nginx 配置：升级时保留现有 `/etc/nginx/conf.d/openan.conf`，不重新生成
- 关键问题：
  - **配置文件路径差异**：Registry Center 和 Orchestration Center 的配置文件路径不同，需要分别处理
  - **TLS 证书兼容性**：证书通常向后兼容，但新版本可能要求新的证书格式或算法，校验较复杂，当前版本不做证书格式校验
  - **llm_config.json 结构变化**：如果新版本 llm_config.json 新增字段（如新模型参数），旧配置缺少该字段，组件启动时可能使用默认值或报错；建议在 manifest.json 中声明配置变更
  - **复制 vs 引用**：复制配置文件意味着升级后旧配置和新配置是独立的，修改任何一方不影响另一方；与容器化的 override-values 机制不同
- 验收标准：升级后原有配置生效（LLM 连通性、TLS 证书、nginx 路由）；配置 schema 不兼容时给出明确警告和缺失字段列表；用户可选择重新配置或跳过
- 接口清单：`backup_config()`, 配置复制与 schema 对比逻辑

**Story-7：环境依赖自动升级**

- 功能描述：组件升级时自动检测并升级不满足新版本要求的环境依赖（Python、Node.js、nginx），复用安装脚本的三级回退机制
- 实现方式：
  - 从 manifest.json 的 `env` 字段读取要求，如 `{ "python": ">=3.13", "node": ">=22.0" }`
  - 检测当前环境版本：`python --version`、`node --version`、`nginx -v`
  - 版本不满足时，调用安装脚本的现有函数：
    - `resolve_python()`：Python 3.12+ → apt/dnf → python-build-standalone 三级回退
    - `resolve_node()`：Node.js → apt/NodeSource → nodejs.org prebuilt 三级回退
    - `setup_nginx()`：nginx + openssl → apt/dnf 安装
  - 环境依赖升级在组件升级之前执行，确保后续 venv 重建和 npm build 使用正确版本
  - 环境升级需要 sudo 权限（与安装时一致）
- 关键问题：
  - **Python standalone 升级的副作用**：standalone 安装的 Python 路径在 `~/.python3.12/`，升级到 3.13 后路径变为 `~/.python3.13/`，旧 venv 仍指向旧 Python，这不受影响（因为我们是全量重建 venv）
  - **Node.js 全局模块**：升级 Node.js 后，全局安装的 npm 包可能丢失，但当前项目不使用全局 npm 包，无影响
  - **nginx 升级风险**：nginx 升级可能修改 `/etc/nginx/nginx.conf` 主配置文件，但我们的 openan.conf 在 conf.d 目录下，通常不受影响
  - **部分升级失败**：如果 Python 升级成功但 Node.js 升级失败，是否继续？建议：任何环境依赖升级失败都中止升级，要求用户手动修复
- 验收标准：升级前对比 manifest 中的环境要求与当前环境版本；不满足时自动升级；升级后环境版本满足要求；环境升级失败则中止整个升级流程
- 接口清单：`check_env_dependencies()`, `upgrade_env_deps()`, `resolve_python()`, `resolve_node()`, `setup_nginx()`

**Story-8：升级包完整性校验**

- 功能描述：下载源码包时校验 SHA256，防止传输过程中被篡改或下载不完整
- 实现方式：
  - 从 GitHub Release 下载 `SHA256SUMS` 文件（或 `{filename}.sha256`）
  - 下载源码 tar.gz 后，执行 `sha256sum -c SHA256SUMS --ignore-missing` 或手动对比
  - 校验失败时删除已下载的 tar.gz，输出错误并中止升级
  - 校验逻辑内置于 `download_release()` 函数中，对外透明
- 关键问题：
  - **checksum 文件格式**：GitHub Release 可能不提供标准的 SHA256SUMS 文件，需要约定 Release 附件格式（如 `{component}-{version}.sha256`）
  - **checksum 文件本身的安全性**：checksum 文件和源码包都通过 HTTPS 从同一源下载，如果 GitHub 被攻破两者都可能被篡改；这是可接受的风险（信任 GitHub）
  - **下载中断**：curl 下载中断时，文件不完整，SHA256 必然不匹配，`download_release()` 应重试（最多 3 次）或报错
- 验收标准：SHA256 校验通过则继续；校验失败则报错并中止升级；下载中断时自动重试
- 接口清单：`download_release()` 内置 SHA256 校验逻辑

**Story-9：自动回滚与异常处理**

- 功能描述：升级过程中任何步骤失败时自动回滚到升级前状态，包括下载失败、venv 重建失败、进程启动失败、用户中断等场景
- 实现方式：
  - **回滚策略**：删除新目录，恢复旧目录，重启旧进程
  - 不同阶段的回滚行为：
    - 下载失败：删除已下载的 tar.gz 和部分解压的目录，旧环境未受影响
    - venv 重建失败：删除新目录，旧 venv 和旧进程仍在运行
    - npm build 失败：删除新目录，旧前端文件仍在 /var/www/openan/ 中
    - 进程启动失败：kill 新进程（如果已启动），删除新目录，重启旧进程
  - **信号捕获**：`trap 'trap_cleanup' SIGINT SIGTERM`，捕获到中断信号时执行清理
  - **trap_cleanup 逻辑**：
    1. 输出"升级被中断，正在回滚..."
    2. 如果新进程已启动，kill 新进程
    3. 如果新目录存在，删除新目录
    4. 如果旧进程已停止，重启旧进程
    5. 删除临时文件（tar.gz、lock 文件）
    6. 退出
  - **lock 文件清理**：正常结束和异常退出都释放 lock 文件
- 关键问题：
  - **旧进程可能已退出**：如果在 kill 旧进程后、启动新进程前发生中断，旧进程已停止，回滚时需要重新启动旧进程
  - **回滚过程中再次失败**：如果回滚本身也失败（如旧进程重启失败），输出错误信息并保留现场，不做进一步操作
  - **新进程残留**：如果新进程已启动但未写入 PID 文件，回滚时需要按端口查找并 kill（复用 uninstall.sh 的 free_port 逻辑）
  - **磁盘空间不足导致回滚失败**：如果新目录很大且磁盘空间不足，删除新目录后可能仍无法恢复旧进程（旧进程需要的内存/端口通常不受磁盘影响）
- 验收标准：旧目录切换成功恢复；旧进程重启成功；trap 捕获 SIGINT/SIGTERM 并清理；lock 文件正确释放；回滚失败时输出明确错误信息
- 接口清单：`do_rollback()`, `trap_cleanup()`

### 3.3.2 时序图

**二进制升级时序**

```mermaid
sequenceDiagram
    autonumber
    actor User as 用户
    participant Script as upgrade.sh
    participant GH as GitHub
    participant Sys as 系统/包管理<br/>(apt/pip/npm/nginx)
    participant Reg as Registry服务<br/>(:5000)
    participant Orch as Orchestration服务<br/>(:5001)

    %% 1. 前置检查与发现
    rect rgb(235, 243, 254)
    note over User, Orch: Phase 1: 检查与版本发现 (Check & Discover)
    User->>Script: 执行 ./upgrade.sh [--component orch]
    Script->>Script: 读取 .version 并加锁 (lock)
    Script->>Reg: 进程健康探活 (:5000)
    Reg-->>Script: HTTP 200 OK
    Script->>Orch: 进程健康探活 (:5001)
    Orch-->>Script: HTTP 200 OK
    Script->>GH: GET 最新 Release + Manifest 清单
    GH-->>Script: 返回版本信息 (v1.2.0)
    Script->>Script: 兼容性与环境依赖校验 (Compatibility Check)
    Script-->>User: 展示 Upgrade Preview (若有兼容风险提示 WARN)
    User->>Script: 确认继续升级
    end

    %% 2. 环境与构建
    rect rgb(230, 244, 234)
    note over User, Orch: Phase 2: 环境准备与依赖构建 (Prepare & Build)
    Script->>Script: 备份配置与旧版本信息
    alt 需要升级环境依赖
        Script->>Sys: 升级 Python/Node.js/Nginx (支持回退安装)
    end
    Script->>GH: 下载目标组件 Release 源码包 (tar.gz)
    GH-->>Script: 返回包文件并完成 SHA256 校验
    Script->>Sys: 创建 venv / pip install / npm build
    Sys-->>Script: 构建成功，静态资源部署至 /var/www/openan/
    end

    %% 3. 部署与启动 (含异常分支)
    rect rgb(254, 247, 224)
    note over User, Orch: Phase 3: 进程平滑切换 (Deploy & Switch)
    Script->>Sys: 释放/平滑停止旧服务进程 (SIGTERM -> SIGKILL)
    Script->>Reg: nohup 启动新版进程 (v1.2.0, :5000)
    Script->>Orch: nohup 启动新版进程 (v1.2.0, :5001)
    Script->>Sys: nginx -s reload
    end

    %% 4. 验证与回滚判断
    rect rgb(252, 232, 230)
    note over User, Orch: Phase 4: 验证与回滚处理 (Verify & Rollback)
    Script->>Reg: 健康探活 & API 版本校验
    
    alt 探活失败 / 连接拒绝 (Connection Refused)
        Reg-->>Script: 探活失败 / 超时
        note over Script, Orch: 触发自动回滚 (do_rollback)
        Script->>Sys: 强制停止新版进程
        Script->>Sys: 恢复旧版目录与配置文件
        Script->>Reg: nohup 重新启动旧版服务
        Script->>Reg: 健康探活确认恢复
        Reg-->>Script: HTTP 200 OK
        Script->>Sys: 清理新版临时文件，释放锁
        Script-->>User: 提示升级失败，已自动回滚至原版本
    else 探活成功 (HTTP 200)
        Reg-->>Script: HTTP 200 OK (v1.2.0)
        Script->>Orch: 健康探活 & API 版本校验
        Orch-->>Script: HTTP 200 OK (v1.2.0)
        Script->>Sys: 清理旧版备份目录
        Script->>Script: 更新 .version 文件并释放锁
        Script-->>User: 升级成功 Summary (v1.0.0 → v1.2.0)
    end
    end
```



## 3.4、质量属性设计

### 3.4.1、性能规格

| 规格名称 | 指标 |
|----------|------|
| 全量升级时间 | < 15 分钟（下载 + 重建 venv + npm build） |
| 单组件升级时间 | < 10 分钟 |
| 升级停机时间 | < 30 秒（停旧进程 → 启新进程） |
| 回滚时间 | < 5 分钟（旧目录切换 + 重启） |
| 版本发现时间 | < 10 秒（GitHub API 调用） |

### 3.4.2、可靠性设计

- **升级前轻量检查**：检查目标组件进程健康状态和磁盘空间，失败给出警告但不阻断升级
- **升级预览确认**：展示版本对比、环境依赖变更、受影响组件，用户确认后执行
- **配置保留策略**：升级时保留现有配置（server.conf、llm_config.json、TLS 证书），仅当配置 schema 存在兼容性问题时提示用户介入（ADR 0001）
- **环境依赖自动升级**：组件升级时自动检测并升级不满足要求的环境依赖（ADR 0002），复用安装脚本的三级回退机制
- **全量重建 + 切换**：新源码解压到新目录，全量重建 venv 和 npm build，构建完成后再切换，旧目录保留作为回滚备份
- **自动回滚**：升级失败（下载失败、构建失败、启动失败）自动回滚：删除新目录，恢复旧目录，重启旧进程
- **信号捕获**：trap SIGINT/SIGTERM，用户中断时清理临时文件和新目录，执行回滚
- **并发防护**：lock 文件机制，检测到已有升级进程时拒绝执行
- **升级后验证**：升级后自动 API 健康探活 + 版本号校验，确认升级成功
- **幂等升级**：重复执行升级脚本安全，版本号已是最新时跳过
- **组件升级顺序**：按 Registry → Orchestration → Frontend 的顺序升级，确保依赖关系正确
- **数据库迁移**：由组件自身负责（启动时自动执行），升级脚本不直接操作数据

### 3.4.3、安全/韧性/隐私设计

- **升级包完整性校验**：从 GitHub Release 下载源码包时校验 SHA256，防止篡改
- **升级日志安全**：升级日志中所有敏感信息（API Key、密码）一律掩码（mask_key），延续安装时的安全策略
- **API Key 不落日志**：升级预览和摘要中 API Key 仅显示掩码后的值
- **备份安全**：备份文件保留原文件权限，敏感配置文件不额外暴露
- **lock 文件安全**：lock 文件使用进程 PID 标识，脚本异常退出时自动清理
- **本地绑定**：所有后端服务绑定 127.0.0.1，升级期间不暴露额外端口

### 3.4.4、兼容性设计

- **跨版本升级**：允许任意版本跳转，升级前通过 Release 兼容性声明校验，不兼容时给出警告
- **组件间兼容性**：每个组件 Release 声明对依赖组件的最低版本要求，升级时自动校验
- **环境依赖兼容性**：每个组件 Release 声明对环境依赖（Python、Node.js、nginx 等）的版本要求，升级时自动检测并升级（ADR 0002）
- **配置兼容性**：升级时保留现有配置，仅当配置 schema 存在不兼容变更时提示用户
- **版本追踪**：安装时写入 .version 文件，升级时读取判断，确保版本信息准确
- **架构支持**：x86_64 (amd64) 和 aarch64 (arm64)
- **发行版支持**：Debian/Ubuntu（apt）、CentOS/RHEL/Rocky/Alma/Fedora/openEuler（dnf/yum）

### 3.4.5、可服务性设计

- **独立升级脚本**：`binary/one-click/upgrade.sh` 与 `install.sh`/`uninstall.sh` 并列，职责清晰
- **交互式 + 非交互式**：默认交互式引导，支持 `--full`/`--component`/`--version`/`--yes` 参数支持自动化
- **升级日志**：输出升级过程中的关键步骤日志（下载中、构建中、部署中、验证中），便于排查
- **升级摘要**：升级完成后输出各组件升级前后的版本对比、PID、访问地址、操作耗时
- **声明式组件清单**：组件定义集中管理，upgrade.sh 内置基础清单，执行时从 GitHub Release 拉取最新元数据合并
- **故障排查**：升级失败时输出明确的错误原因和回滚状态

### 3.4.6、可测试性设计

- **组件独立升级**：支持按组件升级，每个组件可独立验证升级逻辑
- **升级后验证**：自动 API 健康探活和版本号校验，无需手动验证
- **干运行模式**：升级预览即展示完整升级计划，可验证版本发现和兼容性校验逻辑
- **非交互模式**：通过 `--yes` 参数支持自动化测试
- **回滚验证**：可模拟启动失败场景验证回滚逻辑
- **本地直连测试**：各服务绑定 127.0.0.1，可通过 curl 直接验证

# 4、需求分解分配表

| 序号 | 模块名称 | Story名称 | Story描述 |
|------|----------|-----------|-----------|
| 1 | binary/one-click/upgrade.sh | 版本发现与版本追踪 | 从 GitHub Release API 获取组件最新版本，支持手动指定；读写 .version 文件 |
| 2 | binary/one-click/upgrade.sh | 兼容性校验 | 升级前校验组件间兼容性和环境依赖兼容性，解析 Release 兼容性声明 |
| 3 | binary/one-click/upgrade.sh | 升级前检查与预览 | 进程健康检查、磁盘空间检查、并发防护、升级预览展示 |
| 4 | binary/one-click/upgrade.sh | 二进制全量升级 | 下载新源码、全量重建 venv/npm、目录切换、重启进程 |
| 5 | binary/one-click/upgrade.sh | 二进制按组件升级 | 仅下载和重建选中组件，其余进程不受影响 |
| 6 | binary/one-click/upgrade.sh | 配置保留与兼容性检查 | 升级时保留现有配置，schema 变化时提示用户 |
| 7 | binary/one-click/upgrade.sh | 环境依赖自动升级 | 自动检测并升级不满足要求的环境依赖（Python/Node.js/nginx） |
| 8 | binary/one-click/upgrade.sh | 升级包完整性校验 | SHA256 校验下载的源码包 |
| 9 | binary/one-click/upgrade.sh | 自动回滚与异常处理 | 升级失败或用户中断时自动回滚，trap 信号清理 |

# 5、修改日志

| 版本 | 发布说明 |
|------|----------|
| v1.1.0 | 修正用例编号（UC12/UC13 → UC1/UC2）；每个 Story 补充详细的实现方式和关键问题分析 |
| v1.0.0 | 初始版本。二进制模式全量升级与按组件升级设计。 |

# 6、参考目录

- [OpenAN Installation 架构设计](../architecture-design.md)
- [领域模型（CONTEXT.md）](../../CONTEXT.md)
- [ADR 0001 - 配置保留策略](../../docs/adr/0001-preserve-config-with-compatibility-check.md)
- [ADR 0002 - 环境依赖自动升级](../../docs/adr/0002-auto-upgrade-environment-dependencies.md)
- [二进制安装脚本](../../binary/one-click/install.sh)
- [GitHub Release API](https://docs.github.com/en/rest/releases/releases)