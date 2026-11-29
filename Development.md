# 开发教程

## 1. 技术栈

| 层级 | 技术选型 |
| :--- | :--- |
| **后端** | Go 1.27（`net/http`、`embed.FS`、无 CGO 静态编译） |
| **存储** | SQLite（纯 Go `modernc.org/sqlite`，WAL 模式、用户隔离 KV） |
| **通信与安全** | `gorilla/websocket`、`golang.org/x/crypto`（bcrypt）、JWT、4 通道 WebRTC P2P |
| **前端** | React 19、TypeScript 7、Vite 8（Rolldown）、Tailwind CSS 4、Lucide React |
| **容器** | `node:26-alpine` → `golang:1.27-alpine` → `alpine:3.24` 多架构构建 |

---

## 2. 安全原则

- **不做宿主机控制**：不提供 Docker 管理、服务启停、Shell 执行等能力，不依赖 `docker.sock`。
- **只读遥测**：节点监控仅只读采集 `/proc`、`/sys` 与 `/etc/os-release`，无外部子进程调用。
- **本地优先**：核心前端资源全量本地自托管，内置字体在本地模式下由服务端缓存代理；内置拦截高危投毒 CDN（BootCDN / Staticfile）。
- **权限隔离**：外部插件须显式声明 `kv` / `http:proxy` 权限，`secret` 配置对非管理员自动脱敏，禁止覆盖内置插件 ID。

---

## 3. 插件架构与分级

插件分为两类，本质统一的扩展机制如下：
- **Core（`tier: "core"`）**：核心能力（导航、搜索、监控、剪贴板、快传），支持启停与策略配置，**不可卸载**。
- **Community（`tier: "community"`）**：全部非核心扩展，**均支持卸载**（`DELETE /api/plugins/{id}`）。其中官方维护插件（时钟、天气、一言）通过 `source: "official"` 展示 **`Official`** 标识，卸载后可一键重装（`POST /api/plugins/{id}/install`）；第三方插件支持 `.zip` / JSON 热安装（`iframe` / `ESM`）。

### 目录结构

```text
Orbit/
├── cmd/orbit/         # 入口与内置插件装配
├── docs/              # 项目文档
├── deploy/            # Nginx / Caddy 反代示例
├── internal/
│   ├── auth/          # 密码哈希、JWT 与三网识别
│   ├── config/        # 环境变量与版本号
│   ├── db/            # SQLite 初始化与自动迁移
│   ├── kernel/        # Hub：路由守卫、认证、WSHub、KV、插件、代理与插件 SDK
│   ├── plugin/        # Plugin / Host / Manifest 契约
│   ├── plugins/       # Core 与 Official 后端插件
│   └── webui/         # embed.FS 前端产物
└── web/src/
    ├── api/           # API 与并行分片上传客户端
    ├── core/          # 顶栏、自由布局、抽屉、弹窗、文件管理、组件中心
    ├── lib/           # 动效、字体、CDN、壁纸、WebRTC
    ├── sdk/           # 前端插件 SDK、追光动效引擎与注册表
    └── plugins/       # Core 与 Official 前端插件
```

---

## 4. 本地开发

环境要求：**Go 1.27+**、**Node.js 26+**。

```bash
go run ./cmd/orbit                    # 终端 1：后端（:8080）
cd web && npm install && npm run dev  # 终端 2：前端热重载（代理 /api 至 :8080）
```

测试与构建：

```bash
make test                # 运行全部 Go 测试
cd web && npm run build  # 类型检查 + Vite 构建
make build               # 编译静态二进制 bin/orbit
```

---

## 5. 开发社区插件与原生插件

- **社区扩展（`.zip` / JSON 热安装）**：完整清单格式与官方 SDK 用法请参见 **[[插件 SDK 规范|Plugin-SDK]]**。
- **原生 Go + React 插件**：
  1. 后端在 `internal/plugins/<name>/` 实现 `internal/plugin/host.go` 中的 `Plugin` 接口，并在 `cmd/orbit/main.go` 注册。
  2. 前端在 `web/src/plugins/<name>/index.tsx` 导出 `OrbitPlugin` 并在 `web/src/plugins/index.ts` 注册。
