

图 3.21 显示了此 HTML 在典型浏览器中的呈现方式。

![](img/0ebe22efbc8b3f8cbe6a83ceaf542486_183_0.png)

**图 3.21: 使用 display 属性将列表更改为段落的示例**

请注意，即使列表项失去了项目符号并以内联方式显示，列表本身仍然具有其块属性，包括列表通常具有的额外左外边距。这可能不完全是你想要的。你可以通过使用另一条 CSS 语句调整列表的外边距来修复它，如下所示：

```
ul.post-listing { margin-left: -2em; }
```

有时需要采取相反的操作：将一组内联元素（例如锚点或 span 元素）更改为块元素，以便它们像段落一样显示。但也许 display 属性最重要的用途是根据用户操作使项目出现和消失。示例 3.22 中的 HTML 代码和 CSS 会在鼠标按钮在 "missing" 链接上按下时使第一个段落消失。松开按钮时，它会重新出现。发生这种情况时不会加载新页面，因为链接的 href 属性指向当前加载的页面。

## 示例 3.22: 使用 display 属性使元素消失

```
<!DOCTYPE html>
<html>
<head>
<title>Example 3.22</title>
<style type="text/css">
a:active + p { display: none; } /* the paragraph after the link */
</style>
```

## 示例 3.22: 使用 display 属性使元素消失（续）

```
</head>
<body>
<a href="#">Something is missing.</a>
<p>The following sentence is false.</p>
<p>The previous sentence is true.</p>
</body>
</html>
```

图 3.22 显示了此代码在两个浏览器窗口中的显示方式。在右侧窗口中，鼠标位于链接上，并且鼠标按钮被按下，导致第一个段落消失。

![](img/0ebe22efbc8b3f8cbe6a83ceaf542486_184_0.png)

**图 3.22: 使用 :active 伪类更改同级元素的 display 属性**

将元素的 display 属性从 block 更改为 none 的效果是使其看起来好像该元素在页面上从未存在过一样。元素后面的内容会上移，以占据该元素曾经占据的空间。当然，该元素仍然存在，并可以通过脚本方法访问。

如果在示例 3.22 中改用 visibility 属性

```
a:active + p { visibility: hidden; }
```

链接后面的段落仍然会消失，但它占据的空间仍然存在。最后一个段落不会上移以取代它的位置。

将块元素的 display 属性设置为 inline-block 值，指示浏览器像处理内联图像一样处理该元素。该元素失去其外边距，成为其父元素内容流的一部分，但保留其他盒属性，包括高度、宽度、内边距和边框。如果 inline-block 元素嵌入文本中，浏览器会将其底行文本的基线与父元素文本的基线对齐。示例 3.23 说明了这种关系。

## 示例 3.23: inline-block 元素的 HTML 和 CSS 编码

```
<!DOCTYPE html>
<html>
<head>
<title>Example 3.23</title>
<style type="text/css">
#faq p.pad { display: inline-block;
 border: thin dotted; padding: 1px;
 font: bold small sans-serif; }

#faq p.mad { position: relative;
 bottom: -1em; }
</style>
</head>
<body>
<div id="faq">
The reason that the numbers on a keyboard are arranged
<p class="pad">7 8 9<br/>4 5 6<br/>1 2 3</p>
while the keys on a telephone are
<p class="pad mad">1 2 3<br/>4 5 6<br/>7 8 9</p> is ...
</div>
</body>
</html>
```

图 3.23 显示了此代码在典型浏览器中的显示方式。请注意，第二个内联块段落的位置被偏移，以将中间行（4 5 6）与父元素文本的基线对齐。由于嵌入的段落字体较小，偏移量正好为 -1 em。如果嵌入元素的字体大小与父元素相同，则偏移量将为 -1.2 em，因为这是行高与字体大小的正常比率，并且接近字体大小值中中等与小号的比率。

![](img/0ebe22efbc8b3f8cbe6a83ceaf542486_186_0.png)

**图 3.23: 作为内联块元素嵌入的段落**

display 值为 run-in 的 HTML 元素是另一种混合元素形式。此设置提供了一种将一个元素“压入”紧随其后的块元素开头的方法。当你对标题的处理方式缺乏新点子时，这是一种有用的技术。示例 3.24 展示了如何使标题流入紧随其后的元素，仿佛它是该元素的内联部分一样。

## 示例 3.24: 四级标题合并到后续段落中

```
<!DOCTYPE html>
<html>
<head>
<title>Example 3.24</title>
<style type="text/css">
body { border: thin solid; padding: 0 1em; }
h4.smerge { display: run-in;
padding-right: 0.5em;
font: large sans-serif; }
</style>
</head>
<body>
<h4 class="smerge">Market Smarts:</h4>
<p>The question is not whether the passerby wants to buy
your lemonade but whether he is thirsty.</p>
</body>
</html>
```

5. 此处使用的是 Safari 浏览器。在撰写本文时，Firefox 的 HTML 解析器不识别 display 属性的 run-in 值。

图 3.24 显示了合并后的元素在浏览器中的外观。请注意，四级标题保留其字体大小和字体系列。

![](img/0ebe22efbc8b3f8cbe6a83ceaf542486_187_0.png)

**图 3.24: 为段落创建 run-in 标题**

## 溢出

在使用内容管理系统和生成的内容时，经常会出现元素的内容量超过元素所能容纳的情况。这时 overflow 属性就派上用场了。所有元素的默认值都是 visible，这意味着内容会可见地溢出元素的边缘。其他允许的值为 hidden、scroll、auto 和 inherit。hidden 值会导致任何超出内容在元素边缘被裁剪。没有可用选项允许读者查看被裁剪掉的内容。

scroll 值指示浏览器允许用户查看已溢出包含元素的内容。浏览器通常通过提供滚动条和/或在 iPad、电子阅读器和平板电脑等触控设备上启用滑动手势来实现这一点。scroll 值表示无论是否存在溢出都启用滚动。另一方面，auto 值指示浏览器仅在必要时启用滚动。

## 浮动与清除

任何 HTML 块元素都可以设置为浮动，使其移动到包含元素的左侧或右侧边缘，而其余内容则围绕它流动。当图像元素的 align 属性设置为 left 或 right 时，就会发生这种情况。浮动元素的包含元素是其最近的祖先元素。浮动元素保留其外边距和内边距。对于向左浮动的元素，Web 作者通常将左外边距和内边距设置为 0，以使其左边缘与上下内容的左边缘对齐。他们还会提供足够的右外边距或内边距，以在视觉上将元素与围绕其流动的内容分开。右浮动元素则应用相反的设置。是使用外边距还是内边距取决于你希望浮动元素的背景位于何处。

浮动元素既是其父元素内容流的一部分，又脱离了该流，因为它相对于某个祖先元素浮动到一个位置，但它会影响其后的所有元素。

除了 left 和 right 值之外，float 属性还可以具有 none 和 inherit 值。float 值为 none 不会导致元素下沉。该值之所以存在，是因为它是默认值，也是一种关闭之前 CSS 语句可能已设置的元素浮动行为的手段。inherit 值表示采用父元素的 float 属性值。这很少使用。建议作者在浮动元素的设置中明确指定。

clear 属性应用于元素时，定义了元素的哪一侧不允许其他元素浮动。允许的值为 left、right、both 和 none。在紧随浮动元素之后的元素上设置 clear: both; 的效果是在清除元素上方添加足够的空间，使其顶边移动到浮动对象底部以下。如果该元素已经远离所有浮动元素，则不会添加额外空间。right 和 left 值可用于微调元素的清除行为。none 值表示不执行任何清除操作。它仅存在以覆盖元素当前生效的任何先前 CSS clear 值。

## 总结

以下是本章需要记住的重要要点：

- 层叠样式表 (CSS) 提供了高效指定整个站点呈现布局和样式的手段。CSS 还可对任何给定网页上的任何给定元素的呈现进行精确控制。

- 每条 CSS 语句由一个选择表达式后跟一个或多个用花括号括起来的规则组成。每条规则由一个属性名称、一个或多个适合该属性的值以及一个可选的重要性标记组成。

- CSS 包含伪元素和伪类，可根据元素的状态（例如 hover）或情况（例如 first-letter）选择元素，以实现时尚的排版效果。

