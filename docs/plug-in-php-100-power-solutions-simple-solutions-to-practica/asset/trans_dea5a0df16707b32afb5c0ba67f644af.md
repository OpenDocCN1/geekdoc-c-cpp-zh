

## The Plug-in

```
function DeflateBetween(id1, id2, w, h, msecs, interruptible, CB)
{
    Deflate(id1, w, h, msecs, interruptible, CB)
    Reflate(id2, w, h, msecs, interruptible, CB)
}
```

## Zoom()

此插件在某些方面与 Deflate() 和 Reflate() 插件类似，但功能更强大，包括使用对象中心作为焦点进行放大和缩小，在缩放期间填充边距以保持相同的宽度和高度（确保其他对象不会因大小调整而受到干扰），以及指定结束宽度和高度。

在图 6-7 中，显示了四个图标，每个图标都将其鼠标事件附加到 Zoom() 插件，因此当鼠标悬停在它们上方时它们会放大，当鼠标移开时它们会缩小回原状。在图中，第二个图标当前处于放大状态。

## 关于插件

此插件会在一段时间内将对象在两组提供的宽度和高度之间进行缩放。它还可以填充对象以保持其整体尺寸，并支持三种不同的缩放样式。它需要以下参数：

- id 一个对象、对象 ID，或对象和/或对象 ID 的数组
- w 如果为 true 或 1，将缩放对象的宽度
- h 如果为 true 或 1，将缩放对象的高度
- fromw 对象应从中缩放的宽度
- fromh 对象应从中缩放的高度
- tow 对象应缩放到的宽度

![](img/faacab81da20861e0f8059a56e67dfa4_185_0.png)

图 6-7 鼠标悬停时缩放图标

- **toh** 对象应缩放到的高度
- **msecs** 动画应耗费的毫秒数
- **pad** 如果大于 0，对象将使用 CSS 填充进行填充（因此它始终保持相同的尺寸）；否则，如果为 -1，则不需要填充，并且 `id` 在缩放期间可能不会移动。如果 `pad` 为 0 或 null，则除了不应用填充外，对象在调整大小期间将移动以保持居中。
- **interruptible** 如果为 true（或 1），此插件可以被对同一对象的新调用中断；否则，如果为 `false`（或 0），则调用不可中断

## 变量、数组和函数

| Variable | Description |
| :--- | :--- |
| `j` | 如果 `id` 是数组，用于对其进行索引的局部变量 |
| `tox` | 包含最终水平偏移量的局部变量 |
| `toy` | 包含最终垂直偏移量的局部变量 |
| `midx` | 包含水平中心偏移量的局部变量 |
| `midy` | 包含垂直中心偏移量的局部变量 |
| `width1` | 包含对象左侧填充量的局部变量 |
| `width2` | `width1` 的副本，包含对象右侧填充量 |
| `height1` | 包含对象顶部填充量的局部变量 |
| `height2` | `height1` 的副本，包含对象底部填充量 |
| `stepw` | 包含每个步骤宽度变化量的局部变量 |
| `steph` | 包含每个步骤高度变化量的局部变量 |
| `INTERVAL` | 包含值 30 的全局变量 |
| `HID` | 包含值 'hidden' 的全局变量 |
| `ZO_W` | `id` 的属性，包含其当前宽度 |
| `ZO_H` | `id` 的属性，包含其当前高度 |
| `ZO_Flag` | `id` 的属性，如果正在进行缩放则设置为 `true` |
| `ZO_Int` | `id` 的属性，如果缩放可能被中断则设置为 `true` |
| `ZO_Count` | `id` 的属性，包含动画的当前帧号 |
| `ZO_IID` | `id` 的属性，包含使用 `clearInterval()` 取消中断所需的值 |
| `paddingLeft` | id 的 style.paddingLeft 属性 |
| `paddingTop` | id 的 style.paddingTop 属性 |
| `paddingRight` | id 的 style.paddingRight 属性 |
| `paddingBottom` | id 的 style.paddingBottom 属性 |
| `overflow` | id 的 style.overflow 属性 |
| `setInterval()` | 用于向另一个函数启动重复中断的函数 |
| `clearInterval()` | 用于停止重复中断的函数 |
| `Math.max()` | 用于返回两个值中最大值的函数 |
| `Math.floor()` | 用于删除浮点数小数点后的任何数字并返回整数的函数 |
| `Math.round()` | 用于将浮点数向上或向下舍入到最接近的整数的函数 |
| `DoZoom()` | 用于执行缩放动画的子函数 |
| `ZoomPad()` | 用于在缩放期间填充对象以使其保持相同尺寸的子函数 |
| `NoPx()` | 用于删除属性 'px' 后缀的插件 |
| `Px()` | 用于向值添加 'px' 后缀的插件 |
| `W()` | 用于返回对象宽度的插件 |
| `H()` | 用于返回对象高度的插件 |
| `X()` | 用于返回对象水平偏移量的插件 |
| `Y()` | 用于返回对象垂直偏移量的插件 |
| `GoTo()` | 用于将对象移动到新位置的插件 |
| `Resize()` | 用于调整对象尺寸的插件 |

## 工作原理

此插件相当长，因为它需要实现多个不同的目标，但如果您遵循此说明，您将看到它如何分解为易于消化的部分。但是，如果您只想使用它，则不需要了解此函数的工作原理，因此请不要被这篇冗长的评论所劝退。

到现在您应该已经非常熟悉第一部分代码了，因为它检查 id 是否为数组，如果是，则将每个元素递归传递给同一函数以单独处理，如下所示：

```
if (id instanceof Array) {
    for (var j = 0 ; j < id.length ; ++j)
        Zoom(id[j], w, h, fromw, fromh, tow, toh,
            msecs, pad, interruptible, CB)
    return
}
```

之后，需要保存对象当前 x 和 y 坐标的副本（如果尚未保存），如下所示：

```
if (typeof O(id).ZO_X == UNDEF)
{
    O(id).ZO_X = X(id)
    O(id).ZO_Y = Y(id)
}
```

typeof 运算符检查属性 ZO_X 是否已定义；如果未定义，则为其赋值，并为属性 ZO_Y 赋值，这些值取自插件的 X() 和 Y()。

### 如果当前未进行缩放

接下来，插件通过查看 id 的 ZO_Flag 属性来检查是否当前正在对其进行缩放。如果未进行缩放，则在开始缩放前需要初始化三个变量，如下所示：

```
if (O(id).ZO_Flag)
{
    O(id).ZO_W = Math.max(fromw, tow)
    O(id).ZO_H = Math.max(fromh, toh)
    O(id).ZO_Count = 0
}
```

前两条语句将 fromw、tow、fromh 和 toh 中的起始宽度和高度以及目标宽度和高度中较大的一个值分配给 id 的 ZO_W 和 ZO_H 属性。这为缩放的宽度和高度设置了默认值，以防只设置一个维度发生变化（因此，不变的维度将保留此值）。ZO_Count 属性也初始化为零。

### 如果正在进行缩放

如果正在进行缩放，则会检查 ZO_Int 属性。如果它不是 true，则插件可能不会被中断，因此会返回。接下来，通过调用 clearInterval() 函数停止重复中断。此外，因为中断可以对正在进行的缩放执行的唯一有用操作是反转缩放方向，因此将 id 的 ZO_Count 属性设置为其逆值。执行此操作的代码部分如下：

```
else
{
    if (O(id).ZO_Int) return
    else clearInterval(O(id).ZO_IID)
}
O(id).ZO_Count = (msecs / INTERVAL) - O(id).ZO_Count
```

如果缩放无法中断，则插件返回。否则，当前重复中断将被取消。

最后一条语句基于 msecs / INTERVAL 的结果，即使缩放持续 msecs 毫秒所需的步骤数。因此，例如，如果 ZO_Count 属性的值为 34 中的 10，那么要反转缩放，只剩下 10 个步骤即可返回到起始缩放级别。

