# 插件 SDK 规范

Orbit 为外部社区插件（`iframe` 与 `ESM`）提供官方统一的样式、通信与追光动效 SDK。**请直接引用宿主提供的官方 SDK，避免在插件内自行重复实现追光/倾斜动画，以确保与昼夜主题、圆角、字体及全局动效开关完全兼容。**

---

## 1. 插件清单（`manifest.json`）

打包 `manifest.json` + 入口文件（`widget.html` 或 `widget.mjs`）为 `.zip`，在 **设置 → 组件中心** 上传即可热安装生效：

```json
{
  "id": "community.hello",
  "name": "示例微件",
  "version": "1.0.0",
  "description": "样式托管、隔离 KV 与内网代理示例",
  "icon": "sparkles",
  "tier": "community",
  "defaultEnabled": true,
  "access": {
    "minRole": "user",
    "allowPublic": true,
    "guest": { "mode": "hidden" },
    "permissions": ["kv", "http:proxy"]
  },
  "style": { "managed": true, "supportsCardless": true },
  "contributes": {
    "widgets": [
      { "id": "main", "label": "示例", "minW": 240, "defaultW": 320, "resizable": true, "defaultVisible": true }
    ]
  },
  "external": {
    "entry": "widget.html",
    "renderMode": "iframe",
    "configFields": [
      { "key": "target_url", "label": "接口地址", "type": "url" },
      { "key": "api_key", "label": "API 密钥", "type": "password", "secret": true }
    ],
    "httpProxy": {
      "status": {
        "method": "GET",
        "url": "{{target_url}}",
        "headers": { "Authorization": "Bearer {{api_key}}" },
        "timeoutMs": 5000
      }
    }
  }
}
```

---

## 2. `iframe` 插件直接引用官方 SDK

在 `widget.html` 的 `<head>` 中直接引入宿主提供的两个零外链端点：

```html
<link rel="stylesheet" href="/api/sdk/orbit-plugin.css" />
<script src="/api/sdk/orbit-plugin.js"></script>
```

### 自动获得的能力

- **外层卡片追光无缝联动**：宿主 `ExternalWidgetHost` 会自动接管外层卡片的 3D 微倾与圆形追光，跨 `iframe` 边界平滑跟随指针并实时响应「全局动画效果」与「3D 追光动效」开关。
- **设计 Token 与主题自动同步**：自动同步 `data-theme`、`data-cardless`、`data-orbit-animations`、`data-orbit-spotlight` 及所有 CSS 变量（`--orbit-font`、`--radius-*`、`--brand`、`--pill-bg`、`--hover-bg` 等）。
- **子卡片统一追光**：若插件内部包含子卡片，直接添加 `.orbit-motion-card` 类或调用 `OrbitPluginSDK.bindCard(el)`，即可复用与宿主完全一致的追光与悬停动效。

### `window.OrbitPluginSDK` API

| 方法 | 说明 |
| :--- | :--- |
| `sdk.ready()` | 通知宿主插件就绪并触发首次主题/动效状态同步 |
| `sdk.onTheme(cb)` | 订阅主题、无卡片模式、`animations`、`spotlight` 与网络区域变更 |
| `sdk.getState()` | 获取当前同步状态快照 |
| `sdk.proxy(route, opts?)` | 调用 `manifest.external.httpProxy` 中声明的后端代理路由 |
| `sdk.kv.get(key?)` / `set(key, val)` / `delete(key)` | 用户隔离 KV 持久化存储 |
| `sdk.toast(msg, warn?)` | 触发 Orbit 宿主统一通知气泡 |
| `sdk.observeHeight(rootEl)` / `sdk.reportHeight(rootEl)` | 自动监听并上报卡片内容高度 |
| `sdk.bindCard(el)` | 为内部子卡片绑定统一的追光与微倾动效（返回解绑函数） |

---

## 3. 原生 `ESM` 插件（`widget.mjs`）

导出 `mount(el, ctx)`，可选返回清理函数或导出 `unmount(el)`：

```js
export function mount(el, ctx) {
  // ctx.theme / ctx.cardless / ctx.animations / ctx.spotlight / ctx.vars
  // ctx.motion.bindCard(subCardEl) -> 绑定与宿主完全一致的追光动效
  // ctx.onThemeChange(cb) / ctx.kv / ctx.proxy / ctx.toast / ctx.zone / ctx.config
  const off = ctx.onThemeChange((next) => {
    // 响应主题与动效开关变化
  });
  return () => off?.();
}
```

> 可在 Orbit 的 **设置 → 组件中心** 直接一键安装官方「星轨探测 · 样式示例（`iframe`）」或「原生 ESM 样式卡示例（`ESM`）」查看完整源码。
