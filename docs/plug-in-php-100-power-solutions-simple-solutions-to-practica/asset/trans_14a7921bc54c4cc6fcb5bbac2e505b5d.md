

{
    o[id].DF_Flag = false
    if (w) ResizeWidth( id, O(id).DF_OldW)
    if (h) ResizeHeight( id, O(id).DF_OldH)
    clearInterval(O(id).DF_ID)
    if (typeof CB == "FUNCTION") eval(CB)
}
}

## 插件 47 DeflateToggle()

如果使用此插件，您无需跟踪哪些对象已被或未被收缩，还能节省额外代码。在图 6-5 中，`Reflate()` 插件章节中的示例已更新为使用此插件。

### 关于插件

此插件在对象的收缩和展开状态之间切换。它接受以下参数：

- **id** 对象、对象 ID，或对象和/对象 ID 的数组
- **w** 如果为 true 或 1，对象的宽度将收缩或重新展开
- **h** 如果为 true 或 1，对象的高度将收缩或重新展开
- **msecs** 动画应耗费的毫秒数
- **interruptible** 如果为 true（或 1），此插件可被对同一对象的新调用中断；否则，如果为 false（或 0），则调用不可中断

![](img/faacab81da20861e0f8059a56e67dfa4_180_0.png)

图 6-5 图像会自动在展开和收缩状态之间切换。

### 变量、数组和函数

| j | 如果 id 是数组，用于对其建立索引的局部变量 |
|---|---|
| Deflated | id 的属性，如果 id 已收缩则为 true |
| Deflate() | 将对象收缩至 0 宽度和 0 高度的插件 |
| Reflate() | 将对象恢复至原始尺寸的插件 |

### 工作原理

此插件使用许多其他插件的标准递归技术来确定 id 是否为数组；如果是，则将数组的每个元素递归地传回同一函数以单独处理，如下所示：

```
if (id instanceof Array)
{
    for (var j = 0 ; j < id.length ; ++j)
        DeflateToggle(id[j], w, h, msecs, interruptible, CB)
    return
}
```

之后只有两条语句，第一条用于测试 id 的 Deflated 属性。如果为 true，则表示对象已被（或正在）收缩，因此会调用 Reflate() 插件。否则，对象是展开的（或正在重新展开），因此会调用 Deflate() 插件，如下所示：

```
if (O(id).Deflated)    Reflate(id, w, h, msecs, interruptible, CB)
else                  Deflate(id, w, h, msecs, interruptible, CB)
```

### 使用方法

您可以使用此插件来替代同时调用 Deflate() 和 Reflate() 两个插件，并免去跟踪其收缩/展开状态的麻烦。以下代码与 Reflate() 章节中的前一个示例类似，但更短，因为它使用 DeflateToggle() 而非同时使用 Deflate() 和 Reflate() 两个插件：

```
<span id='d'>Mouseover Me</span>

<img id='p1' src='photo1.jpg' />
<img id='p2' src='photo2.jpg' />
<img id='p3' src='photo3.jpg' />

<script>
window.onload = function()
{
    Locate('p1', ABS, 0, 30)
    Locate('p2', ABS, 160, 30)
    Locate('p3', ABS, 320, 30)
    Deflate('p2', 1, 0, 1, 1)

    O('d').onmouseover = toggle
    O('d').onmouseout = toggle
function toggle()
{
    DeflateToggle('p1', 1, 1, 2000, 1)
    DeflateToggle('p2', 1, 0, 2000, 1)
    DeflateToggle('p3', 0, 1, 2000, 1)
}
</script>
```

为了增加多样性，我在 Locate() 插件的调用之后添加了一个对 Deflate() 的调用，以便第二张图片一开始就是收缩状态。请注意，我为该调用传递了 1 毫秒的值（允许的最快速度），因此从实际效果来看，它是即时的。

尝试将鼠标移入移出“Mouseover Me”文本，观察图片如何随之切换其收缩/展开状态，并在光标移入移出时平滑地在各种动画类型之间切换。

要充分了解此插件能为您做什么，您可能希望将动画时长从 2000 毫秒更改为其他值，将 interruptible 参数更改为 0，通过更改 w 和 h 参数来改变动画类型，或在不同位置使用不同的图片。

> 提示 请记住，第二个和第三个参数（w 和 h，用于指定是否修改宽度和/或高度）必须对对象的所有收缩、展开和切换操作保持一致，才能正确地收缩和展开。例如，如果您仅收缩对象的宽度，然后尝试仅展开其高度，则不会发生任何情况，因为高度未被收缩。在这种情况下，只有对象的宽度可以被展开。

### 插件

```
function DeflateToggle(id, w, h, msecs, interruptible, CB)
{
    if (id instanceof Array)
    {
        for (var j = 0 ; j < id.length ; ++j)
            DeflateToggle(id[j], w, h, msecs, interruptible, CB)
        return
    }

    if (O(id).Deflated)  Reflate(id, w, h, msecs, interruptible, CB)
    else                 Deflate(id, w, h, msecs, interruptible, CB)
}
```

## DeflateBetween()

此插件提供与 FadeBetween() 插件类似的功能，不同之处在于它以三种不同的方式（高度、宽度或宽度和高度）调整一对对象的大小，而不仅仅是从一个淡入淡出到另一个。此插件适合创建专业的幻灯片效果，或用于交换内容。在图 6-6 中，两张图片已被

![](img/faacab81da20861e0f8059a56e67dfa4_183_0.png)

图 6-6 通过收缩一个对象并展开另一个对象来交换两个对象

相互叠加，当较大的图片收缩时，较小的图片会展开，很快就会和原始图片一样大，而当原始较小的图片达到该大小时，原始图片早已消失。

### 关于插件

此插件通过同时收缩一个对象并展开另一个对象来交换两个对象。它需要以下参数：

- **id1** 对象、对象 ID，或对象和/对象 ID 的数组
- **id2** 对象、对象 ID，或对象和/对象 ID 的数组
- **w** 如果为 true 或 1，对象的宽度将收缩或重新展开
- **h** 如果为 true 或 1，对象的高度将收缩或重新展开
- **msecs** 动画应耗费的毫秒数
- **interruptible** 如果为 true（或 1），此插件可被对同一对象的新调用中断；否则，如果为 false（或 0），则调用不可中断

### 变量、数组和函数

| Deflate() | 将对象收缩至零宽度和零高度的插件 |
|---|---|
| Reflate() | 将对象恢复至先前尺寸的插件 |

### 工作原理

此插件仅针对第一个对象调用一次 `Deflate()`，针对第二个对象调用一次 `Reflate()`。

### 使用方法

要使用此插件，您需要确保第二个对象已被收缩。理想情况下，您还应通过将每个对象的位置样式设置为‘absolute’或‘relative’来将其从 HTML 中的位置释放出来。您可能还会将对象相互叠加。

以下示例完成了所有这些操作，并包含一个 span，您可以将鼠标移至其上以启动交换：

```
<span id='d'>Mouseover Me</span>
<img id='p1' src='photo1.jpg' />
<img id='p2' src='photo2.jpg' />
<script>
window.onload = function()
{
Locate(Array('p1', 'p2'), ABS, 0, 30)
Deflate('p2', 1, 1, 1, 0)

O('d').onmouseover = swap1
O('d').onmouseout = swap2

function swap1()
{
DeflateBetween('p1', 'p2', 1, 1, 1000, 1)
}

function swap2()
{
DeflateBetween('p2', 'p1', 1, 1, 1000, 1)
}
}
</script>
```

HTML 部分创建了一个带有文本“Mouseover Me”的 span，并显示两张图片。所有三个项目都有唯一的 ID。

在 <script> 部分，两张图片都被设置了‘absolute’位置样式，并使用 Locate() 插件的调用定位在横向 0 像素、纵向 30 像素处。然后使用 Deflate() 插件在最短时间内（1 毫秒）对第二张图片进行收缩，这几乎是即时的。

最后，div 的 onmouseover 和 onmouseout 事件按顺序附加到 swap1() 和 swap2() 函数，这些函数调用 DeflateBetween() 插件以在图片 1 和图片 2 之间交替切换，或从图片 2 切换回图片 1。

过渡被分配了 1000 毫秒（即 1 秒）来完成。由于 interruptible 参数设置为 1，您可以将鼠标移入移出“Mouseover Me”文本，以即时在显示一张图片或另一张图片之间切换。

您可能希望尝试更改 w 和 h 参数，以查看可以实现的各种不同效果。

