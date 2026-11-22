

```
{
  Hide(Array('h1', 'h2', 'h3'))
  O('h1').onmouseover = function() { Show('h1') }
  O('h1').onmouseout = function() { Hide('h1') }
  O('h2').onmouseover = function() { Show('h2') }
  O('h2').onmouseout = function() { Hide('h2') }
  O('h3').onmouseover = function() { Show('h3') }
  O('h3').onmouseout = function() { Hide('h3') }
}
</script>
```

这一切都很简单直接。HTML 部分分为两部分。第一部分显示一个标题以及包含三个子标题的 span，第二部分显示三个 div，每个包含不同的 limerick。

然后 <script> 部分通过一次 Hide() 调用隐藏所有三个 div，该调用中传入一个对象 ID 数组。随后是六条语句，它们通过使用匿名内联函数，将 Hide() 或 Show() 插件附加到子标题的 onmouseover 或 onmouseout 事件上。

每当鼠标移到任何子标题上时，匹配的 div 将通过调用 Show() 显示出来。一旦鼠标移出子标题，就会进行匹配的 Hide() 调用将其再次移除。

## 将 JavaScript 放在 HTML 中

如你所见，我在创建网页中此类交互部分时，偏好在 HTML 和 JavaScript 之间保持强分离。我认为这样能让 HTML 更易读，也更容易更新。不过，如果你更倾向于在 HTML 中嵌入 JavaScript 调用，可以将三个 span 行替换为以下内容：

```
<span id='h1' onmouseover="Show('h1')" onmouseout="Hide('h1')">Beard Limerick's</span>
<span id='h2' onmouseover="Show('h2')" onmouseout="Hide('h2')">Bee Limerick's</span>
<span id='h3' onmouseover="Show('h3')" onmouseout="Hide('h3')">Chin Limerick's</span>
```

如果你确实选择这种附加到鼠标事件的方法，可以从 <script> 部分删除最后六条语句，但仍需保留初始的 Hide() 语句，以便在页面加载时隐藏所有 div。

## 插件

```
function Show(id, CB)
{
  S(id, 'display', 'block')
  O(id, 'HI_Flag', false)
  if (typeof CB != UNDEF) eval(CB)
}
```

## HideToggle()

本章的最后一个插件将 `Hide()` 和 `Show()` 插件合并为一个插件，用于在对象状态之间切换，而无需事先知道它处于哪种状态。图 5-15 显示了一段信息性段落，点击时会通过单次调用此插件将其替换为另一段。

### 关于插件

如果对象已显示，此插件会将其隐藏；如果对象已隐藏，则会将其显示。它需要以下参数：

- **id** 一个对象；一个对象 ID，或对象和/或对象 ID 的数组

### 变量、数组和函数

| 变量/函数 | 描述 |
| :--- | :--- |
| j | 如果 id 是数组，用于遍历 id 的局部变量 |
| HI_Flag | 由 Hide() 和 Show() 插件设置的标志。如果为 true，则对象隐藏；如果为 false 或未设置，则对象显示。 |
| display | id 的 style.display 属性 |
| Show() | 用于显示已隐藏对象的插件 |
| Hide() | 用于隐藏对象的插件 |

### 工作原理

此插件使用你之前见过几次的常规代码来遍历 id（如果它恰好是数组）。它使用 `instanceof` 运算符来判断，如果是数组，则局部变量 j 使用 `for ()` 循环遍历 id，并将数组的每个单独元素递归传回同一函数。数组处理完毕后，函数返回。

如果 id 不是数组，则检查 id 的 display 属性。如果其值不是 'none'，则对象可见，因此会调用 Hide() 插件。否则，对象可见，因此会调用 Show() 插件。

### 使用方法

要使用此插件，传入要隐藏或显示的对象。与大多数情况一样，你也可以传入对象 ID 或对象和/或对象 ID 的数组。以下示例说明了创建几个不同元素并在它们之间切换：

```
<div id='democrat'><h2>Democrat Info</h2>
The Democratic Party is one of the world's oldest parties, and<br />
has the most registered voters of any party in the world as of<br />
2004. It is considered to be left of center.</p>
<a id='democrat' href='#'>Click to see Republican info</a></div>
<div id='republican'><h2>Republican Info</h2>
The Republican Party is often called the Grand Old Party or the<br />
GOP, despite being the younger of the two major parties. It is<br />
considered to be right of center.</p>
<a id='republican' href='#'>Click to see Democrat info</a></div>
<script>
window.onload = function()
{
Hide('republican')
O('democrat').onclick = toggle
O('republican').onclick = toggle
function toggle()
{
HideToggle(Array('democrat', 'republican'))
}
}
</script>
```

在 HTML 部分，创建了两个 div，一个用于美国民主党信息，另一个用于美国共和党信息。在信息文本（摘自维基百科）之后，每个 div 还包含一个链接，用于显示备选信息。

在 `<script>` 部分，第二个 div（ID 为 'republican'）被隐藏，因此只显示一个 div。也可以隐藏另一个 div，但切换功能要正常工作，一开始必须隐藏其中一个。

然后进行两次附加，分别附加到两个 div 的 onclick 事件上。它们只是将 toggle() 函数附加到事件上，请记住，省略括号是将函数本身（而非函数返回值）附加到事件上。

最后，toggle() 函数调用 HideToggle() 插件，传入两个 div ID。由于一个显示、一个隐藏，切换两者会用一个替换另一个。

### 插件

```
function HideToggle(id, CB)
{
if (id instanceof Array)
{
for (var j = 0 ; j < id.length ; ++j)
HideToggle(id[j], CB)
return
}
if (S(id).display != 'none') Hide(id, CB)
else Show(id, CB)
}
```

## 第 6 章

### 移动与动画

从这一点开始，插件变得非常有趣，因为大部分核心函数已经介绍完毕。使用已概述的工具，本章中的插件使你能够在屏幕上滑动对象、随时间收缩和膨胀对象，并以多种方式缩放对象。利用所有这些，你只需几行代码即可创建非常出色的效果。

## 插件 43 Slide()

此插件允许你随时间将对象从一个位置滑动到另一个位置，因此可用于按需滑入元素、隐藏和显示对象，或创建动画效果。图 6-1 显示一张图片正在从浏览器左下角滑动到右上角的过程。

### 关于插件

此插件在一段时间内将对象从一个位置移动到另一个位置。它仅支持单个对象（不支持数组），因为如果有多个对象，只能看到最顶层的那个。因此，你只能向此插件传入一个对象或对象 ID。它需要以下参数：

- id 要么是一个对象，要么是一个对象 ID——不能是对象数组
- frx, fry id 初始位置的左上角
- tox, toy id 最终位置的左上角
- msecs 动画应耗费的毫秒数
- interruptible 如果为 true（或 1），此插件可被同一对象上的新调用中断；如果为 false（或 0），则调用不可中断

![](img/faacab81da20861e0f8059a56e67dfa4_159_0.png)

图 6-1 此插件随时间平滑滑动对象。

### 变量、数组和函数

| stepx | 每次水平移动量的局部变量 |
| --- | --- |
| stepy | 每次垂直移动量的局部变量 |
| count | 用于计步的局部变量 |
| len1 | 包含起点到终点距离的局部变量 |
| len2 | 动画中断并给出新坐标后，包含新起点到终点距离的局部变量 |
| SL_Flag | 分配给 id 的新属性：滑动进行中时为 true，否则为 false 或未设置 |
| SL_Int | 分配给 id 的新属性：如果此插件的上一次调用将滑动设置为不可中断，则为 true |
| SL_IID | 分配给 id 的新属性，用于停止重复中断 |
| INTERVAL | 值为 30 的全局变量 |
| Distance() | 用于计算两个位置之间距离的子函数 |
| DoSlide() | 用于执行滑动动画的子函数 |
| GoTo() | 用于将对象移动到新位置的插件 |
| setInterval() | 用于设置重复调用另一个函数的函数 |
| clearInterval() | 用于停止由 setInterval() 创建的中断的函数 |

### 工作原理

代码的第一部分测试 id 的 SL_Flag 属性是否存在。如果其值为 true（或 1），则 id 上的滑动已在进行中。使用的语句如下：

```
if (id.SL_Flag)
```

接下来，测试 id.SL_Int 属性。如果为 false，则此 id 上之前对 slide() 的调用会将该变量设置为指示函数不可中断，因此函数返回。

否则，允许中断插件，因此通过调用 clearInterval() 并传入 id 的 SL_IID 属性（由 SetInterval() 返回）来停止当前滑动。执行此操作的代码如下：

```
if (id.SL_Int) return
else clearInterval(id.SL_IID)
```

接下来，由于插件已被中断，有必要允许中断的滑动从之前停止的位置开始。此外，由于停止对象的坐标不会是传递给中断

