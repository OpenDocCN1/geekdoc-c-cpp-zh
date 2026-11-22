

（这就是optgroup名称的由来）带有一个在列表中显示但不能作为表单字段“答案”被选中的标签。例如，代码片段

```
<select name="grades">
  <optgroup label="Good Grades">
    <option value="A">A</option>
    <option value="B">B</option>
  </optgroup>
  <optgroup label="Average Grades">
    <option value="C">C</option>
  </optgroup>
  <optgroup label="Bad Grades">
    <option value="D">D</option>
    <option value="F">F</option>
  </optgroup>
</select>
```

生成一个如下所示的下拉列表：

好成绩
A
B
平均成绩
C
坏成绩
D
F

在这种情况下，只有 A、B、C、D 和 F 可选，但 <optgroup> 标签是可见的。

## 文本字段、文本区域和其他输入类型

本章前面提到的 <input type="text"> 属性仅允许用户输入单行文本。当你希望在单个输入项中允许多行文本时，请使用 <textarea> 和 </textarea> 标签创建文本区域，而不仅仅是文本字段。你在这两个标签之间包含的任何文本都将显示为该框中的默认条目。以下是清单 15.1 中的示例：

```
<textarea id="message" name="message" rows="7" cols="55">Your
message here...</textarea>
```

你可能已经猜到，rows 和 cols 属性控制输入框中可容纳的文本行数和列数。cols 属性不如 rows 属性精确，它近似表示一行文本可容纳的字符数。不过，文本区域框确实有滚动条，因此用户可以输入比显示区域所容纳的更多文本。

text 和 textarea 对象还有一些你可以使用的 JavaScript 方法：

- focus() 将焦点设置到字段。这会将光标定位在字段中，并使其成为当前字段。

- blur() 正好相反；它从字段中移除焦点。

- select() 选中字段中的文本，就像用户用鼠标可以做的那样。所有文本都被选中；无法只选中部分文本。

你还可以使用事件处理程序来检测文本字段值何时更改。text 和 textarea 对象支持以下事件处理程序：

- onFocus 事件在文本字段获得焦点时发生。

- onBlur 事件在文本字段失去焦点时发生。

- onChange 事件在用户更改字段中的文本然后移出该字段时发生。

- onSelect 事件在用户选中字段中部分或全部文本时发生。不幸的是，无法确切知道选中了文本的哪一部分。（如果使用前面描述的 select() 方法选中了文本，则不会触发此事件。）

如果使用，这些事件处理程序应包含在 <input> 标签声明中。例如，以下文本字段包含一个显示警告的 onChange 事件：

```
<input type="text" name="text1" onChange="window.alert('Changed.');">
```

不过，让我们暂时回到基本的 <input> 元素，因为 HTML5 为输入提供了比简单的“text”多得多的类型选项，例如内置日期选择器。缺点是并非所有浏览器都完全支持其中许多选项（例如内置日期选择器）。以下是几种完全支持但本课未详细讨论的不同输入类型：

- type="email"——这显示为常规文本字段，但使用表单验证时，内置验证会检查它是否是格式正确的电子邮件地址。某些移动设备默认会显示相关键（例如 @ 符号），而无需额外的用户交互。

- type="file"*——此输入类型打开一个对话框，以便你在计算机上搜索要上传的文件。

- type="number"*——与为每个数字创建带有 <option> 标签的 <select> 列表不同，此类型允许你指定 min 和 max 值以及数字之间的步长，以在浏览器端自动生成列表。你可以在清单 15.1 中看到此用法。

- type="range"——与刚才介绍的 number 类型非常相似，此类型允许你指定 min 和 max 值以及数字之间的步长，但在此情况下，它显示为水平滑块。

- type="search"——这显示为常规文本字段，但带有额外控件，有时用于允许用户使用 x 或类似字符清除搜索框。

- type="url"——此输入类型显示为常规文本字段，但使用表单验证时，内置验证器会检查它是否是格式正确的 URL。某些移动设备默认会显示相关键（例如 .com 虚拟键），而无需额外的用户交互。

你可以使用 https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input 中的图表，随时了解这些和其他 <input> 类型的状态。

## 使用 HTML5 表单验证

HTML5 的许多功能让 Web 开发者非常高兴。其中最简单却最能改变生活的功能可能就是包含表单验证。在 HTML5 表单验证存在之前，我们必须创建复杂的基于 JavaScript 的表单验证，这让所有相关人员都头疼不已。

但现在不再如此！HTML5 默认验证表单，除非你在 <form> 元素中使用 novalidate 属性。当然，如果你在表单字段本身中没有使用 required 属性，那么就没有什么可验证的。如前一节所学，字段不仅会针对内容（任何内容）进行验证，还会根据其类型进行验证。例如，在清单 15.1 中，我们有一个电子邮件地址的必填字段：

```
<p><label class="question" for="the_email">What is your e-mail address?</label>
<input type="email" id="the_email" name="the_email"
placeholder="Please use a real one!"
size="50" required></p>
```

在图 15.2 和 15.3 中，你可以看到表单会自动验证内容是否存在，但当你尝试在字段中输入垃圾字符串而不是电子邮件地址时，它还会“惩罚”你。

![](img/fd1a045802321d7c8ab685a617971216_419_0.png)

**图 15.2** 在必填字段中没有内容的情况下尝试提交表单会导致验证错误。

### 注意

电子邮件地址的验证始于输入看起来像电子邮件地址，终于此。这种模式匹配确实是你对电子邮件地址可以进行的唯一类型的“验证”，除非进行耗时的后端处理脚本。

你可以使用 `<input>` 字段的 `pattern` 属性来指定自己的模式匹配要求。`pattern` 属性使用正则表达式，这是一个足够庞大、足以单独成书的话题。但请看一个小示例。如果你想确保 `<input>` 元素仅包含数字和字母（无特殊字符），可以使用以下内容：

```
<input type="text" id="the_text" name="the_text"
placeholder="Please enter only letters and numbers!"
size="50" pattern="[a-z,A-Z,0-9]" required >
```

这里的模式表示，如果字段中包含 a 到 z 之间的任何字母、A 到 Z 之间的任何字母（区分大小写）以及 0 到 9 之间的任何数字，则有效。要了解有关正则表达式的更多信息而无需购买整本书，请查看 http://regexone.com/ 上的在线教程。

![](img/fd1a045802321d7c8ab685a617971216_420_0.png)

**图 15.3** 在期望电子邮件地址的字段中尝试提交格式错误的内容会导致验证错误。

## 提交表单数据

表单通常包含一个按钮，用于将表单数据提交到服务器上的脚本或调用 JavaScript 操作。在本章剩余部分中，我们将先介绍一些 JavaScript 操作，然后转向使用 PHP 进行后端处理。

说到那个按钮——你可以使用 value 属性在提交按钮上放置任何你喜欢的标签：

```
<input type="submit" value="Place My Order Now!">
```

除非使用 CSS 更改样式，否则灰色按钮的大小会调整以适应 value 属性中的标签。当用户单击它时，表单上的所有数据项都会发送到表单 action 属性中指定的电子邮件地址或脚本。

你还可以包含一个重置按钮，它会清除表单上的所有条目，以便用户在改变主意或出错时可以重新开始。使用以下内容：

```
<input type="reset" value="Clear This Form and Start Over">
```

如果标准提交和重置按钮看起来有点单调，请记住你可以使用 CSS 为它们设置样式。如果这还不够好，你会很高兴地知道，有一种简单的方法可以用自己的图形替换这些按钮。要为提交按钮使用你选择的图像，请使用以下内容：

```
<input type="image" src="button.gif" alt="Order Now!">
```

button.gif 图像会显示在页面上，当用户单击 button.gif 图像时，表单也会被提交。你可以包含通常与该标签一起使用的任何属性，例如 alt 和 style。

表单元素还包含一种通用按钮类型。在 <input> 标签中使用 type="button" 时，你会得到一个本身不执行任何操作的按钮，但可以使用 JavaScript 事件处理程序（例如 onclick）为其分配操作。

## 使用 JavaScript 处理表单事件

表单对象有两个方法：submit() 和 reset()。你可以使用这些方法自行提交数据或重置表单，而无需用户单击按钮。这样做的一个原因是，当用户单击图像或执行通常不会提交表单的其他操作时提交表单。

### 注意

> 如果使用 submit() 方法将数据发送到服务器或通过电子邮件发送，大多数浏览器都会提示用户验证是否要提交信息。无法在用户不知情的情况下完成此操作（而且在用户不知情的情况下绝不应该对数据做任何事情）。

表单对象有两个事件：Submit 和 Reset。你可以在定义表单的 <form> 标签内为这些事件指定一组 JavaScript 语句或函数调用。

