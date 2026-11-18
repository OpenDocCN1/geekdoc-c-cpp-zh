

![](img/2b138c20966528ff3745bbe6412f8a7f_198_0.png)

图 7.8. 居中的径向渐变

现在让我们来调整位置：

```
background-image: radial-gradient(circle farthest-corner at 30px 30px, #FFF, #000);
```

这会将渐变中心放置在距元素顶部 30 像素、距左侧 30 像素的位置，如图 7.9 所示。与 background-position 一样，你可以使用数值、百分比或关键字来设置渐变的位置。

![](img/2b138c20966528ff3745bbe6412f8a7f_198_1.png)

图 7.9. 位置偏离中心的径向渐变

现在让我们来看看形状和尺寸参数。形状可以取两个值之一：circle 或 ellipse，其中 ellipse 为默认值。

对于尺寸参数，你可以使用以下值之一（示例结果见图 7.10）：

- **最近边** 渐变的形状与盒子中靠近其中心的一边相交（对于圆形），或与靠近中心的垂直边和水平边都相交（对于椭圆）。它创建了四个关键字中最小的渐变。
- **最近角** 渐变的形状大小设置为从其中心开始正好与盒子最近的角相交。
- **最远边** 与 `closest-side` 类似，但形状的大小设置为与盒子中离其中心最远的一边相交——或者在椭圆的情况下，与最远的垂直边和水平边相交。
- **最远角** 渐变的形状大小设置为从其中心开始正好与盒子最远的角相交。它创建了四个关键字中最大的渐变。
- **长度值** 对于尺寸，我们本可以使用长度单位来代替上述四个关键字之一，百分比值支持用于椭圆声明，但不支持用于圆形。如果声明长度值，圆形渐变仅支持一个值；对于椭圆，长度单位需要同时声明水平和垂直半径，宽度在高度之前。

长度值或关键字决定了 100% 颜色终止点的位置。该颜色终止点之后的任何点都将与该颜色终止点的颜色相同。

![](img/2b138c20966528ff3745bbe6412f8a7f_200_0.png)

图 7.10. 径向渐变尺寸

颜色终止点语法与线性渐变相同：一个颜色值后跟可选的终止点位置。让我们来看最后一个示例：

```
background-image: radial-gradient(circle farthest-side at 30px 30px, #FFF, #000 30%, #FFF);
```

这将创建一个如图 7.11 所示的渐变。

![](img/2b138c20966528ff3745bbe6412f8a7f_200_1.png)

图 7.11. 具有修改后的尺寸和形状以及额外颜色终止点的径向渐变

## 带前缀的 WebKit 语法

要使用目前在 iOS 5.1 及以下、Android 4.3 及以下以及 BlackBerry 10 上的带前缀 WebKit 语法来创建图 7.11 中的示例，我们需要为值添加前缀并重新排序值的组成部分：

```
background-image: -webkit-radial-gradient(30px 30px,
circle farthest-side, #FFF, #000 30%, #FFF);
```

我们用 -webkit- 为属性值添加前缀。位置首先声明，不带 at 关键字。除此之外，带前缀的版本与不带前缀的语法类似。

## 制作我们自己的径向渐变

让我们运用所学知识，为 The HTML5 Herald 实现一个径向渐变。你可能没有注意到，但表单提交按钮的背景中有一个径向渐变。径向渐变的中心位于按钮区域之外，朝向左侧并稍微位于底部下方，如图 7.12 所示。

![](img/2b138c20966528ff3745bbe6412f8a7f_201_0.png)

图 7.12 The HTML5 Herald 注册表单按钮上的径向渐变

我们需要声明至少三个背景图像：一个用于 IE9 的 SVG 文件、用于移动 WebKit 的旧版 WebKit 语法，以及用于现代浏览器的不带前缀的版本：

```
input[type=submit] {
background-color: #333;
/* SVG for IE9 */
background-image: url(../images/button-gradient.svg);
/* prefixed for Android 4 to 4.3, Blackberry and UC Browser */
background-image: -webkit-radial-gradient(30% 120%, circle,
rgba(144,144,144,1) 0%,
rgba(72,72,72,1) 50%);
background-image: radial-gradient(circle at 30% 120%,
rgba(144, 144, 144, 1) 0%,
rgba(72,72,72,1) 50%);
}
```

圆的中心距左侧 30%，距顶部 120%，因此实际上位于容器底部边缘下方。我们为颜色 #484848（即 rgba(72,72,72)）和 #909090（即 rgba(144,144,144)）包含了两个颜色终止点。

以下是用作回退的 SVG 文件：

```
<?xml version="1.0" standalone="no"?>
<!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 1.0//EN"
"http://www.w3.org/TR/2001/REC-SVG-20010904/DTD/svg10.dtd">
<svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="
http://www.w3.org/1999/xlink" version="1.1">
<title>Button Gradient</title>
<defs>
<radialGradient id="grad" cx="30%" cy="120%" fx="30%" fy="120%"
r="50%" gradientUnits="userSpaceOnUse">
<stop offset="0" stop-color="#990909" />
<stop offset="1" stop-color="#484848" />
</radialGradient>
</defs>
<rect x="0%" y="0%" width="100%" height="100%"
style="fill:url(#grad)" />
</svg>
```

语法相当说明性，但我们无论如何会在第 12 章介绍 SVG。请记住，你也可以利用 background-position 和 background-size 来进行设计。

## 重复渐变

有时你会发现自己想要创建一个在元素背景上重复的渐变图案。虽然可以通过重复背景图像（使用 background-repeat）来创建重复的线性渐变，但没有等效的方法可以轻松创建重复的径向渐变。幸运的是，CSS3 通过 repeating-linear-gradient 和 repeating-radial-gradient 语法来解决这个问题。带厂商前缀的 repeating-linear-gradient 语法在 Firefox 3.6+、Safari 5.0.3+、Chrome 10+ 和 Opera 11.10+ 中受支持，不带前缀的自 IE10、Firefox 16、Safari 6.1、iOS 7.1、Opera 12.1、Chrome 26（虽然可能有些古怪）甚至 Opera Mobile 12.1 起受支持。

就颜色终止点和角度而言，repeating-linear-gradient 和 repeating-radial-gradient 的语法与不重复的版本相同。

以下是只需几行 CSS 即可创建的示例：

```
.repeat_linear_1 {
 background-image:
 repeating-linear-gradient(to right,
 rgba(0,0,0,0.5) 10%,
 rgba(0,0,0,0.1) 30%);
}
.repeat_radial_2 {
 background-image:
 repeating-radial-gradient(circle at top left,
 rgba(0,0,0,0.9),
 rgba(0,0,0,0.1) 10%,
 rgba(0,0,0,0.5) 20%);
}
.multiple_gradients_3 {
 background-image:
 repeating-linear-gradient(to right,
 rgba(0,0,0,0.5) 10%,
 rgba(0,0,0,0.1) 30%),
 repeating-radial-gradient(circle at top left,
 rgba(0,0,0,0.9),
 rgba(0,0,0,0.1) 10%,
 rgba(0,0,0,0.5) 20%);
}
```

生成的渐变如图 7.13 所示。

![](img/2b138c20966528ff3745bbe6412f8a7f_204_0.png)

图 7.13. 重复渐变的几个示例

需要记住的重要区别是，在重复渐变中，颜色终止点的位置值很重要。在常规渐变中，最后一个颜色终止点位置仅仅是颜色过渡的终点。在重复渐变中，第一个颜色终止点是渐变的开始，最后一个颜色终止点位置是渐变的结束：它从该位置的第一个颜色终止点开始重复。在我们的示例中，两个颜色终止点分别位于 10% 和 30%。这意味着渐变将重复五次，因为每个占包含对象宽度的 20%（30% - 10% = 20%）。在我们的径向示例中，第一个颜色终止点没有位置，因此默认为 0%。

## 多个背景图像

你可能已经注意到，我们带有线性渐变的广告还不完整：我们缺少自行车。在 CSS3 之前，添加自行车需要在标记中放置一个额外的元素来包含新的背景图像。在 CSS3 中，不需要为每个背景图像包含一个元素；它为我们提供了向任何元素（甚至伪元素）添加多个背景图像的能力。

要理解多个背景图像，你需要了解各种背景属性的语法和值。无论你有一个背景图像还是多个，所有背景属性（包括 background-image 和简写属性 background）的值语法都是相同的。要为多个背景图像声明，只需用逗号分隔各个图像的值即可。例如：

