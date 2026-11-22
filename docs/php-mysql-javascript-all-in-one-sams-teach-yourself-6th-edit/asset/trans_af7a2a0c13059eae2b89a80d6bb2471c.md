

由后端脚本处理，每个数据项都按名称标识——你将在本章后面使用 PHP 处理表单时看到这一点。此名称将成为变量，并赋予一个值。该值要么是用户在表单中输入的内容，要么是用户所选元素关联的值。

例如，如果用户在先前定义的文本框中输入 Jane Doe，则会向表单处理脚本发送一个变量；该变量为 user_name，其值为 Jane Doe。表单处理脚本使用此类变量名和值。

注意 此处的表单处理脚本已做大幅简化，仅为了在本章这一部分进行说明。提供给处理脚本的变量的确切外观（或名称）取决于该脚本的编程语言。但从概念上讲，可以说输入元素的名称将成为变量的名称，而输入元素的值将成为该变量在后端的值。

要在 JavaScript 中使用此文本字段（或其他字段），请记住文本对象使用 name 属性；你可以像这样引用前面代码片段中字段的值：

```
document.formname.user_name.value
```

## 标记每个表单数据项

标记表单数据与使用 name 或 id 属性来标识表单元素以供日后使用不同。相反，<label></label> 标签对包围着充当表单元素标题的文本。表单元素的 <label> 为元素提供了额外上下文，这对于屏幕阅读器软件尤其重要。

你可以在清单 15.1 中看到两个不同的示例。首先，你可以看到 <label> 包围着向用户提出的第一个问题（"您的姓名是什么？"）。使用 for 属性将此标签绑定到具有相同 id 的 <input> 元素（在此例中为 the_name）：

```
<p><label class="question" for="the_name">What is your name?</label>
<input type="text" id="the_name" name="the_name"
placeholder="Enter your full name."
size="50" required autofocus></p>
```

屏幕阅读器会向用户读出 "您的姓名是什么？"，然后说 "文本框"，以提醒用户用适当信息完成文本字段。在清单 15.1 的另一个示例中，你使用 <label> 来包围复选框列表中的不同选项（以及列表中后来出现的单选按钮列表）：

```
<p><span class="question">Please check all that apply:</span><br>
<input type="checkbox" id="like_it" name="acme_statements[]"
value="I really like your Web site.">
<label for="like_it">I really like your Web site.</label><br>
<input type="checkbox" id="the_best" name="some_statements[]"
value="It's one of the best sites I've ever seen">
<label for="the_best">It's one of the best sites I've ever
seen.</label><br>
<input type="checkbox" id="jealous" name="some_statements[]"
value="I sure wish my site looked as good as yours.">
<label for="jealous">I sure wish my site looked as good as
yours.</label><br>
<input type="checkbox" id="no_taste" name="some_statements[]"
value="I have no taste and I'm pretty dense, so your site
didn't do much for me.">
<label for="no_taste">I have no taste and I'm pretty dense, so your
site didn't do much for me.</label></p>
```

在这种情况下，屏幕阅读器会读出 `<label>` 标签包围的文本，然后说 "复选框"，以提醒用户从给定选项中选择一个。标签应用于所有表单元素，并且可以像其他容器元素一样使用 CSS 进行样式设置——样式不会影响屏幕阅读器，但有助于布局美观和可读性。

## 分组表单元素

在清单 15.1 中，你可以看到 `<fieldset>` 和 `<legend>` 元素被使用了三次，以创建三个不同的表单字段组。`<fieldset>` 元素正是如此——它包围表单元素组，为用户提供额外上下文，无论用户是直接在 Web 浏览器中访问，还是借助屏幕阅读器软件。`<fieldset>` 元素仅定义分组；`<legend>` 元素包含将显示或大声读出以描述此分组的文本，例如清单 15.1 中的以下内容：

```
<fieldset>
<legend>Personal Information:</legend>
<p><label class="question" for="the_name">What is your name?</label>
<input type="text" id="the_name" name="the_name"
placeholder="Enter your full name."
size="50" required autofocus></p>
...
</fieldset>
```

在这种情况下，当屏幕阅读器读取与表单元素关联的 `<label>` 时（如你在前一节中所学），它还会附加 `<legend>` 文本。在前面的示例中，它将被读作 "个人信息。您的姓名是什么？" 文本框。`<fieldset>` 和 `<legend>` 元素可以使用 CSS 进行样式设置，因此分组元素的视觉提示可以轻松在 Web 浏览器中显示（如前面在图 15.1 中所见）。

### 在表单中包含隐藏数据

想要将某些数据项发送到处理表单的服务器脚本，但又不希望用户看到这些数据项？使用带有 type="hidden" 属性的 <input> 标签。此属性对显示无影响；它只是在提交表单结果时，将你指定的任何名称和值添加到表单结果中。

如果你使用的是 Web 托管提供商提供的表单处理脚本，可能会被指示使用此属性来告诉脚本将表单结果发送到哪个电子邮件地址。例如，包含以下代码会在表单提交后将结果发送到 me@mysite.com：

```
<input type="hidden" name="mailto" value="me@mysite.com">
```

你有时会看到脚本使用隐藏输入元素来携带在接收表单提交结果时可能有用的其他数据；隐藏表单字段的一些示例包括电子邮件地址和电子邮件主题。如果你使用的是 Web 托管提供商提供的脚本，请查阅随该脚本提供的文档，以了解有关可能所需隐藏字段的更多详细信息。

### 探索表单输入控件

有多种输入控件可用于从用户那里获取信息。你已经看到了一个文本输入选项；接下来的几个部分将向你介绍可用于设计表单的其余大多数表单输入选项。

### 复选框

除了文本字段之外，最简单的输入类型之一是复选框，它显示为一个小方块。用户可以单击复选框来选择或取消选择一组中的一个或多个项目。例如，清单 15.1 中的复选框显示在读取 "请勾选所有适用项" 的文本之后，暗示用户确实可以勾选所有适用项。

```
<p><span class="question">Please check all that apply:</span><br>
<input type="checkbox" id="like_it" name="some_statements[]"
value="I really like your site.">
<label for="like_it">I really like your Web site.</label><br>
<input type="checkbox" id="the_best" name="some_statements[]"
value="It's one of the best sites I've ever seen">
<label for="the_best">It's one of the best sites I've ever seen</label><br>
<input type="checkbox" id="jealous" name="some_statements[]"
value="I sure wish my site looked as good as yours.">
<label for="jealous">I sure wish my site looked as good as
yours.</label><br>
<input type="checkbox" id="no_taste" name="some_statements[]" 
value="I have no taste and I'm pretty dense, so your site
didn't do much for me.">
<label for="no_taste">I have no taste and I'm pretty dense, so your
site didn't do much for me.</label></p>
```

name 属性中使用括号（[]）向后端处理脚本指示，将一系列值放入此单个变量中，而不是仅放入一个值（嗯，如果用户只选择一个复选框，可能只有一个值）。如果用户选择第一个复选框，文本字符串 I really like my Web site 将被放入 website_response[] 容器中。如果用户选择第三个复选框，文本字符串 I sure wish my site looked as good as yours. 也会被放入 website_response[] 容器中。处理脚本随后将该变量作为数据数组而非单个条目来处理。

### 提示

如果你发现输入元素的标签显示得太靠近元素，只需在 `<input>` 标签的结束与标签文本的开始之间添加一个空格，如下所示：

```
<input type="checkbox" name="mini">
<label>Mini Piano Stool</label>
```

然而，你可能会看到使用组内单独变量名的复选框组。例如，以下是编写复选框组的另一种方式：

```
<p><span class="question">Please check all that apply:</span><br>
<input type="checkbox" id="like_it" name="liked_site" value="yes"> <label for="like_it">I really like my Web site.</label><br>
<label for="like_it">I really like your Web site.</label><br>
<input type="checkbox" id="the_best" name="best_site" value="yes"> <label for="the_best">It's one of the best sites I've ever seen.</label><br>
<label for="the_best">It's one of the best sites I've ever seen.</label><br>
<input type="checkbox" id="jealous" name="my_site_sucks" value="yes"> <label for="jealous">I sure wish my site looked as good as yours.</label><br>
<label for="jealous">I sure wish my site looked as good as yours.</label><br>
<input type="checkbox" id="no_taste" name="am_dense" value="yes"> <label for="no_taste">I have no taste and I'm pretty dense, so your site didn't do much for me.</label><br>
<label for="no_taste">I have no taste and I'm pretty dense, so your site didn't do much for me.</label></p>
```

