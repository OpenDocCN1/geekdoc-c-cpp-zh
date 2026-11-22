

`&nbsp;` 实体用于将文本与边框分开，否则文本会与边框重叠。`Locate()` 调用使用全局变量 `ABS` 作为快捷方式，将 `test` div 设置为 `absolute` 位置。它还将 div 定位到 20,20 处。然后 `Resize()` 调用将 div 变成 100×100 像素的正方形。在此示例中，与其使用颜色使 div 易于查看，不如通过调用 `S()` 为 div 添加实线边框。最后，调用 `CenterX()` 使 div 水平居中。

## 插件

```
function CenterX(id)
{
    if (id instanceof Array)
    {
        for (var j = 0 ; j < id.length ; ++j)
        CenterX(id[j])
    }
    return
}
S(id).left = Px(Math.round((GetWindowWidth() - W(id)) / 2 + SCROLL_X)
```

## CenterY()

这是 `CenterX()` 的配套插件，可让您垂直居中对象。图 4-11 显示了使用此插件居中的 div。

### 关于插件

此插件沿垂直轴居中对象（或多个对象）。它需要以下参数：

- id 对象、对象 ID，或对象或对象 ID 的数组

![](img/faacab81da20861e0f8059a56e67dfa4_121_0.png)

图 4-11 垂直居中 div

### 变量、数组和函数

| j | 如果 id 是数组，用于索引 id 的局部整数变量 |
| --- | --- |
| top | 对象的 style.top 属性 |
| SCROLL_Y | 全局变量，包含浏览器垂直滚动的像素数 |
| GetWindowHeight() | 浏览器窗口的可用高度（考虑滚动条） |
| H() | 获取对象高度的插件 |
| Px() | 添加后缀 'px' 的插件 |

### 工作原理

此插件与 CenterX() 几乎相同，只是对象沿其垂直轴居中。有关详细信息，请参阅 CenterX() 部分。

### 使用方法

使用此插件垂直居中对象时，您可以使用如下代码：

```
<div id="test"&nbsp;Test </div><div>
<script>
window.onload = function(){
    Locate("test", ABS, 20, 20)
    Resize("test", 100, 100)
    S("test").border = 'solid ' + Px(1)
    CenterY("test")
}
</script>
```

此示例在 HTML 部分创建一个 div，然后在 <script> 部分，使用 Locate() 命令和全局变量 ABS 将对象的 style.position 属性设置为 'absolute'。它还将对象移动到位置 20,20。

然后使用 Resize() 将 div 调整为宽度和高度均为 100。之后，为其添加单像素边框使其突出，最后一行调用 CenterY() 插件将其垂直居中。

### 插件

```
function CenterY(id)
{
    if (id instanceof Array)
    {
        for (var j = 0 ; j < id.length ; ++j)
            CenterY(id[j])
        return
    }
    S(id).top = Px(Math.round((GetWindowHeight() - H(id)) / 2 + SCROLL_Y)
}
```

## Center()

通常情况下，当您居中对象时，通常希望同时在水平和垂直方向上居中，因此此插件将前两个插件合并为一个函数，如图 4-12 所示。

### 关于插件

此插件沿对象的垂直轴和水平轴居中对象（或多个对象）。它需要以下参数：

- id 参数；对象 ID，或对象或对象 ID 的数组

### 变量、数组和函数

| 函数 | 描述 |
|---|---|
| CenterX() | 水平居中对象的插件 |
| CenterY() | 垂直居中对象的插件 |

### 工作原理

由于 CenterX() 和 CenterY() 插件都已编写为接受可以是对象和/或对象 ID 的数组、单个对象或对象 ID 的参数，因此此插件需要做的工作很少，它只是依次调用每个插件，将 id（无论是否为数组）传递给每个插件。

![](img/faacab81da20861e0f8059a56e67dfa4_123_0.png)

图 4-12 水平和垂直居中 div

### 使用方法

要在水平和垂直方向上完全居中对象，可以使用如下代码：

```
<div id='test'>Test div</div>
<script>
window.onload = function()
{
    Locate('test', ABS, 20, 20)
    Resize('test', 100, 100)
    S('test').border = 'solid ' + Px(1)
    Center('test')
}
</script>
```

此示例与前两个示例非常相似，只是在末尾调用 Center() 插件以完全居中 div。

这就介绍完了本章的插件，我们即将开始真正大显身手，因为在下一章中，我们将开始使对象不可见，然后让它们重新出现，平滑地淡入淡出，甚至更多。在此过程中，我将向您展示如何将这些效果用于实际。

### 插件

```
function Center(id)
{
    CenterX(id)
    CenterY(id)
}
```

## 第 5 章

## 可见性

您在网站上看到的许多最令人印象深刻的效果也是最简单的。例如，一张图片平滑淡入淡出到另一张图片，通常比其他擦除或溶解转换更美丽。同样，即时显示或隐藏对象，如果做得好，也是干净利落、赏心悦目的。

本章重点介绍这类效果，范围从设置对象的可见性（或不可见性）到对象淡入淡出、对象之间淡入淡出等等。本章的插件还提供了许多后续插件所需的基本功能——尤其是第 8 章中的菜单和导航插件。

## Invisible()

为了循序渐进地进入本章，我们将从几个简短实用的插件开始，这些插件是每个 JavaScript 程序员工具箱中都需要的。第一个是 Invisible()，它使对象从网页上消失，但其占用的空间保持不变，这与隐藏对象不同（隐藏对象会塌陷并导致周围元素占据其空间，有关该效果请参见插件 40，Hide()）。

图 5-1 显示了一个带有文本“Now you see me...”的 span，后面跟着一些不在 div 中的纯文本，内容为“and soon you won’t”。已弹出一个警告窗口，让您在调用 Invisible() 之前先看到这些元素。图 5-2 显示了单击警告后发生的情况：span 中的阴影文本不可见，但其他文本片段保持原位，表明 span 仍然存在，只是不可见。

### 关于插件

此插件使对象不可见，同时保留对象的位置和尺寸。它需要以下参数：

- id 对象、对象 ID，或对象和/或对象 ID 的数组

### 变量、数组和函数

| visibility | 对象（或多个对象）的 style.visibility 属性 |
|---|---|
| HID | 值为 'hidden' 的全局变量 |

![](img/faacab81da20861e0f8059a56e67dfa4_127_0.png)

图 5-1。阴影区域是一个 span，单击警告时将消失。

![](img/faacab81da20861e0f8059a56e67dfa4_128_0.png)

图 5-2 单击警告后，阴影 span 变得不可见。

### 工作原理

此插件以一种方式调用 S() 插件，使您可以向其传递对象和/或对象 ID 的数组、单个对象或对象 ID。然后将对象（或多个对象）的 style.visibility 属性设置为全局变量 HID 中的值，即 'hidden'。

### 使用方法

要使用此插件，请传递要使其不可见的对象或多个对象。以下示例展示了一种可能的用法：

```
<span id="ghost">Now you see me...</span> and soon you won't
<script>
window.onload = function()
{
S("ghost").backgroundColor = 'lightblue'
Resize("ghost", 128, 32)
alert("Click OK to see the object disappear")
Invisible("ghost")
}
</script>
```

此示例首先在 HTML 部分创建一个 span 并为其添加一些文本。随后是 span 中未包含的更多文本。然后，在 <script> 部分，将 span 的背景颜色设置为浅蓝色并调整大小以使其突出。

接下来，会弹出一个警告，让您有机会在调用 Invisible() 插件之前查看初始显示。单击警告的“确定”按钮后，将进行调用，span 的内容变得不可见。

**提示** 当您希望在隐藏对象时保持布局不变时，应优先使用此插件，而不是插件 40，Hide()。插件 31 保留对象的尺寸，而插件 40 会完全折叠对象，导致周围元素移入并占据新空出的空间。

