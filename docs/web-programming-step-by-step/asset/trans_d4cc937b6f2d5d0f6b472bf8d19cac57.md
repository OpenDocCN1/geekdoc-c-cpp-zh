

## 示例 6.22 表单布局的 CSS 代码

```css
fieldset {
  background-color: #ffffcc;
  margin-left: auto; margin-right: auto;
  width: 21em;
}
form {
  font-family: "Helvetica", sans-serif;
}
input {
  margin-bottom: 0.5em;
}
input[type="submit"] {
  font-weight: bold;
  margin-left: 10em;
}
label.heading {
  float: left;
  margin-right: 1em;
  text-align: right;
  width: 7em;
}
legend {
  background-color: white;
  border: 1px solid black;
  padding: 0.25em;
}
```

![](img/b9238616310716971170a44e5b96fc70_243_0.png)

## 图 6.3 改进后的表单外观

## 自检

- 4. 文本框上的 size 和 maxlength 属性有什么区别？这些属性对 textarea 无效；我们使用哪些属性来代替设置其大小？

- 5. 如果用户在下面的表单中输入姓名 "Jessica Miller" 并勾选两个框，表单将获取什么 URL（包括其完整的查询字符串）？表单代码有什么问题？

```html
<form action="http://www.webstepbook.com/params.php">
<div>
Name: <input type="text" name="name" />
Gender:
<input type="checkbox" name="male" /> Male
<input type="checkbox" name="female" /> Female
<input type="submit" />
</div>
</form>
```

- 6. 如何将单选按钮排列成一组，以便一次只能选中一个？

- 7. 下面的表单代码有什么问题？

```html
<form action="http://www.webstepbook.com/params.php">
<div>
Your favorite stooge
<input type="radio" name="stooge" /> Larry
<input type="radio" name="stooge" /> Moe
<input type="radio" name="stooge" /> Curly
<input type="submit" />
</div>
</form>
```

- 8. 使用哪两个标签来创建下拉列表框？如何将列表框中的项目分组？下拉列表框与多行列表框有什么区别？

- 9. 下面的表单代码有什么问题？

```html
<form action="http://www.webstepbook.com/params.php">
<div>
<select>
<option name="stooge">Larry</option>
<option name="stooge">Moe</option>
<option name="stooge">Curly</option>
</select>
<input type="submit" />
</div>
</form>
```

## 6.3 提交数据

在本节中，我们将探讨表单和查询参数如何提交到 Web 服务器的一些高级问题。这在以后我们使用服务器端编程语言编写的代码中处理该数据时非常重要。

### 6.3.1 URL 编码

表单提交时发送的参数成为 HTTP 请求的 URL 或请求数据包的一部分，这限制了参数值中可以出现的字符。例如，如果你想发送一个名为 icecream、值为 Ben&Jerrys 的参数，你可能会尝试以下 URL：

```
http://www.webstepbook.com/params.php?icecream=Ben&Jerrys
```

但这个 URL 会让 Web 服务器困惑，因为 & 也是用于分隔多个查询参数的字符。服务器实际上会认为你正在发送两个参数：一个名为 icecream，值为 Ben，另一个名为 Jerrys，值为空。这不是我们想要的。

**URL 编码** 替换查询参数中的字符，以便它们可以安全地传递到 Web 服务器。

我们已经讨论过 HTML 编码的概念，例如在编写网页时将 < 替换为 &lt; 实体。浏览器在将查询参数发送到 Web 服务器之前，会对其进行另一种编码。URL 编码不使用以 & 开头的实体，而是使用由 % 字符后跟字符代码数字组成的实体。例如，& 符号的编码是 %26，因此传递前面所示的 Ben&Jerrys 参数的正确方式如下：

```
http://www.webstepbook.com/params.php?icecream=Ben%26Jerrys
```

网上有所有字符及其 URL 编码等效项的表；本章的参考部分指向 w3schools.com 上的一个好表。但幸运的是，你通常不需要知道太多关于 URL 编码的内容就能应付。浏览器会在表单即将发送到服务器时自动对查询参数进行编码，因此你不需要手动编码它们。此外，Web 服务器通常也会为你手动解码参数。我们在这里主要介绍 URL 编码，以便你在提交的 URL 中的查询参数发现奇怪字符时了解它。

### 6.3.2 隐藏输入参数

有时你希望向服务器提交一个额外的查询参数，但又不希望它在表单的 UI 上可见。例如，也许你正在为在线商店创建网站，有几种产品的订单表单，但所有表单都提交到服务器上的同一个 URL。你需要在每个订单表单页面上有一个查询参数来指定正在订购哪种产品，但你不希望用户在页面上看到它。

可以使用隐藏输入参数来实现此效果。隐藏参数由 type 为 "hidden" 的 input 元素表示。隐藏参数还必须具有 name 和 value 属性，指定应传递到服务器的名称/值对。

```html
<form action="http://www.webstepbook.com/params.php">
<fieldset>
<label>Name: <input type="text" name="name" /></label> <br />
<label>Meal: <input type="text" name="meal" /></label> <br />
<label>Meat?
<input type="checkbox" name="meat" checked="checked" />
</label> <br />
</fieldset>

<!-- two hidden input parameters -->
<input type="hidden" name="organization" value="ScumCo" />
<input type="hidden" name="year" value="2008" />
<input type="submit" value="Submit Meal Preferences" />
</form>
```

![](img/b9238616310716971170a44e5b96fc70_246_0.png)

### 示例 6.23 隐藏输入参数

隐藏参数在屏幕上没有外观，但它会与页面上的所有其他参数一起发送到服务器。例如，如果你输入姓名 Jane、餐食 pizza，勾选 Meat 框，然后单击 Submit，浏览器将使用以下查询字符串向 http://www.webstepbook.com/params.php 的 Web 服务器页面发出请求：name=Jane&meal=pizza&meat=on&organization=ScumCo&year=2008

隐藏输入参数的提交值不能由用户直接更改，但如果有必要，我们稍后将学习如何使用 JavaScript 代码更改它。

### 6.3.3 HTTP 请求：GET 与 POST

在本教程的第一章中，在讨论 HTTP 协议基础知识之前，我们简要提到过，可以使用两种不同的 HTTP 请求方法从浏览器提交信息：GET 和 POST。当浏览器从 Web 服务器请求信息时，应使用 GET 请求；当浏览器向服务器提交新信息时，应使用 POST 请求。GET 请求将其信息作为查询参数在 URL 中传输，它从服务器请求。POST 请求将其查询参数嵌入到 HTTP 请求数据包的标题中，它们在 URL 中不可见。

> GET 请求
> 从 Web 服务器请求信息，在 URL 中传递查询参数。

GET 请求相对于 POST 请求有一些相对优势。许多开发人员和用户认为 GET 请求更容易理解，因为参数在 URL 中可见。此外，GET 请求的结果可以加书签或作为链接发送给朋友，因为有关请求的所有信息都在 URL 本身中。

> POST 请求
> 向服务器提交信息，在 HTTP 数据包内传递查询参数。

POST 请求相对于 GET 请求也有一些优势。GET 请求中可以放入的信息量非常有限，因为它必须放在 URL 中。查询参数的最大长度约为 100-200 个字符，不足以提交大量数据。此外，POST 请求不在 URL 和浏览器地址栏中显示查询参数这一事实可能是可取的，例如如果信息是私密或敏感的。

