---
title: ✅ 管理你的项目
summary: 用构思导图、甘特图和待办清单轻松管理项目。
date: 2023-10-23
authors:
  - me
tags:
  - Hugo Blox
  - Markdown
image:
  caption: '图片来源： [**Unsplash**](https://unsplash.com)'
---

用构思导图、甘特图和待办清单轻松管理项目。

## 构思

Hugo Blox 支持使用 Markdown 扩展绘制思维导图。

插入标记为 `markmap` 的 Markdown 代码块，还可以像下面这样指定导图高度。

在 `markmap` 代码块中编写 Markdown 列表，通过缩进创建所需层级：

<div class="highlight">
<pre class="chroma">
<code>
```markmap {height="200px"}
- Hugo Modules
  - Hugo Blox
  - netlify
  - netlify-cms
  - slides
```
</code>
</pre>
</div>

渲染效果如下：

```markmap {height="200px"}
- Hugo Modules
  - Hugo Blox
  - netlify
  - netlify-cms
  - slides
```

## 图表

Hugo Blox 支持使用 _Mermaid_ Markdown 扩展绘制图表。

**甘特图**示例：

    ```mermaid
    gantt
    section 项目阶段
    已完成 :done,    des1, 2014-01-06,2014-01-08
    进行中        :active,  des2, 2014-01-07, 3d
    并行任务 1   :         des3, after des1, 1d
    并行任务 2   :         des4, after des1, 1d
    并行任务 3   :         des5, after des3, 1d
    并行任务 4   :         des6, after des4, 1d
    ```

渲染效果如下：

```mermaid
gantt
section 项目阶段
已完成 :done,    des1, 2014-01-06,2014-01-08
进行中        :active,  des2, 2014-01-07, 3d
并行任务 1   :         des3, after des1, 1d
并行任务 2   :         des4, after des1, 1d
并行任务 3   :         des5, after des3, 1d
并行任务 4   :         des6, after des4, 1d
```

## 待办清单

也可以用 Markdown 编写待办清单：

```markdown
- [x] 编写数学公式示例
  - [x] 编写图表示例
- [ ] 完成其他事项
```

渲染效果如下：

- [x] 编写数学公式示例
  - [x] 编写图表示例
- [ ] 完成其他事项

## 觉得这篇文章有帮助？欢迎分享 🙌
