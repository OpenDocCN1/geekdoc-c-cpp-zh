

### 提示
正在寻找版权 © 和注册商标 ® 符号？这些代码分别是 &copy; 和 &reg;。
要创建未注册商标 ™ 符号，请使用 &trade;。

## 表 5.1 常用英语特殊字符

| 字符 | 数值代码 | 代码名称 | 描述 |
| :--- | :--- | :--- | :--- |
| & | &#38; | &amp; | 引号 |
| < | &#60; | &lt; | 小于 |
| > | &#62; | &gt; | 大于 |
| ¢ | &#162; | &cent; | 分符号 |
| £ | &#163; | &pound; | 英镑 |
| | &#166; | &brvbar; or &brkbar; | 断开的垂直条 |
| § | &#167; | &sect; | 节符号 |
| © | &#169; | &copy; | 版权 |
| ® | &#174; | &reg; | 注册商标 |
| ° | &#176; | &deg; | 度数符号 |
| +− | &#177; | &plusmn; | 加减号 |
| ² | &#178; | &sup2; | 上标二 |
| ³ | &#179; | &sup3; | 上标三 |
| · | &#183; | &middot; | 中间点 |
| ¼ | &#188; | &frac14; | 四分之一 |
| ½ | &#189; | &frac12; | 二分之一 |
| ¾ | &#190; | &frac34; | 四分之三 |
| Æ | &#198; | &AElig; | 大写 AE 连字 |
| æ | &#230; | &aelig; | 小写 ae 连字 |
| É | &#201; | &Eacute; | 带重音的大写 E |
| é | &#233; | &eacute; | 带重音的小写 e |
| × | &#215; | &times; | 乘号 |
| ÷ | &#247; | &divide; | 除号 |

虽然您可以通过数字指定字符实体，但每个符号也有一个助记名称，通常更容易记住。

HTML/XHTML 使用一种称为 *字符实体* 的特殊代码来表示 © 和 ® 等特殊字符。字符实体始终以 & 开头并以 ; 结尾。表 5.1 列出了最常用的字符实体，尽管 HTML 支持更多。

表 5.1 包含尖括号、引号和和号的代码。
如果您希望这些符号在页面上显示，则必须使用这些代码；否则，Web 浏览器会将其解释为 HTML 命令。

在清单 5.3 和图 5.3 中，展示了表 5.1 中几个符号的用法。

## 清单 5.3 特殊字符代码

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
    "http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">

<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Punctuation Lines</title>
</head>

<body>
<p>
Q: What should you do when a British banker picks a fight
with you?<br />
A: &pound; some &cent;&cent; into him.
<hr />

Q: What do you call it when a judge takes part of a law
off the books?<br />
A: &sect; violence.
<hr />

Q: What did the football coach get from the locker room
vending machine in the middle of the game?<br />
A: &frac14; back at &frac12; time.
<hr />

Q: How hot did it get when the police detective interrogated
the mathematician?<br />
A: &x533;&deg;
<hr />

Q: What does a punctilious plagiarist do?<br />
A: &copy;
<hr />
</p>
</body>
</html>
```

**图 5.3**
清单 5.3 中的 HTML 页面在大多数 Web 浏览器中的显示效果如下。

![](img/dc3540d1870e97001a88e6a215b15714_100_0.png)

## 在页面上对齐文本

现在您已经了解如何在文本级别更改内容的外观，是时候更进一步，修改页面上出现的文本块了。在 Web 上阅读信息时，大多数段落自动左对齐这一事实很容易被视为理所当然。但是，确实存在一些情况，您可能会选择将内容右对齐，甚至居中对齐页面。HTML 允许您对齐单个 HTML 块级元素，例如 <p> 或 <div> 标签对中包含的文本。不过，在深入探讨块元素对齐的细节之前，让我们先简要了解一下属性的工作原理。

### 使用属性

属性用于提供与 HTML 标签相关的附加信息。属性是在 HTML 标签内部使用的特殊代码字，用于精确控制标签的行为。即使在最简单的 Web 内容中，它们也非常重要，因此您必须熟练使用它们。

属性会调用应用于特定标签的样式、类或 ID。如果您在样式表中定义了特定的类或 ID——如在第 3 章“了解层叠样式表”中所学——则可以在标签本身中使用 class="someclass" 或 id="someid" 来调用该类或 ID。当浏览器呈现内容以供显示时，它会查阅样式表，以根据关联的样式定义确定内容的确切外观。同样，您可以使用 style 属性为特定元素包含样式信息，而无需将元素连接到实际的样式表。例如，使用 <p> 标签开始段落时，可以通过设置 style 属性来指定该段落中的文本应左对齐、右对齐还是居中对齐页面。如果要将该特定段落与现有类或 ID 关联，请设置 class 或 id 属性。

在以下示例中，每个段落都可以左对齐：

```
<p style="text-align: left;">Text goes here.</p>
<p class="leftAlignStyle">Text goes here.</p>
<p id="firstLeftAlign">Text goes here.</p>
```

在第一个段落中，样式直接出现在 style 属性中。在第二个段落中，如果样式表中 leftAlignStyle 类的条目包含 text-align 语句，则该段落将左对齐。同样，如果样式表中 firstLeftAlign 类的条目包含 text-align 语句，则第三个段落将左对齐。

在前面的示例中，您可能注意到标签、属性和样式均使用小写。严格的 XHTML 标准要求标签和属性必须小写；XHTML 标准还要求属性值必须用引号括起来。

例如，大多数流行的 Web 浏览器都会呈现以下代码：

```
<p STYLE=TEXT-ALIGN:CENTER>
```

但是，此代码不符合 XHTML 标准，因为标签是大写的，style 属性及其值 (text-align:center) 是大写的，且值未用引号括起来。如果要保持与最新标准和软件的兼容性，应始终改用以下代码：

```
<p style="text-align:center">
```

## 对齐块级元素

要在不在样式表中创建单独类或 ID 的情况下，将 <p> 等块级元素右对齐到页边距，只需在段落开头的 <p> 标签内放置 style="text-align:right"。同样，要居中元素，请使用 <p style="text-align:center">。要将段落左对齐，请使用 <p style="text-align:left">。

**注意** HTML 中的每个属性和样式规则都有一个默认值，在您未自行设置属性时会假定使用该值。对于 <p> 标签的 text-align 样式规则，默认值为 left，因此使用精简版 <p> 标签的效果与使用 <p style="text-align:left"> 相同。学习常用样式规则的默认值是成为优秀 Web 页面开发人员的重要部分。

style 属性的 text-align 部分称为 *样式规则*，这意味着它正在设置 HTML 元素的特定样式方面。有许多样式规则可供您使用，以仔细控制 Web 内容的格式。

text-align 样式规则不仅专用于 `<p>` 标签。事实上，您可以将 `text-align` 样式规则与任何块级元素一起使用，其中包括 `<h1>`、`<h2>`、其他标题标签以及 `<div>` 标签等。`<div>` 标签尤其实用，因为它可以包含其他块级元素，从而使您一次性控制大量 Web 内容的对齐方式。`<div>` 标签中的 div 是指 *分区*。

清单 5.4 演示了如何将 style 属性和 `text-align` 样式规则与 `<p>` 和 `<div>` 标签一起使用。结果如图 5.4 所示。您将在第 III 部分学习 `<div>` 标签的更多高级用法。

## 清单 5.4 与 style 属性一起使用的 text-align 样式规则

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">

<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Bohemia</title>
</head>

<body>
<div style="text-align:center">
<h1>Bohemia</h1>
<h2>by Dorothy Parker</h2>
</div>

<p style="text-align:left">
Misters and actors and artists and such<br />
Never know nothing, and never know much<br />
Sculptors and singers and those of their kidney<br />
Tell their affairs from Seattle to Sydney.
</p>

<p style="text-align:center">
Playwrights and poets and such horses’ necks<br />
Start off from anywhere, and up at sex<br />
Diarists, critics, and similar roe-br />
Never say nothing, and never say no.
</p>

<p style="text-align:right">
People Who Do Things exceed my endurance;<br />
God, for a man that solicits insurance!
</p>

</body>
</html>
```

