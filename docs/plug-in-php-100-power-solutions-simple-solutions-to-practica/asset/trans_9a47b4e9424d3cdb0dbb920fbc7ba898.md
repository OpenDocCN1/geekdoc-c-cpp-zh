

注意 如前所述，当使用在一个或多个维度上具有奇数值的对象时，在翻转过程中可能会出现水平或垂直方向轻微的一像素抖动。这种情况发生是因为不同浏览器对小数进行四舍五入的方式存在差异，插件通过记住翻转前对象的位置并在之后恢复它们来修复此问题。尽管几乎不可察觉，但如果您希望避免这种微小的干扰，则应仅使用具有偶数值的维度。在使用 Flip() 之前调用 Resize() 插件，可以很容易地确保这一点。

## 插件

```
function Flip(id1, id2, w, h, msecs, pad)
{
 if (O(id1).ZO_Flag || O(id2).ZO_Flag) return

 var swap = "ChainThis('VisibilityToggle(\'#1\')')"
 var fast = "ZoomToggle('#1', #2, #3, 1, #4, 0)"
 var slow = "ZoomToggle('#1', #2, #3, #4, #5, 0)"

 Chain(Array(
  InsVars(slow, id1, w, h, msecs / 2, pad),
  InsVars(fast, id2, w, h, pad),
  InsVars(swap, id2),
  InsVars(slow, id2, w, h, msecs / 2, pad),
  InsVars(slow, id1, w, h, msecs / 2, pad),
  InsVars(fast, id1, w, h, pad)
 ))
}
```

## HoverSlide()

该插件将对象放置在浏览器的一个边缘上，只露出一小部分，其余部分隐藏。当您将鼠标移到其上时，对象会滑出到窗口中以显示自身，然后在您移开鼠标时再滑回去。

图 7-8 显示了一个附加到浏览器顶部的对象，只显示钢琴的琴键。在图 7-9 中，鼠标已移过键盘并将对象滑入浏览器以显示自身。

### 关于插件

该插件将对象放置在浏览器边界的一个边缘上，大部分不可见，位于浏览器外部，只显示一小块区域，您可以将鼠标移到其上使对象滑入和滑出。它需要以下参数：

- **id** 对象或对象 ID——不能是对象数组
- **where** 对象应附加到的边缘，可选 'top'、'left'、'right' 和 'bottom'

图 7-8
对象附加到浏览器顶部，仅显示其底部。

![](img/faacab81da20861e0f8059a56e67dfa4_231_0.png)

- **offset** 对象相对于边缘左侧或顶部的偏移量——如果 offset 是数字，则该量为精确的像素偏移量；但如果它是以 % 符号开头的字符串（例如“%50”），则对象将沿边缘按该百分比放置
- **showing** 对象必须伸入浏览器的像素数
- **msecs** 对象滑入或滑出所需的毫秒数

图 7-9
将鼠标移到对象上方后，它会滑入视野。

![](img/faacab81da20861e0f8059a56e67dfa4_231_1.png)

### 变量、数组和函数

| 变量/函数 | 描述 |
|---|---|
| w & h | 包含 id 可沿边缘放置的最远位置的局部变量 |
| o | 包含沿边缘或沿边缘向下显示 id 的位置（像素）的局部变量 |
| t | 包含 id 滑出时未显示的对象部分（像素）的局部变量 |
| u | 包含动画步骤数的局部变量 |
| x, y | 包含 id 左上角坐标的局部变量 |
| s | 包含滑动时每步移动 id 的量的局部变量 |
| ox, oy | 在更新 id 的 HS_X 和 HS_Y 属性时使用的局部变量 |
| HS_X, HS_Y | 包含 id 左上角坐标的属性 |
| HS_IID | id 的属性，用于清除由 setInterval() 设置的重复中断 |
| INTERVAL | 包含值 30 的全局变量 |
| TP, BM, LT, RT | 代表 'top'、'bottom'、'left' 和 'right' 的全局变量 |
| onmouseover | 当鼠标移过 id 时附加到 id 的事件 |
| onmouseout | 当鼠标移出 id 时附加到 id 的事件 |
| Math.max() | 返回两个值中较大值的函数 |
| Math.min() | 返回两个值中较小值的函数 |
| setInterval() | 启动重复中断的函数 |
| clearInterval() | 结束重复中断的函数 |
| substr() | 返回字符串一部分的函数 |
| GetWindowWidth() | 返回浏览器宽度的插件 |
| GetWindowHeight() | 返回浏览器高度的插件 |
| W() | 返回对象宽度的插件 |
| H() | 返回对象高度的插件 |
| GoTo() | 将对象移动到新位置的插件 |
| SlideIn() | 启动 id 滑入浏览器的子函数 |
| SlideOut() | 启动 id 滑出浏览器的子函数 |
| DoSlideIn() | 执行滑入动画的子子函数 |
| DoSlideOut() | 执行滑出动画的子子函数 |

### 工作原理

该插件首先通过获取浏览器宽度，减去 id 的宽度，并将结果放在 w 中，来找到 id 可沿边缘放置的最远位置。变量 h 也为垂直边缘计算，如下所示：

```
var w = GetWindowWidth() - W(id)
var h = GetWindowHeight() - H(id)
```

接下来，如果 offset 是数字，则变量 o 设置为零；如果 offset 是以 % 字符开头的字符串，则 o 被赋值为将参数的数值部分除以 100 所得的值。在第一种情况下，零的值将稍后表示 offset 中传入了精确的像素偏移量；但在第二种情况下，已为 id 的位置指定了沿边缘的百分比距离，该值现在位于 o 中。执行此操作的代码如下：

```
var o = offset[0] == '%' ? 0 : offset.substr(1) / 100
```

### 如果选择了左侧或右侧边缘

接下来，插件需要确定将使用哪个边缘，因此它首先将 where 的值与全局变量 LT 和 RT（分别包含字符串 'left' 和 'right'）进行测试。如果是其中之一，则执行以下代码：

```
var t = W(id) - showing
var u = Math.min(t, msecs / INTERVAL)
var x = where == LT ? t - u : w + t
var y = o ? h * o : offset
var s = t / u
```

这将 id 默认不显示的部分赋给 t，然后 u 被赋值为动画在 msecs 毫秒内完成所需的步骤数。之后，通过再次检查 where 参数是否包含 'left'（即 LT 的值）来确定 x 和 y 坐标。如果是，则表示正在使用左侧边缘，因此 x 设置为 -t，这将 id 放置在屏幕外足够远的位置，使得只有 showing 像素的对象可见。否则，x 将以类似方式设置为将对象移出屏幕右侧边缘。

y 变量的计算方式类似，如果 o 为零，则设置为 offset 中的值（换句话说，是请求沿边缘的绝对偏移量）；否则设置为 h * o，因为 o 是一个分数值，表示对象应位于边缘上的百分比，而 h 是对象可能出现的每条边缘的最大距离。

最后，s（即每帧滑动中 id 应移动的步长）通过将 t（id 默认不显示的部分）除以 u（使动画持续 msecs 毫秒所需的步骤数）来计算。插件动画阶段将使用所有这些变量。

### 如果选择了顶部或底部边缘

如果为对象的放置选择了顶部或底部边缘，则会进行非常类似的一组计算以获取 t、u、x、y 和 s 所需的值，如下所示：

```
var t = H(id) - showing
var u = Math.min(t, msecs / INTERVAL)
var x = o ? w * o : offset
var y = where == TP ? -t : h + t
var s = t / u
```

### 设置事件

设置部分的最后几行代码将 id 移动到位置 x,y；将每个值的副本存储在 HS_X 和 HS_Y 属性中；并设置 onmouseover 和 onmouseout 事件，分别调用 SlideIn() 和 SlideOut() 子函数：

```
GoTo(id, x, y)
O(id).HS_X = x
O(id).HS_Y = y
O(id).HS_Y = y
O(id).onmouseover = SlideIn
O(id).onmouseout = SlideOut
```

### SlideIn() 子函数

该函数的任务是在鼠标移过对象的任何部分时将对象滑入视野。它首先通过调用 clearInterval() 取消任何先前运行的常规中断（例如，如果对象正在滑出过程），然后设置一个新的常规中断到 DoSlideIn() 子函数，如下所示：

```
if (O(id).HS_ID) clearInterval(O(id).HS_ID)
O(id).HS_ID = setInterval(DoSlideIn, INTERVAL)
```

所有动画都在此子函数中进行。不过，首先为了使用更小、更易管理的变量名，ox 和 oy 被赋予 id 的 HS_X 和 HS_Y 属性中的值。这些是 id 左上角的位置：

```
var ox = O(id).HS_X
var oy = O(id).HS_Y
```

接下来，一组 if... else if... 语句通过将 where 参数与全局变量 TP、BM、LT 和 RT 进行检查，来测试正在使用的边缘是顶部、底部、左侧还是右侧。然后，只要 id 仍有进一步移动的空间，ox 或 oy 的值就会按步长 s 增加或减少。否则，如果没有进一步移动需要进行，则调用 clearInterval() 函数来停止重复中断，如下所示：

```
if (where == TP && oy < 0) oy = Math.min(0, oy + s)
else if (where == BM && oy > h) oy = Math.max(h, oy - s)
else if (where == LT && ox < 0) ox = Math.min(0, ox + s)
else if (where == RT && ox > w) ox = Math.max(w, ox - s)
else clearInterval(O(id).HS_ID)
```

