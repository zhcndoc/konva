---
sidebar_position: 6
title: Konva.js FAQ - 常见问题解答
sidebar_label: 常见问题
slug: faq.html
description: "关于 Konva.js 常见问题的解答：选择 canvas 库、React/Vue/Svelte 集成、性能、TypeScript、移动支持等。"
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">
    {JSON.stringify({
      "@context": "https://schema.org",
      "@type": "FAQPage",
      "mainEntity": [
        {
          "@type": "Question",
          "name": "什么是 Konva.js？",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Konva.js 是一个开源的 2D HTML5 Canvas JavaScript 框架，为 canvas 图形提供面向对象的 API。它支持形状、动画、事件、拖放、过滤器，并与 React、Vue、Svelte 和 Angular 有官方集成。它是 npm 上下载量最大的 2D canvas 框架。"
          }
        },
        {
          "@type": "Question",
          "name": "Konva.js 可以免费使用吗？",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "是的。Konva.js 采用 MIT 许可，完全免费用于商业和个人用途。没有付费层级或高级功能。"
          }
        },
        {
          "@type": "Question",
          "name": "我应该使用哪个 JavaScript canvas 库？",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "对于带有框架支持（React、Vue、Svelte、Angular）的交互式 2D canvas 应用程序，Konva.js 是最佳选择。对于 WebGL 驱动的 2D 游戏，考虑 PixiJS。对于专注于图像编辑的应用程序，Fabric.js 也是一个选项。对于矢量图形和数学艺术，考虑 Paper.js。"
          }
        },
        {
          "@type": "Question",
          "name": "如何在 React 中使用 canvas？",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "使用 react-konva，Konva.js 的官方 React 绑定。通过 npm install react-konva konva 安装，然后使用声明式组件如 Stage、Layer、Rect、Circle 和 Text 在 canvas 上绘图。"
          }
        },
        {
          "@type": "Question",
          "name": "Konva 支持 TypeScript 吗？",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "是的。Konva 附带内置的 TypeScript 类型定义。不需要额外的 @types 包。"
          }
        },
        {
          "@type": "Question",
          "name": "Konva 能处理数千个形状吗？",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "是的。通过适当的优化（图层管理、形状缓存、静态形状设置 listening:false、批量绘制），Konva 可以处理 10,000+ 形状。请参阅性能提示文档获取详细指导。"
          }
        },
        {
          "@type": "Question",
          "name": "Konva 能在移动端工作吗？",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "是的。Konva 完全支持移动浏览器，包括触摸事件（tap、touchstart、touchmove、touchend）、多点触控手势和响应式 canvas 大小调整。"
          }
        }
      ]
    })}
  </script>
</Head>

## 常见问题

### 什么是 Konva.js？

Konva.js 是一个开源的 2D HTML5 Canvas JavaScript 框架，为 canvas 图形提供面向对象的 API。它支持形状、动画、事件、拖放、过滤器，并与 React、Vue、Svelte 和 Angular 有官方集成。它是 npm 上下载量最大的 2D canvas 框架。

Konva 使用 舞台 → 图层 → 形状（Stage → Layer → Shape）层次结构，其中每个图层（Layer）都是一个单独的 `<canvas>` 元素，以实现最佳的渲染性能。

[阅读完整概述 →](/docs/overview.html)

### Konva.js 可以免费使用吗？

是的。Konva.js 采用 MIT 许可，完全免费用于商业和个人用途。没有付费层级或高级功能。源代码可在 [GitHub](https://github.com/konvajs/konva) 上获取。

### 有基于 Konva 的现成设计编辑器吗？

有。[Polotno](https://polotno.com/?utm_source=konvajs&utm_medium=docs&utm_content=faq-editor) 是由 Konva 维护者基于 Konva 开发的商业设计编辑器 SDK。它提供 Canva 类编辑器在画布之外所需的功能：模板、支持字体加载的文本引擎、侧边面板和工具栏、历史记录，以及 PNG、PDF 和视频导出。如果编辑器本身就是你的产品，而且你需要掌控文档模型，请直接使用 Konva。如果编辑器用于支持你销售的其他产品，可以使用 Polotno。[Canvas 编辑器示例](/docs/sandbox/Canvas_Editor.html)展示了自行构建的方式，以及开发成本较高的部分。

### 我应该使用哪个 JavaScript canvas 库？

这取决于您的用例：

- **Konva.js** — 最适合交互式 2D canvas 应用程序（设计编辑器、注释工具、图表、交互式地图、仪表板）。拥有最佳的框架集成（React、Vue、Svelte、Angular）以及最全面的拖放和事件系统。
- **PixiJS** — 最适合 WebGL 驱动的 2D 游戏和高帧率渲染。使用 WebGL 进行 GPU 加速。
- **Fabric.js** — 适合图像编辑和操作工具。功能集与 Konva 类似，但没有官方框架绑定。
- **Paper.js** — 最适合矢量图形、数学艺术和路径操作。
- **p5.js** — 最适合创意编码、生成艺术和教育目的。

有关详细比较，请参阅我们的 [Canvas 库比较指南](/docs/guides/best-canvas-library.html)。另请参阅 [为什么选择 Konva？](/docs/guides/why-konva.html) 以深入了解 Konva 的设计用途（以及非设计用途）。

### 如何在 React 中使用 canvas？

使用 [`react-konva`](https://github.com/konvajs/react-konva)，Konva.js 的官方 React 绑定：

```bash
npm install react-konva konva
```

```jsx
import { Stage, Layer, Rect, Circle } from 'react-konva';

function App() {
  return (
    <Stage width={window.innerWidth} height={window.innerHeight}>
      <Layer>
        <Rect x={20} y={20} width={100} height={100} fill="red" />
        <Circle x={200} y={100} radius={50} fill="green" />
      </Layer>
    </Stage>
  );
}
```

`react-konva` 为所有 Konva 形状提供声明式 React 组件，完全支持 React 状态、属性和事件处理。

[阅读完整 React 教程 →](/docs/react/index.html)

### 如何在 Vue 中使用 canvas？

使用 [`vue-konva`](https://github.com/konvajs/vue-konva)：

```bash
npm install vue-konva konva
```

[阅读完整 Vue 教程 →](/docs/vue/index.html)

### 如何在 Svelte 中使用 canvas？

使用 [`svelte-konva`](https://github.com/konvajs/svelte-konva)：

```bash
npm install svelte-konva konva
```

[阅读完整 Svelte 教程 →](/docs/svelte/index.html)

### 如何在 Angular 中使用 canvas？

使用 [`ng2-konva`](https://github.com/konvajs/ng2-konva)：

```bash
npm install ng2-konva konva
```

[阅读完整 Angular 教程 →](/docs/angular/index.html)

### Konva vs Fabric.js — 我应该选择哪个？

两者都是 2D Canvas 框架，但在关键领域有所不同：

- **框架支持**：Konva 有官方的 React、Vue、Svelte 和 Angular 绑定。Fabric.js 没有官方框架绑定。
- **架构**：Konva 采用多图层方法（每个 Layer 都是一个单独的 canvas），以实现更好的渲染性能。Fabric.js 使用单个 canvas。
- **拖放**：两者都内置拖放功能。Konva 的事件系统支持事件冒泡和事件委托。
- **TypeScript**：两者都附带 TypeScript 定义。

选择 Konva 用于交互式应用程序，尤其是配合 React/Vue/Svelte 使用时。如果您需要其特定的图像操作功能，请选择 Fabric.js。

[阅读完整比较 →](/docs/guides/best-canvas-library.html)

### Konva vs PixiJS — 我应该选择哪个？

它们服务于不同的目的：

- **Konva** 使用 2D Canvas API 并采用面向对象的方法。最适合交互式应用程序、UI 元素、设计编辑器、注释工具。
- **PixiJS** 使用 WebGL 进行 GPU 加速渲染。最适合 2D 游戏、具有数千个移动精灵的动画以及高帧率图形。

如果您正在构建具有 UI 交互（点击、拖放、调整大小、悬停）的应用程序，请选择 Konva。如果您正在构建具有许多动画精灵的游戏，请选择 PixiJS。

[阅读完整比较 →](/docs/guides/best-canvas-library.html)

### Konva 支持 TypeScript 吗？

是的。Konva 附带内置的 TypeScript 类型定义。不需要额外的 `@types` 包。只需安装 `konva`，TypeScript 就会自动获取类型：

```bash
npm install konva
```

这也适用于 `react-konva`、`vue-konva` 和其他官方绑定。

### Konva 能处理数千个形状吗？

是的，通过适当的优化。关键技术：

1. **图层管理** — 使用多个图层分离静态和动态内容
2. **形状缓存** — 使用 `shape.cache()` 缓存复杂形状，将其作为图像进行渲染
3. **禁用监听** — 在不需要事件的形状上设置 `listening: false`
4. **让 Konva 负责重绘** — 由于 Konva 8 会自动进行批量重绘，因此更改后的 `layer.draw()` 和 `layer.batchDraw()` 调用[不需要](/docs/performance/Batch_Draw.html)
5. **禁用完美绘制** — 对于同时具有填充和描边的形状，设置 `perfectDrawEnabled: false`

Konva 有演示渲染 [10,000 个形状](/docs/sandbox/10000_Shapes_with_Tooltip.html) 和 [20,000 个节点](/docs/sandbox/20000_Nodes.html)。

[阅读所有性能提示 →](/docs/performance/All_Performance_Tips.html)

### Konva 能在移动端工作吗？

是的。Konva 完全支持移动浏览器，包括：

- 触摸事件：`tap`、`dbltap`、`touchstart`、`touchmove`、`touchend`
- 多点触控手势（捏合缩放、双指旋转）
- 响应式 canvas 大小调整
- 基于触摸的拖放

[阅读移动事件教程 →](/docs/events/Mobile_Events.html)

### 我可以将 Konva 与 Node.js 一起使用吗？

可以。Konva 可以借助一个 Canvas 库在服务器上渲染：[`canvas`](https://www.npmjs.com/package/canvas)、[`skia-canvas`](https://www.npmjs.com/package/skia-canvas) 或 [`@napi-rs/canvas`](https://www.npmjs.com/package/@napi-rs/canvas)。安装其中一个，并导入它的后端模块：

```bash
npm install konva canvas
```

```js
import Konva from 'konva';
import 'konva/canvas-backend'; // or 'konva/skia-backend', or 'konva/napi-backend'
```

这允许您在服务器上生成图像、创建缩略图，或在没有浏览器的情况下在 Node.js 中运行 canvas 操作。

[阅读 Node.js 教程 →](/docs/nodejs/nodejs-setup)

### 如何将 canvas 导出为图像或 PDF？

**图像导出：**
```javascript
const dataURL = stage.toDataURL({ pixelRatio: 2 }); // 默认为 PNG
const jpegURL = stage.toDataURL({ mimeType: 'image/jpeg', quality: 0.8 });
```

可以使用 jsPDF 等第三方库进行 **PDF 导出**，这类库会将 Canvas 的图像放入 PDF。请参阅 [Canvas 转 PDF 示例](/docs/sandbox/Canvas_to_PDF.html)。Konva 不提供矢量或印刷级（CMYK、PDF/X）PDF 输出。基于 Konva 开发的设计编辑器 SDK [Polotno](https://polotno.com/docs/pdf-export?utm_source=konvajs&utm_medium=docs&utm_content=faq-pdf) 为此提供了 PDF 导出包。它接收设计的 JSON 描述，其格式与 Konva 节点相近，因此可以将舞台映射为这份 JSON，无需编辑器即可使用。

[阅读导出教程 →](/docs/data_and_serialization/High-Quality-Export.html)

### 如何实现拖放？

在任何形状上设置 `draggable: true`：

```javascript
const rect = new Konva.Rect({
  x: 50,
  y: 50,
  width: 100,
  height: 100,
  fill: 'red',
  draggable: true,
});
```

Konva 支持拖放边界、吸附到网格、放置事件以及图层之间的拖放。

[阅读拖放教程 →](/docs/drag_and_drop/Drag_and_Drop.html)

### Konva 仍在积极维护吗？

是的。Konva 仍在积极维护，并定期发布版本。查看[更新日志](https://github.com/konvajs/konva/blob/master/CHANGELOG.md)以了解近期更新，查看 [GitHub 仓库](https://github.com/konvajs/konva)以了解持续的开发活动。Konva 由 [Polotno](https://polotno.com/?utm_source=konvajs&utm_medium=docs&utm_content=faq-maintained) 团队维护。Polotno 是基于 Konva 的商业设计编辑器 SDK，并为 Konva 的持续开发提供资助。
