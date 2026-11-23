

现在，您随时可以将其入队：

```php
<?php
wp_enqueue_script( $handle );
?>
```

## 在 WordPress 中管理样式

这超出了本章的范围，但实在太过相似，不提一下似乎说不过去：添加、注册和入队样式表（即 CSS 文件）的方式与添加脚本相同，使用接受相同参数的类似函数：

- 核心样式在文件 wp-includes/script-loader.php 的 wp_default_styles() 中定义。
- 使用 wp_enqueue_style() 添加样式。

## 在何处包含脚本

您现在知道，使用 wp_enqueue_script() 可以选择将脚本插入文档标题或文档主体末尾。这有什么区别？

您还读到过，仅在需要时插入脚本很重要，例如在插件的设置页面上。该如何实现？

## 头部？页脚？还是内联？

函数 wp_enqueue_script() 可以将脚本插入 <head> 或靠近 </body> 结束标签的位置。但您也可以手动插入，在代码中输出 <script src="http://example.com/script.js"></script>。最后，您还可以将脚本直接内联到文档中。

每种情况都有其首选方法：

## 在头部

典型的脚本引入会在文档 <head> 中添加 JavaScript 库，就像 wp_enqueue_script() 默认所做的那样：

```
<head>
<script type="text/javascript" src="/js/library.js"></script>
</head>
```

这样做时，页面元素可能尚未对脚本可用，因为它们尚未加载。您通常可以在此处包含库和函数定义，以便在页面后面使用。

## 靠近页脚

相反的选择是在 HTML 文档末尾附近添加 <script> 标签，通常位于页面的页脚：

```
<script type="text/javascript" src="/js/script.js"></script>
</body>
</html>
```

Yahoo! 在其“加速您的网站的最佳实践”中广泛推崇这种技术（参见 http://developer.yahoo.com/performance/rules.html）。如果您需要包含第三方脚本，而该脚本在加载和执行时可能会减慢或停止页面的渲染（例如托管在其他网站上的小部件），则此规则可能很有效。通过在页面末尾添加它，读者有机会在小部件停止页面渲染之前先查看一些页面内容，从而使整体体验不那么笨拙。

## 在页面内容中

在页面中添加 JavaScript 的另一种方法是将其 <script> 标签插入页面内的任意位置：

```
<script type="text/javascript" src="/js/script.js"></script>
```

有些情况下，您不希望始终在头部或页脚加载脚本。让我们暂时回到第 10 章“短代码 API”：在本章中，您创建了一个插件，仅当帖子包含适当的短代码时才添加 Google 地图脚本。这样做，您仅在页面中的帖子需要时才加载脚本，而不是使用 wp_enqueue_script() 系统性地加载它。

## 内联

添加 JavaScript 的最后一种选择是将其直接内联到文档中，而不是指定 <script> 标签的 src 属性：

```
<script type="text/javascript">
var something = 123;
doSomething();
</script>
```

您也可以将小段 JavaScript 内联添加，通常是在它不会用过多内联内容使页面杂乱，并且不足以证明制作外部 JavaScript 文件合理的情况下。

如果您希望关注 HTML 或 XHTML 代码验证，请记住使用以下语法：

## 有效的 XHTML 语法

```
<script type="text/javascript">
/* <![CDATA[ */
// content of your JavaScript goes here
/* ]]> */
</script>
```

## 有效的 HTML 5 语法

```
<script>
// content of your Javascript goes here
</script>
```

## 斟酌最佳方案

用于与 WordPress 一起开发的首选 JavaScript 库是 jQuery，它有一个方便的方法来声明脚本应仅在 DOM（即页面元素）准备好后才开始执行。如果您使用 jQuery 的文档就绪方法，那么脚本是在标题、页脚还是页面中的任何位置加载就变得不那么重要了。

对于您未编写且不依赖此类 DOM 就绪技术的脚本，考虑加载它们的最佳位置仍然很重要。

## 仅在需要时添加脚本

比在页面中的哪个位置加载脚本更重要的是，仅在需要时加载它。这样做，您不仅可以减少网站负载、页面渲染时间和带宽使用，还可以降低脚本与不相关的其他脚本发生冲突的几率。

您现在可以编写一个插件来执行这项重要任务：仅在需要的地方添加给定脚本，并且只在需要的地方添加。因为本节的目标是学习如何在 WordPress 中针对特定页面进行 JavaScript 引入，所以脚本是简单的 `alert()` 框，用于立即识别哪个脚本已加载。

## 获取插件脚本的位置

您的插件必须在用户安装时猜测自己的 URL，然后才能将其随附的 JavaScript 添加到页面中。在第 2 章“插件基础”中，您了解了适当的插件文件夹结构，每种文件类型都有一个子目录，如图 12-3 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_371_0.png)

图 12-3

假设您遵循这条明智的建议，以下代码片段包含位于插件目录 `/js` 子目录中名为 `script.js` 的文件：

```php
<?php
// guess current plugin directory URL
$plugin_url = plugin_dir_url( __FILE__ );

// Enqueue script
wp_enqueue_script( 'boj_script', $plugin_url . 'js/script.js' );
?>
```

这是一个很棒的可重用代码片段：它不会对用户安装的具体细节（例如 wp-content 目录的位置）进行硬编码。函数 plugin_dir_url() 返回作为参数传递的插件文件的 URL 目录路径（带尾随斜杠）。（例如，它将返回 http://example.com/wp-content/plugins/bj_insertjs/。）

> 永远不要对插件的路径或 URL 进行硬编码：您无法假设 wp-content 文件夹在用户安装中的位置，因为它不一定存在于主 WordPress 目录中。相反，请使用这个始终安全的代码片段来猜测插件的位置，即使用户重命名了插件文件夹，它也能正常工作。

对于此插件，您可以使用 boj_insertjs 作为前缀，插件首先定义其自身的脚本位置：

```php
<?php
/*
Plugin Name: Add JavaScript
Plugin URI: http://example.com/
Description: Demonstrates how to properly insert JS into different pages
Author: Ozh
Author URI: http://wrox.com
*/

// URL to the /js directory of the plugin
define( 'BOJ_INSERTJS', plugin_dir_url( __FILE__ ) . 'js' );
```

代码片段 boj_insertjs/plugin.php

## 在管理页面中添加

一般规则是 wp_enqueue_script() 需要尽早调用，并在向页面打印任何内容之前调用。要使用的钩子和技术取决于您需要脚本的确切位置。

插件可以在各种页面上添加不同的脚本：

- 所有管理页面上的一个脚本
- 仅在插件设置页面上的一个脚本
- 仅在 Users 菜单下另一个插件生成的页面上的一个脚本
- 仅在编辑评论页面上的一个脚本

因为您在此处要添加的脚本仅涉及管理区域，您可以依赖仅在此上下文中发生的钩子。由于您在管理菜单中添加了一些页面，钩子 admin_menu 是一个完美的候选：

```
// Add new admin pages
add_action( 'admin_menu', 'boj_insertjs_add_page' );

// Add new admin pages
function boj_insertjs_add_page() {
```

在此函数中，您将按顺序添加四个脚本，如以下代码片段所示：

```
// 1. Add JS to all the admin pages
wp_enqueue_script( 'boj-insertjs-1', BOJ_INSERTJS . '/admin.js' );
```

您已入队一个脚本，它可以在管理区域的所有页面上加载，无论是内置的（如仪表板）还是由插件创建的：

```
// 2. Add a page under Settings
$settings = add_options_page( 'Insert JS', 'Insert JS', 'manage_options',
'boj_insertjs_settings', 'boj_insertjs_options_page' );
```

现在您使用 add_options_page() 添加了一个菜单项。使用此函数调用的返回值，您可以挂钩到一个有趣的钩子，即“load-$pagename”，其中页面名称是可变部分：

```
// Add JS to the plugin setting page only
add_action( 'load-' . $settings, 'boj_insertjs_add_settings_script' );
```

此操作仅在加载插件设置页面时触发。现在创建另一个插件页面，并使用不同的钩子也仅在该页面上触发一个操作：

```
// 3. Add a page under Users
$users = add_users_page( 'Insert JS', 'Insert JS', 'manage_options',
'boj_insertjs_users', 'boj_insertjs_users_page' );

// 4. Add JS to the users page, with a different hook
add_action( 'admin_print_scripts-' . $users, 'boj_insertjs_add_users_script' );
// end of function boj_insertjs_add_page()
```

现在需要定义这两个特定于管理页面的操作：它们将是常规的 wp_enqueue_script() 调用：

