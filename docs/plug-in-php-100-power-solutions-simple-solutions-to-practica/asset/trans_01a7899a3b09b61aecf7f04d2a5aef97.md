

Figure 7-7 当鼠标悬停在图像上时，图像会平滑地翻转。

![](img/faacab81da20861e0f8059a56e67dfa4_226_0.png)

## 关于插件

此插件接受两个对象，并对其进行动画处理，使它们看起来像是背靠背连接在一起一样翻转过来。它需要以下参数：

- id1 一个对象或对象ID——它不能是数组
- id2 一个对象或对象ID——它不能是数组
- w 如果为 true 或 1，则会翻转宽度
- h 如果为 true 或 1，则会翻转高度
- msecs 翻转所需的毫秒数
- pad 如果设置，对象在翻转过程中会被填充以保持其整体尺寸

## 变量、数组和函数

| 变量/属性 | 说明 |
|---|---|
| swap | 局部字符串变量，包含适合 InsVars() 使用的命令字符串，用于向链中添加对 VisibilityToggle() 的调用 |
| fast | 局部字符串变量，包含适合 InsVars() 使用的命令字符串，用于向链中添加对 ZoomToggle() 的 1 毫秒调用 |
| slow | 局部字符串变量，包含适合 InsVars() 使用的命令字符串，用于向链中添加长度为 msecs / 2 的对 ZoomToggle() 的调用 |
| ZO_Flag | id1 和 id2 中任一或两者的属性，如果对象上已有缩放操作正在进行，则会设置该属性 |
| CallBack() | 插件，用于启用将任何命令添加到链中 |
| VisibilityToggle() | 插件，用于切换对象的可见性 |
| ZoomToggle() | 插件，用于切换对象的缩放状态 |
| Chain() | 插件，用于启动一系列调用的执行链 |

## 工作原理

此函数首先检查 id1 和 id2 的 ZO_Flag 属性状态。如果其中任一为 true，表示对象上已有缩放操作正在进行，因此函数返回，如下所示：

```
if (o(id1).ZO_Flag || o(id2).ZO_Flag) return
```

接下来，创建三个局部字符串变量，以保持代码整洁并防止任何行换行。它们也很高效，因为每个字符串都会被使用两次。这些是赋值语句：

```
var swap = "ChainThis('VisibilityToggle('"#1"','')")"
var fast = "ZoomToggle('*1', #2, #3, #4, 0)"
var slow = "ZoomToggle('*1', #2, #3, #4, #5, 0)"
```

变量 swap 被赋予一个适合的字符串，用于在链中启用 VisibilityToggle() 插件（通过 ChainThis() 插件实现）。字符串 fast 和 slow 包含用于向 ZoomToggle() 插件发送调用的字符串，其中一个耗时 1 毫秒（因此几乎是瞬时的），另一个耗时指定的时间。

字符串中的 #1、#2 等等是变量或值占位符。当这些字符串传递给 InsVars() 插件时，这些占位符将被也传递给它的值或变量所替换。

插件中的最终调用是对 Chain() 插件的调用，向其传递一系列六个命令，这些命令都通过 InsVars() 插件来将字符串与变量组合，如下所示：

```
Chain(Array(
    InsVars(slow, id1, w, h, msecs / 2, pad),
    InsVars(fast, id2, w, h, pad),
    InsVars(swap, id2),
    InsVars(slow, id2, w, h, msecs / 2, pad),
    InsVars(swap, id1),
    InsVars(fast, id1, w, h, pad)
))
```

我将代码分成列排列，以便您更清楚地看到正在传递的值。命令序列执行以下六个步骤：

- 1. 在 msecs 指定时间的一半内将 id1 缩小。这执行翻转动画的第一半。
- 2. 在 1 毫秒的时间内将 id2 缩小。这确保 id2 快速缩小，以便稍后可以以正常速度缩放。
- 3. 切换 id2 的可见性（从隐藏变为可见）。在 id2 被缩小后，这使得将其设置为可见以准备缩放变得安全。
- 4. 在 msecs 指定时间的一半内将 id2 放大。这执行翻转动画的第二半。
- 5. 切换 id1 的可见性（从可见变为隐藏）。这通过使 id1 不可见来整理翻转后的状态。
- 6. 在 1 毫秒的时间内将 id1 放大。一旦不可见，id1 就会被放大回来，此时对象处于可以反向翻转的状态。

## 使用方法

要创建翻转动画，您首先需要两个尺寸相等的对象。然后必须将它们相互叠加，并关闭第二个对象的可见性属性，使用如下代码：

```
idc = Array('a', 'b')
Locate(idc, ABS, 10, 10)
VisibilityToggle('b')
Flip('a', 'b', 1, 0, 1000, 0)
```

这段代码获取两个 ID 为 'a' 和 'b' 的对象，将它们的名称放入数组 idc 中，然后通过调用 Locate() 插件将它们定位到绝对位置 10,10。对象 'b' 的可见性随后由 VisibilityToggle() 插件关闭。最后，Flip() 插件被调用，传入这两个对象，并设置为仅翻转宽度（因此翻转将围绕垂直轴扭转）。指定的时间为 1000 毫秒，且不使用填充。

以下是一个示例，创建一个关于广义相对论的迷你网页，其中包含一张阿尔伯特·爱因斯坦的照片，当您将鼠标悬停在其上时，照片会翻转，揭示背面的更多信息：

```
<img id='a' src='einstein1.png' />
<img id='b' src='einstein2.png' />
<div id='c'><font size='5'><b>General Relativity</b></font>
<p align='justify'>General relativity is a theory of gravitation developed by Einstein in the years 1907-1915. The development of general relativity began with the equivalence principle, under which the states of accelerated motion and being at rest in a gravitational field (for example when standing on the surface of the Earth) are physically identical. The upshot of this is that free fall is inertial motion; an object in free fall is falling because that is how objects move when there is no force being exerted on them, instead of this being due to the force of gravity as is the case in classical mechanics.</p></div>
<script>
window.onload = function()
{
Hide('c')
width = GetWindowWidth()
Resize("c", width - 220, 260)
Show("c");
ids = Array("a", "b");
Resize(ids, ABS, width - 205, 5)
Resize(ids, 200, 264)
VisibilityToggle("b")
O("a").onmouseover = function() { Flip("a", "b", 1, 0, 250, 0) }
O("b").onmouseout = function() { Flip("b", "a", 1, 0, 250, 0) }
}
</script>
```

HTML 部分显示两张图片以及包含文章文本的 div。<script> 部分随后通过调用 Hide() 隐藏文本，因为它即将被调整大小；如果不这样做，Internet Explorer 浏览器在下一条命令中会返回错误的浏览器宽度，因为它会为可能需要滚动条做准备。调整文章文本大小后，会调用 Show() 插件将其再次显示，现在它的尺寸已缩小以适应当前窗口，Internet Explorer 不会尝试为滚动条留出空隙，以防万一需要它。

接下来，ids 数组被填充图片 ID，并传递给 Locate() 插件，以将它们放置在浏览器的右上角。还会调用 Resize() 插件，因为不幸的是，奇数宽度和高度有时会根据所使用的浏览器导致动画出现轻微的 1 像素扰动（与它们处理四舍五入的方式有关），因此确保传递给 Flip() 的对象的两个维度都是偶数是获得最佳效果的最简单方法。它还确保两张图片具有相同的尺寸，并能整齐地翻转。

接下来，在设置鼠标事件以调用 Flip() 之前，将第二个对象设置为不可见。必须这样做，因为两张图片相互叠加，可能具有不同的 zIndex 值，因此您必须通过使另一个不可见来确保正确的图片在前面。

在最后两行中，对象 'a' 的 onmouseover 事件附加到从对象 'a' 到 'b' 的翻转，而对象 'b' 的 onmouseout 事件附加到从对象 'b' 到 'a' 的翻转。

在任何翻转之前，对象 'a' 将是可见的，因此将鼠标悬停在其上将开始翻转。翻转完成后，对象 'b' 将可见，鼠标仍然悬停在其上（除非用户迅速将其移开），这就是为什么要将对象 'b' 的 onmouseout 事件附加的原因：这样当鼠标移开时，动画就会翻转回来。

## 对象以及图片

虽然图片能提供最佳的翻转效果，但您可以将任何类型的对象（例如 div 或表格等）传递给 Flip() 插件。这意味着，例如，您可以有一个电子邮件按钮，当鼠标悬停在其上时翻转过来，以显示一个用于输入电子邮件地址以订阅新闻通讯的小表单。如果您这样做，文本和对象会流入和流出对象，而不是像图片那样旋转，因此您会得到略有不同——但仍然有趣——的效果。

您还可以使用 Flip() 根据单选按钮的选择或链接的点击来交换 HTML 部分。别忘了，您可以水平或垂直翻转对象，甚至可以同时执行两者以创建缩小再放大的效果。尝试更改示例最后两行中的值，看看会得到什么不同的结果。

