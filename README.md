# 智子 2.0

基于 Gemini 的单页对话客户端：思考推理、联网搜索、图片与 PDF 理解。界面为玻璃拟态风格，本地静态部署即可使用。

Powered by Gemini。

## 功能

- **多模型切换**：下拉选择模型，选项旁会标注是否支持思考 / 联网
- **思考模式**：流式展示思考过程，结束后可折叠（部分模型固定开启或无此开关）
- **联网搜索**：Google Search grounding，回复底部展示去重后的来源链接
- **多模态附件**：图片、PDF、文本文件；支持选择文件或从剪贴板粘贴；单文件小于 18MB
- **流式输出**：SSE 增量渲染 Markdown（GFM），代码高亮，一键复制回答
- **输入体验**：Enter 发送、Shift+Enter 换行、↑↓ 回溯历史提问、输入框自动增高
- **新建对话**：顶栏清空当前会话

## 模型与能力

| 显示名 | 模型 ID | 思考 | 联网 |
| --- | --- | --- | --- |
| Gemma 4 26B | `gemma-4-26b-a4b-it` | 固定开启 | ✓ |
| 2.5 Flash | `gemini-2.5-flash` | 可开关 | ✓ |
| 2.5 Flash-Lite（默认） | `gemini-2.5-flash-lite` | — | ✓ |
| 3.5 Flash-Lite | `gemini-3.5-flash-lite` | — | — |
| 3.1 Flash-Lite | `gemini-3.1-flash-lite` | — | — |
| 4 Helium | `gemini-helium` | 可开关 | — |
| 4 Hydrogen | `gemini-4-hydrogen` | 可开关 | — |
| 3.8 Flash | `gemini-3.8-flash` | 可开关 | — |
| 3.6 Flash | `gemini-3.6-flash` | 可开关 | — |
| 3.0 Flash | `gemini-3-flash-preview` | 可开关 | — |

规则：`gemini-2*` 与 `gemma-*` 支持联网（切换到这些模型时默认打开联网）；名称含 `lite` 的模型不提供思考开关；Gemma 4 26B 思考无法关闭。

## 使用

用任意静态服务器打开本目录，或直接用浏览器打开 `index.html`（部分环境对 `fetch` 有跨域限制，建议本地起服务）：

```bash
npx serve .
```

旧接口：`https://agent.jasonbai.dpdns.org/api/chat`  
对话请求发往 `https://baiapi.netlify.app/api/agent`（POST JSON，响应为 SSE）。

请求体大致为：

```json
{
  "model": "gemini-2.5-flash-lite",
  "thinking": false,
  "search": true,
  "messages": [{ "role": "user", "text": "...", "files": [] }]
}
```

SSE 事件类型：`thought` / `text` / `grounding` / `error` / `done`。

## 仓库结构

| 文件 | 说明 |
| --- | --- |
| `index.html` | 页面、样式与全部交互逻辑 |
| `marked.min.js` | Markdown 解析 |
| `highlight.min.js` / `github.min.css` | 代码高亮 |
| `gemini-logo*.png` / `gemini-logo.svg` | 图标与品牌资源 |

对话历史仅保存在当前页内存中，刷新或点「新建对话」会清空。
