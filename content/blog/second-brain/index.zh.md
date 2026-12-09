---
title: 🧠 用第二大脑理清思路
summary: 建立个人知识库，与同行分享你的知识。
date: 2023-10-26
authors:
  - me
tags:
  - Second Brain
  - Markdown
image:
  caption: '图片来源： [**Unsplash**](https://unsplash.com)'
---

建立个人知识库，与同行分享你的知识。

Hugo Blox 提供灵活的笔记功能。

用本地文件夹中的纯文本 Markdown 文件建立知识库。

把它用作第二大脑。你可以通过网站公开分享知识，也可以存放在私有 GitHub 仓库中，搭建仅自己可访问的密码保护网站。

## 思维导图

Hugo Blox 支持使用 Markdown 扩展绘制思维导图。

这种开放格式也支持在 Obsidian 等其他工具中编辑导图。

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

下面是更复杂的导图示例，包含文本格式、代码块和数学公式：

<div class="highlight">
<pre class="chroma">
<code>
```markmap
- 思维导图
  - 链接
    - [Hugo Blox 文档](https://docs.hugoblox.com/)
    - [Discord 社区](https://discord.gg/z8wNYzb)
    - [GitHub](https://github.com/HugoBlox/kit)
  - 功能
    - Markdown formatting
    - **inline** ~~text~~ *styles*
    - multiline
      text
    - `inline code`
    -
      ```js
      console.log('hello');
      console.log('code block');
      ```
    - Math: $x = {-b \pm \sqrt{b^2-4ac} \over 2a}$
```
</code>
</pre>
</div>

渲染效果如下：

```markmap
- 思维导图
  - 链接
    - [Hugo Blox 文档](https://docs.hugoblox.com/)
    - [Discord 社区](https://discord.gg/z8wNYzb)
    - [GitHub](https://github.com/HugoBlox/kit)
  - 功能
    - Markdown formatting
    - **inline** ~~text~~ *styles*
    - multiline
      text
    - `inline code`
    -
      ```js
      console.log('hello');
      console.log('code block');
      ```
    - Math: $x = {-b \pm \sqrt{b^2-4ac} \over 2a}$
```

## 高亮

用 `mark` <mark>高亮</mark>重要文字：

```html
<mark>高亮文字</mark>
```

## 提示框

使用[提示框](https://docs.hugoblox.com/reference/markdown/#callouts)突出显示备注、提示和警告。

使用 `> [!NOTE]` 语法创建提示框。

```markdown
> [!NOTE]
> Markdown 提示框可用来展示通知、提示或定义。
```

渲染效果如下：

> [!NOTE]
> Markdown 提示框可用来展示通知、提示或定义。

也可以使用 `warning` 类型，提醒读者留意关键信息：

> [!WARNING]
> Markdown 提示框可用来展示通知、提示或定义。

## 觉得这篇文章有帮助？欢迎分享 🙌
