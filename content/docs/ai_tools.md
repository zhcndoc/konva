---
sidebar_position: 3
title: 用于 Konva.js 开发的 AI 工具
sidebar_label: AI 工具
hide_table_of_contents: true
slug: ai_tools.html
description: "使用 AI 更快地构建 Konva.js 应用。与经过 Konva 文档训练的 AI 机器人聊天，或将 Konva MCP 服务器连接到 Cursor、Claude Desktop、Windsurf 和其他 AI 编码工具。"
---

## 使用 Konva 和 AI 进行编码

我们提供了多种 AI 工具，帮助您更快地构建 Konva 应用。所有这些工具均由 [CrawlChat](https://www.crawlchat.com/) 提供支持。

AI 代理广泛使用 Konva 文档来回答您的问题。请记住它是一个 LLM（大型语言模型），就像任何现代 LLM 一样，它可能会给出错误的答案。

## AI 聊天机器人

点击任何页面上的"Ask AI"按钮，提出关于 Konva 的问题。

您也可以加入 [Konva Discord 社区](https://discord.gg/8FqZwVT) 并在那里询问 `@AiBot-CrawlChat`。

## MCP（模型上下文协议）

MCP 是一种标准协议，用于将 AI 编码工具连接到外部文档。通过 Konva MCP 服务器，Cursor、Claude Desktop 和 Windsurf 等工具在帮助您编写代码时可以直接访问 Konva 文档。

### Cursor

将以下内容添加到您的 Cursor MCP 设置中：

**重要提示：Cursor 仅在"Agent"模式下使用 MCP。"Ask"和其他模式不会使用它。**

```json
"konva-documentation": {
  "command": "npx",
  "args": [
    "crawl-chat-mcp",
    "--id=67d221efb4b9de65095a2579",
    "--name=konva_documentation"
  ]
}
```

### Claude Desktop

将以下内容添加到您的 Claude Desktop 配置文件 (`claude_desktop_config.json`) 中：

```json
{
  "mcpServers": {
    "konva-documentation": {
      "command": "npx",
      "args": [
        "crawl-chat-mcp",
        "--id=67d221efb4b9de65095a2579",
        "--name=konva_documentation"
      ]
    }
  }
}
```

在 macOS 上，配置文件位于 `~/Library/Application Support/Claude/claude_desktop_config.json`。在 Windows 上，位于 `%APPDATA%\Claude\claude_desktop_config.json`。

### Windsurf

将以下内容添加到您的 Windsurf MCP 配置中：

```json
"konva-documentation": {
  "command": "npx",
  "args": [
    "crawl-chat-mcp",
    "--id=67d221efb4b9de65095a2579",
    "--name=konva_documentation"
  ]
}
```

### 通用 MCP 命令

对于任何兼容 MCP 的工具，请使用：

```
npx crawl-chat-mcp --id=67d221efb4b9de65095a2579 --name=konva_documentation
```

## 可供 LLM 阅读的文档

Konva 为 AI 工具提供机器可读的文档文件：

- [`/llms.txt`](/llms.txt) — Konva 的简明概述及关键文档链接（遵循 [llmstxt.org](https://llmstxt.org/) 标准）
- [`/llms-full.txt`](pathname:///llms-full.txt) — 与索引相同，后附每个文档页面的全文，适合一次读取整个文件的工具。
- [`/llms-small.txt`](pathname:///llms-small.txt) — 同样包含索引和正文，但省略沙盒示例，体积适合单个模型上下文。
- [`<page>.md`](pathname:///docs/overview.md) — 每个文档页面也会在相同路径下以带有 `.md` 扩展名的纯 Markdown 形式提供

这些文件帮助 AI 助手提供有关 Konva 的准确答案。

如果你使用 [Polotno](https://polotno.com/?utm_source=konvajs&utm_medium=docs&utm_content=ai-tools) 构建设计编辑器，可以参阅其[使用 AI 构建](https://polotno.com/docs/build-with-ai?utm_source=konvajs&utm_medium=docs&utm_content=ai-tools)页面，获取对应的文档文件和 MCP 配置。Polotno 是由 Konva 维护者基于 Konva 开发的商业设计编辑器 SDK。

## 使用 AI 配合 Konva 的技巧

当向 AI 工具询问关于 Konva 的问题时，如果您做到以下几点，将获得更好的结果：

- 在提示词中明确提及"Konva"或"react-konva"
- 引用特定的 Konva 功能（例如"Transformer"、"Layer"、"toDataURL"）
- 一次询问一个任务，而不是合并多个问题
- 对于导出任务，请说明你需要哪种输出。Konva 导出的是栅格图像，而 AI 助手常常用“PDF 中嵌入图像”来回答“PDF”。[Canvas 转 PDF](/docs/sandbox/Canvas_to_PDF.html) 页面说明了这种做法在什么情况下不够用
- 根据 [Konva 文档](https://konvajs.org/docs/overview.html) 和 [API 参考](https://konvajs.org/api/Konva.html) 验证 AI 生成的代码。
