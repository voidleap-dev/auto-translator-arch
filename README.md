# auto-translator 架构设计

基于本地小模型的浏览器翻译扩展，零 API 成本，双语对照注入。

本仓库公开项目的**架构设计、MV3 工程实践和踩坑经验**，不包含可运行源码。

---

## 系统架构

```mermaid
graph LR
    A[Content Script<br>选区检测/注入] -->|chrome.runtime.sendMessage| B[Background Service Worker<br>请求中转/队列管理]
    B -->|HTTP POST| C[Ollama 本地服务<br>qwen2.5:3b]
    C -->|翻译结果| B
    B -->|response| A
    A --> D[DOM 双语注入]
    
    E[Popup/Options] -->|storage.sync| B
    B -->|配置变更事件| A
```

## 核心设计决策

### 1. 为什么必须用 Background Service Worker 中转

**问题**：Content Script 直接请求 `localhost:11434`（Ollama）会被 CORS 拦截。MV3 的 Content Script 没有独立的 origin，继承宿主页面的 origin。

**尝试过的方案**：
- ❌ Content Script 直接 fetch → CORS 拒绝
- ❌ 在 manifest 里声明 host_permissions → MV3 下 Content Script 仍受页面 CSP 限制
- ✅ Background Service Worker 中转 → SW 有独立 origin，不受页面 CSP 约束

**关键约束**：MV3 的 `chrome.runtime.onMessage` 必须 return Promise 响应。如果用 `sendResponse` 回调模式，SW 会在回调执行前被挂起（30s 生命周期），Content Script 收到 `undefined`。这个 bug 调试了两天。

### 2. 并发队列设计

**问题**：用户快速划词多次，或全文翻译时同时发出几十个请求，Ollama 单实例扛不住。

**方案**：Background 内维护一个固定容量队列（默认 3 并发）。

```
请求入队 → 队列未满？→ 立即发送
                ↓ 满
           等待空位（FIFO）
                ↓
        超时 60s → 丢弃 + 返回超时错误
        失败 → 重试 1 次 → 仍失败 → 返回错误
```

**取舍**：
- 不做优先级（划词和全文翻译同等对待）
- 不做请求合并（每次选区独立翻译，避免上下文混淆）
- 队列容量可配置（storage.sync 同步，所有标签页共享）

### 3. 配置缓存与失效策略

**问题**：每次翻译请求都读 `chrome.storage.sync` 太慢（异步 I/O ~5-10ms），高频划词时累积延迟明显。

**方案**：Background 启动时加载配置到内存缓存，监听 `chrome.storage.onChanged` 事件主动失效。

```
SW 启动 → 读 storage → 缓存到内存
storage 变更事件 → 清除缓存 → 下次请求时重新读取
```

**踩坑**：MV3 的 SW 会被浏览器随时挂起/重启。重启后内存缓存丢失，必须重新加载。最初没处理这个 case，导致 SW 重启后第一次请求拿到空配置。

### 4. 选区检测 → 上下文组装 → 注入

**流水线**：

| 步骤 | 触发 | 处理 |
|------|------|------|
| 选区识别 | mouseup / 双击 | 获取 Selection text + 周围 2 句上下文 |
| 英文检测 | 选区文本 | 正则判断是否含英文（>30% 英文字符才触发） |
| 上下文组装 | 检测结果=英文 | 拼接：前文 + 选区 + 后文 → Prompt |
| 模型调用 | 组装完成 | 入队 → SW → Ollama → 返回译文 |
| 双语注入 | 译文返回 | 在选区 DOM 节点后插入 `<span class="translation">` |

**注入策略**：
- 划词翻译：inline 注入，紧跟选区文本
- 全文翻译：逐段注入，每段原文后追加译文块
- 动态网页（SPA）：MutationObserver 监听 DOM 变化，新内容自动检测

**踩坑**：某些网站（如 Google Docs）的 DOM 结构极度嵌套，Selection API 拿到的 text 和视觉顺序不一致。加了 `Range.cloneContents()` 兜底，按视觉顺序重排。

### 5. 本地模型选择

**方案**：Ollama + qwen2.5:3b（默认）

**取舍**：
| 模型 | 大小 | 速度 | 质量 | 决策 |
|------|------|------|------|------|
| qwen2.5:3b | 1.8GB | 快（<2s/句） | 够用 | ✅ 默认 |
| qwen2.5:7b | 4.4GB | 中（3-5s/句） | 好 | 可选，用户手动切 |
| HY-MT1.5 | — | — | 翻译专用 | ❌ 需 GGUF 导入，Ollama 不原生支持 |

**为什么不用云端 API**：用户明确要求零成本 + 隐私（翻译内容不上传）。本地模型是唯一选择。

---

## WXT 框架工程实践

### 为什么选 WXT 而不是原生 MV3

- 原生 MV3 开发体验差：手动管理 manifest.json、无 HMR、无 TypeScript 类型推导
- WXT 提供：自动 manifest 生成、HMR（开发时）、TypeScript 原生支持、模块化 entrypoints
- 构建产物：`.output/edge-mv3`（Edge/Chrome 通用）

### 项目结构

```
src/
├── entrypoints/
│   ├── background.ts      # Service Worker（队列、中转、缓存）
│   ├── content.ts         # Content Script（选区、注入、检测）
│   ├── popup/             # 弹窗 UI（React）
│   └── options/           # 设置页（React）
├── components/            # 共享 React 组件
├── lib/                   # 工具函数（翻译逻辑、DOM 操作）
└── assets/                # 图标、样式
```

### 踩坑记录

| 问题 | 根因 | 解法 |
|------|------|------|
| Content Script 收不到回复 | onMessage 用 sendResponse 回调，SW 挂起后回调丢失 | 改为 return Promise |
| 译文注入后页面布局崩溃 | 注入的 span 继承了宿主页面的 CSS（如 `display: block`） | Shadow DOM 隔离样式 |
| Shadow DOM closed 模式下拖拽失效 | host 上 setPointerCapture 吞掉内部 click 事件 | 事件绑定在 Shadow DOM 内部元素 |
| 深色模式下译文看不清 | 注入样式写死颜色 | 监听 `prefers-color-scheme`，动态切换 |
| SPA 页面切换后翻译失效 | Content Script 只加载一次，新路由的 DOM 没被监听 | MutationObserver + URL 变化检测 |

---

## 已知限制

- Ollama 必须本地运行，未启动时扩展静默失败（无全局错误提示）
- 全文翻译在超长页面（>500 段）时内存占用高，未做分页
- 不支持 PDF/图片内文字翻译（仅 DOM 文本）
- qwen2.5:3b 对专业术语翻译质量一般，无术语库定制
