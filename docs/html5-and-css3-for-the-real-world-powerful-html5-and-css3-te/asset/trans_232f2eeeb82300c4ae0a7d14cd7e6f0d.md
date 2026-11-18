

![](img/2b138c20966528ff3745bbe6412f8a7f_193_0.png)

图 7.7. Photoshop 中的线性渐变示例

通过 Photoshop 截图你会注意到，第一个颜色终止点的位置在 37%，不透明度为 0%。我们可以使用此工具获取 CSS 声明的数据，先是为旧版浏览器带 -webkit- 前缀的版本，接着是 W3C 非前缀语法：

```
.ad-ad3 {
  background-image:
    -webkit-linear-gradient(
      270deg,
      rgba(0,0,0,0.4) 0,
      rgba(0,0,0,0) 37%,
      rgba(0,0,0,0) 83%,
      rgba(0,0,0,0.06) 92%,
      rgba(0,0,0,0) 98%
    );
  background-image:
    linear-gradient(
      180deg,
      rgba(0,0,0,0.4) 0,
      rgba(0,0,0,0) 37%,
      rgba(0,0,0,0) 83%,
      rgba(0,0,0,0.06) 92%,
      rgba(0,0,0,0) 98%
    );
}
```

我们希望渐变从广告的最顶部一直延伸到底部，因此将角度设置为 180deg，即向下方向，或者说从 0 度的顶部顺时针旋转 180 度。带前缀语法的角度不同，为 270deg：在旧版本中，0 度指向右侧而非顶部，且角度测量为逆时针，而最终语法则为顺时针。

然后我们添加了 Photoshop 渐变中的所有颜色终止点。请注意，我们省略了渐变的终点，因为最后一个颜色终止点在 98%——该终止点之后的所有内容都将与该终止点的颜色相同（在此例中，为 0% 不透明度的黑色，即完全透明）。

## 带 SVG 的线性渐变

我们还需要为几个浏览器添加线性渐变。对于不支持渐变的 IE9，我们可以将 SVG 文件声明为背景图像。通过在 SVG 文件中创建渐变，并将该 SVG 声明为元素的背景图像，我们可以重现使用 CSS3 渐变实现的相同效果。

![](img/2b138c20966528ff3745bbe6412f8a7f_194_0.png)

**SVG**
SVG 是可缩放矢量图形（Scalable Vector Graphics）的缩写。它是一种基于 XML 的语言，用于通过一组元素定义矢量图形——就像在 HTML 中用于定义文档结构的元素一样。我们将在第 12 章中深入介绍 SVG，但目前我们只需浏览基础知识，因为我们要创建的只是一个简单的渐变。

SVG 文件听起来令人生畏，但用于创建渐变时却非常直接。以下是我们以 SVG 形式呈现的渐变：

```xml
<?xml version="1.0" standalone="no"?>
<!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 1.0//EN"
"http://www.w3.org/TR/2001/REC-SVG-20010904/DTD/svg10.dtd">
<svg xmlns="http://www.w3.org/2000/svg"
xmlns:xlink="http://www.w3.org/1999/xlink" version="1.1">
<title>Module Gradients</title>
<defs>
<linearGradient id="grad" x1="0" y1="0" x2="0" y2="100%">
<stop offset="0%" stop-opacity="0.3" stop-color="#000000" />
<stop offset="0.37" stop-opacity="0" stop-color="#000000" />
<stop offset="0.83" stop-opacity="0" stop-color="#000000" />
<stop offset="0.92" stop-opacity="0.06" stop-color="#000000" />
<stop offset="0.98" stop-opacity="0" stop-color="#000000" />
</linearGradient>
</defs>
<rect x="0" y="0" width="100%" height="100%"
style="fill:url(#grad)" />
</svg>
```

查看 SVG 文件，你会发现它与 CSS3 中线性渐变的语法非常相似。我们在 linearGradient 元素中声明渐变类型和方向，然后添加颜色终止点。与最旧的 WebKit 语法类似，方向是通过起始和结束坐标（从 x1, y1 到 x2, y2）来设置的。颜色终止点相当自解释，它们有一个介于 0 和 1 之间的 offset 来确定位置，以及一个 stop-color 来确定颜色。声明渐变后，我们还需要创建一个矩形（rect 元素），并使用 style 属性用我们的渐变填充它。

这样一来，我们就创建了一个小巧的渐变，但如何在网站上使用它呢？将 SVG 文件以 .svg 扩展名保存。然后在 CSS 中，像声明 JPEG、GIF 或 PNG 一样，使用相同的语法将 SVG 声明为背景图像：

```
.ad-ad3 {
  background-image: url("../images/gradient.svg");
}
```

SVG 背景应在 CSS3 渐变之前声明，因此同时支持两者的浏览器将使用后者。支持渐变的浏览器甚至足够智能，如果 SVG 在 CSS 中稍后被另一个 background-image 属性覆盖，则不会下载该 SVG。

我们的 CSS 线性渐变与 SVG 版本之间的主要区别在于，SVG 背景图像不会像 CSS 渐变那样默认占据容器的 100% 高度和宽度。要使 SVG 填充容器，请将 SVG 矩形的高度和宽度声明为 100%。

# 带 IE 筛选器的线性渐变

对于 IE 9 之前的版本，我们可以使用专有的 IE 筛选器语法来创建简单的渐变。IE 渐变筛选器不支持颜色终止点、渐变角度，或者（如我们稍后将看到的）径向渐变。你所能做的只是指定渐变是水平还是垂直，以及“终止”和“起始”颜色。

这相当基础，但如果你需要在这些旧版浏览器上使用渐变，它可以提供解决方案。

IE 的筛选器语法如下：

```
filter:progid:DXImageTransform.Microsoft.gradient(GradientType=0,
startColorstr='#COLOR', endColorstr='#COLOR'); /* IE6 & IE7 */
-ms-filter: "progid:DXImageTransform.Microsoft.gradient(GradientType=
0,startColorstr='#COLOR', endColorstr='#COLOR')"; /* IE8 */
```

GradientType 参数应设置为 1 表示水平渐变，或 0 表示垂直渐变。

由于我们用于广告块的渐变需要颜色终止点，因此我们将跳过使用 IE 筛选器。即使没有渐变，广告看起来也还可以，所以一切都好。

如前所述，IE 的筛选器可能会对性能产生重大影响，因此如果使用，请尽量少用。计算筛选器效果的显示需要处理时间，有些效果比其他效果更慢。我们不建议使用 Microsoft 筛选器：网站不需要在所有浏览器中都看起来一样。

# 行业工具

既然你已经了解如何创建线性渐变，并掌握了其晦涩语法的复杂之处，那么即使忘记刚才学到的语法细节也不必担心。有一些非常酷的工具可以帮助你创建线性渐变，而无需为旧语法和新语法重新编写代码。

John Allsop 的 CSS3 Sandbox¹ 是一款工具，可让你创建带有颜色终止点的渐变，并为径向渐变和线性渐变提供单独的选项卡。该工具仅使用十六进制颜色表示法创建渐变，但它确实提供可复制粘贴的代码，因此你可以复制代码，然后（如果你愿意）将十六进制颜色值切换为 RGBA 或 HSLA。

Damian Galarza 的 Gradient Generator² 支持颜色终止点和 RGB。它甚至允许你使用 HSL 颜色选择器设置颜色，但在代码中将其转换为 RGB。

它不提供 Alpha 透明度，但由于生成的代码是 RGB 格式，因此很容易更新。这个渐变生成器比 John Allsop 的工具更强大，但对新手来说可能有点令人不知所措。

# 径向渐变

径向渐变是圆形或椭圆形的渐变。颜色不是沿直线轴进行，而是从起始点向所有方向融合。要创建径向渐变，你需要定义渐变的中心、大小和形状，以及颜色终止点，就像我们为线性渐变所做的那样。颜色终止点从中心开始并向外延伸。与线性渐变类似，径向渐变在所有浏览器中都受支持（从 IE10 开始）。与线性渐变一样，它们可以在 SVG 中创建，以便为 IE9 提供支持。径向渐变在 IE8 及更早版本中完全不受支持——即使使用筛选器也不例外。

# W3C 语法

让我们从一个基本的圆形渐变开始，来说明标准语法：

```
background-image: radial-gradient(circle farthest-corner at center,
#FFF, #000);
```

这将产生如图 7.8 所示的渐变。我们将渐变形状声明为圆形：默认的径向渐变是一个椭圆，其高度和宽度与设置它的容器具有相同的宽高比，除非大小以不同比例的长度单位声明。我们将大小声明为 farthest-corner，这意味着渐变的终点位于距离渐变中心最远的角落。我们将渐变中心设置为包含块的中心，这是默认值。然后我们定义了白色和黑色两个颜色终止点。颜色终止点的声明方式与线性渐变相同。

