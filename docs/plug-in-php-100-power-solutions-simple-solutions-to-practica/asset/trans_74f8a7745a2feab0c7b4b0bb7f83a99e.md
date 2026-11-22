

这是一个示例，将一些列表元素从浏览器底部飞入，每个元素在其上方元素之后一秒到达目的地：

```
<b>How to become a millionaire...</b>
<li><span id="a">Win the lottery...</span></li>
<li><span id="b">Inherit the money...</span></li>
<li><span id="c">Marry a millionaire...</span></li>
<li><span id="d">Become a movie or pop star...</span></li>
<li><span id="e">Invest $130/month in stocks for 40 years!</span></li>
</ul>
<script>
window.onload = function()
{
 h = GetWindowHeight()
 FlyIn('a', 0, h, 1000)
 FlyIn('b', 0, h, 2000)
 FlyIn('c', 0, h, 3000)
 FlyIn('d', 0, h, 4000)
 FlyIn('e', 0, h, 5000)
}
</script>
```

如果你在好奇，从统计学上看，过去几十年股市的年平均回报率为11%。并且，根据任何复利计算器，每月投资130美元，持续40年，年平均利率为11%，税前及费用前的总回报额将达到1,007,490.02美元。

当然，通货膨胀会侵蚀该金额，大约每十年使其实际价值减半，因此以当今货币计算的最终金额可能更接近250,000美元（税前及费用前）。尽管如此，总共仅投资了62,400美元，这个结果也不算差。顺便说一句，我不是投资顾问，这也不构成任何投资建议。

但我扯远了，回到示例的HTML部分。这段HTML创建了一个简单列表，并将其元素放置在span中。然后<script>部分将浏览器高度放入变量h中，并使用不同的对象ID、刚低于屏幕底部的起始位置以及1到5秒的动画周期，对FlyIn()进行了五次调用。

你也可以同样轻松地从浏览器顶部飞入元素，只需指定约-20的y值；或者从左侧或右侧边缘飞入，从左侧飞入时x参数使用-W('object') - 50，从右侧飞入时x参数使用GetWindowHeight()。事实上，你可以指定任何喜欢的相对x和y坐标，使对象可以以任何角度飞入。

提示 由于对象必须被赋予'absolute'的style position属性才能移动，如果你没有将对象（或一组对象）封装在带有设定尺寸的合适容器（如div或span）中，HTML的其他元素可能会移动自身来填充对象（或对象）先前占据的空间。表格也是你将要飞入的对象的良好占位符。

## 插件

```
function FlyIn(id, x, y, msecs)
{
    if (id instanceof Array)
    {
        for (var j = 0 ; j < id.length ; ++j)
            FlyIn(id[j], x, y, msecs)
        return
    }

    if (O(id).PI_Flag) return
    else O(id).PI_Flag = true

    var tox = X(id)
    var toy = Y(id)
    var fromx = tox + x
    var fromy = toy + y
    var xstep = x / (msecs / INTERVAL)
    var ystep = y / (msecs / INTERVAL)
    var count = 0

    Position(id, ABS)
    var iid = setInterval(DoFlyIn, INTERVAL)

    function DoFlyIn()
    {
        GoTo(id, fromx - xstep * count, fromy - ystep * count)

        if (count++ >= msecs / INTERVAL)
        {
            O(id).PI_Flag = false
            GoTo(id, tox, toy)
            clearInterval(iid)
        }
    }
}
```

## TextRipple()

该插件为文本提供有趣的涟漪效果，通过改变相邻字符的大小来产生从字符串开头到结尾的波浪。图9-7显示了前一个插件FlyIn()的列表元素，但这里它们的onmouseover事件附加到了此插件上。

### 关于插件

该插件对对象中包含的文本从开头到结尾执行波浪或涟漪效果。它需要以下参数：

- **id** 一个对象、对象ID，或对象和/或对象ID的数组
- **number** 重复涟漪的次数——如果number为0，则为无限次
- **msecs** 涟漪应耗费的毫秒数

![](img/faacab81da20861e0f8059a56e67dfa4_313_0.png)

### 变量、数组和函数

| 变量/属性 | 描述 |
|---|---|
| j | 如果id是数组，用于遍历id的局部变量 |
| html | 包含id的HTML内容的局部变量 |
| len | 包含html长度的局部变量 |
| freq | 包含每次调用DoTextRipple()之间时间的局部变量（以毫秒为单位，使得涟漪完成需要msecs毫秒） |
| ctrl1, ctrl2 | 分别用于计算涟漪中每个字符和每次动画重复的局部变量 |
| iid | 包含调用setInterval()结果的局部变量，以便在以后调用clearInterval()时使用 |
| temp | 保存动画每个步骤HTML的局部变量 |
| innerHTML | 包含id的HTML的属性 |
| innerText | 非Firefox浏览器中id包含其文本内容的属性 |
| textContent | Firefox浏览器中id包含其文本内容的属性 |
| TR_Flag | id的属性，当对象上正在进行涟漪时为true |

| 函数 | 描述 |
|---|---|
| Html() | 返回对象HTML内容的插件 |
| InsVars() | 将值插入字符串的插件 |
| DoTextRipple() | 执行动画的子函数 |
| setInterval() | 设置重复中断的函数 |
| clearInterval() | 停止重复中断的函数 |
| substr() | 返回子字符串的函数 |

### 工作原理

该插件首先使用`j`遍历`id`（如果它是数组），并递归调用自身来单独处理每个元素：

```
if (id instanceof Array)
{
    for (var j = 0 ; j < id.length ; ++j)
        TextRipple(id[j], number, msecs)
    return
}
```

接下来，检查`id`的`TR_Flag`属性。如果为true，表示对象上已有涟漪正在进行，则直接返回。否则，将该属性设置为`true`，以指示`id`上正在运行涟漪，如下所示：

```
if (O(id).TR_Flag) return
else O(id).TR_Flag = true
```

之后，局部变量`html`被赋予`id`的HTML内容副本；`len`被设置为其长度；`freq`被赋予每次调用`DoTextRipple()`之间的毫秒数，使得涟漪耗时`msecs`毫秒；初始化两个计数器`ctrl1`和`ctrl2`；并调用`setInterval()`来每隔`freq`毫秒向`DoTextRipple()`子函数设置重复中断，如下所示：

```
var html = Html(id)
var len = html.length
var freq = msecs / len
var ctrl1 = 0
var ctrl2 = 0
var iid = setInterval(DoTextRipple, freq)
```

变量`iid`被赋予`setInterval()`返回的值，这将在以后调用`clearInterval()`时使用。

### DoTextRipple()子函数

该函数首先将`temp`赋予`html`的左侧部分（在任何字体大小更改之前），`ctrl1`索引将要操作字体的位置：

```
var temp = html.substr(0, ctrl1)
```

接下来，在for()循环中处理html中将要更改字体大小的每个字符，使得组中外侧字符最小，紧邻其内侧的字符较大，而最大的字符位于中心，如下所示：

```
for (var j = 0 ; j < 7 ; ++j)
    temp += InsVars("%font size='#1'>#2</font>",
        4 - Math.abs(j - 3), html.substr(ctrl1 + j, 1))
```

决定这一点的是4 - Math.abs(j - 3)，对于j的0到6值，它给出以下字体大小值（因为Math.abs()函数将所有负数变为正数）：1, 2, 3, 4, 3, 2, 1。

一旦所有字体大小都已计算并使用InsVars()插件将值插入包含<font size= ... >语句的字符串中并存储在temp中，则将id的innerHTML属性赋为此字符串，以显示它，以及html剩余未更改的部分：

```
Html(id, temp + html.substr(ctrl1 + j))
```

然后一个if()语句递增ctrl1并检查它是否等于len的值。如果是，动画已完成，并执行以下代码：

```
if (++ctrl1 == len)
{
```

如果涟漪已完成，则重置ctrl1，并用另一个if()语句检查是否还有剩余的中断重复，如下所示：

```
ctrl1 = 0
```

```
if (++ctrl2 == number)
{
    if (O[id].innerText)
        O[id].innerText = html
    else
        O[id].textContent = html

    O[id].TR_Flag = false
    clearInterval(iid)
}
```

如果重复已完成，则将html中的值作为文本（而非HTML）保存回id（否则，浏览器会添加不需要的额外HTML标签——仅在更改字体大小时才将HTML保存到属性中）。

接下来，将id的TR_Flag属性设置为false，以指示所有涟漪均已完成，并调用clearInterval()函数以停止对子函数的任何未来调用，传递先前存储在iid中的值。

然后函数返回，但如果还有待显示的动画帧，将在freq毫秒后再次调用。

### 如何使用

要使用此动画，传递一个对象，例如仅包含文本且没有HTML标记或其他标签的div或span；告诉它重复涟漪的次数；并给出动画应耗费的毫秒数。

