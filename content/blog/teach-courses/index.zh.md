---
title: 👩🏼‍🏫 开设在线课程
summary: 可嵌入视频、播客、代码和 LaTeX 公式，也可以设置自测题。
date: 2023-10-24
math: true
authors:
  - me
tags:
  - Hugo
  - HugoBlox Kit
  - Markdown
image:
  caption: '嵌入视频、LaTeX 公式等富媒体内容'
---

本模板基于 [HugoBlox Kit](https://hugoblox.com)，简化技术内容的发布流程，让你专注创作。

**可嵌入视频、播客、代码和 LaTeX 公式，也可以设置自测题。**

下面演示 Hugo Blox 可以渲染的几种技术内容。

## 视频

教学时可以通过以下方式与学生分享视频：

{{< youtube D2vj0WcvH5c >}}

**Youtube**:

    {{</* youtube w7Ft2ymGmfc */>}}

**Bilibili**:

    {{</* bilibili id="BV1WV4y1r7DF" */>}}

**视频文件**

将视频放在 `assets/media/` 媒体库或[页面目录](https://gohugo.io/content-management/page-bundles/)，再通过 _video_ 简码嵌入：

    {{</* video src="my_video.mp4" controls="yes" */>}}

## 播客

将播客或音乐 MP3 放到页面目录或媒体库，再用 _audio_ 简码嵌入音频：

    {{</* audio src="ambient-piano.mp3" */>}}

试听：

{{< audio src="ambient-piano.mp3" >}}

## 学生自测

使用 `spoiler` 简码折叠习题答案，让学生做完后自行核对：

```markdown
{{</* spoiler text="👉 点击查看答案" */>}}
你找到答案了!
{{</* /spoiler */>}}
```

渲染效果如下：

{{< spoiler text="👉 点击查看答案" >}} 你找到答案了 🎉 {{< /spoiler >}}

## 数学公式

HugoBlox Kit 支持 Markdown 数学公式扩展，可渲染 $\LaTeX$ 公式。通过 `config/_default/params.yaml` 的 `math` 选项启用。

分别使用以下简码渲染 LaTeX 行内公式或独立公式： `{{</* math */>}}$...${{</* /math */>}}` 或 `{{</* math */>}}$$...$${{</* /math */>}}`。

> [!NOTE]
> 使用 Hugo Blox 的 _math_ 简码包裹 LaTeX 公式，避免 Hugo 将公式当作 Markdown 渲染。

**独立公式**示例：

```latex
{{</* math */>}}
$$
\gamma_{n} = \frac{ \left | \left (\mathbf x_{n} - \mathbf x_{n-1} \right )^T \left [\nabla F (\mathbf x_{n}) - \nabla F (\mathbf x_{n-1}) \right ] \right |}{\left \|\nabla F(\mathbf{x}_{n}) - \nabla F(\mathbf{x}_{n-1}) \right \|^2}
$$
{{</* /math */>}}
```

渲染效果如下：

{{< math >}}
$$\gamma_{n} = \frac{ \left | \left (\mathbf x_{n} - \mathbf x_{n-1} \right )^T \left [\nabla F (\mathbf x_{n}) - \nabla F (\mathbf x_{n-1}) \right ] \right |}{\left \|\nabla F(\mathbf{x}_{n}) - \nabla F(\mathbf{x}_{n-1}) \right \|^2}$$
{{< /math >}}

**行内公式**示例 `{{</* math */>}}$\nabla F(\mathbf{x}_{n})${{</* /math */>}}` 渲染效果如下： {{< math >}}$\nabla F(\mathbf{x}_{n})${{< /math >}}.

使用公式换行符的**多行公式**示例 (`\\`):

```latex
{{</* math */>}}
$$f(k;p_{0}^{*}) = \begin{cases}p_{0}^{*} & \text{if }k=1, \\
1-p_{0}^{*} & \text{if }k=0.\end{cases}$$
{{</* /math */>}}
```

渲染效果如下：

{{< math >}}

$$
f(k;p_{0}^{*}) = \begin{cases}p_{0}^{*} & \text{if }k=1, \\
1-p_{0}^{*} & \text{if }k=0.\end{cases}
$$

{{< /math >}}

## 代码

HugoBlox Kit 使用 Hugo 的 Markdown 扩展来高亮代码语法。可在 `config/_default/params.yaml` 中选择代码主题。


    ```python
    import pandas as pd
    data = pd.read_csv("data.csv")
    data.head()
    ```

渲染效果如下：

```python
import pandas as pd
data = pd.read_csv("data.csv")
data.head()
```

## 行内图标

```go
{{</* icon name="python" */>}} Python
```

渲染效果如下：

{{< icon name="python" >}} Python

## 觉得这篇文章有帮助？欢迎分享 🙌
