# auto-translator 架构设计

浏览器全文双语对照翻译扩展（WXT + MV3）。默认走本地 Ollama 小模型零 API 成本，同时实现了 OpenAI 兼容云端可选加速。

本仓库公开项目的**架构设计、MV3 工程实践和踩坑经验**，不包含可运行源码。文档以**当前实际 shipped 的实现**为准，不写未上线的设计。

---

## 系统架构

```mermaid
graph LR
    A[Content Script<br>文本采样/叶子块提取/队列/注入] -->|browser.runtime.sendMessage<br>listener 返回 Promise| B[Background Service Worker<br>跨域请求中转]
    B -->|POST /api/chat| C[Ollama 本地<br>qwen2.5:3b]
    B -.->|POST /chat/completions 可选| D[OpenAI 兼容云端]
    C --> B
    D -.-> B
    B -->|译文| A
    A -->|appendChild inline span| E[双语对照排版]
    F[storage.local<br>开关/配置] -->|onChanged 清缓存| B
```

触发方式：**打开英文页自动全文翻译**（非划词选区）。Content Script 在 `document_idle` 采样页面文本，判定为英文页即启动，并用 MutationObserver 持续接管动态新增内容。

## 核心设计决策

### 1. 为什么必须用 Background Service Worker 中转

**问题**：Content Script 直接 `fetch localhost:11434`（Ollama）会被 CORS 拦截；MV3 下 Content Script 没有独立 origin，继承宿主页面，还受页面 CSP 约束。

**方案**：所有外部请求交给 Background Service Worker 转发。SW 拥有独立扩展 origin，不受宿主页面 CSP 限制；Content Script 只通过 `browser.runtime.sendMessage` 把请求交给 SW，拿回译文。

**踩坑（关键约束）**：MV3 的 `onMessage` listener **必须返回 Promise** 才能异步应答。若用 `sendResponse` 回调，SW 会在回调执行前被挂起，Content Script 永远收到 `undefined`。这里用 `webextension-polyfill` 的 `browser.*`，listener 直接返回 `translate(...)` 的 Promise 即天然异步响应——这是踩出来的坑，也是最容易被后来者写错的地方。

### 2. 触发与动态内容：全文自动 + MutationObserver 防死循环

**问题**：目标是"打开英文页自动出双语"，而现实页面大量懒加载 / SPA 路由会不断插入新内容。

**方案**：

- 采样 `body.innerText` 前 2000 字，英文字符占比 **> 50%** 判定为英文页，启动全文翻译（阈值取 50% 而非更低，是为了避免代码片段多、数字密集的页面误触发）；
- 自动开关由 `storage.local.autoTranslateEnabled` 控制（默认开，关掉后只能手动触发）；
- 翻译完成后挂 `MutationObserver` 监听 `childList/subtree`，对新增节点增量提取翻译。

**防死循环（关键）**：注入的译文节点统一打 `data-translated` 标记。Observer 回调和提取阶段都跳过带该标记的节点及其子树——否则"注入译文 → 被 Observer 捕获成新内容 → 再次翻译注入 → 无限循环"。

**取舍**：不做划词/选词翻译（Selection 方案在早期实验后被简化掉，当前架构不含选区逻辑）。全文自动已覆盖主场景，且实现更稳、维护更省。

### 3. 提取与注入：只碰叶子文本块 + appendChild 内联

**问题**：早期把译文作为**兄弟节点**插到元素后面，直接撑破 flex / grid 布局，页面塌陷。

**方案**（真正的解法是"识别可安全注入的块 + 就地内联追加"，不是靠样式魔法）：

- 用 `TreeWalker` 遍历文本节点，向上找最近块级父元素，并且**只保留叶子文本块**（`isLeafTextBlock`：内部不含任何子元素、纯文本的块）。含子元素的布局容器（如 `<div><span>Nav</span><span>Menu</span></div>`）一律跳过，避免翻译/注入到结构节点上撑破布局；
- 译文用 `<span class="at-block" data-translated>` **appendChild 到原文元素内部末尾**，CSS `display: inline` 让它跟在原文后自然流式排列；类名前缀 `at-` 避免撞宿主页面样式；
- 跳过 `SCRIPT/STYLE/NOSCRIPT/CODE/PRE/TEXTAREA/INPUT`，单块最短 20 字、块内英文占比 > 50% 才译；
- 上下文取前后各一个兄弟元素的文本（各截断 200 字）拼进 prompt，帮模型判断语境；
- 样式经 `style[data-at-styles]` **幂等注入**（多次调用只插一次）；深色模式靠 CSS `@media (prefers-color-scheme: dark)` 静态适配。

**踩坑**：`isLeafTextBlock` 是这套方案的核心——它把"翻译目标"严格限定在结构最末端的文本块上，布局容器交给浏览器自己的排版，注入才不会破坏 flex/grid。（早期版本试过 Shadow DOM 隔离注入样式，最终用轻量的 `at-` 类名前缀 + 幂等 style 注入替代，当前实现里没有 Shadow DOM。）

### 4. 并发队列：固定单路 + 错峰 + 重试（为本地模型定制）

**问题**：本地 Ollama 单实例并发推理会互相卡死，几十个块同时打过去直接崩。

**方案**：队列 `TranslationQueue` 实例化在 Content Script 里，**实际固定 1 路并发**（类默认参数是 3，但调用处显式传 `new TranslationQueue(1)`——本地模型单次推理已占满资源，并行只会更慢）；相邻请求之间 sleep 300ms 给 Ollama 喘息；单块失败延迟 1s 重试一次，不静默吞错。

**取舍**：不做优先级、不合并请求（每块独立翻译，避免上下文串味）；超时不在队列层丢弃，而是由翻译层的 60s `AbortController` 兜底，队列只负责排队与重试。

### 5. 翻译引擎抽象：本地默认 + 云端可选

**问题**：本地零成本但偏慢、专业术语弱；需要能平滑切到云端。

**方案**：统一一层引擎适配：

- Ollama 走 `POST /api/chat`，响应取 `data.message.content`；
- OpenAI 兼容云端走 `POST /chat/completions`，响应取 `data.choices[0].message.content`，带 `Authorization: Bearer <apiKey>`；
- 两者 messages 结构一致，只切 URL、鉴权和响应解析分支；默认 `provider=ollama` + `qwen2.5:3b`，可切云端（DeepSeek 等）。

**配置缓存**：SW 启动读一次 `storage.local` 缓存到模块级变量，避免每块都异步读 storage 累积延迟；改设置后由 background 的 `storage.onChanged`（area==='local'）监听清除缓存，下次请求即生效。

**模型选型**：

| 模型 | 大小 | 速度 | 质量 | 定位 |
|------|------|------|------|------|
| qwen2.5:3b | 1.8GB | 快（<2s/句） | 够用 | 默认 |
| qwen2.5:7b | 4.4GB | 中（3-5s/句） | 更好 | 可选手动切 |
| HY-MT1.5 | — | — | 翻译专用 | 需 GGUF 量化导入 |

### 6. 部署与工程实践

```
pnpm build / build:edge → WXT 打包 MV3 → 浏览器加载
```

- WXT 框架负责 manifest 生成与 content/background/popup 编译，输出目录与目标（chrome-mv3 / edge）以 `wxt.config.ts` 实际构建为准；
- 配置了 `.githooks/pre-commit` 做敏感信息扫描，防止把 key 提交进仓库；
- 环境变量走 `.env.example` 模板，真实配置不入 git。

## 已知限制 / 现状说明

- **设置面板未实现**：popup 仍是 WXT 脚手架占位、无独立 options 页；`provider / model / 开关` 目前需改 `storage.local`，普通用户暂时没有可视化配置入口（属后续规划，未上线）。
- **划词选区翻译、Shadow DOM 隔离样式**：做过设计探索但最终未采用——前者被全文自动方案取代，后者被"叶子块检测 + appendChild inline + `at-` 类名"取代。当前架构不依赖这两者。
- Ollama 未启动时扩展静默失败，无全局错误提示。
- 全文翻译在超长页面（>500 段）内存占用偏高，未做分页。
- 仅处理 DOM 文本，不支持 PDF / 图片内文字。
- qwen2.5:3b 对专业术语翻译质量一般，无术语库定制。
