

- gap 在每个对象之间留出的像素数
- msecs 每个对象滑入或滑出所需的毫秒数

## 变量、数组和函数

| 变量 | 描述 |
|---|---|
| len | 包含 ids 中对象数量的局部变量 |
| total | 包含所有对象汇合时所占总宽度或高度（包括间隙）的局部变量 |
| start | 包含第一个对象应放置位置沿边缘的位置的局部变量 |
| a | 包含每个对象宽度或高度的局部数组 |
| jump | 在定位对象时，包含每个对象及间隙累进宽度的局部变量 |
| j | 用于索引 a 数组以保存每个对象宽度或高度的局部变量 |
| TP & BM | 包含值 'top' 和 'bottom' 的全局变量 |
| W() | 用于返回对象宽度的插件 |
| H() | 用于返回对象高度的插件 |
| GetWindowWidth() | 用于返回浏览器宽度的插件 |
| GetWindowHeight() | 用于返回浏览器高度的插件 |
| HoverSlide() | 用于将对象从浏览器边缘滑入和滑出的插件 |

## 工作原理

这个插件首先要做的是给一些局部变量赋值，如下所示：

```
var len = ids.length
var total = gap * (len - 1)
var start = (offset[0] != '$') ? 0 : offset.substr(1) / 100
var a = []
var jump = 0
```

变量 len 被赋值为 ids 数组中的项目数，total 被赋值为所有间隙的像素宽度。接下来，start 被设置为 0，或者如果 offset 以字符 $ 开头，则设置为 offset / 100 的值。之后，如果 start 为 0，则将使用 offset 中的值以精确位置将对象对齐到所需位置。否则，start 包含起始点的百分比值。

之后，创建数组 a 以保存对象的宽度，并将 jump 初始化为 0；它将存储到目前为止的当前宽度和间隙，每当对象被分配位置时。

接下来，有两段代码，如果要在浏览器顶部或底部使用菜单，则执行第一段：

```
if (where == TP || where == BM)
{
    for (var j = 0 ; j < len ; j++)
    {
        a[j] = W(ids[j])
        total += a[j]
    }

    start = start ? (GetWindowWidth() - total) * start : offset * 1
}
```

第一行将 where 参数与 TP 和 BM（包含值 'top' 和 'bottom' 的全局变量）进行比较。如果 where 是这些值之一，菜单将水平布局，因此 for () 循环通过使用 W() 插件获取对象宽度，将所有对象宽度放入 a 数组中。变量 total 也会随之递增，因此当循环结束时，它将包含所有对象宽度和所有间隙宽度的总和（后者之前已赋值）。

然后，如果 start 不为零，它包含之前分配的百分比值，因此由 GetWindowWidth() 返回的浏览器宽度减去 total 中的值，再乘以 start（一个小于 1 的分数值），结果放入 start。该值表示从边缘开始的百分比偏移。但是，如果 start 为 0，则 offset 包含菜单应距离边缘的精确像素数。由于此值可能是字符串，因此乘以 1 将其转换为整数。然后将结果放入 start。

if () 语句的第二部分重复该过程，替换适用于屏幕左侧或右侧边缘的值，如下所示：

```
else
{
    for (var j = 0 ; j < len ; ++j)
    {
        a[j] = H(ids[j])
        total += a[j]
    }
}

start = start ? (GetWindowHeight() - total) * start : offset * 1
```

最后，另一个 for () 循环遍历 ids 数组，并为每个对象调用 HoverSlide() 插件，根据 start 的值加上 jump 中的值将它们全部放置在正确位置。最初，jump 为零，因此没有额外偏移，但随着每个对象被添加到菜单中，jump 会随之前对象的宽度和间隙大小递增，以便每个额外对象位于距前一个对象的正确距离处。

## 使用方法

要使用此插件，需要为每个滑动菜单部分创建一个对象。div 非常适合此任务。在每个 div 中填充所需的图片、链接和任何其他内容，并确保 div 的边缘是一个合适的标签，能让人们想要将鼠标悬停其上。现在你只需调用插件，如下所示：

```
HoverSlideMenu(ids, 'top', '$50', 20, 10, 200)
```

在此示例中，数组 ids 中的对象被传递给插件，指示它将菜单放置在浏览器顶部，沿边缘 50% 的位置（因此在中间），向浏览器内突出 20 像素，每个对象之间 10 像素间距，以及滑入和滑出时间为 200 毫秒。

以下是将此类菜单组放置在屏幕顶部的示例：

```
<div id='m1'>
&nbsp;&nbsp;&nbsp;&nbsp;<a>World News</a><br />
&nbsp;&nbsp;&nbsp;&nbsp;<a>Entertainment News</a><br />
&nbsp;&nbsp;&nbsp;&nbsp;<a>Tech News</a><br />
&nbsp;&nbsp;&nbsp;&nbsp;<a>Business News</a><br />
</center></font color='yellow'>NEWS</font></b></center></div>
<div id='m2'>
&nbsp;&nbsp;&nbsp;&nbsp;<a>Hurricane News</a><br />
&nbsp;&nbsp;&nbsp;&nbsp;<a>Long Term Forecast</a><br />
&nbsp;&nbsp;&nbsp;&nbsp;<a>National Weather</a><br />
&nbsp;&nbsp;&nbsp;&nbsp;<a>Local Weather</a><br />
</center></font color='yellow'>WEATHER</font></b></center></div>
<div id='m3'>
&nbsp;&nbsp;&nbsp;&nbsp;<a>Football News</a><br />
&nbsp;&nbsp;&nbsp;&nbsp;<a>Baseball News</a><br />
&nbsp;&nbsp;&nbsp;&nbsp;<a>Soccer News</a><br />
&nbsp;&nbsp;&nbsp;&nbsp;<a>Hockey News</a><br />
</center></b><font color='yellow'>SPORT</font></b></center></div>
<script>
window.onload = function()
{
    ids = Array('m1', 'm2', 'm3')
    Hide(ids)
    Resize(ids, 150, 100)
    Position(ids, FIX)
    S(ids, 'backgroundColor', 'red')
    S(ids, 'color', 'cyan')
    Show(ids)
    HoverSlideMenu(ids, 'top', '$50', 21, 10, 200)
}
</script>
```

此示例创建三个 div，并使用 `<u>` 标签在其中放置模拟链接——在实际应用中，你可能会在此处使用 `<a href=...` 标签。每个对象还被赋予唯一 ID。此外，`&raquo;` HTML 实体创成对向右指的括号。

然后，在 `<script>` 部分，`ids` 数组被填充对象名称，`Hide()` 插件使它们不可见，以便在创建菜单时能整齐显示——而且你不应该看到它们跳来跳去。这也有助于隐藏可能导致某些浏览器返回一个为潜在水平滚动条腾出空间的值的内容，从而确保一切居中正确。

在调整对象大小、设置样式位置并分配颜色后，可以使用 `Show()` 安全地再次显示对象。事实上，你 `must` 这样做，以便插件能够查找它们的尺寸。最后，调用 `HoverSlideMenu()` 插件，菜单将被显示。

注意：不需要给所有对象相同的尺寸——它们仍然会整齐排列，彼此之间由 gap 参数传递的值间隔。如果你希望所有菜单直接紧挨着对齐，也可以将 gap 指定为 0。另外，不要忘记，如果使用 'absolute' 样式位置，菜单会随页面滚动，但如果使用 'fixed'，它们将保持在你放置的位置，即使页面滚动也是如此。

## 插件

```
function HoverSlideMenu(ids, where, offset, showing, gap, msecs)
{
    var len    = ids.length
    var total  = gap * (len - 1)
    var start  = (offset[0] != '$') ? 0 : offset.substr(1) / 100
    var a      = []
    var jump   = 0

    if (where == TP || where == BM)
    {
        for (var j = 0 ; j < len ; ++j)
        {
            a[j]   = W(ids[j])
            total += a[j]
        }

        start = start ? (GetWindowWidth() - total) * start : offset * 1
    }
    else
    {
        for (var j = 0 ; j < len ; ++j)
        {
            a[j]   = H(ids[j])
            total += a[j]
        }

        start = start ? (GetWindowHeight() - total) * start : offset * 1
    }

    for (var j = 0 ; j < len ; ++j)
    {
        HoverSlide(ids[j], where, start + jump, showing, msecs)
        jump += a[j] + gap
    }
}
```

## PopDown()

使用此函数，可以使用多种不同的过渡效果从浏览器中移除对象。此插件特别适合菜单效果，如你将在本章的其他插件中看到。图 8-2 显示了来自资源网站 art.comworks.com 的四个头像。

