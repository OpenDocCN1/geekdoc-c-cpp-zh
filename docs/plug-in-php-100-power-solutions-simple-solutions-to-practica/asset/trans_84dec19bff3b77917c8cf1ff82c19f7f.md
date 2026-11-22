

如果是这种情况，会创建局部字符串 temp，并使用局部变量 j 作为索引遍历 calls 数组。这样做是因为链式重复的方式是不断将整个链作为新链的单个语句传递。要理解这一点，请考虑以下伪代码：

```
if expr is true then-
    Add this statement to a chain
    Also add this statement
    Then add this statement
    Now add all of the above including the if statement to the chain
```

这里发生的情况与 While() 插件中的代码所做的相同。它首先计算表达式，如果为真，则将其传递的所有语句发送到 Chain() 插件。然后它还会发送所有前面的语句，以便在第一个序列执行完毕后，if() 语句及其关联的调用会再次出现，并再次传递给 While() 插件进行处理。

## 如何将对 While() 的额外调用添加到链中

本质上，前面的操作是将对 While() 的调用作为链中的一项添加进去。为此，从 calls 数组中提取每个元素并将其追加到字符串 temp。

这是因为稍后将被调用的 Chain() 插件不接受本身就是数组的数组元素。相反，此类元素必须是字符串值，稍后将通过调用 eval()（由 NextInChain() 插件执行，发生在语句轮到执行时）转换为数组。创建 temp 的代码如下：

```
var temp = '' ;
for (var j = 0 ; j < calls.length ; ++j)
    temp += '"' + calls[j].replace(/"/g, '\\"') + '",
```

每次循环时，都会提取 calls[j] 中的值，并使用 replace() 函数转义任何双引号，将其从 " 更改为 \"。因为每个字符串段的开头和结尾都会添加一个双引号（后跟一个逗号），所以字符串内部出现的任何未转义的双引号都会与外部引号冲突并导致语法错误，就像以下语句会失败一样：

```
string = "She said "Hello""
```

带有转义双引号的此语句的正确版本是：

```
string = "She said \"Hello\""
```

## 组装后的字符串

假设 chain 包含以下两个字符串：

```
FadeOut('obj', 50, 0)
FadeIn('Obj', 50, 0)
```

经过前面代码处理后，它将变成以下字符串：

```
"FadeOut('obj', 50, 0)", "FadeIn('obj', 50, 0)",
```

现在我们有一个字符串，可以与包含 Array() 单词的另一个字符串合并，在删除最后一个逗号后看起来如下：

```
Array("FadeOut('obj', 50, 0)", "FadeIn('obj', 50, 0)")
```

然后可以使用 eval() 函数将此字符串求值回数组。如前所述，需要删除最后一个逗号，这是通过以下代码行完成的，它使用 substr() 函数将其修剪掉：

```
temp = temp.substr(0, temp.length -1)
```

temp 中的新字符串现在已准备好转换为最终字符串，以作为链的一部分添加到 calls 数组中，这是通过以下语句完成的：

```
calls.push(InsVars("While ('#1', Array(#2)", expr, temp))
```

这使用 InsVars() 插件将 expr 中的值和 temp 中刚刚组装的字符串插入到传递给 push() 调用的字符串中。

在前面的 calls.push() 语句中，如果 expr 的内容只是数字 1（一个始终为真的表达式），则整个新字符串将如下所示：

```
While('1', Array("FadeOut('obj', 50, 0)", "FadeIn('obj', 50, 0)"))
```

如您所见，这是对 While() 插件本身的一个格式完美的调用，事实上，它将始终与您的代码在第一种情况下对插件所做的调用完全相同。

## 如何使用它

使用此插件比解释其工作原理要简单得多。您只需调用 While()，将其传递一个字符串表达式和一个要在表达式求值为真时链式调用的调用数组，如下所示：

```
var c = 0
While("c++ < 3", Array("FadeIn('obj', 50, 0)", "FadeOut('obj', 50, 0)"))
```

在这里，变量 c 被赋值为 0，然后调用 While()，将其传递表达式 c++ < 3。每次链重复时，c 的值都会递增，直到达到 3，此时表达式将求值为假，因此 While() 将结束。在此示例中，对象 'obj' 将闪烁三次，然后变得不可见。

下面是一个更有趣的示例，它动画化了一艘在海上航行的船，包括淡入淡出等效果：

```
<div id='sea'></div>
<img id='ship' src='ship1.png' />
<script>
window.onload = function()
{
    width = GetWindowWidth()
    height = GetWindowHeight()
    x = width - 200
    y = height - 150

    Locate("sea", ABS, 0, height - 50)
    Resize("sea", width, 50)
    S(document.body).backgroundColor = '#b7d4dc'
    S("sea").backgroundColor = '#90a5a6'
    Locate("ship", ABS, 0, y)

    While("KEY_PRESS != ' '",
        Array(
            "FadeIn('ship', 500, 0)",
            "InsVars('Slide('ship', #1, #2, #3, #4, 5000,0)', 0, y, x, y),
            "FadeOut('ship', 500, 0)",
            "InsVars('CallBack("GoTo('ship', #1, #2)")', 0, y)
        )
    )
}
</script>
```

这两行 HTML 设置了一个 div 来表示大海，并显示一艘帆船的图片。接下来，`<script>` 部分首先获取浏览器的宽度和高度，并将 `x` 和 `y` 设置为帆船在调用 `Slide()` 插件时使用的值。

之后，大海被赋予“绝对”属性，以便可以将其放置在精确位置，然后调整大小，使其占据浏览器底部 50 像素。为了表示天空和海洋的颜色，`document.body` 对象的背景颜色被更改，而“sea”对象的背景颜色也被更改。最后，船被定位在起始位置 0, y。

本示例的最后部分是 `While()` 语句，它传递以下表达式：

"KEY_PRESS != ' '"

KEY_PRESS 是一个全局变量，会自动设置为最后按下的键的值，因此此表达式将在按下空格键之前一直返回 true。

调用链中的前三个语句很明显；它们让船淡入，在浏览器中移动，然后淡出。然而，最后一个调用更有趣一些，因为它是使用 `CallBack()` 插件将一个不可链式的插件（在此例中为 `GoTo()`）转换为可链式插件的示例，仅针对这一次调用。

它使用 `InsVars()` 插件将变量和值插入到包含 `GoTo()` 调用的字符串中。然后将此字符串放在 `CallBack()` 调用内，使其变得可链式。

因此，第四个语句将船移回起始位置，为它的下一次航行做准备——前提是空格键仍未被按下。

注意 因为传递给 While() 语句的表达式仅在每个调用链开始时进行测试，所以整个链总会在停止前执行完毕。如果您需要比这更精确的控制，可以始终清空全局数组 CHAIN_CALLS（它包含链中的所有项目）。这将在当前语句执行完毕后停止链，可以通过执行语句 CHAIN_CALLS.length = 0 来完成。如果您需要对用户输入做出更快速的反应，While() 语句不是您最好的插件选择，而应该考虑创建一些事件驱动的代码。

## 插件

```
function While(expr, calls)
{
    if (eval(expr))
    {
        var temp = '';
        for (var j = 0 ; j < calls.length ; ++j)
            temp += '"' + calls[j].replace(/"/g, '\\"') + '",';
        temp = temp.substr(0, temp.length - 1);
        calls.push(InsVars("While('#1', Array(#2)", expr, temp));
        Chain(calls);
    }
}
```

## Pause()

在动画过程中，您经常需要让它暂停一段时间，可以使用 Pause() 插件来实现。使用它，您可以指定以毫秒为单位的时间段，直到链中的下一个插件被调用。在图 7-4 中，前一个插件 While() 的示例在链中插入了几个额外命令，这些命令将缩放

图 7-4 JavaScript 中的插件：Windows Internet Explorer 将时间延迟插入链中

![](img/faacab81da20861e0f8059a56e67dfa4_220_0.png)

