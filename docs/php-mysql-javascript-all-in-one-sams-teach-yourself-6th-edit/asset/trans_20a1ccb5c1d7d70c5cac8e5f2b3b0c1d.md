

在学习用于创建表单的 HTML 元素之前，你至少应该在概念上理解这些表单中的信息是如何传回给你的。实际的幕后（服务器端或后端）过程需要至少掌握一种编程语言的知识——或者至少在使用他人的服务器端脚本处理表单输入时，能够遵循特定说明。

表单包含用户可点击以提交表单的按钮；该按钮可以是你自己创建的图片，也可以是在创建表单 <input> 元素并将其 type 值设置为 submit 时生成的标准 HTML 表单按钮。当有人单击表单提交按钮时，表单中输入的所有信息都会发送到你在 <form> 元素的 action 属性中指定的 URL。该 URL 应指向一个特定脚本，用于处理你的表单，通过电子邮件发送表单内容或执行交互过程中的另一步骤（例如，从搜索引擎请求结果或将商品放入在线购物车）。

当你开始考虑对表单内容做的不仅仅是将结果电邮给自己时，你需要额外的技术知识。例如，如果你想创建一家接受信用卡并处理交易的在线商店，那么有许多成熟的做法可供遵循，所有这些做法都旨在确保客户数据的安全。这不是你想轻率涉足的操作。

## 创建表单

每个表单都必须以一个开始 <form> 标签开头，该标签可以位于 HTML 文档 body 部分的任何位置。<form> 标签通常具有三个属性，即 name、method 和 action，如下所示：

```
`<form name="my_form" method="post" action="myprocessingscript.php">`
```

最常用的方法是 post，它将表单输入结果作为文档发送到后端脚本。你也可以使用 method="get"，它会将结果作为 URL 查询字符串的一部分提交。action 属性指定发送表单数据的地址。这里有两个选项：

- 你可以输入 Web 服务器上表单处理程序或脚本的位置，表单数据随后将发送到该程序。这是最常见的场景。

- 你可以输入 mailto: 后跟你的电子邮件地址，每当有人填写表单时，表单数据都会直接发送给你。但是，这种方法完全取决于用户的计算机是否已正确配置电子邮件客户端。从没有电子邮件客户端的公共计算机访问你网站的人将无法使用此功能。以下是一个示例：

```
`<form name="my_form" method="post" action="mailto:me@mysite.com">`
```

清单 15.1 中创建的表单（如图 15.1 所示）包含了你目前可以在现代浏览器的 HTML 表单中使用的几乎所有类型的用户输入组件。在阅读下面关于每种输入元素类型的说明时，请参考此图和清单。

![](img/fd1a045802321d7c8ab685a617971216_403_0.png)

图 15.1 清单 15.1 中的代码使用了许多常见的 HTML 表单元素。

## 清单 15.1 带有各种用户输入组件的表单

```html
<!DOCTYPE html>
<html lang="en">
<head>
<title>Guest Book</title>
<style type="text/css">
fieldset {
 width: 75%;
 border: 2px solid #ff0000;
 }

legend {
 font-weight: bold;
 font-size: 125%;
 }

label.question {
 width: 225px;
 float: left;
 text-align: left;
 font-weight: bold;
 }

span.question {
 font-weight: bold;
 }

input, textarea, select {
 border: 1px solid #000;
 padding: 3px;
 }

#Buttons {
 margin-top: 12px;
 }
</style>
</head>
<body>
<h1>My Guest Book</h1>
<form name="gbForm" method="post" action="URL_to_script">

<fieldset>
 <legend>Personal Information</legend>

 <p><label class="question" for="the_name">
 What is your name?</label>
 <input type="text" id="the_name" name="the_name"
 placeholder="Enter your full name,"
 size="50" required autofocus/></p>

 <p><label class="question" for="the_email">What is your e-mail
 address?</label>
 <input type="email" id="the_email" name="the_email" placeholder="Please use a real one!" size="50" required/></p></fieldset>

<fieldset><legend>Survey Questions:</legend>

<p><span class="question">Please check all that apply:</span><br>
<input type="checkbox" id="like_it" name="some_statements[]" value="1">
<label for="like_it">I really like your Web site.</label><br>
<input type="checkbox" id="the_best" name="some_statements[]" value="It's one of the best sites I've ever seen" />
<label for="the_best">It's one of the best sites I've ever seen.</label><br>
<input type="checkbox" id="jealous" name="some_statements[]" value="I sure wish my site looked as good as yours." />
<label for="jealous">I sure wish my site looked as good as yours.</label><br>
<input type="checkbox" id="no_taste" name="some_statements[]" value="I have no taste and I'm pretty dense, so your site doesn't do much for me.">
<label for="no_taste">I have no taste and I'm pretty dense, so your site doesn't do much for me.</label></p>

<p><label for="choose_scale">Please rate my site on a scale of 1 (poor) to 10 (awesome):</label><br>
<input type="number" id="choose_scale" name="choose_scale" min="0" max="10" step="1" value="5"/></p>

<p><span class="question">Please choose the one thing you love Best about my web site:</span><br>
<input type="radio" id="the_picture" name="best_thing" value="me">
<label for="the_picture">That amazing picture of you</label><br>
<input type="radio" id="the_cats" name="best_thing" value="cats">
<label for="the_cats">All the cat photos, of course</label><br>
<input type="radio" id="the_story" name="best_thing" value="childhood">
<label for="the_story">The inspiring recap of your suburban childhood</label><br>
<input type="radio" id="the_treasures" name="best_thing" value="Elvis treasures">
<label for="the_treasures">The detailed list of all your Elvis memorabilia</label></p>

<p><label for="how_improve"><span class="question">How can I
improve my web site?</span></label><br>
<select id="how_improve" name="how_improve" size="4" multiple>
<option value="You can't.">You can't. It couldn't be better.</option>
<option value="More about the cats.">More about the cats.</option>
<option value="More about the family.">More about the family.</option>
<option value="More about Elvis.">More about Elvis.</option>
</select></p>
</fieldset>
<fieldset>
<legend>Free for All!</legend>
<p><label for="message"><span class="question">Feel free to send
more praise, gift offers, etc.</span></label>
<textarea id="message" name="message" rows="7" cols="55"></textarea></p>
</fieldset>
<div id="buttons">
<input type="submit" value="Click Here to Submit"> or
<input type="reset" value="Erase and Start Over">
</div>
</form>
</body>
</html>
```

清单 15.1 中的代码使用了一个包含多个 <input> 标签的 <form> 元素。每个 <input> 标签对应一个特定的用户输入组件，例如复选框或单选按钮。input、select 和 textarea 元素在样式表中包含边框，因此可以轻松查看表单中元素的轮廓。请记住，你可以对这些元素应用各种 CSS。

接下来的几个部分将详细介绍 <input> 标签和其他与表单相关的标签。

## 接受文本输入

要在表单中询问用户特定信息，请使用 <input> 标签。虽然该标签不需要显式出现在 <form> 和 </form> 标签之间，但这是良好做法，并能使你的代码更易于理解。你可以将 <input> 元素放置在页面上的任何位置，与文本、图像和其他 HTML 标签相关联。例如，要询问某人的姓名，你可以输入以下文本，后面紧跟一个 <input> 字段：

```
<p><label class="question" for="the_name">What is your name?</label>
<input type="text" id="the_name" name="the_name"
placeholder="Enter your full name."
size="50" required autofocus></p>
```

type 属性指示要显示的表单元素类型——在此示例中为简单的单行文本输入框。（本章将单独讨论每种元素类型。）在此示例中，请注意 placeholder、required 和 autofocus 属性的使用。你将在本章后面了解 required 属性；autofocus 属性会在浏览器渲染表单后立即自动将用户光标聚焦到此文本字段。一个表单只能有一个 autofocus 字段。placeholder 属性允许你定义一些出现在文本框中但在你开始输入时消失的文本。使用此属性，你可以为用户提供更多指导，帮助其完成表单。

## 提示

如果你希望用户输入文本但不在屏幕上显示该文本，可以使用 <input type="password"> 而非 <input type="text">。随后，星号（***）将取代用户输入的文本显示。size、maxlength 和 name 属性对 type="password" 的作用与对 type="text" 完全相同。请记住，隐藏密码的这种技术仅提供视觉保护；传输的密码不关联任何加密或其他保护。

size 属性指示文本输入框的大致宽度（以字符数计）。如果你使用的是比例间距字体，输入框的宽度将取决于用户输入的内容。如果输入内容太长而无法放入框中，大多数 Web 浏览器会自动将文本向左滚动。

maxlength 属性确定用户允许在文本框中输入的字符数。如果用户尝试输入超过指定长度的内容，额外的字符将不会显示。你可以指定比文本框物理尺寸更长、更短或相同的长度。size 和 maxlength 属性仅用于用于文本值的输入字段，例如 type="text"、type="email"、type="URL" 和 type="tel"，但不用于复选框和单选按钮，因为它们具有固定尺寸。

## 为每个表单数据命名

无论输入元素是什么类型，你都必须为其收集的数据命名。你可以为每个输入项使用任何喜欢的名称，只要表单中的每个名称都不同（单选按钮和复选框除外，本章后面将讨论）。当表单

