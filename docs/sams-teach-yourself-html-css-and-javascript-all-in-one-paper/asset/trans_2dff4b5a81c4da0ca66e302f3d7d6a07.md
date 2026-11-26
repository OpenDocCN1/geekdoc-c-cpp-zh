

![](img/3870a92c21cd6c467f898ec70773caaf_103_0.png)

图 5.4
清单 5.4 中文本对齐的结果。

使用 `<div style="text-align:center">` 可确保内容区域（包括两个标题）居中。但是，`<div>` 内各个段落的文本对齐方式会覆盖该设置，并确保第一个段落的文本左对齐，第二个段落居中，第三个段落右对齐。

## HTML 列表的三种类型

为了清晰起见，将网页上的信息作为项目列表呈现通常很有用。HTML 列表有三种基本类型。图 5.5 展示了所有三种类型，清单 5.5 揭示了构建它们所使用的 HTML。

- **有序列表**—一个带缩进的列表，每个有序列表项前都有数字或字母。有序列表以 `<ol>` 标签开始，以闭合 `</ol>` 标签结束。列表项用 `<li></li>` 标签对括起来，每个开始的 `<li>` 标签处会自动换行。整个列表都带有缩进。

- **无序列表**—一个带缩进的列表，每个列表项前都有一个项目符号或其他符号。无序列表以 `<ul>` 标签开始，以 `</ul>` 结束。与有序列表类似，其列表项用 `<li></li>` 标签对括起来。每个开始的 `<li>` 标签处都会出现换行和符号，整个列表都带有缩进。

- 定义列表—术语及其含义的列表。这种列表每个项前没有特殊的数字、字母或符号，以 `<dl>` 开始，以 `</dl>` 结束。`<dt></dt>` 标签对括起每个术语，`<dd></dd>` 标签对括起每个定义。换行和缩进会自动出现。

## 清单 5.5 无序列表、有序列表和定义列表

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>How to Be Proper</title>
</head>
<body>
<h1>How to Be Proper</h1>
<h2>Basic Etiquette for a Gentlemen Greeting a Lady Acquaintance</h2>
<ul>
<li>Wait for her acknowledging bow before tipping your hat.</li>
<li>Use the hand farthest from her to raise the hat.</li>
<li>Walk with her if she expresses a wish to converse. Never make a lady stand talking in the street.</li>
<li>When walking, the lady must always have the wall.</li>
</ul>
<h2>Recourse for a Lady Toward Unpleasant Men Who Persist in Bowing</h2>
<ol>
<li>A simple stare of iciness should suffice in most instances.</li>
<li>A cold bow discourages familiarity without offering insult.</li>
<li>As a last resort: "Sir, I have not the honour of your acquaintance."</li>
</ol>
<h2>Proper Address of Royalty</h2>
<dl>
<dt>Your Majesty</dt>
<dd>To the king or queen.</dd>
<dt>Your Royal Highness</dt>
<dd>To the monarch's spouse, children, and siblings.</dd>
<dt>Your Highness</dt>
<dd>To nephews, nieces, and cousins of the sovereign.</dd>
</dl>
</body>
</html>
```

![](img/3870a92c21cd6c467f898ec70773caaf_105_0.png)

图 5.5 HTML 列表的三种基本类型。

**注意**

请记住，不同的网页浏览器可能会以截然不同的方式显示网页内容。HTML 标准并未明确规定网页浏览器应如何格式化列表，因此使用旧版浏览器的用户可能看不到与您相同的缩进。您可以使用 CSS 对列表项进行精确控制，您将在本章后面学习相关内容。

## 嵌套列表

虽然定义列表官方用途是用于定义术语，但许多网页作者会在任何想要缩进的地方使用它们。实际上，您只需在文本开头放置 `<dl>`、结尾放置 `</dl>` 并跳过 `<dt></dt>` 标签对，即可缩进任何文本。但是，缩进文本更好的方法是使用 `<blockquote></blockquote>` 标签对，它在不预设定义的情况下缩进内容，并允许更清晰的样式设置。使用一组属性，您可以设置元素区域的宽度、高度、背景色、边框类型和颜色以及其他视觉效果。

**注意**

嵌套是指一个标签完全出现在另一个标签内部。嵌套标签也称为包含它们的（父）标签的子标签。缩进嵌套标签是一种常见（但非必需）的编码实践，以便您可以轻松查看它们与父标签的关系。

由于使用 CSS 时您可以对项目的显示进行高度控制，因此无需使用嵌套列表来实现缩进的视觉效果。仅在内容需要时才使用嵌套列表。换句话说，使用嵌套列表来显示信息层次结构，例如在清单 5.6 中。

有序列表和无序列表可以相互嵌套，嵌套层级不限。在清单 5.6 中，一个复杂的缩进大纲是由多个无序列表构建而成。您会在图 5.6 中注意到，Firefox 会自动为前三个缩进层级使用不同类型的项目符号，使列表非常易读。这在现代浏览器中很常见。

## 清单 5.6 使用列表构建大纲

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
  "http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
  <title>Vertebrates</title>
</head>
<body>
<h1>Vertebrates</h1>
<ul>
  <li><span style="font-weight:bold">Fish</span></li>
  <ul>
    <li>Barracundi</li>
    <li>Kissing Gourami</li>
    <li>Humuchukunukun</li>
  </ul>
  <li>
    <li><span style="font-weight:bold">Amphibians</span></li>
    <ul>
      <li>Aura
        <ul>
          <li>Goliath Frog</li>
          <li>Poison Dart Frog</li>
          <li>Purple Frog</li>
        </ul>
      </li>
      <li>Caudata
        <ul>
          <li>Hellbender</li>
          <li>Mudpuppy</li>
        </ul>
      </li>
    </ul>
  </li>
  <li>
    <li><span style="font-weight:bold">Reptiles</span></li>
    <ul>
      <li>Nile Crocodile</li>
      <li>King Cobra</li>
      <li>Common Snapping Turtle</li>
    </ul>
  </li>
</ul>
</body>
</html>
```

如图 5.6 所示，网页浏览器通常会为第一级项目符号使用实心圆点，为第二级使用空心圆圈，为所有更深层级使用实心方块。但是，您可以通过使用 `<ul style="list-style-type:disc">`、`<ul style="list-style-type:circle">` 或 `<ul style="list-style-type:square">` 代替 `<ul>`，明确选择任何层级使用哪种类型的项目符号。

![](img/3870a92c21cd6c467f898ec70773caaf_107_0.png)

图 5.6. 在 Firefox 中，多级无序列表会整齐缩进并添加项目符号，以提高可读性。

您甚至可以通过在 `<li>` 标签中使用 list-style-type 样式规则，更改无序列表中任何单个点的项目符号。例如，以下代码在单词 extra 和 super 前显示空心圆圈，在单词 special 前显示实心方块：

```html
<ul style='list-style-type:circle'>
<li>extra</li>
<li>super</li>
<li style="list-style-type:square">special</li>
</ul>
```

list-style-type 样式规则也适用于有序列表，但您选择的不是项目符号类型，而是要放在每个项前面的数字或字母类型。清单 5.7 展示了如何在多级列表中使用罗马数字（list-style-type:upper-roman）、大写字母（list-style-type:upper-alpha）、小写字母（list-style-type:lower-alpha）和普通数字。图 5.7 显示了生成的大纲，格式非常整齐。

虽然清单 5.7 仅将 list-style-type 样式规则用于 `<ol>` 标签，但您也可以将其用于列表中的特定 `<li>` 标签（尽管很难想象会有这种需求的情况）。您还可以使用 list-style-type:decimal 明确指定普通编号，并使用 list-style-type:lower-roman 生成小写罗马数字。

## 清单 5.7 在多级列表中使用 style 属性的 list-style-type 样式规则

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Advice from the Golf Guru</title>
</head>
<body>
<h1>How to Win at Golf</h1>
<ol style="list-style-type:upper-roman">
<li>Training
<ol>
<li style="list-style-type:upper-alpha">
<li>Watch golf on TV religiously</li>
<li>Get that computer game with Tiger whatsisname</li>
<li>Rent "personal victory" subliminal tapes</li>
</ol>
</li>
<li>Equipment
<ol style="list-style-type:upper-alpha">
<li>Make sure your putter has a pro autograph on it</li>
<li>Pick up a bargain bag of tees-n-balls at Costco</li>
</ol>
</li>
<li>Diet
<ol style="list-style-type:upper-alpha">
<li>Avoid junk food
<ol style="list-style-type:lower-alpha">
<li>No hotdogs</li>
</ol>
</li>
<li>Drink wine and mixed drinks only, no beer</li>
</ol>
</li>
</ol>
</body>
</html>
```

