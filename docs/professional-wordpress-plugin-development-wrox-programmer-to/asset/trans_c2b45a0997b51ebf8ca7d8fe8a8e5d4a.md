

## 刚刚发生了什么？

当通过点击链接调用时，函数 load_tweets() 会添加一些反馈，让用户知道后台正在发生某些事情（“加载中...”），然后向 Twitter 发送一个 JSON 请求，如果成功，将由回调函数处理，该回调函数遍历每个 JSON 项并将其文本元素添加到占位符中。这些事件发生在同一页面上，无需重新加载页面，如图 12-2 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_360_0.png)

> 理解 Ajax 的一个重要限制是同源策略：由于浏览器安全限制，大多数 Ajax 请求无法成功从不同域、子域甚至协议中检索数据。JSONP 请求（如这里所用）不受同源策略限制。

你已经编写了一个带有客户端脚本的页面，可以使用异步获取的数据更新 HTML 文档的一部分（空的 <div> 占位符）：这是一个典型的 Ajax 示例。

查看包含 HTML 和 JavaScript 的完整页面：

![](img/faa0d738571cb7845db4182d73d9a51c_361_0.png)

```html
<html>
<head>
<title>Ajax Example</title>
<script src="http://code.jquery.com/jquery-1.4.2.js"></script>
</head>
<body>
<h1>Ajax example, reading JSON response</h1>
<p>View <a id="load" href="http://twitter.com/ozh">Ozh's latest tweets</a></p>
<div id="tweets"></div>

<script type="text/javascript">
// When the DOM is ready, add behavior to the link
$(document).ready(function(){
    $('#load').click(function(){
        load_tweets();
        // Skip default behavior (ie sending to the link href)
        return false;
    });
});

// Main function: load tweets in JSON
function load_tweets() {
    // Activity indicator
    $('#tweets').html('loading tweets...');

    // Ajax JSON request
    $.getJSON(
        'http://twitter.com/status/user_timeline/ozh.json?count=5&callback=?',
        // Callback function with JSON Response
        function (data) {
            // Put empty <ul> in the placeholder
            $('#tweets').html('<ul></ul>');
            // Read each object in the JSON response and add text to the <ul>
            $.each(data, function(i, tweet) {
                $('#tweets ul').append('<li>'+tweet.text+'</li>');
            });
        }
    );
}
</script>
</body>
</html>
```

## Ajax 最佳实践

这个简单的页面也是一些 JavaScript 和 Ajax 良好实践的绝佳示例：

- 非侵入式 JavaScript — 不会在 HTML 元素中添加不优雅的 onclick="doSomething( )" 片段；行为通过 JavaScript 添加，内容与功能分离。先编写内容；再添加功能。
- 可访问内容 — 非侵入式 JavaScript 的直接结果是，在没有 JavaScript 的浏览器（例如视障人士使用的屏幕阅读器）上，页面带有指向 Twitter 的适当链接，因此能够理解。
- 活动指示器 — 当用户单击“查看推文”链接时，会立即收到反馈（“加载中...”）。这很重要，可以让用户知道后台正在发生某些事情。
- 用户反馈 — 当页面的一部分成功更新时，对用户来说应该很明显。（反例是，例如，页面顶部的登录框会向页面底部添加内容。）在更复杂的应用程序中，处理错误并让用户知道何时出现意外失败也很重要。

> Ajax 使使用称为 throbbers 的微小动画图片来指示后台活动流行起来。诸如 http://ajaxload.info/ 之类的网站允许你创建与设计相匹配的自定义图片。

## 在 WordPress 中添加 JavaScript

回到你最喜欢的话题：WordPress！你现在将学习如何在 WordPress 中使用 JavaScript：首先是重要技术，然后是阐释这些技术的全功能插件。

需要掌握的主要技能是如何将 JavaScript 添加到 WordPress 生成的页面中。虽然乍一看可能微不足道，但如果操作不当，它很快就会成为插件之间或与核心冲突的根源。

## 包含脚本的正确方式

你用于将 JavaScript 插入 WordPress 页面的主要函数是 wp_enqueue_script()，顾名思义，它将脚本添加到所需脚本队列中。

## 介绍 wp_enqueue_script()

wp_enqueue_script() 的目标是注册脚本并告诉 WordPress 正确地将其注入页面。该函数的语法及其五个参数如下：

```php
<?php
// Add a script to the insert queue
wp_enqueue_script( $handle, $src, $dependencies, $ver, $in_footer );
?>
```

- $handle — 函数的唯一必填参数，表示脚本的名称，形式为小写字符串。脚本名称由 WordPress 提供，或由你的插件注册为自定义名称。在这种情况下，你当然应该使其唯一。
- $src — 如果提供，这是脚本的 URL。只有在 WordPress 尚不了解该脚本时才需要此参数。如果脚本已知，则此参数将被简单地忽略。
- $dependencies — 一个可选的句柄数组，表示你要添加的脚本所依赖且因此必须先加载的脚本。仅当 WordPress 不了解该脚本时才需要此参数。
- $ver — 一个可选的版本号，采用字符串形式，例如 1.0 或 3.0.1-RC1。这确保浏览器获取字符串的正确版本，无论其缓存设置如何。
- $in_footer — 一个可选的布尔值，如果你希望脚本放在文档底部靠近闭合 `</body>` 标签处，而不是注入到文档的 `<head>` 中，则将其设置为 `true`。

使用 WordPress 的队列系统添加脚本有四个优点：

- 1. 无论有多少个插件需要同一个脚本，它都只会被添加到页面中一次。
- 2. 你可以精确选择在哪个页面上添加脚本。稍后你将学习如何做到这一点。
- 3. 如下文所述指定依赖项，你可以明确设置多个脚本在页面中包含的顺序，无论 `wp_enqueue_script()` 函数调用的顺序如何。
- 4. 脚本的添加符合 `FORCE_SSL_ADMIN` 常量的值。（也就是说，如果用户在管理区域通过 https 使用 WordPress，脚本也将通过 https 添加。）

通常，你会将 `wp_enqueue_script()` 挂钩到在向浏览器发送任何内容之前发生的早期操作（例如 `init` 或 `template_redirect`），函数调用将在生成的 HTML 文档中输出适当的 `<script>` 标签，如以下代码片段所示：

```php
<?php
add_action( 'init', 'boj_js_add_script' );

function boj_js_add_script() {
    wp_enqueue_script( $handle, $src, $dependencies, $ver, $in_footer );
}
?>
```

你将根据场景使用 `wp_enqueue_script()` 的各种参数，你将在不同用法的具体示例中阅读到这一点。

## 添加核心脚本

你可以轻松使用 `wp_enqueue_script()` 将核心脚本添加到 PHP 代码中，例如 Prototype JavaScript 库。

```php
<?php
// Example 1: Add prototype.js which is bundled with WordPress
function boj_ja_add_script1() {
    wp_enqueue_script( 'prototype' );
}
?>
```

在这个第一个示例中，未提供脚本源：WordPress 附带了 JavaScript 框架 PrototypeJS 的一个版本，因此知道在哪里可以找到它。

这相当于将以下行添加到文档的 `<head>` 中：

```html
<script type="text/javascript"
src="http://example.com/wp-includes/js/prototype.js?ver=1.6.1"></script>
```

注意附加到脚本 URL 的查询字符串：WordPress 会将已知版本号附加到已知脚本上。

## 添加自定义脚本

要使用 `wp_enqueue_script()` 将自定义脚本添加到代码中，你需要指定其源和句柄。

```php
<?php
// Example 2: Add a custom script
function boj_ja_add_script2() {
    wp_enqueue_script( 'boj1', 'http://example.com/script1.js' );
}
?>
```

在这个示例中，你需要指定脚本的完整位置，因为它不是核心脚本。

这相当于以下内容：

```html
<script type="text/javascript"
src="http://example.com/script1.js?ver=3.1"></script>
```

再次注意脚本 URL 中的版本号。因为在 `wp_enqueue_script()` 调用中省略了版本号，WordPress 会将其自身的版本号附加到其上。

## 添加带有依赖项的自定义脚本

现在你将了解如何说明你的脚本依赖于其他脚本。

```php
<?php
// Example 3: Add a custom script that relies on jQuery components
function boj_ja_add_script3() {
    wp_enqueue_script(
        'boj2',
```

