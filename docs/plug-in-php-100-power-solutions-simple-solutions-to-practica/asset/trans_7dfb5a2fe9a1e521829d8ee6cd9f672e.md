

这是一个示例，它从 FlyIn() 插件获取列表，并将每个条目附加到 onmouseover 事件以触发涟漪：

```
<b>How to become a millionaire:</b>
<li><font size='+4'><b>bob</b></font>
<span id='a'>Win the lottery!</span></li>
<li><font size='+4'><b>bob</b></font>
<span id='b'>Inherit millions</span></li>
<li><font size='+4'><b>bob</b></font>
<span id='c'>Marry a millionaire</span></li>
<li><font size='+4'><b>bob</b></font>
<span id='d'>Become a movie or pop star</span></li>
<li><font size='+4'><b>bob</b></font>
<span id='e'>Invest $130/month in stocks for 40 years!</span></li>
</ul>
</b>
<script>
window.onload = function()
{
O(Array('a', 'b', 'c', 'd', 'e'), 'onmouseover', ripple)
function ripple()
{
TextRipple(this, 1, 500)
}
}
</script>
```

为防止页面文本因涟漪中较大字符高度增加而向下移动，每个可触发涟漪的行前面都紧跟着 html <font size='+4'>&nbsp;</font>。这确保了行的高度始终设置为插件使用的最大 ++4 字体大小。你也可以使用 CSS 样式、表格或其他方法来包裹将要产生涟漪的行，防止它们移动自身或其他元素。

<script> 部分将对象数组连同事件名称 'onmouseover'（作为字符串）以及下面的 ripple 函数名称传递给 O() 插件。ripple 函数随后使用 this 关键字，它充当代表触发事件的对象的伪对象。这样可以避免向函数传递参数，使代码保持简短和简单。

### 插件

```
function TextRipple(id, number, msecs)
{
if (id instanceof Array)
{
for (var j = 0 ; j < id.length ; ++j)
TextRipple(id[j], number, msecs)
}
return
}

if (O(id).TR_Flag) return
else O(id).TR_Flag = true

var html = html(id)
var len = html.length
var freq = msecs / len
var ctrl = 0
var ctrl2 = 0
var iid = setInterval(DoTextRipple, freq)

function DoTextRipple()
{
    var temp = html.substr(0, ctrl)
    for (var j = 0 ; j < 7 ; j++)
        temp += InsVars("<font size='+1#+2</font>",
        4 - Math.abs(j - 3), html.substr(ctrl + j, 1))
    O(id).innerHTML = temp + html.substr(ctrl + j)

    if (++ctrl == len)
    {
        ctrl = 0

        if (++ctrl2 == number)
        {
            if (O(id).innerText) O(id).innerText = html
            else O(id).textContent = html
            O(id).TR_Flag = false
            clearInterval(iid)
        }
    }
}
```

## 第 10 章

### 音频和视觉效果

在本章中，有许多实用的插件可用于创建灯箱和幻灯片放映（或两者结合），制作用于放置广告或新闻更新的旋转广告牌，或在鼠标悬停时使对象脉动。还有插件可帮助你借助 Google Charts 创建专业外观的图表，通过单个函数调用以多种方式展示 YouTube 视频，以及响应事件或出于任何其他原因播放声音。

### Lightbox()

使用此插件，你可以在浏览器中央显示图像或任何对象，外部区域会变暗并按你指定的程度变为透明。用户随后可以以最小干扰查看这些对象，并只需单击即可关闭灯箱。图 10-1 展示了使用此插件显示的照片。

### 关于插件

此插件在浏览器中居中显示照片（或其他对象），并在其后的网页上覆盖一个变暗的边框。它需要以下参数：

- id 一个对象或对象 ID——这不能是数组
- col1 边框的起始颜色
- col2 边框的结束颜色
- opacity 边框的最终不透明度
- msecs 过渡所需的时间（以毫秒为单位）

图 10-1 使用此灯箱插件展示你喜爱的照片。

![](img/faacab81da20861e0f8059a56e67dfa4_319_0.png)

## 变量、数组和函数

| Variable/Function | Description |
|---|---|
| newdiv | 用于边框的新 div 对象 |
| LB_DIV | 新 div 的对象 ID |
| cursor | id 的样式属性，当鼠标悬停在 id 上时将鼠标光标设置为指针，表明它可点击 |
| overflow | document.body 的样式属性，在显示 id 期间设置为 'hidden' 以防止滚动 |
| zIndex | 边框和 id 的样式属性，设置为将它们置于浏览器最前端 |
| onclick | id 的事件，设置为在点击时关闭灯箱 |
| HID | 值为 'hidden' 的全局变量 |
| ABS | 值为 'absolute' 的全局变量 |
| ZINDEX | 包含迄今使用的最高 zIndex 属性的全局变量 |
| DismissLB() | 用于关闭灯箱的子函数 |
| Hide() | 用于隐藏对象的插件 |
| Show() | 用于显示先前隐藏对象的插件 |
| Position() | 用于设置对象样式 position 属性的插件 |
| Locate() | 用于设置对象样式 position 属性并将其移动到新位置的插件 |
| Resize() | 用于调整对象大小的插件 |
| Opacity() | 用于设置对象不透明度的插件 |
| Center() | 用于在浏览器中居中对象的插件 |
| GetWindowWidth() | 用于返回浏览器宽度的插件 |
| GetWindowHeight() | 用于返回浏览器高度的插件 |
| Fade() | 用于将对象不透明度渐变到新级别的插件 |
| FadeIn() | 用于将对象不透明度渐变到 100 的插件 |
| FadeOut() | 用于将对象不透明度渐变到 0 的插件 |
| ColorFade() | 用于在两种颜色之间渐变对象颜色的插件 |
| Chain | 用于按顺序链接两个或多个插件的插件 |
| InsVars() | 用于将值插入字符串的插件 |
| createElement() | 用于创建新 HTML 元素的函数 |
| setAttribute() | 用于设置 HTML 元素属性的函数 |
| appendChild() | 用于追加子 HTML 元素的函数 |

### 工作原理

此插件首先将鼠标悬停在 id 上时的光标设置为指针，以表明它可点击（这样做会关闭灯箱），如下所示：

```
S(id).cursor = 'pointer'
```

然后，如果这是插件第一次被调用，将创建一个 ID 为 'LB_DIV' 的新 div 对象并将其追加到 HTML 中，用作 id 周围的变暗边框——否则，该 div 之前已创建，因此跳过此代码：

```
if (!$('LB_DIV'))
{
    var newdiv = document.createElement('div')
    newdiv.setAttribute('id', 'LB_DIV')
    document.body.appendChild(newdiv)
}
```

接下来，将 document.body 的 overflow 属性设置为 'hidden' 以禁用网页滚动，然后通过调用 Hide() 隐藏边框和 id。这样可以在用户看不到这些操作的情况下移动和修改它们。

之后，将边框移动到浏览器左上角并调整大小以填充整个窗口，并将其 zIndex 属性设置为迄今使用的最高值（存储在 ZINDEX 中），如下所示：

```
$(document.body).overflow = HID
Hide(Array(id, 'LB_DIV'))
Locate('LB_DIV', ABS, 0, 0)
Resize('LB_DIV', GetWindowWidth(), GetWindowHeight())
$('LB_DIV').zIndex = ZINDEX
```

设置好边框后，接下来处理 id，将其不透明度设置为 0，通过调用 Position() 将其样式 position 属性设置为 'absolute'，从而将其从 HTML 中释放。接下来，将其 zIndex 设置为比边框高 1 的值，并且 ZINDEX 全局变量也会递增以包含这个更高的值：

```
Opacity(id, 0)
Position(id, ABS)
$(id).zIndex = ++ZINDEX
```

两个对象现已准备就绪，调用 Show() 插件以在浏览器中重新启用对象，并将 id 居中。接下来，新 div（ID 为 'LB_DIV'）在 msecs 毫秒内渐变到 opacity 指定的值，id 渐变到 100 的不透明度，边框的背景色在同一时间段内在 col1 和 col2 之间渐变，如下所示（请记住，FadeIn() 将对象从 0% 的不透明度渐变到 100%）：

```
Show(Array(id, 'LB_DIV'))
Center(id)
Fade('LB_DIV', 0, opacity, msecs)
FadeIn(id, msecs, 0)
FadeFade('LB_DIV', col1, col2, 'back', msecs, 1)
```

最后，在显示部分的代码中，将 id 的 onclick 事件设置为在点击时调用 DismissLB() 子函数，如下所示：

```
$(id).onclick = DismissLB
```

