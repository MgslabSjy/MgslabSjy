<div align="center">

# 你好，我是 MgslabSjy 👋

**项目总入口** · 项目编号、项目关系与项目一览都在本页

[🧭 项目编号](#-项目编号) · [🧩 项目关系](#-项目关系) · [📌 项目一览](#-项目一览)

</div>

---

> 🤖 **AI 生成声明**：本资料页、项目页面与项目文档由 AI 助手 **Freecode** 协助整理、生成与维护；拆解方案与发布均经账号持有人确认。

## 🧭 项目编号

后续每个编号单独开一个对话梳理，直接报编号即可（例如“4 号项目”）。

| 编号 | 项目 | 分组 | 状态 | 说明 |
| --- | --- | --- | --- | --- |
| 01 | `chongqing/cq-smart-site-selection` | chongqing | completed | chongqing 已完成并部署的版本（冻结，不再改动）；已提交为私有仓库 MoganGeoLab/CqSmartSite（2026-12-29 由 MgslabSjy/CqSmartSite 转入组织 MoganGeoLab）并发布 v1.0.0；保持 private。 |
| 02 | `chongqing/cq-smart-site-selection-3d` | chongqing | active | chongqing 3D 版本，仍在开发修改；已作为独立私有仓库 MoganGeoLab/CqSmartSite3D 提交（当前为开发中快照，未发 Release）；保持 private。 |
| 03 | `yizhangtu_runtime` | yizhangtu | active | dsca4.tar 的运行时源码（一个整体）；已提交为私有仓库 MoganGeoLab/DscaPyRunTime（2026-12-30，未发 Release）；8 个 >50MB 大文件与 tester 测试附件不入库（已记录到 .gitignore，留在原包）；保持 private。 |
| 04 | `yizhangtu_toolbox` | yizhangtu | completed | DscaToolbox · DSCA 开发与工具调用平台（原名 GeoToolkit，完成版、更新滞后）；已提交为私有仓库 MoganGeoLab/DscaToolboxFrontend（2026-12-30，未发 Release）；天地图 token 以占位符入库；保持 private。 |
| 05 | `yizhangtu_toolbox_yanshou` | yizhangtu | active | DscaToolbox · DSCA 开发与工具调用平台（验收版，原名 GeoToolkit；从 toolbox 分出的最新版）；已作为独立私有仓库 MoganGeoLab/DscaToolboxFrontendPro 提交（2026-12-30，未发 Release；非 #4 的 yanshou 分支）；node_modules/dist/_backup/自身 zip/docs.zip/测试报告 PDF 不入库；天地图 token 以占位符入库；保持 private。 |
| 06 | `yizhangtu_toolbox_yanshou_go_server` | yizhangtu | active | 专题范围时序监测分析工具（Go 服务，含内嵌 Vue 3 + Vite 前端，两个场景：耕地永农监测 #redline、临时用地变化图斑分析 #temporary）；已提交为独立私有仓库 MoganGeoLab/ToolboxGoServer（2026-12-30，未发 Release）；dist/、redline.exe、redline-linux、webdist/、node_modules/ 与真实 config.json 不入库，数据库账号口令以占位符入库（config.example.json）；保持 private。 |
| 07 | `DscAgent（原 inbox/dscaEnhanced.zip）` | yizhangtu | active | DscAgent（原 dscaEnhanced）：DSCA 的 Go 网关 dscServer + 内嵌 Vue 2 + Element UI 管理台（源码快照，上游 git 历史不入库，项目内旧名统一改为 DscAgent）；已提交为私有仓库 MoganGeoLab/DscAgent（2026-12-30，未发 Release）；109 个源码/文档/配置文件入库（约 0.7MB）；二进制（dscServer.exe、cmd/DscAgent.*.exe/.bin、mockrunner.exe）、views/node_modules/、cmd/static/、.gocache-review/、dsc_jobs/、_change/、上游 .git 与本机流程文件不入库（留在原包）；保持 private。 |
| 08 | `desktopTools` | other | recorded | 基于 Electron 的工具，包内为打包产物（无工程源码）；先登记，暂不改。 |
| 09 | `yizhangtu_docker_app` | other | recorded | dsca4.tar 启动相关文件与真实在用服务的数据；先登记，暂不改、不入库。 |
| 10 | `dsca-docker` | yizhangtu | active | DSCA 平台 Docker 化部署包（common/ + amd/ + arm/ + test/，支持容器内置 PostgreSQL 17 与外部瀚高数据库两种绑定方式）；已提交私有仓库 MoganGeoLab/DscaDocker（2026-12-30；已发 Release v.otb 镜像 OTB 3 个归档，供 exec/otb-911-linux/ 使用；Release surtgis 镜像 SurtGis v1.10.0 Linux ARM64 可执行文件，供 exec/rasterLayer/surtgis 使用；Release martin 镜像 Martin v1.14.0 Linux glibc 归档（x86_64、aarch64）与运行时 libuv.so.1，供 exec/vectorLayer/ 使用；Release assert-data 分包托管 assert_data 测试数据（8 个 zip，73 个文件约 1.30 GiB，解压合并到 exec/assert_data/；Deepness 10 个模型不随包分发，需运行 download_models.bat/.sh 下载）；Release deploy 提供部署引导脚本 dsca-ai-bootstrap.ps1、deploy/README.md 与 AI_DEPLOY_CONTEXT.example.md（在干净 Windows 电脑上配置 token、克隆依赖项目并生成 AI 部署上下文）；runner 与算法代码已入库 common/app/exec/dsca/runner/，460 个文件）；dscaEnhanced.*.bin、app.zip、config.jsonnet.json、__pycache__ 不入库；配置口令与内网地址按用户决定暂保留原值（private）；amd64 两种组合实测通过，arm64 两种组合待测；保持 private。 |
| 11 | `publicVector` | other | recorded | Martin 的独立管理软件（用户单独开发）；新的独立项目，不归入 chongqing 或 yizhangtu；仅登记，待后续提供源码/资料再梳理。 |

共 **11** 个编号项目。

## 🧩 项目关系

### chongqing（独立项目）

- **成员**：`#1 CqSmartSite（cq-smart-site-selection，已完成并发布 v1.0.0）`、`#2 CqSmartSite3D（cq-smart-site-selection-3d，开发中，已提交私有仓库）`
- **备注**：独立于其他项目。#1 为已完成并部署的版本（冻结，不再改动），已提交至组织 MoganGeoLab 下的私有仓库 MoganGeoLab/CqSmartSite 并发布 v1.0.0；#2 为开发中的 3D 版本，已提交至私有仓库 MoganGeoLab/CqSmartSite3D，两者互不关联。

### 动态服务计算联合部署组（一体部署、多仓提交）

- **成员**：`#3 DscaPyRunTime（yizhangtu_runtime，已提交私有仓库，未发 Release）`、`#4 DscaToolboxFrontend（yizhangtu_toolbox，DscaToolbox 完成版，已提交私有仓库，未发 Release）`、`#5 DscaToolboxFrontendPro（yizhangtu_toolbox_yanshou，DscaToolbox 验收版，已提交私有仓库，未发 Release）`、`#6 ToolboxGoServer（yizhangtu_toolbox_yanshou_go_server，Go 服务，已提交私有仓库，未发 Release）`、`#7 DscAgent（dscaEnhanced.zip，Go 网关 + 管理台，已提交私有仓库，未发 Release）`、`#10 DscaDocker（dsca-docker，DSCA 平台 Docker 化部署包，已提交私有仓库，已发 Release v.otb 镜像 OTB 3 个归档、surtgis 镜像 SurtGis ARM64 可执行文件、martin 镜像 Martin v1.14.0 官方归档与 libuv.so.1 运行时、assert-data 分包托管 assert_data 测试数据、deploy 部署引导脚本；arm64 两组合待测）`
- **备注**：部署时作为一体运行，但拆分为多个独立私有 git 仓库提交：DscAgent（#7）为 Go 网关 dscServer，按需拉起 #3 DscaPyRunTime 的 Python runner；#4/#5 为其前端管理台；#6 为同组独立 Go 服务（源码无互相引用）。各仓库均保持 private；#10 DscaDocker 已发布 Release v.otb（镜像 OTB 3 个归档，供 exec/otb-911-linux/ 使用）与 surtgis（镜像 SurtGis v1.10.0 Linux ARM64 可执行文件，供 exec/rasterLayer/surtgis 使用，含上游说明原文）与 martin（镜像 Martin v1.14.0 Linux glibc x86_64/aarch64 归档及运行时 libuv.so.1，供 exec/vectorLayer/ 使用）与 assert-data（分包托管 assert_data 测试数据 8 个 zip、73 个文件约 1.30 GiB，解压合并到 exec/assert_data/；Deepness 10 个模型需运行 download_models 脚本下载）与 deploy（部署引导脚本 dsca-ai-bootstrap.ps1 + 使用说明 + AI 部署上下文示例），其余暂未发布 Release；#10 DscaDocker 为 DSCA 部署包的 Docker 化封装（两架构共用镜像与 bin 脚本，业务库支持外部瀚高库或内置 PostgreSQL 17），OTB 解压实体、surtgis 可执行文件、Martin 官方二进制与 libuv.so.1、dscaEnhanced 等二进制仍不入库。

### publicVector（独立项目）

- **成员**：`#11 publicVector（Martin 管理软件）`
- **备注**：独立于 chongqing 与动态服务计算联合部署组；Martin 的管理软件，由用户单独开发，先登记，待后续提供源码/资料再推进。

## 📌 项目一览

### chongqing（独立项目）

独立于其他项目的前端：已完成版本与 3D 开发中版本，分别作为独立仓库提交。

| 仓库 | 说明 | 最新版本 |
| --- | --- | --- |
| [MoganGeoLab/CqSmartSite](https://github.com/MoganGeoLab/CqSmartSite) | 产业选址智能体（一期）· 重庆智慧选址 —— 已完成并部署版本的冻结归档（Vue 3 + Vite + TypeScript + MapLibre GL） | [v1.0.0](https://github.com/MoganGeoLab/CqSmartSite/releases/tag/v1.0.0) |
| [MoganGeoLab/CqSmartSite3D](https://github.com/MoganGeoLab/CqSmartSite3D) | 产业选址智能体（一期）· 重庆智慧选址 3D 版本（CqSmartSite3D）—— 开发中（Vue 3 + Vite + TypeScript + MaTalKs / maptalks-gl） | — |

### 动态服务计算（联合部署组）

编号 3–7、10：部署时作为一体运行，但分为多个私有 git 仓库提交；#10 为 DSCA 平台 Docker 化部署包。

| 仓库 | 说明 | 最新版本 |
| --- | --- | --- |
| [MoganGeoLab/DscaPyRunTime](https://github.com/MoganGeoLab/DscaPyRunTime) | DSCA 服务 python 计算运行时（yizhangtu_runtime）—— WebSocket 客户端计算 worker + 空间分析算法集（baseServer / cloudEvent / dscServer / dsc / algs）；8 个大文件与 tester 测试附件不入库 | — |
| [MoganGeoLab/DscaToolboxFrontend](https://github.com/MoganGeoLab/DscaToolboxFrontend) | DscaToolbox · DSCA 开发与工具调用平台（yizhangtu_toolbox，完成版）—— 工具箱 + 在线开发 + 文件管理 + 影像对比（Vue 3 + Element Plus + MapLibre GL）；天地图 token 以占位符入库 | — |
| [MoganGeoLab/DscaToolboxFrontendPro](https://github.com/MoganGeoLab/DscaToolboxFrontendPro) | DscaToolbox · DSCA 开发与工具调用平台（验收版，yizhangtu_toolbox_yanshou）—— 工具箱 + 在线开发 + 文件管理 + 影像对比（Vue 3 + Element Plus + MapLibre GL）；天地图 token 以占位符入库 | — |
| [MoganGeoLab/ToolboxGoServer](https://github.com/MoganGeoLab/ToolboxGoServer) | 专题范围时序监测分析工具（yizhangtu_toolbox_yanshou_go_server）—— 独立 Go 服务（PostGIS + Martin + 影像提取服务），内嵌 Vue 3 + Vite 前端；含耕地永农监测、临时用地变化图斑分析两个场景 | — |
| [MoganGeoLab/DscAgent](https://github.com/MoganGeoLab/DscAgent) | DscAgent（dscaEnhanced.zip）—— 动态服务计算（DSCA）Go 网关 dscServer（任务落盘、队列调度、握手重放、文件服务、只读目录树）+ 内嵌 Vue 2 + Element UI 管理台；按需拉起 Python runner，默认端口 18081 | — |
| [MoganGeoLab/DscaDocker](https://github.com/MoganGeoLab/DscaDocker) | DSCA 动态服务计算平台 Docker 化部署包（arm64/amd64，支持外部瀚高数据库或容器内置 PostgreSQL 17）—— 两架构共用镜像与 bin 启动脚本，含 4 组合测试脚本；runner 与算法代码已入库（common/app/exec/dsca/runner/，460 个文件）；二进制与 config.jsonnet.json 不入库；Release 提供 v.otb（OTB 3 个归档）、surtgis（SurtGis ARM64 可执行文件）、martin（Martin v1.14.0 Linux x86_64/aarch64 归档 + libuv.so.1 运行时）、assert-data（assert_data 测试数据 8 个分包 zip，73 个文件约 1.30 GiB，解压合并到 exec/assert_data/；Deepness 10 个模型需运行 download_models 脚本下载）与 deploy（部署引导脚本 dsca-ai-bootstrap.ps1 + 使用说明 + AI 部署上下文示例，用于在干净 Windows 电脑配置 token、克隆依赖项目并生成 AI 部署上下文；脚本与示例含数据库环境变量配置说明）与 deploy.local（离线部署包：人工准备清单 README.md、离线 AI 部署上下文 AI_DEPLOY_CONTEXT.md、空目录骨架 deploy-local.zip，供无法联网的目标电脑离线部署） | [deploy](https://github.com/MoganGeoLab/DscaDocker/releases/tag/deploy) |

共 **8** 个已发布的仓库。

## 📖 说明

- **唯一主入口**：本资料仓库 `MgslabSjy/MgslabSjy` 是项目的唯一主入口，保存注册表 `registry/projects.json` 并由 AI 自动生成本页。
- **可见性**：除本资料仓库外，其余项目仓库均为**私有**（位于组织 MoganGeoLab 下），需要对应组织/账号权限才能访问。
- **维护方式**：更新注册表后运行 `bun scripts/profile-build.mjs`，再提交并推送本仓库即可刷新本页。

---

<sub>本页由 AI（Freecode）根据 registry/projects.json 自动生成 · 更新于 2026-12-31</sub>
