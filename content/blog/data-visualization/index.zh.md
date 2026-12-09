---
title: 📈 用数据可视化清晰呈现结果
summary: 使用 Plotly、Mermaid 和数据表等工具。
date: 2023-10-25
authors:
  - me
tags:
  - Hugo
  - Hugo Blox
  - Markdown
image:
  caption: '图片来源： [**Unsplash**](https://unsplash.com)'
---

Hugo Blox 为技术内容创作者简化了发布流程，让你专注于内容本身。

使用 Plotly、Mermaid 和数据表等工具。

## 图表

Hugo Blox 支持用 [Plotly](https://plot.ly/) 格式制作交互式可视化，适用于各种图表。

将 Plotly JSON 保存到页面目录，例如 `line-chart.json`，然后在需要显示图表的位置添加 `{{</* chart data="line-chart" */>}}` 简码。

演示：

{{< chart data="line-chart" >}}

你也可以使用 [Plotly JSON 编辑器](http://plotly-json-editor.getforge.io/)。

## 流程与结构图

Hugo Blox 支持使用 _Mermaid_ Markdown 扩展绘制图表。

**流程图**示例：

    ```mermaid
    graph TD
    A[Hard] -->|Text| B(Round)
    B --> C{Decision}
    C -->|One| D[Result 1]
    C -->|Two| E[Result 2]
    ```

渲染效果如下：

```mermaid
graph TD
A[Hard] -->|Text| B(Round)
B --> C{Decision}
C -->|One| D[Result 1]
C -->|Two| E[Result 2]
```

**时序图**示例：

    ```mermaid
    sequenceDiagram
    Alice->>John: Hello John, how are you?
    loop Healthcheck
        John->>John: Fight against hypochondria
    end
    Note right of John: Rational thoughts!
    John-->>Alice: Great!
    John->>Bob: How about you?
    Bob-->>John: Jolly good!
    ```

渲染效果如下：

```mermaid
sequenceDiagram
Alice->>John: Hello John, how are you?
loop Healthcheck
    John->>John: Fight against hypochondria
end
Note right of John: Rational thoughts!
John-->>Alice: Great!
John->>Bob: How about you?
Bob-->>John: Jolly good!
```

**类图**示例：

    ```mermaid
    classDiagram
    Class01 <|-- AveryLongClass : Cool
    Class03 *-- Class04
    Class05 o-- Class06
    Class07 .. Class08
    Class09 --> C2 : Where am i?
    Class09 --* C3
    Class09 --|> Class07
    Class07 : equals()
    Class07 : Object[] elementData
    Class01 : size()
    Class01 : int chimp
    Class01 : int gorilla
    Class08 <--> C2: Cool label
    ```

渲染效果如下：

```mermaid
classDiagram
Class01 <|-- AveryLongClass : Cool
Class03 *-- Class04
Class05 o-- Class06
Class07 .. Class08
Class09 --> C2 : Where am i?
Class09 --* C3
Class09 --|> Class07
Class07 : equals()
Class07 : Object[] elementData
Class01 : size()
Class01 : int chimp
Class01 : int gorilla
Class08 <--> C2: Cool label
```

**状态图**示例：

    ```mermaid
    stateDiagram
    [*] --> Still
    Still --> [*]
    Still --> Moving
    Moving --> Still
    Moving --> Crash
    Crash --> [*]
    ```

渲染效果如下：

```mermaid
stateDiagram
[*] --> Still
Still --> [*]
Still --> Moving
Moving --> Still
Moving --> Crash
Crash --> [*]
```

## 数据表

将电子表格另存为 CSV 文件并放到页面目录，再用 _Table_ 简码渲染：

```go
{{</* table path="results.csv" header="true" caption="表 1：结果" */>}}
```

渲染效果如下：

{{< table path="results.csv" header="true" caption="表 1：结果" >}}

## 觉得这篇文章有帮助？欢迎分享 🙌
