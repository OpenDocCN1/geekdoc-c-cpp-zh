
<div class="datetime">2005年8月9日，下午5:04 EDT</div>
<div class="entrytitle">我饿了</div>
<div class="entrybody">
<p>
奇怪。我似乎每天差不多同一时间感到饿。也许是水里有什么东西。
</p>
</div>
<hr />

图 3.40 博客条目的标记。

它足够窄，可以在几乎任何现代显示器上无需水平滚动即可查看，同时又足够宽，可以在博客条目中每行显示合理数量的单词。然后，条目和导航链接的 div 元素在此 body div 内分别向左和向右浮动。请注意，这些 div 元素的宽度之和比包含 div 的宽度少 20 像素，在博客条目和导航链接之间提供了一些视觉分隔。最后一条规则定义了博客条目之间的垂直间距，或者更具体地说，是博客条目与分隔它们的水平线之间的间距。

我们还可以使用 CSS 来设置博客条目组件的样式。例如，示例中第一个条目的标记如图 3.40 所示，图 3.41 给出了与此标记对应的样式规则。鉴于前面的讨论，这些规则不应需要任何解释。

最后，让我们使用 CSS 添加一个“显示引用”功能，如图 3.42 所示。基本思想是，如果将诸如

```
<span class="dquote">It's more important than that.</span>
```

之类的标记包含在文本中，则 span 的内容将在条目中显示，并且还会浮动到包围文本的左侧，放大，并包围在一个三边虚线边框内。此显示引用功能并非万无一失：如果 span 包含在文本底部附近，则它可能与下一个条目重叠，因为浮动元素脱离了正常文档流。但是，如果谨慎使用，它会提供一种有趣的效果。

图 3.43 给出了生成显示引用效果的合适规则。需要注意的是，三边边框是使用两个声明创建的，并且这些声明的顺序很重要（由于层叠规则，第二条规则会覆盖第一条规则的一部分）。

```
/* For displaying a quote */
.dquote {
  float: left;
  font-size: larger;
  padding: 1px;
  margin-right: 5px;
  width: 12em;
  border-style: dotted;
  border-left-style: none;
  border-color: #999;
}
```

图 3.43 用于显示引用的 span 元素的样式规则。

![](img/c6d57da9075e1512a2e36abf96b9b0f2_198_0.png)

图 3.42 显示引用示例（在预览窗口中，该窗口会隐藏导航链接）。

## 3.12 参考文献

本章所涵盖材料的主要参考文献是 CSS2 推荐标准 [W3C-CSS2-0]，我还参考了 CSS 2.1 候选推荐标准的一个版本 [W3C-CSS2-1]，以了解 CSS2 的哪些方面最有可能获得浏览器的广泛支持。W3C 的 CSS 主页 http://www.w3.org/Style/CSS/ 包含指向所有 CSS 推荐标准以及 CSS 相关开发软件、书籍、教程、讨论组和其他资源（包括 CSS 验证器）的链接。CSS3 的初步版本也可在此站点获得。

如前所述，在第 3.3 节中，IE6 之前的 Internet Explorer 版本甚至不完全支持 CSS1，而且 IE6 除非在 HTML 文档中使用适当的文档类型声明，否则也不遵循 CSS 推荐标准。有关 IE6 之前版本的 Internet Explorer 中 CSS 的信息以及如何在 IE6 中启用 CSS 合规性的详细信息，请参见 http://msdn.microsoft.com/library/en-us/dn/ie60/html/cssenhancements.asp。http://www.mozilla.org/catalog/web-developer/css/ 是 Mozilla 面向 CSS 开发者的文档，其中包含了编写本书时 Mozilla 对 CSS2 支持的少量详细信息（但有关了解 Mozilla CSS 支持的其他方法，请参见下一段）。

展望未来，随着新浏览器不断涌现、旧浏览器日益稀少，您会希望定期了解新兴浏览器的 CSS 功能。目前，一套 CSS2 初步测试（以及由 Eric Meyer 整理的其他有用 CSS 信息，他广泛撰写过关于 CSS 的文章）可在 http://www.meyerweb.com/eric/css/ 上获得。大概，最终的 CSS2 测试套件将在 W3C 站点上提供（CSS1 测试套件已在那里提供）。您可以在各种浏览器上自行运行此类测试，也可以依赖他人进行的测试结果。例如，在撰写本章时，我参考了 Christopher Hester（http://www.designdetector.com/articles/CSS2TestsSuiteFailures.php）运行的测试结果，以获取有关 Mozilla 和 IE6 中 CSS2 支持（及不支持）的信息。虽然在您阅读本书时，此资源可能是最新的也可能不是，但稍微在 Web 上搜索“CSS 测试套件”应该能提供您需要的信息。

## 练习

### 3.1. 练习编写简单的样式规则。在以下练习中，请使用下列声明（每行一个）：background-color: silver ; font-size: larger ; 这些将分别被称为“背景声明”和“文本声明”。

- (a) 编写 CSS 样式规则，将背景声明应用于 div 元素，将文本声明应用于 strong 元素。
- (b) 编写一个单一样式规则，将背景和文本声明同时应用于 p 和 em 元素。
- (c) 编写一个单一样式规则，将背景声明应用于 id 属性值为 Nevada 的 HTML 元素以及属于 shiny 类的元素。
- (d) 编写一个样式规则，将文本声明应用于属于 bigger 类的 span 元素。
- (e) 编写一个样式规则，将文本声明应用于其他 span 元素的后代 span 元素。
- (f) 编写一个样式规则，当光标悬停在超链接上时应用背景声明。

### 3.2. 创建三个外部样式表，每个样式表使用上一练习中编写的样式规则的不同子集。然后编写一个使用所有样式规则的完整 XHTML 1.0 Strict 文档。

- (a) 您的文档应将样式表视为三种不同类型：
  - 非持久且首选的样式表
  - 备选样式表
  - 仅在打印 XHTML 文档时使用的样式表
- (b) 使用 @import 规则使您的第一个样式表导入第二个，第二个导入第三个。您的 XHTML 文档应将第一个样式表视为持久样式表。

### 3.3. 编写一个嵌入式样式表（包括适当的 HTML 标签），将文档中所有元素的 font-family 属性值设置为 Gill Sans Bold SmallCaps & OSF。

### 3.4. 假设 HTML 文档的作者、用户和用户代理样式表如下：

```
Author:
div { color:blue }
p {
    color:green;
    font-size:smaller !important }
hmm { color:fuchsia }
```

```
User:
p {
    color:white;
    background-color:black;
    font-size:larger !important }
body { color:yellow }
```

```
User agent:
body { color:black }
```

假设这些是文档中唯一的样式规则（即，没有出现样式属性）。

- (a) 浏览器将为 p 元素的 color 属性使用什么指定值？为 p 元素的 background-color 属性使用什么值？为 font-size 属性使用什么值？如果 p 元素属于 hmm 类，您的任何答案会改变吗？请证明您的答案。
- (b) 浏览器将为 div 元素的 color 属性使用什么指定值？如果 div 元素属于 hmm 类，您的答案会改变吗？该值是否取决于包含 div 的元素类型？请证明您的答案。
- (c) 假设 ol 元素和 body 元素都不属于 hmm 类，那么作为 body 元素子元素的 ol 元素将获得什么颜色值？如果 body 元素（而不是 ol 元素）属于 hmm 类，您的答案会改变吗？请证明您的答案。
- (d) 假设现在将用户代理规则更改为 `* {color:black}` 并回答上一个问题。
