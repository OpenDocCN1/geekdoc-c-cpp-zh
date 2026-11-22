

## DoBillboard() 子函数

该函数首先将 id 的 BB_Flag 属性设置为 true，以指示广告牌正在运行：

```
O(id).BB_Flag = true
```

然后它检查 id 的 BB_Stop 属性，以查看是否可以继续或应该停止：

```
if ( O(id).BB_Stop )
{
    O(id).BB_Flag = false
    clearTimeout( O(id).BB_ID )
    return
}
```

如果 BB_Stop 为 true，则表示已请求停止过渡，因此函数将把 BB_Flag 重置为 false，停止任何待处理的超时，然后返回。除非再次调用插件，否则不会再对其发生中断——此时过渡将从中断处继续。这允许你，例如，在鼠标经过对象时暂停过渡，并在鼠标离开时恢复。

否则，函数继续运行，接下来发生的事情是当前显示的对象将淡出：

```
else FadeOut( objects[ O(id).BB_Index ], msecs, 0 )
```

然后，如果参数 random 为 true（或 1），则应随机选择要显示的后续对象，这是通过以下代码完成的：

```
var rand = O(id).BB_Index
while ( rand == O(id).BB_Index )
    rand = Math.floor( Math.random() * len )
O(id).BB_Index = rand
```

这里 rand 被赋予 O( id ).BB_Index 属性的值，该属性指向当前显示的对象。然后 while() 语句反复选择随机数，将它们放在变量 rand 中，直到它与 O( id ).BB_Index 不同。这确保了广告牌中显示的下一个对象不会与当前对象相同。

一旦找到一个值，它就被放入 O( id ).BB_Index。否则，如果 random 不是 true，则对象按顺序显示，并且 O( id ).BB_Index 递增。如果它大于 objects 数组中的项目数，则将其重置为 0（使用 % 运算符）：

```
else O(id).BB_Index = ++O(id).BB_Index % len
```

此时，O( id ).BB_Index 表示要显示的下一个对象，因此调用 FadeIn() 插件将其淡入：

```
FadeIn( objects[ O(id).BB_Index ], msecs, 0 )
```

最后，取消当前任何待处理的中断，并设置另一个中断，在 msecs + wait 毫秒后再次调用子函数，为淡入淡出过渡和等待期间留出足够时间：

```
clearTimeout(O(id).BB_ID)
O(id).BB_ID = setTimeout(DoBillboard, msecs + wait)
```

## 如何使用

要使用此插件，你需要先准备一个包含对象来容纳广告牌中将轮换的所有项目。然后将子对象放在其中，即可从 JavaScript 调用插件。

以下示例结合了插件 67 RollOver() 中使用的 div，以及一个相同尺寸的新图片：

```
<div id='billb' style='display:none'>

<div id='b1'><img id='p1' src='palace.png' align='left' style=
'padding-right:10px'>For sale: 600 room, 300 year old central London
house, located close to all the amenities, right in the heart of
Westminster city.</div>

<div id='b2'><img id='p2' src='plan.png' align='right' style=
'padding-left:10px'>829,818 sq ft: Historical setting, famous
residents, exquisitely decorated throughout. Phone 555 1234 for more
details.</div>

<img id='b3' src='london.png' />
</div>

<script>
window.onload = function()
{
S('billb').border = 'solid 1px'
Resize('billb', 320, 100)
objects = Array('b1', 'b2', 'b3')
Resize(objects, 320, 100)
S('objects').backgroundColor = '#ffffff'
Show('billb')
Billboard('billb', objects, 1, 500, 3000)

O('billb').onmouseover = pause
O('billb').onmouseout = resume

function pause()
{
 Billboard('billb', '', '', '', 'stop')
}

function resume()
{
Billboard('billb', objects, 1, 500, 3000)
}
</script>
```

我这样布局 HTML，以便你可以清楚地看到主包含对象（ID 为 'billb'）中的三个子对象，其 style display 属性设置为 'hidden'，以便不显示子对象。

在 `<script>` 部分，包含对象被赋予一个实心 1 像素边框（虽然不是必须的，但可以改善外观），并将其大小调整为 320 x 100 像素。然后子对象也调整为这些尺寸，使所有元素相同，然后调用 `Show()` 以重新启用容器 div 的显示，接着调用 `Billboard()` 插件以启动。

接下来，'billb' 的 onmouseover 和 onmouseout 事件分别附加到函数 `pause()` 和 `resume()`。`pause()` 函数只需传递 'billb' 的参数名来引用容器对象，并在 `wait` 参数中传递值 'stop'。在此示例中，所有其他参数都将被忽略，因此已设置为空字符串。然而，`resume()` 函数应与最初启动广告牌的调用相同。

当你将鼠标移到广告牌上时，它将停止旋转，但当你移开鼠标时，它将恢复。当然，此示例中的对象未链接到任何内容，但你可能会将此插件用于广告并使其可点击；你甚至可以在对象中包含表单。

> **注意** 要将所有子对象放在同一位置，它们必须在浏览器中一开始就上下排列。对于 div，情况本身就是如此，但 span 和图像可能需要在其后放置一个 `<br />` 标签以确保正确定位。然后 `Billboard()` 插件减去所有先前对象的高度，以将每个连续对象放置在第一个之上。如果你忘记这样排列它们，一些对象可能无法正确显示，甚至根本无法显示。

## 插件

```
function Billboard(id, objects, random, msecs, wait)
{
var len = objects.length
if (O(id).BB_Ready)
{
var h = 0
O(id).BB_Index = 0
O(id).BB_Ready = true
FadeOut(objects.slice(1), 1, 0)
for (j = 1 ; j < len ; ++j)
{
h -= H(objects[j-1])
Locate(O(objects[j]), REL, 0, h)
}
}

O(id).BB_Stop = (wait == 'stop') ? true : false
if (O(id).BB_Stop && O(id).BB_Flag)
    O(id).BB_ID = setTimeout(DoBillboard, msecs + wait)

function DoBillboard()
{
    O(id).BB_Flag = true

    if (O(id).BB_Stop)
    {
        O(id).BB_Flag = false
        clearTimeout(O(id).BB_ID)
        return
    }
    else FadeOut( objects[O(id).BB_Index ], msecs, 0)

    if (random)
    {
        var rand = O(id).BB_Index
        while (rand == O(id).BB_Index )
            rand = Math.floor(Math.random() * len)
        O(id).BB_Index = rand
    }
    else O(id).BB_Index = ++O(id).BB_Index % len

    FadeIn( objects[O(id).BB_Index ], msecs, 0)
    O(id).BB_ID = setTimeout(DoBillboard, msecs + wait)
}
```

## 80 GoogleChart()

在众多其他产品中，Google 提供了一个用于创建和显示图表的出色程序。但是，要充分利用它，你需要设置许多选项并阅读大量文档。此插件将该服务的主要功能提炼为一组你可以传递给它的基本参数，使该服务非常易于使用。图 10-4 显示了使用该插件显示 3D 饼图。

### 关于插件

此插件接受一个容器（如 div 或 span），并将从 Google Charts 服务获取的图像插入其中。它需要以下参数：

- id 一个对象或对象 ID——这不能是一个数组
- title 图表标题
- tcolor 标题颜色

图 10-4 此插件使从数据集合创建图表变得容易。

![](img/faacab81da20861e0f8059a56e67dfa4_336_0.png)

- tsize 标题字体大小
- type 图表类型，可以是 'line'、'vbar'、'hbar'、'gometer'、'pie'、'pie3d'、'venn' 或 'radar' 之一——有关更多详细信息，请参见表 10-1（有关一些示例图表类型，请参见图 10-5）
- bwidth 如果图表是条形图，则为条形宽度
- labels 数据标签字符串，由 | 字符分隔
- legends 数据图例字符串，由 | 字符分隔
- colors 颜色字符串，每个数据项一个颜色，采用六位十六进制值，由逗号分隔
- bgfill 背景填充颜色，作为六位十六进制字符串
- data 数据，作为数值字符串，由逗号分隔

表 10-1 `type` 参数支持的值及其创建的图表

| 类型值 | 图表类型 |
| :--- | :--- |
| 'line' | 标准折线图 |
| 'vbar' | 垂直条形图 |
| 'hbar' | 水平条形图 |
| 'gometer' | Google Go 表 |
| 'pie' | 标准饼图 |
| 'pie3d' | 3D 饼图 |
| 'venn' | 文氏图 |
| 'radar' | 雷达图 |

