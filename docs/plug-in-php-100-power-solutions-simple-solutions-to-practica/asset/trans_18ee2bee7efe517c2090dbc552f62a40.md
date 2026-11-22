

## 变量、数组和函数

| j | 如果 id 是数组，用于索引 id 的局部变量 |
|---|---|
| ZO_Flag | id 的属性，如果正在对 id 进行缩放，则包含 true |
| ZO_Int | id 的属性，如果缩放可中断，则包含 true |
| ZO_OldW | 包含 id 之前宽度的属性 |
| ZO_OldH | 包含 id 之前高度的属性 |
| Zoomdown | id 的属性，如果已被缩小，则包含 true |
| Zoom() | 用于将对象从一种大小缩放到另一种大小的插件 |

### 工作原理

这个插件首先使用熟悉的代码，如果 `id` 是数组则遍历它，并递归调用自身以分别处理每个元素，如下所示：

```
if (id instanceof Array)
{
    for (var j = 0 ; j < id.length ; ++j)
        ZoomDown(id[j], w, h, msecs, pad, interruptible, CB)
    return
}
```

接下来，插件检查 `id` 上是否已有缩放正在进行，如果是，则检查该缩放是否可中断，如下所示：

```
if (O(id).ZO_Flag && O(id).ZO_Int) return
```

如果存在正在进行的缩放（由 `id` 的 `ZO_Flag` 属性确定）且无法中断（由 `id` 的 `ZO_Int` 属性确定），则插件返回。否则将执行以下代码：

```
else if (!O(id).ZO_OldW)
{
    O(id).ZO_OldW = W(id)
    O(id).ZO_OldH = H(id)
    O(id).ZO_X = X(id)
    O(id).ZO_Y = Y(id)
}
```

这将检查 `ZO_OldW` 属性是否存在。如果不存在，则 `id` 之前未被缩小过，因此其当前宽度和高度将存储在其 `ZO_OldW` 和 `ZO_OldH` 属性中。这些值通过 `W()` 和 `H()` 插件获得。此外，对象的坐标从 `X(id)` 和 `Y(id)` 读取并存储在 `ZO_X` 和 `ZO_Y` 属性中。

最后三条语句中的第一条将 `id` 的 `ZOOM` 属性设置为 `true`，以指示对象正在（或正在进行）缩小。然后将对象的位置重置为 `ZO_X` 和 `ZO_Y` 中存储的值（以处理对象具有奇数维度长度且有时会被一个像素干扰的情况），并调用 `Zoom()` 插件，将其传递给 id 的原始宽度和高度、新的零宽度和高度值，以及 pad 和 interruptible 的值，如下所示：

```
O(id).ZoomDown = true
GoTo(id, O(id).ZO_X, O(id).ZO_Y)
Zoom(id, w, h, O(id).ZO_OldW, O(id).ZO_OldH, 0, 0,
     msecs, pad, interruptible, CB)
```

## 如何使用

要使用此函数，请向其传递一个对象（或对象数组）并指定所需的缩小类型（是缩小水平轴、垂直轴还是两者），以及所需的毫秒数、是否使用填充以及缩放是否可中断，如下所示：

```
ZoomDown(myobject, 1, 1, 1000, 0, 0)
```

这将 myobject 从其当前尺寸在水平和垂直方向上缩小，历时 1000 毫秒。最后两个值指定不应使用填充，并且缩放不应可中断。

下面是一个示例，其中显示了四个图标，它们的 onmouseover 事件已附加到此插件：

```
<img id='i1' src='i1.gif' />
<img id='i2' src='i2.gif' />
<img id='i3' src='i3.gif' />
<img id='i4' src='i4.gif' />

<script>
window.onload = function()
{
    ids = Array('i1', 'i2', 'i3', 'i4')
    O(ids, 'onmouseover', 'down')

    function down()
    {
        ZoomDown(this, 1, 1, 500, 1, 1)
    }
}
</script>
```

HTML 的第一部分显示图像并为它们分配唯一 ID。<script> 部分从 ID 名称创建数组 ids，然后将其传递给 O() 插件，该插件将 down() 函数附加到它们的 onmouseover 事件。

down() 函数只是在鼠标经过时调用 ZoomDown() 来缩小每个图标。你会注意到，一旦图标被缩小，你仍然可以将鼠标移过它留下的空白空间来触发另一次缩放。这是因为 ZoomDown() 插件存储了每个对象的先前宽度和高度值。

与其允许这种混乱的行为，不如将以下插件 ZoomRestore() 附加到图标上，以便当鼠标移开时它们会缩放回原状。

## 插件

```
function ZoomDown(id, w, h, msecs, pad, interruptible, CB)
{
    if (id instanceof Array)
    {
        for (var j = 0 ; j < id.length ; ++j)
        ZoomDown(id[j], w, h, msecs, pad, interruptible, CB)
        return
    }

    if (O(id).ZO_Flag && !O(id).ZO_Int) return
    else if (!O(id).ZO_OldW)
    {
        O(id).ZO_OldW = W(id)
        O(id).ZO_OldH = H(id)
        O(id).ZO_X = X(id)
        O(id).ZO_Y = Y(id)
    }

    O(id).Zoomdown = true
    GoTo(id, O(id).ZO_X, O(id).ZO_Y)
    Zoom(id, w, h, O(id).ZO_OldW, O(id).ZO_OldH, 0, 0,
    msecs, pad, interruptible, CB)
}
```

## ZoomRestore()

这是 ZoomDown() 的配套插件。使用它，可以随时间将先前缩小的对象恢复到其原始尺寸。在图 6-9 中，四个图标已显示，其 mouseover 事件附加到 ZoomDown() 插件，其 onmouseout 事件附加到此插件。

![](img/faacab81da20861e0f8059a56e67dfa4_199_0.png)

图 6-9 图标现在可以使用鼠标缩小和放大。

## 关于插件

此插件接受一个已缩小的对象，并随时间将其缩放回原始尺寸。它接受以下参数：

- **id** 一个对象、对象 ID，或对象和/或对象 ID 的数组
- **w** 如果为 true 或 1，对象的宽度将被放大
- **h** 如果为 true 或 1，对象的高度将被放大
- **msecs** 动画应花费的毫秒数
- **pad** 如果为 0，对象在调整大小期间将移动以保持居中。如果大于 0，对象将使用 CSS 填充进行填充，以在缩小时保留其原始尺寸。如果为 -1，则不会应用填充，并且对象在调整大小期间不会移动。
- **interruptible** 如果为 true（或 1），此插件可以在同一对象上的新调用中被中断；否则，如果为 false（或 0），则调用不可中断

## 变量、数组和函数

| j | 如果 id 是数组，用于索引 id 的局部变量 |
| --- | --- |
| ZO_Flag | id 的属性，如果正在对 id 进行缩放，则包含 true |
| ZO_Int | id 的属性，如果缩放可中断，则包含 true |
| ZO_oldW | 包含 id 之前宽度的属性 |
| ZO_oldH | 包含 id 之前高度的属性 |
| Zoomdown | id 的属性，如果已被缩小，则包含 true |
| Zoom() | 用于将对象从一种大小缩放到另一种大小的插件 |

### 工作原理

此插件以熟悉的代码开始，如果 id 是数组则遍历它，并递归调用自身以分别处理每个元素，如下所示：

```
if (id instanceof Array)
{
  for (var j = 0 ; j < id.length ; j++)
    ZoomRestore(id[j], w, h, msecs, pad, interruptible, CB)
  return
}
```

接下来，插件检查 id 上是否已有缩放正在进行，如果是，则检查该缩放是否可中断，如下所示：

```
if (O(id).ZO_Flag && O(id).ZO_Int) return
```

如果存在正在进行的缩放（由 id 的 ZO_Flag 属性确定）且无法中断（由 id 的 ZO_Int 属性确定），则插件返回。

还会检查 id 的 ZoomDown 属性，因为如果它不是 true，则对象未被缩小，因此插件也会返回。

最后两条语句将 id 的 ZoomDown 属性设置为 false，以指示对象正在（或正在进行）放大，然后调用 Zoom() 插件，将其传递给 id 的当前零宽度和高度、对象在 ZO_OldW 和 ZO_OldH 属性中之前保存的原始宽度和高度值，以及 pad 和 interruptible 的值，如下所示：

```
O(id).Zoomdown = false
Zoom(id, w, h, 0, 0, O(id).ZO_OldW, O(id).ZO_OldH,
    msecs, pad, interruptible, CB)
```

## 如何使用

要使用此函数，请向其传递一个已缩小的对象（或对象数组）并指定所需的放大类型（是放大水平轴、垂直轴还是两者），以及所需的毫秒数、是否使用填充以及缩放是否可中断，如下所示：

```
ZoomRestore(myobject, 1, 1, 1000, 0, 0)
```

这将在 1000 毫秒内将 myobject 的尺寸从零宽度和高度恢复到其原始值。最后两个值指定不应使用填充，并且缩放不应可中断。

以下示例扩展了之前的插件 ZoomDown()，以便在鼠标移开时将图标恢复到其原始大小：

```
<img id="i1" src="i3.gif" />
<img id="i2" src="i4.gif" />
<img id="i3" src="i5.gif" />
<img id="i4" src="i6.gif" />

<script>
window.onload = function()
{
    ids = Array('i1', 'i2', 'i3', 'i4')
    O(ids, 'onmouseout', 'down')
    O(ids, 'onmouseout', 'up')

    function down()
    {
        ZoomDown(this, 0, 1, 500, 1, 1)
    }

    function up()
    {
        ZoomRestore(this, 0, 1, 500, 1, 1)
    }
}
</script>
```

