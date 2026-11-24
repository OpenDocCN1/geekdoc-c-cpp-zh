

| 筛选器 | 描述 |
| :--- | :--- |
| :input | 返回所有在收集输入数据中起作用的元素 |
| :text | 返回 type 属性为 text 的所有 input 元素 |
| :password | 返回 type 属性为 password 的所有 input 元素 |
| :checkbox | 返回 type 属性为 checkbox 的所有 input 元素 |
| :radio | 返回 type 属性为 radio 的所有 input 元素 |
| :submit | 返回 type 属性为 submit 的所有 input 元素 |
| :reset | 返回 type 属性为 reset 的所有 input 元素 |
| :image | 返回 type 属性为 image 的所有 input 元素 |
| :button | 返回 type 属性为 button 的所有 input 元素 |
| :file | 返回 type 属性为 file 的所有 input 元素 |
| :hidden | 返回 type 属性为 hidden 的所有 input 元素 |
| :enabled | 返回当前已启用的所有 input 元素 |
| :disabled | 返回当前已禁用的所有 input 元素 |
| :checked | 返回当前已选中的所有 input 元素 |
| :selected | 返回当前已选中的所有 input 元素 |

特别是 :input 筛选器，指的是你可能在页面表单中找到的所有逻辑输入元素，而不仅限于 <input> 元素。事实上，它还会选取用于显示多行文本框和列表的 <textarea> 和 <select> 元素。表 21-5 中的筛选器为选择同类元素提供了便捷的快捷方式，在功能上等同于其他合法的 jQuery 选择器。例如，:checkbox 等同于以下内容：

```
form input[type=checkbox]
```

如表 21-5 所示，还有其他实用的辅助筛选器可用于获取页面表单中当前启用或禁用的所有输入元素，以及当前选中的所有复选框和单选按钮。

## 筛选器 vs. 查找

要进一步限制查询，可以在封装集上使用 find 或 filter 函数。当然，两者不相同。filter 函数会在当前封装集中查找匹配的元素，而不会查看 DOM 中的后代元素。find 函数则相反，它会在封装集中的每个元素内部查找与表达式匹配的元素。不过，在这样做时，该函数会探索封装集中每个元素的 DOM。

## 操作封装集

jQuery 的强大主要源于其强大的查询语言，该语言允许你选择几乎可以想到的任何 DOM 元素组合。然而，如果没有一套丰富的预定义操作来应用于所选元素，查询语言也不会有多大用处。jQuery 库提供了大量可应用于封装集内容的函数。我们已经了解了如何枚举封装集的内容；现在让我们继续进行更具体的操作。

如前所述，函数调用可以链式调用，因为查询返回的任何封装集本身也是另一个 jQuery 对象，可以进一步查询。以下表达式完全没问题：

```
$("selector").hide().addClass("hiddenElement");
```

它首先会隐藏所有匹配的元素，然后为每个元素添加特定的 CSS 类。然而，在 jQuery 中，并非所有函数都返回 jQuery 对象。你必须意识到这一点，以避免出现棘手的脚本错误。链式调用充当值获取器（不返回 jQuery 对象）的函数是可以的，只要这些函数位于表达式的末尾即可。

> **重要** 在继续之前，值得回顾一下，这是一本 ASP.NET Web Forms 图书。这意味着，尽管版本 4 对生成控件 ID 的算法进行了更改，但你仍有可能最终使用复杂的控件层次结构，而不确切知道给定标记片段实际生成的 ID 是什么。如你在第 6 章“ASP.NET Core 服务器控件”中所见，此问题通过 ASP.NET 4 添加到 Control 类的 ClientIDMode 属性得到解决。获取 ASP.NET 控件客户端 ID 的一种简单方法——至少在 ASP.NET 控件输出单个 HTML 片段时——如下所示：
> 
> ```
> <script type="text/javascript">
>     var selector = "#<%= PanelAdvancedOptions.ClientID %> ";
>     ...
> </script>
> ```
> 
> 该代码块会捕获指定 ASP.NET 控件的 ClientID 属性值，并将其输出到脚本块中。

## 控制可见性

hide 和 show 函数允许你移除或显示与给定选择器匹配的所有元素。这些函数在构建动态视图时非常有帮助，此时你需要根据当前用户的选择调整下一个用户界面。以下是隐藏元素的方法：

```
<script type="text/javascript">
$(document).ready(function () {
$("#panelAdvancedOptions").hide();
});
</script>
```

要显示它，只需将 `hide` 的调用替换为 `show` 的调用即可。`show` 和 `hide` 方法最有趣的方面是内置对完成回调和效果的支持。以下是函数支持的完整签名：

```
$(selector).hide()
$(selector).show()
$(selector).hide(duration, callback)
$(selector).show(duration, callback)
$(selector).hide(duration, easing, callback)
$(selector).show(duration, easing, callback)
```

当指定 duration 时，函数在隐藏或显示元素时会执行动画。duration 参数表示动画运行所需的时间（以毫秒为单位）。你还可以指定一些描述性值，例如 `fast` 和 `slow`，它们对应固定值——具体为 200 毫秒和 600 毫秒。

easing 参数指示用于执行动画的内部函数。默认值为 `linear` 和 `swing`，它们对高度、宽度和不透明度进行动画处理。不同的效果只能通过插件实现。

回调函数在动画结束时运行。该函数不接收任何参数。然而，在回调的上下文中，表达式 `this` 指的是正在执行动画的元素。

```
$("#panelAdvancedOptions").show(1000, function () {
// Perform some action necessary when the panel is displayed.
// The panel takes 1 second of animation to display.
});
...
```

不带参数调用 `show` 和 `hide` 方法几乎等同于设置 `display` CSS 属性。唯一的区别是，所赋值会被缓存，以便通过 `toggle` 函数进行切换：

```
$("#panelAdvancedOptions").toggle();
```

上述调用会切换封装集中所有元素的可见性状态，显示隐藏的元素并隐藏可见的元素。

除了常规的 show 和 hide 方法外，你还可以通过特定动画（如滑动和淡入淡出）来应用可见性更改。方法列于表 21-6 中。

## 表 21-6. 可见性效果

| 函数 | 描述 |
|---|---|
| slideDown | 通过逐渐增加高度来显示任何匹配的元素 |
| slideUp | 通过逐渐减少高度来隐藏任何匹配的元素 |
| slideToggle | 反转当前滑动设置来显示或隐藏所有匹配的元素 |
| fadeIn | 通过逐渐降低不透明度来淡入任何匹配的元素 |
| fadeOut | 通过逐渐增加不透明度来淡出任何匹配的元素 |
| fadeTo | 将所有匹配元素的不透明度淡入淡出至指定不透明度 |

## 样式设置

为选定元素应用 CSS 类也很容易。如果你有兴趣仅调整单个 CSS 属性，可以使用 css 函数，如下所示：

```
$("form input").css(
    {'color' : 'blue',
     'background-color' : 'yellow',
     'border-style' : 'dashed'}
);
```

要处理整个 CSS 类，你可以使用专用函数，如表 21-7 所示。

## 表 21-7. 使用 CSS 类

| 函数 | 描述 |
|---|---|
| addClass | 将指定的 CSS 类添加到任何匹配的元素 |
| removeClass | 从任何匹配的元素中移除指定的 CSS 类 |
| toggleClass | 从任何匹配的元素中切换指定的 CSS 类，意味着如果元素未分配该类则会添加，如果当前已分配则会移除 |

## 绑定和解绑事件

多年来，在 HTML 页面中编写客户端按钮并显式附加到 JavaScript 事件处理程序一直很常见。以下是一个典型示例：

```
<input type="button" value="Click me" onclick="fnClick()" />
```

