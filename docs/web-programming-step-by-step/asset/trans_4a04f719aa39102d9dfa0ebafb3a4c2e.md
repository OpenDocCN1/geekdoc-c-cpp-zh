

## 示例 6.3 带有值属性的基本表单

```html
<form action="http://www.google.com/search">
<div>
Type your Google query:
<input name="q" value="Captain Planet" />
<input type="submit" value="Search Google" />
</div>
</form>
```

![](img/b9238616310716971170a44e5b96fc70_226_0.png)

| 属性 | 值 | 描述 |
|---|---|---|
| type | button, checkbox, file, hidden, password, radio, reset, submit, text, ... | 控件类型 |
| name | text | 控件的参数名称（应唯一） |
| value | text | 控件的“值”（取决于控件）；例如，在文本框上使用时，指定初始文本 |

## 表 6.1 常见输入属性

```html
<input name="q" value="Captain Planet" />
```

![](img/b9238616310716971170a44e5b96fc70_226_1.png)

在我们的表单中，消息文本、输入文本框和“提交查询”按钮都显示在同一行，尽管它们在 HTML 源代码中被换行符分隔。UI 控件是内联元素，因此必须嵌套在适当的块级元素中，页面才能是有效的 HTML。表单不是直接存储内联内容的有效块级元素，因此需要将控件放入其他元素中。我们选择将控件放入表单内的 `div` 元素中。

## 自我检查

- 1. 获取搜索词 "McCain" 的 Google 搜索结果会使用什么 URL 和查询字符串？获取从结果 #5 开始的 "Palin" 结果会使用什么 URL？
- 2. 表单控件上的 name 和 id 属性有什么区别？id 可以替代 name 吗？
- 3. value 属性在文本框控件上起什么作用？在提交按钮上呢？

## 6.2 表单控件

表单中有许多 HTML 元素表示用户界面控件或小部件。这些控件允许用户输入将发送到 Web 服务器的信息。本节介绍的控件包括按钮、单选按钮、复选框、下拉菜单、列表框、文本框和文本区域。这些控件在图 6.1 中所示。

| 控件 | 示例 |
|---|---|
| 文本框 | 在此处输入您的姓名 |
| 文本区域 | 在此处输入您的评论。 |
| 按钮 | 推我的按钮！ |
| 复选框 | 早上 下午 晚上 |
| 单选按钮 | 自取 送货 |
| 下拉菜单 | 教父 |
| 列表框 | 布鲁克林 曼哈顿 皇后区 |

图 6.1 HTML 用户界面控件

在本节的所有示例中，我们的表单都将使用 action URL http://www.webstepbook.com/params.php。这是作者设置的一个页面，仅用于回显发送到它的所有查询参数。

### 6.2.1 文本框

| 元素 | input |
|---|---|
| 描述 | 用于输入单行文本的框（内联） |
| 语法 | <input type="text" name="name" attributes /> |

最简单的表单输入类型是文本框，它允许用户输入街道地址、姓名或邮政编码等文本。HTML 有两种文本输入框：单行文本框和多行文本区域。

如前所述，文本框是使用 input 元素创建的。虽然不是必需的，但标签的 type 属性应设置为 text 以指示文本框。我们还将为标签提供一个具有唯一值的 name 属性。

文本框可以在其 input 标签中指定其他属性。value 属性指定要在框中显示的任何初始文本。size 属性指定文本框在屏幕上应显示的字符长度。用户仍然可以输入超过 size 个字符，但如果用户输入太多，部分文本将滚出视图。maxlength 属性限制用户可以输入到文本框中的最大字符数。

表 6.2 列出了文本框的有用属性。HTML5 引入了几种有用属性，例如在用户开始输入之前向框中添加“占位符”文本、最初将键盘焦点赋予特定表单字段，或指示给定字段是必填项或匹配某个文本模式。在旧浏览器中，这些新属性会被忽略。（我们将在 Web 安全章节中讨论其中一些属性，即用于验证输入的属性。）

| 属性 | 值 | 描述 |
| :--- | :--- | :--- |
| value | text | 文本框中显示的初始文本 |
| size | integer | 文本框的可见长度（字符数） |
| maxlength | integer | 可以输入到文本框中的最大字符数 |
| autocomplete | on, off | 是否提供文本建议以自动完成该字段 |
| autofocus | autofocus | 使控件最初接收键盘焦点 |
| novalidate | novalidate | 指示浏览器在提交前不检查值 |
| placeholder | text | 用户应输入内容的提示或示例；显示为浅灰色文本，当用户单击字段时消失 |
| pattern | regular expr. | 指示有效输入的正则表达式（后文将介绍） |
| required | required | 如果留空，浏览器是否应显示错误 |

表 6.2 文本框属性

示例 6.4 演示了两个文本框，其中一个设置了多个其他属性。

```html
<form action="http://www.webstepbook.com/params.php">
<div>
ID number:
<input type="text" name="idnumber" /> <br />
First name:
<input type="text" name="fname" size="30"
maxlength="20" value="Jethro" />
<input type="submit" />
</div>
</form>
```

![](img/b9238616310716971170a44e5b96fc70_228_0.png)

示例 6.4 文本框

请记住，文本框与所有其他 UI 控件一样，都是内联元素。如果我们希望它们分行显示，必须使用 br 标签将它们分开，或将它们封装在单独的块级元素（如 div）中。

| 元素 | textarea |
| :--- | :--- |
| 描述 | 用于输入多行文本的框（内联） |
| 语法 | `<textarea name="name" rows="height" cols="width">`<br>初始文本<br>`</textarea>` |

如果希望允许用户输入多行文本，请使用 textarea 元素。与 input 标签不同，textarea 不是自闭合标签。尽管它有多行且可能很大，但 textarea 被视为内联元素，必须封装在适当的块级元素中；例如，textarea 不能直接放在页面的 body 内。

放在开头 `<textarea>` 和闭合 `</textarea>` 标签之间的任何文本，在页面加载时都将显示为区域中的初始文本。如果未写入文本，文本区域最初将为空白。

rows 和 cols 属性指定文本区域应有多少行和多少列。这些并非对可以占据文本区域的文本量的硬性限制；如果输入更多文本，将出现滚动条。

示例 6.5 演示了一个文本区域。请注意，闭合 `</textarea>` 标签没有缩进。这是因为如果缩进它，该空白将成为文本区域内初始文本的一部分。如果不希望这样，则不得缩进闭合标签。

```html
<form action="http://www.webstepbook.com/params.php">
<div>
Comments: <br />
<textarea name="comments" rows="4" cols="20">
Type your comments here.
</textarea> <br />
<input type="submit" />
</div>
</form>
```

![](img/b9238616310716971170a44e5b96fc70_229_0.png)

## 示例 6.5 多行文本区域

默认情况下，如果 textarea 中的单词太长，会换行到下一行。实际上没有符合标准的方法来关闭此功能；目前必须在 textarea 标签中使用非标准的 wrap="off" 属性。

HTML5 引入了许多新的专用文本框类型，用于输入特定类型的文本。可以通过为 input 标签的 type 属性设置表 6.3 中所示的值之一来请求这些类型。它们中的大多数看起来和行为都与普通文本框相同，只不过浏览器会尝试限制用户输入的文本，以确保其对给定类型的输入有效。例如，email 类型将用户限制为输入电子邮件地址，而 number 类型将输入限制为数字（在某些浏览器中，它提供上/下箭头来循环浏览数字）。

```html
<input type="email" />
<input type="number" min="1" max="100" />
<input type="number" min="0.0" max="4.0" step="0.1" /> <!-- real numbers -->
```

