

首先是规范⁶。W3C 还整理了一份更简短的入门指南⁷ 和一份编写实践指南⁸。

你也可以查看 Stephan Max 在 SitePoint 上的 WAI-ARIA 入门⁹。最后，你可能会发现审阅 HTML5 Accessibility¹⁰ 很有用，这是一个由无障碍专家 Steve Faulkner 维护的网站，以图表形式总结了不同浏览器从无障碍角度处理 HTML5 语义元素的方式。

- ⁶ http://www.w3.org/TR/wai-aria/
- ⁷ http://www.w3.org/TR/wai-aria-primer/
- ⁸ http://www.w3.org/TR/wai-aria-practices/
- ⁹ http://www.sitepoint.com/introduction-wai-aria/
- ¹⁰ http://www.html5accessibility.com/

## 附录 C：Microdata

Microdata 是另一种正在迅速获得采用和支持的技术，但与 WAI-ARIA 不同，它在技术上是 HTML5 的一部分。尽管仍处于早期开发阶段，但在此提及 Microdata 规范是值得的，因为该技术让我们得以一窥文档可读性和语义的未来可能。

在规范中，**Microdata** 被定义为一种机制，它“以易于编写的方式允许将机器可读数据嵌入 HTML 文档，并具有明确的解析模型。”

使用 Microdata，页面作者可以为 HTML 元素添加特定标签，对其进行注释，以便机器或机器人可以读取。这是通过自定义词汇表来完成的。例如，你可能希望脚本或其他第三方服务能够访问你的页面，并以某种方式与页面上的特定元素进行交互。使用 Microdata，你可以扩展现有的语义元素（例如 `article` 和 `figure`），以允许这些服务对注释内容进行专门访问。

这可能看起来令人困惑，所以让我们来考虑一个现实世界的例子。假设你的网站包含电影评论。你可能将每条评论放在一个 `article` 元素中，并为你的评论附上若干颗星或百分比得分。但是，当像 Google 的搜索蜘蛛这样的机器出现时，它无法知道你的内容中哪部分是实际的评论——它看到的只是页面上的一堆文本。

机器为什么想知道你对一部电影的看法？值得考虑的是，Google 最近开始在其搜索结果页面中显示更丰富的信息，以向搜索者提供不仅仅是查询的文本匹配。它通过使用 Microdata 或其他类似技术读取这些网站页面中编码的评论信息来实现这一点。图 C.1 显示了电影评论信息的示例。

![](img/2b138c20966528ff3745bbe6412f8a7f_390_0.png)

图 C.1. Google 利用 Microdata 在搜索结果中显示其他信息

通过使用 Microdata，你可以精确指定页面的哪些部分对应评论、人物、事件等——所有这些都使用软件应用程序可以理解和利用的一致词汇表。

### HTML5 的语义是否足够？

HTML5 规范现在包含许多新元素，以允许更具表现力的标记。但是，向 HTML 添加仅由少数人使用的元素将适得其反。这会使语言臃肿，使其功能从所有角度都难以维护——无论是规范作者、浏览器供应商还是标准组织。

另一方面，Microdata 允许开发者为特定情况使用自定义词汇表（无论是现有的还是他们自己的）——这些情况无法使用 HTML5 的语义元素实现。因此，现有的 HTML 元素和 HTML5 中添加的新元素被保留为一种语义基线，而特定的注释可以由开发者创建以满足他们自己的需求。

### Microdata 语法

Microdata 与现有的格式良好的 HTML 内容一起工作，并通过名称-值对（也称为 **属性**）添加到文档中。Microdata 禁止你创建新元素；相反，它为你提供了添加自定义属性的选项，这些属性扩展了现有元素的语义。

下面是一个简单示例：

```html
<aside itemscope>
  <h1 itemprop="name">John Doe</h1>
  <p><img src="http://www.sitepoint.com/bio-photo.jpg" alt="John Doe" itemprop="photo"></p>
  <p><a href="http://www.sitepoint.com" itemprop="url">Author's website</a></p>
</aside>
```

在上面的示例中，我们有一个放在 `aside` 元素内的普通作者简介。你首先会注意到的奇特之处是布尔型 `itemscope` 属性。这将 `aside` 元素标识为定义我们 Microdata 词汇表范围的容器。`itemscope` 属性的存在定义了规范所称的 **项目**。每个项目由一组名称-值对来描述。

定义词汇表范围的能力使我们能够在单个页面上定义多个词汇表。在此示例中，`aside` 元素内的所有名称-值对都是单个 Microdata 词汇表的一部分。

在 `itemscope` 属性之后，下一个值得关注的项目是 `itemprop` 属性，其值为 "name"。此时，解释脚本如何从这些属性获取信息，以及我们所说的“名称-值对”是什么意思，可能是个好主意。

### 理解名称-值对

名称是在 `itemprop` 属性的帮助下定义的属性。在我们的示例中，第一个属性名称碰巧是一个名为 `name` 的属性。此范围内还有两个其他属性名称：`photo` 和 `url`。

给定属性的值的定义方式因属性声明所在的元素而异。对于大多数元素，值取自其文本内容；例如，我们示例中的 name 属性将从 h1 标签的开始和结束标签之间的文本内容获取其值。其他元素的处理方式不同。

photo 属性从图像的 src 属性获取其值，因此该值由指向作者照片的 URL 组成。url 属性虽然定义在具有文本内容的元素上（即短语“Author’s website”），但不使用此文本内容来确定其值；相反，它从 href 属性获取其值。

其他不使用其关联文本内容来定义 Microdata 值的元素包括 meta、iframe、object、audio、link 和 time。有关从文本内容以外的位置获取其值的元素的综合列表，请参阅 Microdata 规范的“值”部分。²

### Microdata 命名空间

迄今为止我们所描述的内容对于不打算重用的 Microdata 是可以接受的——但这有点不切实际。Microdata 的真正威力在第三方脚本和页面作者可以访问我们的名称-值对并为其找到有益用途时才会释放，正如我们所讨论的那样。

为了实现这一点，每个项目必须通过 itemtype 属性定义一种类型。请记住，在 Microdata 的上下文中，项目是设置了 itemscope 属性的元素。该元素内的每个元素和名称-值对都是该项目的一部分。因此，itemtype 属性的值定义了该项目词汇表的命名空间。让我们向我们的示例添加一个 itemtype：

```html
<aside itemscope itemtype="http://schema.org/Person">
<h1 itemprop="name">John Doe</h1>
<p><img src="http://www.sitepoint.com/bio-photo.jpg" alt="John Doe" itemprop="photo"></p>
<p><a href="http://www.sitepoint.com" itemprop="url">Author's website</a></p>
</aside>
```

在我们的项目中，我们使用的是 "http://schema.org/Person" URL，它来自 Schema.org，³ 这是一个由几家主要搜索引擎支持的协作项目。该网站包含许多 Microdata 词汇表，包括 Organization、Person、Review、Event 等。

### 延伸阅读

这份对 Microdata 的简要介绍远远不足以涵盖该主题，但我们希望它能让你了解使用这项技术扩展文档语义时所能实现的可能性。

这是一个非常广泛的主题，需要超出本来源进行阅读和研究。考虑到这一点，如果你想深入了解 Microdata 提供的可能性，这里有几个链接可供查看：

- "在 HTML5 Doctor 上扩展 HTML5—Microdata⁴"
- W3C Microdata 规范⁵
- Mark Pilgrim 对 Microdata 的出色概述⁶
- Google 的 Rich Snippets 帮助⁷
- "在 SitePoint 上使用架构提高搜索结果中的内容可见性⁸"

³ http://schema.org/
⁴ http://html5doctor.com/microdata/
⁵ http://www.w3.org/TR/microdata/
⁶ http://diveintohtml5.info/extensibility.html
⁷ http://www.google.com/support/webmasters/bin/answer.py?hl=en&answer=99170
⁸ http://www.sitepoint.com/using-schemas-improve-content-visibility-search-results/

