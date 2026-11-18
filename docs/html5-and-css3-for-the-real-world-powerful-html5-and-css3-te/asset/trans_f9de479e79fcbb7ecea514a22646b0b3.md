

```css
article {
    columns: 3 12em;
    column-rule: 1px solid #CCCCCC;
}
h1 {
    column-span: all;
}
p {
    margin-top: 0;
}
```

我们在段落上添加了 `margin-top: 0`，以确保位于列顶部的段落不会被向下偏移 1em。

为实现跨浏览器兼容性，您需要为 Chrome、Opera 和 Safari 添加 -webkit- 前缀。Firefox 根本不支持 column-span，而 IE 则无需前缀即可支持。在不支持该特性时，包含此功能会导致外观大相径庭，因此您可能希望为不支持它的浏览器开发，并将 column-span: all; 放在 @media queries 或 @supports rules 之后。

例如，对于 _The HTML5 Herald_ 上的第一篇文章，我们本可以将列属性应用到 article 元素而非 .content div，并使用 column-span: all; 来确保视频横跨文章的全宽；然而，这在 Firefox 中会显示得非常糟糕——因此我们选择将视频与列内容分开。

## 其他注意事项

如果您一直跟随我们的示例，可能会注意到您的一些文本块中出现了难看的空洞，如图 9.7 所示。

![](img/2b138c20966528ff3745bbe6412f8a7f_263_0.png)

图 9.7. ‘Rivers’ 出现在您的文本中，当您的列太窄时

当文本设置为 text-align: justify; 且列非常窄时，就会出现此问题，就像我们为 *The HTML5 Herald* 所做的那样。浏览器尚未知道如何像文字处理器一样对单词进行断字，因此它们会尴尬地分开单词，以确保左右边缘保持对齐。

对于 *The HTML5 Herald*，我们使用了名为 Hyphenator20 的 JavaScript 库来对单词进行断字并保持文本整洁。然而，这对您的网站来说可能是不必要的——我们的列非常窄，因为我们试图复制报纸风格。

如果您更喜欢使用 CSS 而非 JavaScript 来断字，那么有一个解决方案。&shy; 字符是一个不可见或“软”连字符，您可以包含它来建议单词中在必要时可以断字的位置。只有在该点出现单词断行时，连字符才会显示。这与常规连字符不同，常规连字符无论该字符处是否有单词断行都会显示。

浏览器正在逐渐获得像文字处理器一样对单词进行断字的能力。实验性 hyphens 属性——可能的值为 none、manual 和 auto——在某些口语中支持自动断字，如 IE 和 Firefox（带前缀）中 lang 属性所定义。Internet Explorer 10 和 Firefox 6 都支持带前缀的实验性 hyphens: auto，前提是浏览器已为文档声明的语言集成了词典。参见 https://developer.mozilla.org/en-US/docs/Web/CSS/hyphens。

现实世界中的网站不太可能需要如此窄的对齐列，但如果您遇到此问题，了解有可用解决方案是件好事。

## 渐进增强

尽管列的浏览器支持仍然有限，但将其包含在您的网站中没有坏处，除非您的设计师对细节极为挑剔。列可以被视为一种渐进增强：使长行更易于阅读。使用不支持列的浏览器的用户不会察觉到他们错过了什么。例如，The HTML5 Herald 在 Internet Explorer 9 中查看时将没有列，如图 9.8 所示。但网站肯定看起来并没有损坏——它只是适应了浏览器的功能。

![](img/2b138c20966528ff3745bbe6412f8a7f_264_0.png)

图 9.8 在 IE9 中查看时，我们的网站没有列——但这没关系！

然而，如果列是您设计中必须提供给所有访问者的重要功能，那么有一些脚本可以提供帮助；例如，Columnizer,21 是 Adam Wulf 开发的一个 jQuery 插件。

## 接下来

CSS 中有许多新特性可以渐进式地增强网站，例如列和字体，不支持的浏览器仍会渲染所有内容。

在内容方面，一套方案适用于所有人。无论用户以何种方式访问，您都希望向所有用户发送相同的内容。然而，在呈现方面，面对不同尺寸和分辨率的浏览器和设备，远非“一套方案适用于所有人”。在较窄的屏幕上，您可能希望包含的列比在大屏幕上更少。您可能还希望在带宽有限的设备上包含更少的字体。

响应式网站不仅仅是“squishy”布局。在下一章中，我们将介绍一些功能，帮助您将正确的设计发送到正确的屏幕尺寸，包括 flexbox，它（结合 media queries）可以实现布局的即时更改。

## 第 10 章

## Flexbox 和 Media Queries

至此，我们已为 *The HTML5 Herald* 添加了许多 CSS3 增强功能。在此过程中，我们通过介绍超出示例网站范围的 CSS3 方面，填补了一些知识缺口。因此，向大家介绍另外两个备受设计师关注的 CSS3 功能，这些功能面向各种设备和屏幕尺寸的受众，非常合适：flexbox 和 media queries。

在第 1 章中，我们讨论了移动设备的增长率以及考虑移动用户需求的重要性。借助 **flexbox**，我们可以创建易于调整大小以适应不同屏幕宽度的布局。例如，我们可以为宽屏提供三列布局，为较窄屏幕提供单列布局，而无需触及 HTML。借助 CSS3 **media queries**，我们可以进一步完善这一概念，不仅创建可调整大小以适应不同屏幕尺寸的布局，甚至可以根据用户的屏幕尺寸和分辨率提供不同的 CSS 规则。

## Flexbox

正如 CSS Flexible Box Layout Module Level 1 中所述，Flexbox 提供了一种高效的方式来布局、对齐和分配文档中元素之间的空间，即使视口和元素的大小未知和/或动态。Flexbox 是一种灵活、无浮动的 CSS 布局方法，可适应不同的屏幕尺寸和显示设备。Flexbox 允许浏览器更改元素的宽度或高度，以最佳填充任何显示设备上的可用空间：元素可以扩展以填充所有可用空间，或收缩以防止溢出。

借助 flexbox，我们可以修改文档对用户的外观——更改源顺序的外观——而无需 JavaScript，也无需实际操作 DOM。Flexbox 允许我们完全将代码结构与其显示方式分离；仅使用 CSS，我们就可以重新排序甚至颠倒元素的显示方式，而无需触及 HTML。

CSS 布局一直被视为困难。Flexbox 使其变得简单。借助 flexbox，我们可以垂直或水平布局元素，占用所有提供的空间或所需的最少空间，只需几行 CSS 即可创建等高或等宽的元素。我们可以在一行或多行上添加任意数量的项目，甚至可以更改内容的显示顺序，而无需触及底层标记。

## Flex 容器和 Flex 项目

Flexbox 的一般思想是，您将一个包含块定义为灵活项目的容器——可以是内联或块级 flex 容器——然后将灵活子元素嵌套到该父容器中。您定义这些子元素是垂直、水平、在一行还是多行上布局，是按源顺序、逆序还是其他顺序，以及这些子元素的布局方向。Flex 容器可以扩展项目以填充空间，或收缩项目以防止溢出：

```html
<ul class="container">
<li class="flexItem">...</li>
<li class="flexItem">...</li>
<li class="flexItem">...</li>
</ul>
```

Flex 容器是包含 flex 项目的父元素。Flex 容器的子元素是 flex 项目：当通过 display 属性将元素转换为 flex 容器时，该 flex 容器的每个子元素都成为 flex 项目。Flex 容器的边距与其内容的边距合并。

应用于父元素或容器的属性包括 display、flex-direction、flex-wrap 和 flex-flow（flex-direction 和 flex-wrap 的简写）。还有应用于容器的对齐属性，包括 justify-content、align-items 和 align-content。子元素或 flex 项目具有用于在父元素内对子元素进行排序和布局的属性，包括 order、align-self、flex-grow、flex-shrink、flex-basis 和 flex（flex-grow、flex-shrink 和 flex-basis 的简写）。

## 容器属性

容器可以显示为块或内联，但避免将这些值用作容器 display 属性的值。要使元素成为 flex 容器，我们确实使用了众所周知的 display 属性，但我们通过分别使用 display: flex 和 display: inline-flex 来定义块和内联呈现，如图 10.1 所示。如果未设置任何值，则该元素不是 flex 容器，子元素也不会是 flex 项目：

