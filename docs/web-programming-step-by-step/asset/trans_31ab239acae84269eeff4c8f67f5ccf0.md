

```php
<?php
session_start();
include("top.php");
?>
<h2>Teachers for <?= $_SESSION["name"] ?>:</h2>
<ul>
<?php
foreach (get_teachers($_SESSION["name"]) as $row) { ?>
    <li> <?= $row["teachername"] ?> </li>
<?php } ?>
</ul>
<?php include("bottom.php"); ?>
```

示例 14.26 teachers.php 的初始内容

## 14.4.4 限制访问

如果用户先登录再查看我们的 grades.php 和 teachers.php 页面，它们工作正常。但如果用户在登录前尝试点击链接查看这些页面，就会发生错误，因为我们的代码试图访问不存在的 $_SESSION 中的会话数据。图 14.9 显示了该错误。（我们的 Web 服务器安装了 Xdebug PHP 扩展，这使得错误具有丰富的格式。）

![](img/b9238616310716971170a44e5b96fc70_583_0.png)

图 14.9 在登录前查看 grades.php 时出错

一种解决方案是在用户登录前避免显示指向 grades.php 和 teachers.php 的链接。但狡猾的用户可以直接将这些页面的 URL 输入浏览器地址栏并查看它们。更好的做法是：如果用户过早尝试访问成绩或教师页面，则将其重定向到用户登录页面。

您可以在 PHP 中使用 header 函数并传递以 Location: 开头并后跟感兴趣的 URL 的特定字符串，从一个页面设置到另一个页面的重定向。header 函数必须在 PHP 代码中尽早调用，在生成任何 HTML 输出之前。

```
header("Location: URL");
```

示例 14.27 重定向到另一个页面

由于我们有几个页面都希望确保用户已登录，因此让我们创建另一个辅助函数来检查用户是否已登录，如果未登录，则重定向到用户登录页面 user.php。示例 14.28 显示了这样的函数。如果我们的会话变量 "name" 未设置，代码将重定向到 user.php。代码在重定向后调用 die，以确保重定向后调用者不会生成其他输出。

```
function ensure_logged_in() {
    if (!isset($_SESSION["name"])) {
        header("Location: user.php");
        die;
    }
}
```

### 示例 14.28 重定向到登录页面的函数

grades.php 页面稍作修改，在其代码顶部附近使用这个新函数。修改后，先前显示的错误不再发生；相反，会显示 user.php 要求用户登录。应对 teachers.php 进行类似修改。

```
<?php
session_start();
ensure_logged_in();
include("top.php");
?>
```

## 14.4.5 登出

到目前为止，该站点没有任何显式的登出方式。用户可以在浏览器中清除 Cookie 以删除会话 Cookie，但这对大多数 Web 用户来说并不实用。我们站点目前的一个相关特性是：如果用户在登录后重新访问用户登录页面 user.php，他/她会看到同一个要求输入姓名和密码以登录的表单。如果用户已经登录，我们不应该再要求他们提供这些信息。让我们通过向 user.php 添加一些额外代码来一举两得。

我们可以通过检查会话变量 "name" 是否存在来判断用户是否已登录。我们将在代码中插入一个 if/else 语句，如果用户已登录，则显示不同的结果。我们将显示他们的当前学生姓名，以及一个允许用户通过提交到我们将创建的名为 logout.php 的新页面来登出的表单。

```
<?php if (isset($_SESSION["name"])) { ?>
<h2>User Status:</h2>
<p>You are logged in as <?= $_SESSION["name"] ?>.</p>
<form id="logout" action="logout.php" method="post">
<input type="submit" value="Log out" />
<input type="hidden" name="logout" value="true" />
</form>
<?php } else { ?>
<h2>Log in</h2>
<form id="login" action="login.php" method="post">
<dl>
<dt>Name:</dt> <dd><input type="text" name="name" /></dd>
<dt>Password:</dt> <dd><input type="password" name="password" /></dd>
<dt></dt> <dd><input type="submit" value="Log in" /></dd>
</dl>
</form>
<?php } ?>
```

### 示例 14.29 修订后的 user.php 内容

logout.php 的代码相当简短。该页面只是销毁与当前会话关联的任何数据，并告诉 PHP 对未来会话使用新的会话 ID。为了保险起见，之后我们将浏览器重定向回索引页面。

```
session_destroy();
session_regenerate_id(true);
header("Location: index.php");
```

### 示例 14.30 logout.php 的初始内容

## 14.4.6 添加“闪现”消息

此时，我们的站点大部分已完成。核心功能正常：用户能够登录、查看成绩和教师，并成功登出。但用户体验还有待改进。我们的几个页面会重定向到其他页面，这可能会让用户感到困惑。用户可能会问：“我点击了成绩页面，为什么却得到了登录页面？”或者：“我刚输入了姓名和密码，它把我送回了首页。我是否登录成功？”我们站点的用户界面并不明确一个页面如何连接到另一个页面。

如果我们在从一个页面重定向到另一个页面时能显示一条快速消息，让用户了解重定向的原因，那将很好。许多网站和库采用的一种常见 Web 设计模式是存储一个名为“闪现消息”的会话变量，旨在页面之间过渡时显示一次。（该名称与 Adobe Flash 浏览器插件无关。）

基本思路如下：当页面 A 要重定向到页面 B 时：

- 页面 A 将会话“闪现”变量设置为存储其消息。
- 页面 A 将浏览器重定向到页面 B。
- 页面 B 看到会话变量中的“闪现”消息并将其显示给用户。
- 页面 B 清除“闪现”消息，以免再次显示。

由于我们将在页面之间重定向时使用闪现消息，因此让我们编写一个函数，以便轻松地从一个页面重定向到另一个页面。该函数将接受要重定向到的 URL 参数，以及（可选）到达该页面后要显示的闪现消息文本。示例 14.31 显示了完整代码。

```
# Redirects current page to the given URL and optionally sets flash message.
function redirect($url, $flash_message = NULL) {
    if ($flash_message) {
        $_SESSION["flash"] = $flash_message;
    }
    header("Location: $url");
    die;
}
```

### 示例 14.31 带可选“闪现”消息的重定向函数

现在我们有了一些可以设置闪现消息的代码，我们需要一种方法在重定向到的页面中显示这些闪现消息。最简单的方法是在 top.php 中放置一些新的 PHP 代码，因为我们所有的页面都以该代码开头。这样，我们就不必在站点的每个页面中单独且重复地处理闪现消息。

显示闪现消息的代码如示例 14.32 所示。代码检查会话变量 "flash" 是否已设置。如果是，则将其显示在一个 div 中。注意，在显示闪现消息后，代码会取消设置闪现会话变量以将其删除，以便不会再次显示。

```
<?php
session_start();
if (isset($_SESSION["flash"])) {
  # temporary message across page redirects
  ?>
  <div id="flash"><?= $_SESSION["flash"] ?> </div>
  <?php
  unset($_SESSION["flash"]);
}
?>
```

### 示例 14.32 在 top.php 中显示“闪现”消息

现在我们有了重定向函数和显示闪现消息的代码，可以开始使用它了。一个非常有用的地方是在我们的 ensure_logged_in 函数中，该函数确保用户在查看成绩或教师页面前已登录，如果未登录，则重定向到 user.php 页面。如果用户未登录，我们将重定向，并且现在会显示一条闪现消息，告诉用户必须先登录才能查看这些页面。示例 14.33 显示了修订后的代码，以及用户在未登录时点击成绩链接后现在看到的内容。#flash div 显示带有一点 CSS 的内容，以使其居中并给它一个浅色阴影背景。

```
function ensure_logged_in() {
  if (!isset($_SESSION["name"])) {
    redirect("user.php", "You must be logged in to view that page.");
  }
}
```

![](img/b9238616310716971170a44e5b96fc70_586_0.png)

### 示例 14.33 确保用户已登录的修订函数

```
#flash { background-color: #ffffcc; padding: 0.5em; text-align: center; }
```

我们可以在各种页面中使用这个很好的新闪现消息功能，每当我们想要从一个页面重定向到另一个页面时都可以使用。例如，我们可以在 login.php 中使用它：当用户

