
为本示例，我将调用的水平 w 参数设置为 0，这样只允许调整对象的高度。这样做的效果是，如果让图标完全缩小又放大回来，图标看起来会围绕其水平轴旋转。你也可以改为将垂直 h 参数设置为零（但不能两者都设为零），然后图标看起来会围绕其垂直轴旋转。

### 插件

```
function ZoomRestore(id, w, h, msecs, pad, interruptible, CB)
{
    if (id instanceof Array)
    {
        for (var j = 0 ; j < id.length ; ++j)
            ZoomRestore(id[j], w, h, msecs, pad, interruptible, CB)
        return
    }

    if ((O(id).ZO_Flag && !O(id).ZO_Int) || !O(id).Zoomdown)
        return

    O(id).Zoomdown = false
    Zoom(id, w, h, 0, 0, O(id).ZO_OldW, O(id).ZO_OldH,
        msecs, pad, interruptible, CB)
}
```

## 插件 52 ZoomToggle()

本章的最后一个插件将前面几个缩放插件整合为一个，它可以以三种不同的方式实现向下和向上的缩放。在图 6-10 中，显示了四个图标，每个图标都附加到此插件，并设置为当鼠标移入和移出时围绕其垂直轴缩放。

![](img/faacab81da20861e0f8059a56e67dfa4_202_0.png)

图 6-10 在四个不同图标上使用 ZoomToggle() 插件

### 关于插件

此插件切换对象的缩小状态。如果对象已缩小，则将其恢复到原始尺寸；否则，对象将缩小到零宽度和零高度。它需要以下参数：

- **id** 对象、对象 ID，或对象 ID 和/或对象 ID 的数组
- **w** 如果为 true 或 1，将缩放对象的宽度
- **h** 如果为 true 或 1，将缩放对象的高度
- **msecs** 动画应耗费的毫秒数
- **pad** 如果为 0，对象在调整大小期间将被移动以保持居中。如果大于 0，对象在缩小期间将使用 CSS 填充来保留其原始尺寸。如果为 -1，则不应用任何填充，且对象在调整大小期间不会被移动。
- **interruptible** 如果为 true（或 1），此插件可被同一对象上的新调用中断；否则，如果为 false（或 0），则该调用不可中断

### 变量、数组和函数

| j | 如果 id 是数组，用于索引 id 的局部变量 |
|---|---|
| ZO_Flag | id 的属性，如果正在对 id 进行缩放，则包含 true |
| ZO_Int | id 的属性，如果缩放可中断，则包含 true |
| ZoomDown() | id 的属性，如果已缩小，则包含 true |
| ZoomDown() | 将对象缩小到零宽度和零高度的插件 |
| ZoomRestore() | 将对象恢复到原始尺寸的插件 |

### 工作原理

此插件以熟悉的代码开始，用于遍历 id（如果它是数组），并递归调用自身以分别处理每个元素，如下所示：

```
if (id instanceof Array)
{
    for (var j = 0 ; j < id.length ; ++j)
        ZoomRestore(id[j], w, h, msecs, pad, interruptible, CB)
    return
}
```

接下来，测试 id 的 ZO_Flag 属性。如果为 true，表示当前正在对 id 进行缩放，因此接着测试 ZO_Int 属性。如果不为 true，则当前缩放不可中断，因此插件返回，使用以下代码：

```
if (o(id).ZO_Flag && !o(id).ZO_Int) return
```

最后两条语句检查 id 的 Zoomdown 属性。如果不为 true，则对象未缩小，因此调用 ZoomDown() 插件；否则，对象已缩小，因此调用 ZoomRestore() 插件，如下所示：

```
if (!(id).Zoomdown) ZoomDown(id, w, h, msecs, pad, interruptible, CB)
else ZoomRestore(id, w, h, msecs, pad, interruptible, CB)
```

### 使用方法

使用此插件时，无需跟踪对象的缩小状态，因为你可以直接调用它，插件将决定对象是需要缩小还是放大。你只需指定缩放是否可以在水平或垂直方向（或两者）发生、缩放速度、是否对对象进行填充，以及缩放是否可中断，如下所示：

```
ZoomToggle(myobject, 1, 0, 750, 0, 0)
```

此语句将切换对象 myobject 的缩小状态，并仅允许缩放在其宽度上进行（因此对象看起来会围绕其垂直轴旋转）。缩放将耗时 750 毫秒，不会对 myobject 进行填充，且不可中断。

以下示例与前几个插件中的示例类似，显示了四个图标，并可以通过将鼠标移入和移出它们来控制它们的缩放状态：

```
<img id="i1" src="i6.gif" />
<img id="i2" src="i2.gif" />
<img id="i3" src="i1.gif" />
<img id="i4" src="i5.gif" />
<script>
window.onload = function()
{
    var id = Array('i1', 'i2', 'i3', 'i4')
    ZoomToggle(Array('i1', 'i3'), 1, 1, 1, 1, 0)
    O(id, 'onmouseout', 'toggle')
    O(id, 'onmouseout', 'toggle')
    function toggle()
    {
        ZoomToggle(this, 1, 0, 500, 1, 1)
    }
}
</script>
```

在 id 数组赋值后立即有一个对 ZoomToggle() 的额外调用，它切换第一个和第三个图标的缩小状态。这意味着当你将鼠标移过图标时，可以轻松看到 ZoomToggle() 效果，有些图标会缩放进入视图，而其他图标会缩小。我选择仅允许对对象的宽度进行缩放，以便图标看起来围绕其垂直轴旋转。

在第 7 章中，我将展示如何将一组插件连接或链接在一起，以及其他好东西，这样每个插件仅在前一个插件完成后才会被调用。这允许产生非常有创意且专业外观的动画效果，并进一步扩展用户交互。

> 不要忘记，虽然本章我主要关注图像，但所有插件都适用于任何类型的对象，因此你可以滑动、收缩和缩放 HTML 块或任何可放置在其中或是可见对象的内容。

### 插件

```
function ZoomToggle(id, w, h, msecs, pad, interruptible, CB)
{
  if (id instanceof Array)
  {
    for (var j = 0 ; j < id.length ; ++j)
      ZoomToggle(id[j], w, h, msecs, pad, interruptible, CB)
    return
  }

  if (O(id).ZO_Flag && !O(id).ZO_Int) return

  if (!O(id).Zoomdown) ZoomDown(id, w, h, msecs, pad, interruptible, CB)
  else ZoomRestore(id, w, h, msecs, pad, interruptible, CB)
}
```

## 第 7 章

## 链式调用与交互

在本章中，我将展示如何将本书中的许多插件链接在一起，以形成动作或动画序列。这些可以是你编写的用于创建惊艳开场效果的动画，也可以是用于执行简单动作（例如移动菜单元素）的小型链条。

链式调用也有助于确保一个动作在另一个动作之后执行。在 JavaScript 中这非常难以实现，因为它是事件驱动的，因此同时调用的插件通常会相互并行运行。然而，通过在许多插件末尾添加所谓的回调函数，一个插件可以设置为在完成时调用另一个插件——因此称为链式调用。

你还将学习如何在支持链式调用的函数上使用回调（就像一个迷你的两部分链条）。

## 53 Chain()、NextInChain() 和 CallBack()

这些插件是一组函数，使你可以排列一系列插件调用以按顺序运行，每个插件在完成时调用下一个。这是在 JavaScript 中创建惊艳动画效果的绝佳方法，你可能原本认为这种效果只能在 Java 或 Flash 等程序中实现。图 7-1 显示了一个球，它通过将四个对 Slide() 插件的调用链接在一起，被设置为在屏幕上弹跳。

### 关于插件

chain() 插件接受一个插件调用数组，然后将它们压入堆栈，以便每个调用可以一次弹出一个，并在前一个完成时执行。

它需要以下参数：

- **calls** 包含要调用的插件序列的字符串数组

表 7-1 列出了能够通过回调调用其他插件的插件。

![](img/faacab81da20861e0f8059a56e67dfa4_207_0.png)
