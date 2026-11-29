

```
<!-- a spacer image of 200px between two other images -->
<img src="images/smiley.png" alt="smiley face" />
<img src="images/pixel.gif" width="200" height="1" alt="spacer" />
<img src="images/puppy.jpg" alt="cute puppy" />
```

![](img/b9238616310716971170a44e5b96fc70_123_0.png)

## 示例 4.17 使用间距图片（不良风格）

当今我们回首往事，对这种极其糟糕的 hack 感到羞愧。正确的做法是在一张图片的一侧设置 200px 的外边距，以将其与另一张图片分开。示例 4.18 中的代码看起来相同，但风格好得多。

```
<img src="images/smiley.png" alt="smiley face" />
<img id="puppy" src="images/puppy.jpg" alt="cute puppy" />

#puppy {
 margin-left: 200px;
}
```

## 示例 4.18 使用CSS边距间距图片（更好的风格）

## 4.2.2 默认样式

即使你没有在页面上显式定义任何样式，页面也有各种默认样式会被应用。例如，段落之间会有一点垂直外边距，标题会以较大的粗体字体显示。表 4.6 列出了应用于每个页面的最常见默认样式，除非被你自己的 CSS 样式覆盖。

| HTML 标签 | 默认样式 |
| :--- | :--- |
| body | margin: 8px; |
| p, blockquote, ul, ol, dl, fieldset, form, b | margin: 1.12em 0; |
| blockquote | margin-left: 40px; margin-right: 40px; |
| h1, h2, h3, h4, h5, h6, strong | font-weight: bold; |
| h1 | font-size: 2em; margin: 0.67em 0; |
| h2 | font-size: 1.5em; margin: 0.75em 0; |
| h3 | font-size: 1.17em; margin: 0.83em 0; |
| h4 | font-size: 1em; margin: 1.12em 0; |
| h5 | font-size: 0.83em; margin: 1.50em 0; |
| h6 | font-size: 0.75em; margin: 1.67em 0; |
| cite, em, var, address, i | font-style: italic; |
| pre, code, tt, kbd, samp | font-family: monospace; |
| ol, u, dd | margin-left: 40px; |
| ins, u | text-decoration: underline; |
| table | border-spacing: 2px; |
| th | font-weight: bold; text-align: center; |

表 4.6 HTML标签的默认样式

一些 Web 开发者不喜欢依赖默认样式，因为它们有时会因浏览器而异。因此，他们提供一个 *重置样式表*，显式设置上述所有内容以及任何其他所需的默认值。有关更多信息，请参见本章的参考资料部分。

## 4.2.3 使用Firebug查找盒模型问题

我们推荐使用 Firefox 进行 Web 开发，如果你使用 Firefox 进行 Web 编程，那么你必须安装 Firebug。这是一个功能极其强大的插件，除了许多其他功能外，它还允许你“检查”任何页面的代码，以查看其盒模型的可视化布局、所有 CSS 属性，并通常了解你想了解的屏幕上内容的任何信息。它是回答“为什么我的页面看起来是这样？”这类问题的一个非凡工具。

![](img/b9238616310716971170a44e5b96fc70_124_0.png)

图 4.6 使用Firebug检查元素

查找盒模型问题的最快方法是在 Firefox 中右键单击元素并选择“检查元素”，如图 4.6 所示。你将在左侧看到 HTML，在右侧看到应用于该元素的 CSS 样式。检查这些样式，确保你期望的样式都存在。如果元素的大小或位置不正确，请单击右侧 Firebug 的“布局”选项卡，以查看元素的大小和形状，包括其内边距和外边距、每个区域的彩色高亮显示以及一个方便的标尺叠加层，如图 4.7 所示。

![](img/b9238616310716971170a44e5b96fc70_125_0.png)

Firebug 是 Web 开发的绝佳工具。从 http://www.getfirebug.com/ 安装它。
（撰写本文时，Google Chrome 现在包含一个与 Firebug 非常相似的内置工具，可以通过基本相同的说明来使用。其他浏览器也可能包含类似工具。）

## 自我检查

- 4. 如果你为元素指定宽度为 10em，内边距为 2em，边框宽度为 1em，外边距为 1em，那么该元素占用的总水平空间是多少？
- a) 10em
- b) 12em
- c) 14em
- d) 16em
- e) 18em
- f) 20em

- 5. 外边距和内边距有什么区别？

- 6. 考虑以下 HTML/CSS 代码：
  <div> <p>Hello there</p> </div>
  div {
   border: 5px solid black;
   padding: 1em;
   }
  p {
   background-color: blue;
   border: 5px solid red;
   color: white;
   margin: 1em;
   padding: 4em;
   }

以下哪项最符合代码在浏览器中呈现的外观？

- a) [图表：一个大方形轮廓包含一个较小的深色矩形，带有文本 'hello there']

- b) [图表：一个紧贴文本 'hello there' 的方形轮廓]

- c) [图表：一个大方形轮廓包含一个大的深色矩形，带有文本 'hello there']

## 4.3 浮动元素

有时，浏览器的正常布局根本无法按你想要的方式定位元素。例如，你可能希望有多列文本。你可能希望页面一侧有一张图片，文字环绕其周围。你可能希望有一个包含有用链接的侧边栏。这些布局都无法通过我们迄今所见的 CSS 属性来实现。在接下来的章节中，我们将学习浮动布局，它们正好适用于这类情况。

| 属性 | 含义 | 值 |
| :--- | :--- | :--- |
| width | 设置元素内容区域的宽度 | 尺寸（px, pt, %, em） |

在讨论浮动布局之前，我们必须提及 CSS width 属性。通常，块级元素的宽度等于整个页面宽度。但如果你通过设置 width 属性值来指定其他宽度，就可以控制该元素及其内容在浏览器中显示的宽度。width 属性仅适用于块级元素和 img 元素；对于其他内联元素会被忽略。示例 4.50 演示了两个设置了宽度的元素。

```
<p id="ex1">I am the very model of a modern Major-General.</p>
<p id="ex2">I've information vegetable, animal, and mineral.</p>

#ex1, #ex2 {
  border: 2px solid black;
  width: 12em;
}
#ex2 {
  text-align: right;
}
```

![](img/b9238616310716971170a44e5b96fc70_127_0.png)

## 示例 4.19 元素宽度

请注意，如果 text-align 设置为 right，则会使元素内的文本右对齐，但元素本身仍位于页面左侧。我们可以使用适当的左外边距和右外边距来右对齐整个 div。我们在此提及 width 属性是因为它在创建浮动布局时非常重要。

## 4.3.1 float 属性

| 属性 | 含义 | 值 |
| :--- | :--- | :--- |
| float | 是否将定位“浮动”以将此元素从正常内容流中提取 | left, right, none（默认） |

CSS float 属性将元素从正常内容流中提起，并将其移动到页面的左侧或右侧边缘，在那里它悬浮或浮动于其他内容之上。附近元素的文本会根据需要环绕浮动元素。

浮动元素的垂直位置与它在页面上原本的位置相同。其水平位置与文档的左侧或右侧边缘齐平。如果浮动元素包含在另一个块级元素中，则它会相对于该元素的边缘浮动。如果你希望它距离边缘有一段距离，可以在浮动元素上设置外边距。无法将内容浮动在页面中央，只能浮动到左侧或右侧边缘，这对初学者 Web 开发者来说可能令人沮丧。

**浮动元素**
被从正常页面布局中提取并放置在页面或其包含元素的最左侧或最右侧边缘的元素。

浮动元素非常适合你希望“悬停”在页面一侧且有多行文本环绕其周围的元素。示例 4.20 演示了一个浮动元素，图 4.8 显示了浏览器中将产生的布局草图。

```
<div id="sidebar">...</div>
<h1>...</h1>
<p>...</p>
<p>...</p>

#sidebar {
    float: right;
}
```

![](img/b9238616310716971170a44e5b96fc70_128_0.png)

许多新手 Web 程序员不理解浮动与对齐之间的区别。他们决定，如果想要某物在页面右侧，就应该始终将其右浮动。但浮动比简单的对齐更为激进。浮动元素被从文档的正常块流中移除；其他块级元素会围绕浮动元素并在其下方进行布局，在布局目的上忽略它。但这些块级元素内的内联内容会尊重浮动元素并整齐地环绕其周围。经验法则是，如果你只是想要某物在页面左侧或右侧，请对齐它。如果你希望它悬停在页面的一侧且有其他内容环绕其周围，请浮动它。

通常我们浮动块级元素，例如 div，事实上，当任何元素被浮动后，它随后被视为块盒。这意味着它可以有宽度设置和水平外边距，不像大多数内联内容。经常被浮动的一个内联元素是 img，它会产生一个与多行文本部分并排的悬停图片。这也避免了将高图片与大量较短的邻近文本内联放置的麻烦。示例 4.21 演示了一个浮动图片。

