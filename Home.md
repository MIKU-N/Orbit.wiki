# Orbit · 星轨

**美观 · 轻量 · 快速 · 开箱即用的个人起始页**

基于 **Hub + Plugin** 微内核架构，集成三网智能导航、聚合搜索、只读监控、跨端剪贴板与局域网快传。

---

## 文档导航

| 页面 | 说明 |
| :--- | :--- |
| **[[快速开始|Quick-Start]]** | 一键启动、初始化、Sun-Panel JSON 迁移、核心功能与快捷键 |
| **[[部署教程|Deployment]]** | Docker Compose / 单文件二进制 / 源码编译、环境变量、反代与备份升级 |
| **[[开发教程|Development]]** | 技术栈、Hub + Plugin 架构、本地开发联调与社区扩展开发 |
| **[[插件 SDK 规范|Plugin-SDK]]** | 官方统一插件样式与追光动效 SDK（`/api/sdk/orbit-plugin.{css,js}`、`ESM ctx.motion`） |

---

## 核心特性

- **美观**：毛玻璃卡片 / 无卡片双风格，支持日夜切换动效、3D 追光动效、自由 2D 布局与移动端适配。
- **轻量**：纯 Go 单一静态二进制内嵌 React SPA 与纯 Go SQLite，无 CGO、无外部数据库，内存约 **10–25 MB**。
- **快速**：前端资源与内置字体均支持本地加载/缓存；书签按 `LAN / Tailscale / WAN` 自动路由；支持 4 通道 WebRTC P2P 与 4 路并行分片快传。
- **插件化**：按 **Core / Community** 管理，官方扩展以 `Official` 标识归入 Community，除 Core 外均支持卸载与重装；第三方扩展支持 `.zip` / JSON 热安装。

---

## 安全边界

> **不提供对服务器自身的控制功能（如 Docker 管理、服务启停、宿主机终端等）。**

Orbit 仅提供只读宿主机遥测（读取 `/proc`、`/sys` 与 `/etc/os-release`），不挂载 `docker.sock`、不要求 `privileged`，坚持最小权限原则。

---

## 一键体验

```bash
mkdir -p /opt/orbit/data && cd /opt/orbit
curl -fsSLO https://raw.githubusercontent.com/MIKU-N/Orbit/main/docker-compose.prod.yml
docker compose -f docker-compose.prod.yml up -d
```

访问 `http://<服务器IP>:8080` 按向导创建管理员即可使用。更多方式请见 [[部署教程|Deployment]]。
