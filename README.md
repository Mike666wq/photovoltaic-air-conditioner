# 光伏·空调仿真平台

面向光储直柔空调实验平台，涵盖光伏、储能、热泵、相变蓄能和末端空调。Web 应用提供交互原理图、实验数据导入与回放，以及实验设备和电池管理系统（BMS）的实时观测。实时观测由服务端接收采集客户端上传的数据，对设备保持只读。Web 页面支持窄屏，Android 与 Windows 客户端通过原生 WebView 打开同一站点。

本仓库在 GitHub 上公开可读。项目专有部分适用 [专有版权声明](./LICENSE)，第三方组件继续适用各自原有条款。

## 页面入口

| 路由 | 功能 |
|---|---|
| `/` | 原理图、部件动画、接线、参数预设和实验回放 |
| `/analysis` | 实验数据导入、时序分析、能量统计、批次对比和数据质量检查 |
| `/monitoring` | 统一登录、管理员工作台和按账户授权的设备列表 |
| `/monitoring/devices/:deviceId` | 单台实验设备或 BMS 的实时指标和短时趋势 |
| `/monitoring/manage` | 首次管理员初始化、设备接入与审批、账户及逐设备授权 |

兼容入口 `/experiment/realtime` 和 `/bms/realtime` 跳转到各自分类的设备列表，`/bms/manage` 跳转到管理页。

## 本地快速开始

使用与 [CI](./.github/workflows/ci.yml) 一致的 Node.js 20 和 pnpm 9.0.0。在仓库根目录执行以下命令，开发地址为 `http://localhost:5173`。

```bash
pnpm install --frozen-lockfile
pnpm --filter web dev
```

另开终端，在仓库根目录执行检查及构建。

```bash
pnpm --filter web typecheck
pnpm --filter web test
pnpm --filter web base:check
pnpm --filter web test:realtime
pnpm --filter web build
```

生产构建输出至 `apps/web/dist`，包含原理图部件 SVG。可用 `pnpm --filter web preview` 预览构建产物。已安装依赖且本机无法调用 pnpm 时，参考 [Web 应用命令](./apps/web/README.md#命令) 中的本地二进制用法。

实时监控默认关闭。需要本地联调时，使用 [部署说明中的本机 HTTP 配置](./deploy/README.md#开发与验收)，并准备隔离的临时注册目录和测试初始化密钥。

## 导入实验数据

从 `/analysis` 上传 CSV、XLS、XLSX 或 PDF。程序按列名别名识别字段。对同一批次的多个来源，默认按真实时间戳对齐并保留共同有效帧。数据质量中心列出缺失时间戳、重复时间戳、越界或错位等问题，保留原始行供检查。

可将下面的合成数据另存为 UTF-8 编码的 `demo-bms.csv`，上传后查看电池 BMS 数据源。自动测试所用的合成 XLSX 夹具可参见 [导入验收测试](./apps/web/src/services/actualDataAcceptance.test.ts)。本地 `data/` 目录由 Git 忽略，实际采集文件由用户运行时上传。

```csv
采样时刻,电压(V),电流(A),SOC(%),剩余容量(Ah),环境温度
2026/01/01 08:00:00,51.8,1.2,75.0,72.0,24.0
2026/01/01 08:00:02,51.7,1.3,74.9,71.9,24.1
```

## 部署与发布

生产镜像由 Node.js 服务提供 Web 应用和 API，容器默认监听 `8080`，健康检查路径为 `/health`。启用实时监控时使用单 Node 进程、Kubernetes 单副本 `Recreate`，配置同源 HTTPS、独立可写注册卷和只读初始化密钥文件。环境变量和脱敏配置示例见 [Kubernetes 部署说明](./deploy/README.md#必需环境与资源边界)。

实时设备接入在 `/monitoring/manage` 完成。支持认领的采集端发起请求后，由管理员审批并分配设备权限。新设备认领获批时默认启用常驻上传，可通过服务端设备配置接口调整。仍可手工注册并向采集端提供配置。入口及操作步骤见 [注册与凭据](./deploy/README.md#注册与凭据)。

| 发布路径 | 触发方式与产物 | 后续操作 |
|---|---|---|
| Web 与服务端 | `vX.Y.Z` 或 `vX.Y.Z-rcN` 标签触发 [Release](./.github/workflows/release.yml)，校验源码并将镜像推送到 GHCR。正式版同时更新 `latest`。 | 运维使用该次发布的镜像摘要手动更新 Kubernetes 并检查 rollout。网页页眉显示构建标签和提交 SHA。 |
| Android 与 Windows 客户端 | 手动触发 [Client Packages](./.github/workflows/client-build.yml) 可生成试装产物。正式版用 `client-vX.Y.Z` 标签，两端构建和 APK 签名校验通过后发布 APK、Windows 安装 EXE 及校验文件。 | 按[客户端安装与验收](./deploy/CLIENT-INSTALL.md)完成试装后发布正式标签。Android 构建使用 JDK 17、Gradle 8.11.1 和 SDK 35。Windows 构建使用 .NET 8 和 Inno Setup 6，运行依赖 WebView2 Evergreen Runtime。客户端独立发版，云端通过 Web 发布路径更新。 |

两条发布路径都要求版本标签指向 `main` 已包含的提交。

## 源码与文档

| 路径 | 内容 |
|---|---|
| [`apps/web/`](./apps/web/README.md) | React、Vite、TypeScript、Zustand 和 ECharts 应用，含 Node.js 实时 API 与测试 |
| [`base-elements/`](./base-elements/README.md) | 原理图部件 SVG、视觉与动画接入规范 |
| [`clients/`](./clients/) | Android Kotlin WebView 与 Windows WinForms WebView2 工程 |
| [`deploy/`](./deploy/README.md) | Kubernetes 更新、状态检查、回滚和实时模块接入 |
| [`AGENTS.md`](./AGENTS.md) | 工程约定、架构和实现约束 |
| [CI/CD 部署说明](./CICD持续集成部署.md) · [CI/CD 概念](./CICD持续集成概念.md) | 工作流、镜像和部署背景 |
