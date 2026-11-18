

给其中一个子项设置值为 2，该子项将占用其他子项两倍的空间：

```css
.container {
  display: flex;
}
.flexItem:first-of-type {
  flex-grow: 2;
}
.flexItem:last-of-type {
  flex-grow: 3;
}
```

```css
.container {
  display: flex;
}
.items:first-of-type {
  flex-grow: 2;
}
.items:last-of-type {
  flex-grow: 3;
}
```

![](img/2b138c20966528ff3745bbe6412f8a7f_280_0.png)

图 10.9. flex-grow 属性示例

在我们的场景中，如果有一个项目的 flex-grow 设置为 2，另一个设置为 3，在为所有项目腾出空间后，第一个项目将占用可用区域的 40%，后者将占用 60%，可用区域的比例为 2:3（这可能与父级宽度的 40% 和 60% 不同）。

当你使用 flex-grow 时，所有空间都会被占用，因此使用 justify-content 没有意义。

我们可以使用 flex-basis 来定义每个项目的默认宽度。没有它，我们的示例就不美观。默认情况下，flex 项目使用容纳其内容所需的最少空间。在我们的示例中，flex 项目的大小已有所不同，因为它们的宽度与内容（包括内边距）一样窄。我们可以使用带长度单位值的 flex-basis 来定义 flex 项目的默认大小。剩余空间会被分配，比例可由 flex-grow 控制。你还可以设置 flex-basis: content，它会根据项目的内容自动调整 flex 项目的大小。

但如果考虑 flex-basis 和容器大小后，空间仍不足以容纳所有 flex 项目怎么办？这时 flex-shrink 就派上用场了：它定义了 flex 项目在必要时收缩的能力：

```css
.container {
  display: flex;
}
.flexItem {
  flex-basis: 200px;
}
.flexItem:first-of-type {
  flex-shrink: 3;
}
.flexItem:last-of-type {
  flex-shrink: 2;
}
```

本示例中所有 flex 项目的宽度均为 200px。如果容器宽度超过 1000px（5×200px），任何具有 flex-grow 属性的项目都会变宽；但是，如果容器宽度小于 1000px 且空间不足以容纳所有 flex 项目，则 flex-shrink 值最大的 flex 项目会先收缩。

最好避免将 flex-shrink、flex-grow 或 flex-basis 作为单独属性设置。相反，你应该使用 flex 简写属性一次性设置这三个属性。设置 flex: none 等同于设置 flex: 0 0 auto。如果未指定这些属性中的任何一个，默认值为 flex: 0 1 auto；

## 几点说明

某些属性在 flex 容器上没有意义，因此会被忽略。列属性、vertical-align、float 和 clear 对 flex 项目没有影响。另一方面，盒模型属性（如 margin、min-height 和 min-width）会影响 flex 项目。

flex 容器的绝对定位子项的定位方式是：其静态位置相对于其 flex 容器的主轴起始内容框角来确定。

Flexbox 的 center 对齐属性实现真正的居中：即使 flex 项目溢出 flex 容器，它也会保持居中。目前你无法滚动溢出的内容，但我们相信这很快就会得到解决：

```css
.container {
  display: flex;
  flex-direction: row;
  justify-content: space-around;
  align-items: center;
  height: 100px;
}
```

## 将 Flexbox 应用于 The HTML5 Herald

```css
#authors {
  display: flex;
}
#authors section:nth-of-type(2) {
  order: 2;
}
```

通过在父级上设置 display: flex，三个作者部分将成为 flex 项目。我们使用 order 属性重新排序项目，如图 10.10 所示。

![](img/2b138c20966528ff3745bbe6412f8a7f_283_0.png)

图 10.10. The HTML5 Herald 上的 Flexbox 实际应用

默认情况下，三个作者部分将并排显示。但是，当页面较窄时——例如，在屏幕宽度小于 500px 的移动设备上——我们希望每个作者描述占用 100% 的宽度。我们可以使用媒体查询来更改窄浏览器的布局。

## 媒体查询

媒体查询是名为响应式网页设计的近期设计趋势的核心。在响应式网页设计中，所有页面元素（包括图像和小部件）都经过设计和编码，可以根据用户浏览器的功能和尺寸，无缝且优雅地调整大小和重新对齐。

## 什么是媒体查询？

在 CSS3 之前，开发人员可以使用 media 属性为样式表指定媒体类型。你可能见过如下所示的 link 元素：

```html
<link rel="stylesheet" href="print.css" media="print">
```

请注意，媒体类型指定为 print。除 print 之外，可接受的值还包括 screen、handheld、projection、all 以及其他你不太可能见到的值。media 属性允许你根据网站查看所使用的设备类型来指定加载哪个样式表。这已成为提供打印样式表的一种常见方法。

借助 CSS3 的媒体查询，你可以（根据 W3C 规范³）“通过允许更精确地标记样式表来扩展媒体类型的功能”。这是通过结合媒体类型和检查特定媒体特征是否存在的表达式来实现的。因此，媒体查询让你可以为各种设备更改内容的呈现方式（CSS），而无需更改内容本身（HTML）。

## 语法

让我们实现一个基本的媒体查询表达式：

```html
<link rel="stylesheet" href="style.css" media="screen and (color)">
```

这告诉浏览器，相关样式表应用于所有彩色屏幕设备。简单——这应该涵盖你受众中的几乎所有人。你也可以使用 @import 实现同样的效果：

```css
@import url(styles.css) screen and (color);
```

此外，你还可以使用 @media 规则实现媒体查询，我们在前面第 9 章讨论 @font-face 时曾提及。@media 可能是媒体查询最著名的用法，也是你最可能使用的方法：

```css
@media handheld and (max-width: 380px) {
/* styles go here */
}
```

在此示例中，此表达式将应用于最大显示宽度为 380 像素的所有手持设备。该块中的任何样式都仅应用于匹配该表达式的设备。请注意，这可能不是你想要的：智能手机只是小型计算机。Android 和 iOS 碰巧匹配 screen，但实际上会忽略 handheld。

以下是使用 @media 的更多媒体查询示例，让你了解表达式可以多么灵活和多样。此样式仅适用于最小设备宽度（或屏幕宽度）为 320px 且最大设备宽度为 480px 的基于屏幕的设备：

```css
@media only screen and (min-device-width: 320px) and \
(max-device-width: 480px) {
/* styles go here */
}
```

这是一个稍微复杂一点的示例：

```css
@media only screen and (-webkit-min-device-pixel-ratio: 1.5), \
only screen and (min-device-pixel-ratio: 1.5) {
/* styles go here */
}
```

在此示例中，我们使用 only 关键字，以及 and 关键字和逗号（逗号的行为类似于 or 关键字）。此代码将专门针对 iPhone 4 的高分辨率显示屏，如果你希望该设备显示不同的图片集，这可能会很有用。为媒体查询添加 only 前缀会导致不符合 CSS3 标准的浏览器忽略该规则。

### 媒体查询的灵活性

使用上述语法，媒体查询允许你根据各种情况更改网站或应用程序的布局。例如，如果你的网站使用两列布局，你可以指定侧边栏列移到底部和/或变为水平排列，或者在较小分辨率下将其完全删除。在智能手机等小型设备上，你可以提供完全不同的样式表，仅保留最基本的内容。

此外，你可以更改图像和其他通常不是流体的元素的大小，以适应用户的设备或屏幕分辨率。这种灵活性允许你为几乎任何类型的设备定制用户体验，同时让所有用户都能访问最重要的信息和你网站的品牌标识。

在 The HTML5 Herald 中，我们希望为窄屏幕更改布局。我们的报纸宽 758px。在宽度小于 500px 的设备上，查看页面所需的滚动会带来糟糕的用户体验。借助媒体查询，我们可以缩窄

