

### 3.4.3 文本和列表

还有几个关于文本的微妙属性我们尚未处理。注意所有段落的文本如何充满每一行。这是一种两端对齐的文本排列方式。我们可以通过将段落的 text-align 属性设置为 justify 来实现这种效果。还要注意段落首行开头有一点（2em）的缩进。这是通过 text-indent 属性实现的。以下样式以所需方式格式化段落：

```
p {
text-align: justify;
text-indent: 2em;
}
```

一级标题是居中的，这不是默认外观。我们可以通过在 h1 标签上将 text-align 设置为 center 来实现这一点。

```
h1 {
background-color: black;
color: white;
font-size: 2em;
text-align: center;
}
```

页面上的链接不应有下划线。默认情况下会给它们加下划线。要更改这一点，我们可以将链接的 text-decoration 属性设置为 none。

```
a {
color: #151854;
font-weight: bold;
text-decoration: none;
}
```

页面上的有序列表使用大写罗马数字。可以通过将其 list-style-type 属性设置为 upper-roman 来实现。请注意，我们不能将此添加到现有的有序列表规则中，因为该规则也针对无序列表。因此，我们将创建另一条仅针对 ol 标签并设置其列表样式类型的规则。

```
ol {
list-style-type: upper-roman;
}
```

### 3.4.4 使用 ID 和类定位元素

页面上只剩下两个需要修复的地方。第一是关于啤酒和苹果酒的最后一段应该是斜体。第二是包含图片的段落应该居中。对于斜体段落，你可能会想回到 HTML 中，将该段落的文本放入 em 标签，因为 em 默认显示为斜体。这样可以产生正确的外观，但在语义上并不理想。并不是说段落内容需要强调，否则我们一开始就会把它放在 em 标签中；我们只是想要斜体字体。我们建议相反地，给该段落一个 id 元素，并使用合适的 CSS 规则来定位该 ID。HTML 中段落的开头必须更改为：

```
<p id="dublinbeer">The price of a pint of beer is about &#8364;5.
Although I would recommend the cider (around &#8364;8 a pint).</p>
```

仅针对该段落并将其斜体化的 CSS 规则如下：

```
#dublinbeer {
  font-style: italic;
}
```

第二个未解决的问题，即居中的图形，可以用类似的方法解决。但这里我们不使用 id，而是使用 class。如果网站增长并展示更多关于杰西卡各种旅行的故事，页面上可能会有更多图形，我们可能希望全部将它们居中。当我们想要可能定位多个元素时，class 比 ID 好得多。我们不太可能有另一个啤酒信息段落，所以在那里使用 ID 也没问题。对 HTML 的以下更改在带有图形图像的段落上设置了一个 class：

```
<p class="figure">
  Here is a picture of a surfer at Puerto Escondido...
  &iexcl;&iquest;beacute; ondal <br /> <img src=".../images/surfer.jpg"
  width="292" height="193" alt="Surfer" /> </p>
```

我们在周围的段落上设置 class，而不是图片或其中的文本，因为块级元素是可以设置文本对齐方式的元素类型。以下规则定位带有 figure class 的元素并将它们居中：

```
.figure {
  text-align: center;
}
```

### 3.4.5 最终文件内容

在前面各部分的所有更改之后，我们最终得到一个 HTML 文件和一个 CSS 文件。经过稍作修改的新版 traveler.html 如示例 3.49 所示。只需对页面内容进行最小修改即可对其进行样式设置，这是良好风格的标志。为了便于样式设置而添加额外的 HTML 标签，通常意味着你一开始就选择了错误的标签，或者你正在选择一种糟糕的方式来尝试对页面进行样式设置。

完整的 traveler.css 文件如示例 3.50 所示。文件包含一个头部注释，这始终是一种良好的做法。我们不会对每个单独的规则进行注释，除了我们选择对包含 class 或 ID 的规则进行注释，以说明正在定位哪些元素，从而提高清晰度。规则（以及每个规则中的属性）按字母顺序列出，这是可选的，但也是一种良好的做法，以便你可以在较大的 CSS 文件中更快地找到规则。

```
<!DOCTYPE html>
<html>
<head>
<title>Traveler Times</title>
<meta charset="utf-8" />
<meta name="description" content="Page of Jessica's many travels." />
<link href="traveler.css" type="text/css" rel="stylesheet" />
</head>
<body>
<h1>Traveler Times Newspaper</h1>
<h2>Latin America</h2>
<h3>Puerto Escondido: Sun, Surf, and Sand</h3>
<p>Puerto Escondido is known for one of the world's best surfing beaches, Playa Zicatela. It has a beautiful yellow sand beach and huge world-class surfing waves (but be careful if you go swimming...the current is <em>very</em> strong!).</p>
<p class="figure">
Here is a picture of a surfer at Puerto Escondido...
<img src="images/surfer.jpg" width="200" height="120" alt="Surfing" />
width="292" height="193" alt="Surfer" />
</p>
<h3>Tikal: Mayan Ruins in the Guatemalan Jungle</h3>
<p>Tikal is the largest of the ancient ruined cities of the Mayan civilization. It is a really awesome, magical place. If you go to Tikal, you have three main lodging options:</p>
<ul>
<li><a href="http://www.tikalpark.com/tikalhotels.htm">Tikal National Park</a></li>
<li><a href="http://www.passplanet.com/Guatemala/el_remate.htm">El Remate</a> (~30km away): Hotels or hostels.</li>
<li><a href="http://wikitravel.org/en/Flores_(Guatemala)">Flores</a> (~50km away): Hotels or hostels.</li>
</ul>
<h2>Europe</h2>
<h3>Drunk in Dublin</h3>
<p>Thrown back pints with the locals in Dublin this past summer made me really appreciate the pub culture. The top three bars in Dublin for good <q>craic</q> (i.e. good fun) in order of my preference are:</p>
<ol>
<li>Davy Byrne's</li>
<li>Kehoe's</li>
<li>Long Hall</li>
</ol>
<p id="dublinbeer">The price of a pint of beer is about &#8364;5. Although I would recommend the cider (around &#8364;8 a pint).</p>
</body>
</html>
```

```
/* Traveler Times style sheet, by Jessica Miller */

a {
    color: #151854;
    font-weight: bold;
    text-decoration: none;
}

body {
    font-family: "Verdana", "Geneva", sans-serif;
    font-size: 12pt;
}

/* a particular paragraph with information about beer prices */
#dublinbeer {
    font-style: italic;
}

/* paragraphs that contain figure images in them */
.figure {
    text-align: center;
}

h1 {
    background-color: black;
    color: white;
    font-size: 1.8em;
    text-align: center;
}

h2, h3 {
    background-color: #336699;
    color: white;
}

ol {
    list-style-type: upper-roman;
}

ol, ul {
    background-color: #cccccc;
}

p {
    text-align: justify;
    text-indent: 2em;
}
```

## 章节摘要

- 层叠样式表（CSS）是描述网页外观或呈现的语言。CSS 文档由选择 HTML 元素并向其应用样式的规则组成。
- 最常见的 CSS 属性之一用于颜色、字体和其他文本属性。
- CSS 代码可以放在 HTML 页面内，但更好的做法是将其分离到 .css 文件中。
- 许多应用于元素的样式也适用于其内部的元素；这称为继承。
- 当两个或多个冲突的样式规则应用于同一元素时，优先级和特异性规则决定哪条规则“获胜”。
- HTML id 属性可用于唯一标识特定单个元素以进行样式设置。class 属性可用于标识一组元素以进行样式设置。
- W3C CSS 验证器可让你检查 CSS 代码的语法。

## 参考文献

- W3 所有 CSS 属性列表：http://www.w3.org/TR/CSS21/propidx.html
- W3 CSS 规范：http://www.w3.org/TR/CSS/
- W3C CSS 验证器：http://jigsaw.w3.org/css-validator/
- 维基百科，CSS：http://en.wikipedia.org/wiki/Cascading_Style_Sheets
- 各操作系统的字体：http://www.apadellel.com/web-fonts
- W3Schools CSS 颜色名称：http://www.w3schools.com/css/css_colors.asp
- HTML 颜色代码表：http://html-color-codes.com/ http://www.december.com/html/spec/colorhex.html

