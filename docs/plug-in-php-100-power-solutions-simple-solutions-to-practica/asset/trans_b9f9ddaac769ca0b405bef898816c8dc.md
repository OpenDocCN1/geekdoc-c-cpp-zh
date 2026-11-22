

通过为 what 参数设置 'text' 或 'back' 来设置背景颜色；以毫秒为单位选择过渡持续时间；最后，决定希望过渡重复多少次。

下面是一个以两种不同方式使用该插件的示例。一种是不断在两种提供的颜色之间过渡来突出显示某些文本，另一种则响应 onmouseover 和 onmouseout 事件在两种颜色之间淡入淡出：

```
<center>
<b>
<font face='Verdana' size='6'>
<span id='t'>New - See our latest offers!</span><br />
<span id='m'>Mouseover Me!</span>
</font>
</b>
</center>
```

```
<script>
window.onload = function()
{
ColorFade('t', '#ffffffff', '#0000ff', 'text', 2000, 0)
ColorFade('t', '#ffff0000', '#ffff00', 'back', 2000, 0)

O('m').onmouseover = function() { fade('#000000', '#0088ff') }
O('m').onmouseout = function() { fade('#0088ff', '#000000') }

function fade(a, b)
{
ColorFade('m', a, b, 'text', 200, 1)
}
}
</script>
```

文本部分创建了 ID 为 't' 和 'm' 的两个 span。在 <script> 部分，前两条命令将 't' 的背景色和文本色设置为在黄色（'#ffff00'）和蓝色（'#0000ff'）之间过渡。因为传递了数字参数 0，过渡将无限次继续。

在此之后，'m' span 的 onmouseover 和 onmouseout 事件被附加到一个名为 fade() 的小函数上，该函数以数字参数 1 调用 ColorFade()，因此每次过渡只发生一次。这意味着当鼠标移入时，颜色会淡入淡出为浅蓝色（'#0000ff'），当鼠标移开时，它会淡回黑色（'#000000'）。

将鼠标移到第二个 span 上，即可查看可为链接和其他元素实现的平滑淡入淡出鼠标悬停效果。

> 注意 奇数次过渡会将对象颜色从第一种颜色更改为第二种颜色，而偶数次过渡会将其更改回来。这意味着数字参数值为 1、3、5 等等时，会保留第二种颜色显示；而 2、4、6 等等时，所有过渡结束后会恢复第一种颜色。

## 插件

```
function ColorFade(id, color1, color2, what, msecs, number, interruptible)
{
    if (id instanceof Array)
    {
        for (var j = 0 ; j < id.length ; ++j)
            ColorFade(id[j], color1, color2, what, msecs, number)
        return
    }

    if (O(id)['CF_Flag' + what])
    {
        if (O(id)['CF_Int' + what]) return
        else clearInterval(O(id)['CF_ID' + what])
    }
    else O(id)['CF_Flag' + what] = true

    if (color1[0] == '#') color1 = color1.substr(1)
    if (color2[0] == '#') color2 = color2.substr(1)

    var step = Math.round(msecs / INTERVAL)
    var index = 0
    var count = 0
    var direc = 1
    var cols = []
    var steps = []

    for (var j = 0 ; j < 3 ; ++j)
    {
        var tmp = HexDec(color2.substr(j * 2, 2))
        cols[j] = HexDec(color1.substr(j * 2, 2))
        steps[j] = (tmp - cols[j]) / step
    }

    if (what == 'text') var prop = 'color'
    else var prop = 'backgroundColor'

    O(id)['CF_Int' + what] = interruptible
    O(id)['CF_ID' + what] = setInterval(DoColorFade, INTERVAL)
}
function DoColorFade()
{
    var temp = '#'
    for (var j = 0 ; j < 3 ; ++j)
        temp += DecHex(ZeroToFF(cols[j] + index * steps[j]))
    S(id)[prop] = temp
    if ((index += direc) > step || index < 0)
    {
        direc = -direc
if (++count == number)
{
    O(id)['CF_Flag' + what] = false
    clearInterval(O(id)['CF_ID' + what])
}

function ZeroToFF(num)
{
    return Math.round(Math.min(255, Math.max(0, num)))
}

}
```

## FlyIn()

使用此插件，您可以让文本（或任何对象）从您选择的任何位置以所需速度飞入文档中的其位置。图 9-6 显示了一个包含五个项目的列表，它们设置为从浏览器底部飞入，在五秒钟内每秒一个。

### 关于插件

此插件在您指定的时间内将对象飞入其最终位置。它需要以下参数：

- id 一个对象、对象 ID 或对象和/或对象 ID 的数组
- x 如果指定，动画应开始的相对水平偏移量——可以是正值或负值
- y 如果指定，动画应开始的相对垂直偏移量——可以是正值或负值
- msecs 动画应花费的毫秒数

![](img/faacab81da20861e0f8059a56e67dfa4_308_0.png)

图 9-6 与其让对象保持静止，不如在开始时让它们飞入？

### 变量、数组和函数

| j | 如果 id 是数组，用于遍历 id 的局部变量 |
|---|---|
| tox, toy | 包含 id 原始（以及最终）位置的局部变量 |
| fromx, fromy | 包含 id 用于动画的起始位置的局部变量 |
| xstep, ystep | 包含每帧移动 id 的量的局部变量 |
| count | 用于计算动画帧数的局部变量 |
| ABS | 值为 'absolute' 的全局变量 |
| FI_Flag | id 的属性，如果该对象上已有飞入正在进行，则为 true |
| setInterval() | 用于启动重复中断的函数 |
| clearInterval() | 用于结束重复中断的函数 |
| DoFlyIn() | 用于执行动画的子函数 |
| Position() | 用于设置对象样式 position 属性的插件 |
| GoTo | 用于将对象移动到新位置的插件 |

### 工作原理

此插件首先使用 j 遍历 id（如果它是数组），并递归调用自身来单独处理每个元素：

```
if (id instanceof Array)
{
    for (var j = 0 ; j < id.length ; ++j)
        FlyIn(id[j], x, y, msecs)
    return
}
```

接下来，检查 id 的 FI_Flag 属性。如果为 true，表示对象上已有飞入正在进行，因此返回。否则，将该属性设置为 true 以指示 id 上正在运行飞入，如下所示：

```
if (O(id).FI_Flag) return
else O(id).FI_Flag = true
```

之后，将 DoFlyIn() 子函数将使用的各种局部变量设置如下：

```
var tox = X(id)
var toy = Y(id)
var fromx = tox + x
var fromy = toy + y
var xstep = x / (msecs / INTERVAL)
var ystep = y / (msecs / INTERVAL)
var count = 0
```

变量 tox 和 toy 保存对象的当前位置，作为飞入目标位置的记录。然后将动画的起始位置放入 fromx 和 fromy，每帧每个维度的步长值存储在 xstep 和 ystep 中，并初始化计数器 count。

最后，在设置部分，id 对象从 HTML 中释放，并使用全局变量 ABS 将其样式 position 属性设置为 'absolute'。这使其可以在文档中移动到任何位置。接下来，调用 setInterval() 函数，每隔 INTERVAL 毫秒向 DoFlyIn() 子函数发送重复中断。调用函数的结果保存在 iid 中，以便在稍后调用 clearInterval() 时使用：

```
Position(id, ABS)
var iid = setInterval(DoFlyIn, INTERVAL)
```

### DoFlyIn() 子函数

此函数仅使用 GoTo() 插件将 id 移动到动画中的每个位置，如下所示：

```
GoTo(id, fromx - xstep * count, fromy - ystep * count)
```

然后，一个 if() 语句检查 count 是否大于或等于 msecs / INTERVAL。如果是，飞入已完成并执行以下代码，但无论是否等于该值，在测试后都会递增 count，如下所示：

```
if (count++ >= msecs / INTERVAL)
{
```

如果飞入已完成，则将 id 的 FI_Flag 属性设置为 false 以指示这一点，并调用 GoTo() 以确保 id 放置在完全正确的位置（因为 xstep 和 ystep 通常是浮点值，使用它们计算的最终值可能会相差一两个像素）。然后通过调用 clearInterval() 停止重复中断，如下所示：

```
O(id).FI_Flag = false
GoTo(id, tox, toy)
clearInterval(iid)
```

然后函数返回，如果飞入尚未完成，它将在 INTERVAL 毫秒后再次被调用，以此类推，直到动画完成。

### 如何使用

要使用此插件，请传递一个对象，并在接下来的两个参数中提供相对水平和垂直坐标，以指定希望对象从哪里飞入。您还必须告诉插件动画应花费多少毫秒。

