

```javascript
else
{
    O(id).FA_Start = start
    O(id).FA_Level = start
}

O(id).FA_Flag = true
O(id).FA_End = end
O(id).FA_Int = interruptible
O(id).FA_Step = end > O(id).FA_Start ? stepval : -stepval
O(id).FA_OutEnd = end < O(id).FA_Start ? true : false
O(id).FA_ID = setInterval(DoFade, INTERVAL)
}
function DoFade()
{
    O(id).FA_Level += O(id).FA_Step

    if (O(id).FA_Level >= Math.max(O(id).FA_Start, O(id).FA_End) ||
        O(id).FA_Level <= Math.min(O(id).FA_Start, O(id).FA_End))
    {
        O(id).FA_Level = O(id).FA_End
        O(id).FA_Flag = false
        clearInterval(O(id).FA_ID)
        if (typeof CB != 'UNDEF') eval(CB)
    }
    Opacity(id, O(id).FA_Level)
}
```

## FadeOut()

该插件会将传入的任何对象或对象逐渐淡出。在图 5-8 中，每个图片上方都有一些文本，当鼠标悬停在其上时，会使下方的图片逐渐淡出。

![](img/faacab81da20861e0f8059a56e67dfa4_143_0.png)

图 5-8 右侧图片已被淡出。

### 关于该插件

该插件会在指定的一段时间内将对象逐渐淡出。它接受以下参数：

- id 一个对象、对象 ID，或对象和/或对象 ID 的数组
- msecs 过渡应花费的毫秒数
- interruptible 如果设置，则淡出可以被中断；否则不能

### 变量、数组和函数

| Fade() | 在两个不透明度级别之间淡出对象的插件 |
|---|---|

### 工作原理

该插件调用 Fade() 插件，但所需参数更少。由于 Fade() 的工作方式，该插件也接受对象、对象 ID，或对象和/或对象 ID 的数组。

### 使用方法

在希望对象被淡出的任何位置调用 FadeOut()。例如，这可以是 HTML 内的 onmouseover 或 onclick 事件，也可以是 JavaScript 代码段中的调用，如下例所示：

```
<center><br />
<span id="sp1"></span>
<span id="sp2">Mouseover 2</span></p>
<img id="i1" src="i1.gif" />
<img id="i2" src="i2.gif" />
```

```
<script>
window.onload = function()
{
O('sp1').onmouseover = function() { FadeOut('i1', 500, 1) }
O('sp2').onmouseover = function() { FadeOut('i2', 500, 1) }
}
</script>
```

此示例的 HTML 部分创建两个 span 来配合两个图片。<script> 部分随后将 onmouseover 事件附加到每个 span 上，以便当鼠标悬停在 span 文本上时，其下方的图片会逐渐淡出。

图片淡出后，你仍可将鼠标悬停在每个 span 上，图片会再次淡出。这看起来不太好，因为图片在淡出前会突然出现，但可以通过以下插件纠正。

### 插件

```
function FadeOut(id, msecs, interruptible, CB)
{
Fade(id, 100, 0, msecs, interruptible, CB)
}
```

## FadeIn()

该插件是 `Fade()` 插件的一个简单前端；它会将先前被淡出的对象逐渐淡入，如图 5-9 所示。

### 关于该插件

该插件会在指定的一段时间内使对象逐渐淡入。它接受以下参数：

- **id** 一个对象、对象 ID，或对象和/或对象 ID 的数组
- **msecs** 过渡应花费的毫秒数
- **interruptible** 如果设置，则淡入可以被中断；否则不能

### 变量、数组和函数

| Fade() | 在两个不透明度级别之间淡出对象的插件 |
|---|---|

### 工作原理

该插件调用 `Fade()` 插件，但所需参数更少。由于 `Fade()` 的工作方式，该插件也接受对象、对象 ID，或对象和/或对象 ID 的数组。

### 使用方法

你可以以与前一个插件大致相同的方式使用此插件：无论是在 HTML 内还是在 JavaScript 代码段中。以下示例是前一个示例的修改版本；当你将鼠标悬停在“鼠标悬停 1”和“鼠标悬停 2”部分上时，此示例会使图片逐渐淡入和淡出。

![](img/faacab81da20861e0f8059a56e67dfa4_145_0.png)

图 5-9 右侧图片已被淡入，左侧图片已被淡出。

```
<center><br />
<span id="sp1">Mouseover 1</span>
<span id="sp2">Mouseover 2</span><p>
<img id="i1" src="11.gif" />
<img id="i2" src="12.gif" />
</center>

<script>
window.onload = function()
{
    O("sp1").onmouseover = function() { FadeOut("i1", 500, 1) }
    O("sp2").onmouseover = function() { FadeOut("i2", 500, 1) }
    O("sp1").onmouseout = function() { FadeIn("i1", 500, 1) }
    O("sp2").onmouseout = function() { FadeIn("i2", 500, 1) }
}
</script>
```

将此插件与 FadeOut() 一起使用的主要好处是，它们一起所需的参数比 Fade() 插件更少，更容易记住，且更简短。它们还被接下来的两个插件使用，这两个插件分别在对象的淡出和淡入状态之间切换，以及在两个对象之间平滑淡入淡出。

### 插件

```
function FadeIn(id, msecs, interruptible, CB)
{
    Fade(id, 0, 100, msecs, interruptible, CB)
}
```

## FadeToggle()

使用此插件时，你不需要知道对象当前是淡出还是淡入状态；它会为你跟踪状态并反转该状态。图 5-10 显示了一个房屋图标，正使用此插件重新淡入视图。

![](img/faacab81da20861e0f8059a56e67dfa4_146_0.png)

图 5-10 房屋开始淡入视图。

### 关于该插件

该插件会根据对象的先前状态将其淡入或淡出。它需要以下参数：

- id 一个对象、对象 ID，或对象和/或对象 ID 的数组
- msecs 过渡应花费的毫秒数
- interruptible 如果设置，则淡入淡出可以被中断；否则不能

### 变量、数组和函数

| j | 如果 id 是数组，用于遍历 id 中元素的局部变量 |
|---|---|
| Fadeout | 赋予 id 的新属性，如果对象已被淡出，则设置为 true |
| FadeIn() | 将对象淡入的插件 |
| FadeOut() | 将对象淡出的插件 |

### 工作原理

该插件必须使用自己的代码来遍历 id（如果 id 是数组），因为需要分别检查每个对象的 id 的 Fadeout 属性。它采用许多先前插件的标准形式，使用单个数组元素递归调用同一函数。

插件的后半部分是检查 Fadeout 属性的地方。如果设置为 true，则该值之前已由 Fade() 插件（本章前面讨论过）赋值。设置为 true 时，表示对象已被淡出。如果 Fadeout 属性不存在或设置为 false，则表示对象未被淡出。

因此，基于 Fadeout 的值，FadeToggle() 插件会决定调用 FadeIn() 插件将对象淡入，还是调用 FadeOut() 插件将对象淡出。

### 使用方法

你可以将此插件附加到 HTML 内的事件上，也可以从 JavaScript 代码段中调用它。在以下示例中，对 FadeToggle() 的相同调用附加到了 span 的 onmouseover 和 onmouseout 事件上：

```
<center><br />
<img id="i1" src="i1.gif" /><br />
<span id="sp1">Hover</span>
<script>
window.onload = function(){
    FadeToggle('i1', 1, 1)
    O('sp1').onmouseover = function(){ FadeToggle('i1', 500, 1) }
    O('sp1').onmouseout = function(){ FadeToggle('i1', 500, 1) }
}
</script>
```

请务必查看 `<script>` 部分中的第一个调用。注意它为淡入淡出设置了仅 1 毫秒的过渡时间。这是设置可切换元素以反向状态启动的推荐方法，因为它会导致过渡发生，但仅持续一帧动画。

如果你希望房屋图片一开始就是淡出状态，此技术很有用：对 FadeToggle() 的调用会尽可能快地完成第一次淡出——快到肉眼无法察觉。运行示例时，你几乎不会注意到图片，直到将鼠标悬停在文本上。

图片淡出后，其余两行代码附加到两个鼠标事件上。当你将鼠标悬停在文本上时，房屋会平滑地淡入和淡出，因为 interruptible 参数设置为 1，允许对过渡进行平滑中断。

### 插件

```
function FadeToggle(id, msecs, interruptible, CB)
{
    if (id instanceof Array)
    {
        for (var j = 0 ; j < id.length ; ++j)
            FadeToggle(id[j], msecs, interruptible, CB)
        return
    }

    if (id.Fadeout) FadeIn(id, msecs, interruptible, CB)
    else
        FadeOut(id, msecs, interruptible, CB)
}
```

## FadeBetween()

该插件以类似于幻灯片程序中淡入淡出过渡的方式，在两个图片之间平滑过渡。图 5-11 显示两个重叠的图片正在互相淡入淡出。

![](img/faacab81da20861e0f8059a56e67dfa4_148_0.png)

图 5-11 房屋和人物图标正在互相淡入淡出。

