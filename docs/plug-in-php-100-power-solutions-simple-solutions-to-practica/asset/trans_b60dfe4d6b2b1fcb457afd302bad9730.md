

<img id='15' src='15.gif' /><br clear='all' />
<img id='16' src='16.gif' />
</span>

注意，我添加的全是一些 `<br clear='all' />` 语句，以确保元素上下排列。现在，你可以在 `<script>` 部分将 `where` 参数改为 `'left'` 或 `'right'`，以便将停靠栏附加到左侧或右侧边缘。

> 提示 你可以为包围的 span 应用背景或渐变，以获得更好的效果。

## 插件

```
function DockBar(id, items, where, increase, msecs)
{
    Position(id, FIX)

    for (var j = 0 ; j < items.length ; ++j)
    {
        if (where == TP || where == BM)
            S(items[j]).verticalAlign = where
        else
            O(items[j]).align = where

        var oldw = W(items[j])
        var oldh = H(items[j])

        S(items[j]).cursor = 'pointer'
        O(items[j]).DB_Parent = id
        O(items[j]).DB_Where = where
        O(items[j]).DB_OldW = oldw
        O(items[j]).DB_OldH = oldh
        O(items[j]).DB_NewW = Math.round(oldw + oldw * increase / 100)
        O(items[j]).DB_NewH = Math.round(oldh + oldh * increase / 100)

        O(items[j]).onmouseover = DockUp
        O(items[j]).onmouseout = DockDown
    }

    GoToEdge(id, where, 50)
}

function DockUp()
{
    Zoom(this, 1, 1, O(this).DB_OldW, O(this).DB_OldH,
        O(this).DB_NewW, O(this).DB_NewH, msecs, 0, 1)
}

function DockDown()
{
    Zoom(this, 1, 1, O(this).DB_NewW, O(this).DB_NewH,
        O(this).DB_OldW, O(this).DB_OldH, msecs, 0, 1)
}
```

### RollOver()

你几乎肯定见过并使用过鼠标悬停时会变化的翻转图片，但有没有想过让翻转对象也做同样的事情？这个插件正是为此而设。使用它，翻转对象可以包含 HTML、图片以及你喜欢的任何内容，因此比简单的图片翻转功能强大得多。

图 8-9 展示了一个分类广告网站上的广告。当你将鼠标悬停在广告上时，它会翻转以显示图 8-10 中的新详细信息。

### 关于插件

此插件接受两个对象，可以是图片、div 或包含 HTML 和/或图片的 span。它会创建一个翻转效果，使得当鼠标移过第一个对象时显示第二个对象。它需要以下参数：

- **ro1** 一个对象、对象 ID，或对象及/或对象 ID 的数组——如果是数组，则 ro2 也必须是包含相同元素数量的数组
- **ro2** 一个对象、对象 ID，或对象及/或对象 ID 的数组——仅当 ro1 是数组时，此项才应为数组

### 变量、数组和函数

| 变量/函数 | 描述 |
|---|---|
| a | 包含 ro1 和 ro2 中对象的局部数组 |
| w, h | 包含对象宽度和高度的局部变量 |
| x, y | 包含对象左上角坐标的局部变量 |
| iid | 包含调用 setInterval() 结果的局部变量，稍后用于调用 clearInterval() |
| MOUSE_X, MOUSE_Y | 包含鼠标指针当前水平和垂直位置的全局变量 |
| Hide() | 用于隐藏对象的插件 |
| HideToggle() | 用于切换对象隐藏/显示状态的插件 |
| Locate() | 用于将对象移动到另一位置并为其分配样式 position 属性（如 'relative' 或 'absolute'）等的插件 |
| onmouseover | ro1 的事件，用于调用 DoRoll() 子函数 |
| DoRoll() | 用于从 ro1 执行翻转到 ro2，然后设置重复中断以调用 RollCheck() 子函数，查看鼠标是否已移开的子函数 |
| RollCheck() | 子子函数，被调用时每隔 INTERVAL 毫秒返回一次，除非鼠标已移开 ro2，在这种情况下对象会再次翻转回来 |

### 工作原理

此插件支持数组和单个对象，在所有插件中几乎是独一无二的，因为如果第一个参数是数组，则第二个参数也必须是数组。

图 8-9
此“出售”分类广告已附加了翻转效果。

![](img/faacab81da20861e0f8059a56e67dfa4_272_0.png)

通常，如果第一个参数是数组，第二个参数（单个对象）会被分配给数组的所有元素，但此插件要求要么是两个单个对象，要么是两个数组。在前一种情况下，第一个对象会与第二个对象进行翻转。在后一种情况下，第一个数组的每个元素都会与第二个数组中对应的元素进行翻转。代码的前几行用于递归地将两个数组的元素作为单个项传回同一函数，以便作为单个项进行处理（没有错误检查，因此请确保传入两个匹配的数组或两个对象）：

```
if (r1 instanceof Array)
{
    for (var j = 0 ; j < r1.length ; ++j)
        RollOver(r1[j], r2[j])
    return
}
```

接下来，将元素 r1 和 r2 赋值给局部数组 a，以便后续函数更容易访问它们。然后，将对象的宽度、高度以及水平和垂直位置保存在局部变量 w、h、x 和 y 中，如下所示：

```
var a = Array(r1, r2)
var w = W(r1) + 1
var h = H(r1) + 1
var x = X(r1)
var y = Y(r1)
```

图 8-10
当鼠标移过时，显示第二个对象。

![](img/faacab81da20861e0f8059a56e67dfa4_272_1.png)

宽度和高度各加了一个像素，以解决某些浏览器中边界处可能出现异常的问题，否则这可能导致翻转效果快速循环。

主设置部分的最后三行隐藏 r2，使只有 r1 可见，然后将 r1 和 r2 都定位到其包围对象相对的 0,0 偏移处，使它们重叠在一起。最后，一个 onmouseover 事件将 DoRoll() 子函数附加到 r1 的 onmouseover 事件，如下所示：

```
Hide(r2)
Locate(a, REL, 0, 0)
O(r1).onmouseover = DoRoll
```

### DoRoll() 子函数

此函数交换两个对象的可见性属性，使 r2 可见且 r1 隐藏。然后，它设置一个重复中断，每隔 INTERVAL 毫秒调用一次 RollCheck() 子子函数，如下所示：

```
HideToggle(a)
var iid = setInterval(RollCheck, INTERVAL)
```

局部变量 iid 被赋予 setInterval() 返回的值，稍后将由 clearInterval() 用于取消重复中断。

### RollCheck() 子函数

此函数仅检查鼠标是否已移出对象所占据的区域。如果是，它会将两个对象交换回来，使 r1 可见且 r2 再次隐藏。然后，它通过调用 clearInterval() 取消重复中断，如下所示：

```
if (MOUSE_X < x || MOUSE_X > x + w ||
    MOUSE_Y < y || MOUSE_Y > y + h)
{
    HideToggle(a)
    clearInterval(iid)
}
```

### 为什么不使用 onmouseout 而使用 RollCheck()？

尽管我很想使用 onmouseout 来代替 RollCheck()，但对于包含许多不同项目的对象来说，这样做是不可能的，因为在这些项目之间移动鼠标光标通常会触发不需要的 onmouseout 事件。因此，最简单且 100% 可靠的解决方案是检查鼠标是否已移出区域，然后调用原本应附加到 onmouseout 事件的代码。

### 如何使用

要使用此插件，你需要准备两个宽度和高度相同的对象。然后可以将它们作为参数传入。或者，如果你愿意，可以创建几组匹配的配对用作翻转效果，并将两个数组传递给插件。如果你需要创建许多组，这样可以节省重复调用插件的次数。

下面是一个示例，使用两个单个对象为分类广告创建翻转效果：

```
<div id="r1">
<img id="p1" src="palace.png" align="left">
For sale: 6-room, 300-year-old central London house, located
close to all the amenities, right in the heart of Westminster city.</div>
```

```
<div id="r2">
<img id="p2" src="plan.png" align="right">
829,818 sq ft: Historical setting, famous residents, exquisitely
decorated throughout. Phone 555 1234 for more details.</div>
```

```
<script>
window.onload = function()
{
rolls = Array('r1', 'r2')
S(rolls).border('1', 'solid 1px')
Resize(rolls, 320, 100)
S('p1').paddingRight = Px(10)
S('p2').paddingLeft = Px(10)
RollOver('r1', 'r2')
}
</script>
```

HTML 部分创建两个 div，并在每个 div 中放置一些文本和一张图片。然后，<script> 部分创建数组 rolls，为每个对象添加边框，并将它们都调整为 320×100 像素。

对 S() 插件的几次调用在图片周围设置了一些内边距，以便文本不会紧贴图片对齐，然后调用 RollOver() 插件将两个对象合并为一个翻转效果。

### 插件

```
function RollOver(r1, r2)
{
if (r1 instanceof Array)
{
for (var j = 0 ; j < r1.length ; ++j)
RollOver(r1[j], r2[j])
return
}
```

```
var a = Array(r1, r2)
var w = W(r1) + 1
var h = H(r1) + 1
var x = X(r1)
var y = Y(r1)
Hide(r2)
Locate(a, REL, 0, 0)
O(r1).onmouseover = DoRoll
```

```
function DoRoll()
{
```

