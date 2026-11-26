

这种方法的好处是，你可以轻松创建一个包含多个页面且外观风格一致的网站。而且，你可以将页面的视觉样式隔离到单一文档（样式表）中，这样一次更改就会影响所有页面。

## 亲自动手

### 创建自己的样式表

从零开始，创建一个名为 mystyles.css 的新文本文档，并为以下基本 HTML 标签添加一些样式规则：<body>、<p>、<h1> 和 <h2>。创建好样式表后，新建一个包含这些基本标签的 HTML 文件。尝试不同的样式规则，亲自看看在样式表文件中做一个简单的更改，就能多么轻松地改变段落中整段文本的样式。

## CSS 样式入门

你现在已掌握 CSS 样式表的基础知识，了解它们基于描述网页中信息外观的样式规则。本章接下来的几个部分将简要介绍一些最重要的样式属性，并让你开始在自己的样式表中使用 CSS。

CSS 包含各种用于控制字体、颜色、对齐方式和边距等的样式属性。CSS 中的样式属性大致可分为两大类：

- 布局属性——包含影响网页上元素定位的属性，例如边距、内边距、对齐方式等
- 格式属性——包含影响网站中元素视觉显示的属性，例如字体类型、大小、颜色等

### 布局属性

CSS 布局属性用于确定内容在网页上的放置方式。最重要的布局属性之一是 display 属性，它描述了元素相对于其他元素的显示方式。display 属性有四个可能的值：

- block—元素在新行上显示，如新段落。
- list-item—元素在新行上显示，旁边带有列表项标记（项目符号）。
- inline—元素与当前段落内联显示。
- none—元素不显示；它被隐藏。

要更容易理解 display 属性，可以将网页上的每个元素在显示时想象为占据一个矩形区域——display 属性控制该矩形区域的显示方式。例如，block 值会使元素单独放在新行上，而 inline 值则将元素放在其前面的内容旁边。display 属性是少数几个可以在大多数样式规则中应用的样式属性之一。以下是设置 display 属性的示例：

```
display:block;
```

你可以使用 width 和 height 属性控制元素的矩形区域大小。与许多与大小相关的 CSS 属性一样，width 和 height 属性值可以用多种不同的度量单位指定：

- in—英寸
- cm—厘米
- mm—毫米
- px—像素
- pt—磅

你可以在样式表中随意混合使用单位，但通常最好在一组相似的样式属性中保持一致。例如，你可能希望对字体属性使用磅，对尺寸使用像素。以下是使用像素单位设置元素宽度的示例：

```
width: 200px;
```

### 格式属性

CSS 格式属性用于控制网页上内容的外观，而不是控制内容的物理定位。最流行的格式属性之一是 border 属性，它用于在元素周围建立一个带有框或部分框的可见边界。以下 border 属性提供了一种描述元素边框的方法：

- border-width—边框边缘的宽度
- border-color—边框边缘的颜色
- border-style—边框边缘的样式
- border-left—边框的左侧
- border-right—边框的右侧
- border-top—边框的顶部
- border-bottom—边框的底部
- border—所有边框边

border-width 属性用于设置边框边缘的宽度。它通常以像素表示，如以下代码所示：

```
border-width:5px;
```

不出所料，border-color 和 border-style 属性用于设置边框颜色和样式。以下是设置这两个属性的示例：

```
border-color:blue;
border-style:dotted;
```

border-style 属性可以设置为以下任何值：

- solid—单线边框
- double—双线边框
- dashed—虚线边框
- dotted—点线边框
- groove—带凹槽外观的边框
- ridge—带凸脊外观的边框
- inset—带内凹外观的边框
- outset—带外凸外观的边框
- none—无边框

border-style 属性的默认值为 none，这就是为什么元素没有边框，除非你将 border 属性设置为不同的样式。最常见的边框样式是 solid 和 double。

border-left、border-right、border-top 和 border-bottom 属性允许你单独设置元素每个边的边框。如果你希望四个边的边框相同，可以单独使用 border 属性，它期望以下用空格分隔的样式：border-width、border-style 和 border-color。以下是使用 border 属性设置由两条（双线）红线组成、总宽度为 10 像素的边框的示例：

```
border:10px double red;
```

元素边框的颜色由 border-color 属性设置，而元素内部区域的颜色则使用 color 和 background-color 属性设置。color 属性设置元素中文本（前景）的颜色，background-color 属性设置文本后面背景的颜色。以下是将两个颜色属性设置为预定义颜色的示例：

```
color:black; background-color:orange;
```

你还可以通过以十六进制（在第 8 章“使用颜色、图像和多媒体”中详细介绍）或 RGB（红、绿、蓝）十进制值指定颜色，就像在 HTML 中一样，为这些属性分配自定义颜色：

```
background-color:#999999; color:rgb(0,0,255);
```

你还可以轻松控制网页内容的对齐方式和缩进。这是通过 text-align 和 text-indent 属性实现的，如以下代码所示：

```
text-align:center; text-indent:12px;
```

在元素正确对齐和缩进后，你可能想设置其字体。以下字体属性用于设置与字体相关的各种参数：

- font-family—字体系列
- font-size—字体大小

### 注意

border-style 默认值为 none 的例外情况是当图像放置在 <a> 标签内以充当链接图像时。在这种情况下，默认会自动设置 solid 边框。这就是为什么你经常看到链接图像带有 border-style:none 样式，用于关闭自动边框。

- font-style—字体样式（正常或斜体）
- font-weight—字体粗细（细体、中粗、粗体等）

font-family 属性指定字体系列名称的优先级列表。使用优先级列表而不是单个值，以便在给定系统上字体不可用时提供备选方案。font-size 属性使用度量单位（通常是磅）指定字体大小。最后，font-style 属性设置字体样式，font-weight 属性设置字体粗细。以下是设置这些字体属性的示例：

```
font-family: Arial, sans-serif;
font-size: 36pt;
font-style: italic;
font-weight: medium;
```

现在你对样式属性及其工作原理有了更多了解，请回头查看清单 3.1，看看是否更有意义。以下是该样式表中使用的样式属性回顾，你可以将其作为理解其工作原理的指南：

- font—允许你一次设置多个字体属性。你可以指定一个由逗号分隔的字体名称列表；如果第一个不可用，则尝试下一个，以此类推。你还可以包含“粗体”和/或“斜体”单词以及字体大小。如果你愿意，可以分别使用 font-family、font-size、font-weight 和 font-style 指定每个这些字体属性。
- line-height—在出版界也称为行距。这设置每行文本的高度，通常以磅为单位。
- color—使用标准颜色名称或十六进制颜色代码设置文本颜色（有关更多详细信息，请参见第 8 章）。
- text-decoration—用于关闭链接下划线很有用——只需将其设置为 none。还支持 underline、italic 和 line-through 值。将样式应用于链接的内容将在第 7 章“使用外部和内部链接”中更详细地介绍。
- text-align—将文本对齐到左侧、右侧或居中，并使用 justify 值对文本进行两端对齐。
- padding—为元素的左侧、右侧、顶部和底部添加内边距；此内边距可以是度量单位或页面宽度的百分比。如果你想独立地为元素左侧和右侧添加内边距，请使用 padding-left 和 padding-right。使用

