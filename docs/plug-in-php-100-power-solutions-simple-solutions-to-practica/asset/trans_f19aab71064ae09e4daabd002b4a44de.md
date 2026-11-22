

### 图 8-2
为头像附加四种不同的 Popup() 效果

![](img/faacab81da20861e0f8059a56e67dfa4_246_0.png)

每个头像都在其 onmouseover 事件上附加了不同的 Popup() 样式，当你将鼠标移过它们时，它们会以不同的方式消失。

### 关于插件

此插件接受一个对象，然后以多种样式之一将其从浏览器中移除。它需要以下参数：

- `id` 一个对象或对象 ID，或对象和/或对象 ID 的数组
- `type` 收起类型——可选 'fade'、'inflate'、'zoom' 或 'instant'
- `w` 如果为 true 或 1，对象的宽度（如适用）将减小
- `h` 如果为 true 或 1，对象的高度（如适用）将减小
- `msecs` 过渡应花费的毫秒数，但类型 'instant' 除外，它不使用计时
- `interruptible` 如果为 true 或 1，插件可通过对同一对象的另一次调用来中断

### 变量、数组和函数

| j | 如果 id 是数组，用于遍历 id 的局部变量 |
| --- | --- |
| PO_IsUp | id 的属性，如果已收起则为 false，否则表示已展开 |
| FadeOut() | 随时间淡出对象的插件 |
| Deflate() | 随时间减小对象尺寸的插件 |
| ZoomDown() | 围绕其中心点缩小对象的插件 |
| Hide() | 隐藏对象使其在浏览器中不显示的插件 |
| InsVars() | 将值插入字符串的插件 |

### 工作原理

此插件以标准代码开始，如果 id 是数组则遍历它，并递归地将每个元素传回自身以单独处理，如下所示：

```
if (id instanceof Array)
{
    for (var j = 0 ; j < id.length ; ++j)
        PopDown(id[j], type, w, h, msecs, interruptible)
    return
}
```

接下来，一组 if() ... else if() 语句检查参数 type 中请求的不同收起类型，如下所示：

```
if (type == 'fade')
{
    FadeOut(id, msecs, interruptible,
        InsVars("Hide('*1')", id))
}
else if () ...
```

此第一部分调用 FadeOut() 插件并传递回调函数名 Hide()，id 作为其参数，以便对象在淡出后被隐藏。其他部分以相同方式和相同回调字符串调用 Deflate() 和 ZoomDown()，最后一部分在请求的收起类型为 'instant' 时简单地调用 Hide() 插件。

最后，将 id 的 PO_IsUp 属性设置为 false，以向其他插件指示对象（或正在）收起。

### 使用方法

使用此插件非常简单，只需传递一个对象（或对象数组），以及你想要的收起类型，可选 'fade'、'inflate'、'zoom' 或 'instant'。如果 type 为 'inflate' 或 'zoom'，还需要指定是否应修改宽度或高度（或两者）尺寸。如果 type 为 'fade' 或 'instant'，可以为这些参数传递任何值，例如 0 或 null，因为它们将被忽略。最后，指定收起应花费的毫秒数（如果不是 'instant'）以及插件是否可中断。

以下示例显示四张图片，并为每张图片附加不同的收起样式：

```
<center><a href=example61.html>Reload</a></center> <br /> <br />
<img id='a1' src='avatar1.jpg' />&nbsp; &nbsp;
<img id='a2' src='avatar2.jpg' />&nbsp; &nbsp;
<img id='a3' src='avatar3.jpg' />&nbsp; &nbsp;
<img id='a4' src='avatar4.jpg' /></center>
<script>
window.onload = function()
{
    O('a1').onmouseover = function() { PopDown('a1','fade', 1,1,500,0) }
    O('a2').onmouseover = function() { PopDown('a2','inflate',1,0,500,0) }
    O('a3').onmouseover = function() { PopDown('a3','zoom', 1,1,500,0) }
    O('a4').onmouseover = function() { PopDown('a4','instant',1,1,500,0) }
}
</script>
```

HTML 部分将一组四张图片居中并为它们赋予唯一 ID。还创建了一个用于重新加载页面的链接。接下来，在 <script> 部分，将四个不同的 PopDown() 调用附加到图片的不同 onmouseover 事件上。

当你将鼠标移过任何图片时，它会收起然后隐藏，其他图片会全部移动以占据它之前占用的空间。这就是为什么它们上方有 "Reload" 链接，以便你可以重新加载示例并再次观看。

花些时间尝试每种收起类型，并注意它们之间的不同之处。例如，deflate() 插件会实时减小对象的尺寸，导致其他对象在对象收缩时重新定位，而 ZoomDown() 插件先将对象缩小，然后折叠其宽度和高度。你也可以尝试 w 和 h 参数，看看它们如何改变收起效果类型。

### 插件

```
function PopDown(id, type, w, h, msecs, interruptible)
{
    if (id instanceof Array)
    {
        for (var j = 0 ; j < id.length ; ++j)
            PopDown(id[j], type, w, h, msecs, interruptible)

        return
    }

    if (type == 'fade')
    {
        FadeOut(id, msecs, interruptible,
            InsVars("Hide('*1')", id))
    }
    else if (type == 'inflate')
    {
        Deflate(id, w, h, msecs, interruptible,
            InsVars("Hide('*1')", id))
    }
    else if (type == 'zoom')
    {
        ZoomDown(id, w, h, msecs, 1, interruptible,
            InsVars("Hide('*1')", id))
    }
    else if (type == 'instant') Hide(id)

    O(id).PO_IsUp = false
}
```

## 插件 62 PopUp()

这是 PopDown() 的配套插件。有了它，你可以弹出之前已收起的对象。图 8-3 扩展了 PopDown() 插件中的示例，提供了四个 span 元素，你可以将鼠标移入和移出，以收起对象并再次将其弹回。

### 关于插件

此插件接受一个对象，然后使用多种样式之一恢复其状态。它需要以下参数：

- **id** 一个对象或对象 ID，或对象和/或对象 ID 的数组
- **type** 展开类型，可选 'fade'、'inflate'、'zoom' 或 'instant'
- **w** 如果为 true 或 1，对象的宽度（如适用）将扩展
- **h** 如果为 true 或 1，对象的高度（如适用）将扩展
- **msecs** 过渡应花费的毫秒数，但类型 'instant' 除外，它不使用计时
- **interrupt** 如果为 true 或 1，插件可通过对同一对象的另一次调用来中断

### 变量、数组和函数

| j | 如果 id 是数组，用于遍历 id 的局部变量 |
| --- | --- |
| PO_IsUp | id 的属性，如果已收起则为 false，否则表示已展开 |
| FadeIn() | 随时间淡入对象的插件 |
| Relate() | 随时间扩展对象尺寸的插件 |
| ZoomRestore() | 围绕其中心点放大对象的插件 |
| Hide() | 显示已隐藏对象的插件 |
| InsVars() | 将值插入字符串的插件 |

图 8-3 使用此插件，你可以再次弹出对象。

![](img/faacab81da20861e0f8059a56e67dfa4_249_0.png)

### 工作原理

此插件在开始处有常规代码，如果 id 是数组则遍历它，并递归地将每个元素传回自身以单独处理，如下所示：

```
if (id instanceof Array)
{
    for (var j = 0 ; j < id.length ; ++j)
        PopUp(id[j], type, w, h, msecs, interruptible)
    return
}
```

接下来，由于对象之前已使用 Hide() 插件隐藏，因此通过调用 Show() 将其显示：

```
Show(id)
```

如果 type 为 'instant'，此时只需完成这些操作。如果不是，一组 if ... else if() 语句将根据 type 中的值调用 FadeIn()、Relate() 或 ZoomRestore() 插件之一，如下所示：

```
if (type == 'fade')
    FadeIn(id, msecs, interruptible)
else if (type == 'inflate')
    Relate(id, w, h, msecs, interruptible)
else if (type == 'zoom')
    ZoomRestore(id, w, h, msecs, 1, interruptible)
```

最后，将 id 的 PO_IsUp 属性设置为 true，以向其他插件指示对象（或正在）展开。

```
O(id).PO_IsUp = true
```

### 使用方法

使用此插件的方式与 PopDown() 相同，用于将对象恢复到其原始状态。以下示例扩展了 PopDown() 插件，使图片既可以收起又可以弹回：

```
<center>
<span id='11'>Image 1</span> |
<span id='12'>Image 2</span> |
<span id='13'>Image 3</span> |
<span id='14'>Image 4</span>
<br />
<img id='a1' src='avatar1.jpg' align='left' />
<img id='a2' src='avatar2.jpg' align='left' />
<img id='a3' src='avatar3.jpg' align='left' />
<img id='a4' src='avatar4.jpg' align='left' />
```

