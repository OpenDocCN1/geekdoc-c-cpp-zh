

```
// Add JS to the plugin's settings page
function boj_insertjs_add_settings_script() {
    wp_enqueue_script( 'boj_insertjs2', BOJ_INSERTJS.'settings.js' );
}
```

```
// Add JS to the plugin's users page, in the page footer for a change
function boj_insertjs_add_users_script() {
    wp_enqueue_script( 'boj_insertjs3', BOJ_INSERTJS.'users.js',
    '', '', true
    );
}
```

现在，您可以将另一个脚本加载到特定的核心管理页面中，例如评论页面。同样，load-pagename 钩子可能很有用：

![](img/faa0d738571cb7845db4182d73d9a51c_374_0.png)

```
// Add JS to the Comments page
add_action( 'load-edit-comments.php', 'boj_insertjs_on_comments' );
function boj_insertjs_on_comments() {
    wp_enqueue_script( 'boj_insertjs4', BOJ_INSERTJS.'comments.js' );
}
```

代码片段 boj_insertjs/plugin.php

通过将 wp_enqueue_script() 附加到特定的管理钩子，您已确保给定的脚本仅在需要的管理区域加载。

> 这一点无论如何强调都不为过：在添加 JavaScript 时务必谨慎选择位置，并精准定位到需要脚本的页面。大多数情况下，您只需在插件设置页面添加自定义脚本：使用上述技巧。

## 在公共页面中添加

向公共区域添加脚本的原理类似：依赖一个仅在查看博客部分时触发的钩子，例如 'template_redirect'，当 WordPress 即将加载所需主题时会触发该钩子。

![](img/faa0d738571cb7845db4182d73d9a51c_374_1.png)

// Add JS to pages of the blog
add_action( 'template_redirect', 'boj_insertjs_add_scripts_blog' );
function boj_insertjs_add_scripts_blog() {
    // To all pages of the blog
    wp_enqueue_script( 'boj_insertjs5', BOJ_INSERTJS.'blog.js' );
    // To single post pages
    if( is_single() ) {
        wp_enqueue_script( 'boj_insertjs6', BOJ_INSERTJS.'single.js' );
    }
    // To the "About" page
    if ( is_page('About') ) {
        wp_enqueue_script( 'boj_insertjs7', BOJ_INSERTJS.'about.js' );
    }
}
```

代码片段 boj_insertjs/plugin.php

您在这里所做的是挂钩到仅在公共部分发生的动作，然后使用 is_single() 等条件标签，您已定位到特定页面。您可以在 http://codex.wordpress.org/Conditional_Tags 上了解这些条件标签的更多信息。

当然，您可以使用不仅限于页面类型的其他条件来选择在哪个页面添加 JavaScript。以下是如何在用户未登录时添加脚本，或仅在当前查看的单篇文章包含评论时添加另一个脚本的示例：

```
// Add script if user is not logged in
add_action( 'template_redirect', 'boj_insertjs_notlogged' );
function boj_insertjs_notlogged() {
    if ( !is_user_logged_in() ) {
        wp_enqueue_script( 'boj_insertjs8', BOJ_INSERTJS.'notlogged.js' );
    }
}
// Add script on single post & pages with comments only
add_action( 'template_redirect', 'boj_insertjs_add_ifcomments' );
function boj_insertjs_add_ifcomments() {
    if ( is_single() ) {
        global $post;
        if( $post->comment_count )
            wp_enqueue_script( 'boj_insertjs9', BOJ_INSERTJS.'hascomments.js' );
    }
}
```

## WordPress 中的动态脚本

JavaScript 文件通常是静态的 .js 文件，但有时您需要脚本了解来自 WordPress 的数据，例如选项值或插件路径。

## 不应如何做以及原因

一种明显的方法是提供动态的 script.js.php 文件而不是静态文件，以便 PHP 即时生成 JavaScript。

为了使此类脚本了解 WordPress 数据，许多程序员采用的常见方法大致如下：

- 1. 在 WordPress 中，像往常一样排队动态脚本：

```
<?php
wp_enqueue_script( 'dyn', $path.'./script.js.php' );
?>
```

- 2. 在 script.js.php 文件中，以以下内容开头：

```
<?php
header( 'Content-type: application/javascript' );
include( '.../.../wp-load.php' );
?>
/* javascript (and PHP) code here */
```

（尽管常见）此解决方案存在几个关键缺陷：

- 查找 wp-load.php 或 wp-config.php 可能会很困难：整个 wp-content 目录可能位于非标准位置，不一定是 wp-load.php 所在文件夹的子目录。未能正确包含此文件可能会导致脚本尝试访问 WordPress 函数时出现致命错误。
- 在嵌入式文件中 require wp-load.php 会完全重新实例化 WordPress，这意味着每个页面请求 Web 服务器的负载都会加倍：两次 WordPress init，都从内存中读取所有选项，每个都加载插件，等等。
- 根据配置，浏览器可能不缓存 .js.php 文件，这可能会导致活跃网站出现服务器和带宽问题。

## 更好的解决方案

前面的解决方案很诱人，因为 .js.php 文件支持灵活的代码，例如根据变量值输出完全不同的 JavaScript 代码。

如果必须使用此类文件，更好的解决方案是将所需变量作为查询参数传递给 .js.php 文件，并使该文件完全独立于 WordPress（换句话说，不加载 wp-load.php）。

- 1. 在 WordPress 中，获取所需信息，然后使用查询参数排队动态脚本：

```
<?php
// Get info the script needs
$var1 = get_option( 'myplugin_var1' );
$var2 = get_home_url();

// Craft dynamic query
$script = 'script.js.php?var1=' . $var1 . '&var2=' . $var2 ;
wp_enqueue_script( 'dyn', $path.'./'.$script );
?>
```

- 2. 现在您的 script.js.php 文件将如下所示：

```
<?php
header('Content-type: application/javascript');
// Get variable
$var = isset( $_GET['var1'] ) ? $_GET['var1'] : '' ;
$home = isset( $_GET['var2'] ) ? $_GET['var2'] : '' ;
?>
/* javascript (and PHP) code here using $var and $home */
```

这个解决方案可以说更好，因为您不会在脚本文件中再次实例化 WordPress，该文件现在完全独立于 WordPress 和文件夹位置。

关于缓存仍有一个潜在问题需要解决，因为浏览器可能会也可能不会缓存 script.js.php?args 文件。虽然如果脚本仅用于管理区域，这不会是大问题，但在网站的公共侧可能会很麻烦，因为页面点击量要频繁得多，且来自更多不同的用户。

## 理想的解决方案

一个更强大的解决方案是在需要 JavaScript 的 WordPress 页面中内联输出动态变量，并排队一个完全静态可缓存的文件。例如，在本章下一节“WordPress 中的 Ajax”中，您将编写一个 Ajax 插件，需要知道处理 WordPress 中 Ajax 请求的文件的 URL，例如 http://example.com/wp-admin/admin-ajax.php，并使用这里解释的技术。

首先，您以通常的方式排队一个真正的静态脚本：

```
<?php
// Enqueue the script
wp_enqueue_script( 'boj_myplugin', plugin_dir_url( __FILE__ ) .'js/script.js', );
?>
```

然后，在数组中收集脚本所需的所有 WordPress 数据：

```
<?php
$params = array(
    'option1' => get_option( 'boj_myplugin_option' ),
    'home' => get_home_url(),
);
?>
```

现在，最后告诉 WordPress，无论在哪里包含您的静态脚本，都应在其前面输出内联变量：

```
<?php
wp_localize_script( 'boj_myplugin', 'boj_myplugin_params', $params );
?>
```

函数 wp_localize_script() 需要三个参数：前面 wp_enqueue_script() 调用注册的脚本句柄；选项的唯一名称；以及一组字符串数组，这些字符串将被转换为正确转义和引用的 JavaScript 字符串。

现在查看完整片段及其在页面中的实际结果：

```
<?php
// Enqueue the script
wp_enqueue_script( 'boj_myplugin', plugin_dir_url( __FILE__ ) . 'js/script.js', );

$params = array(
    'option1' => get_option( 'boj_myplugin_option' ),
    'home' => get_home_url()
);

wp_localize_script( 'boj_myplugin', 'boj_myplugin_params', $params );
?>
```

此片段输出类似于以下内容的 HTML：

```
<script type="text/javascript">
/* <![CDATA[ */
var boj_myplugin_params = {
    option1: "it's an option value",
    home: "http://example.com/"
};
/* ]]> */
</script>
<script
type="text/javascript"
src="http://example.com/wp-content/plugins/boj_myplugin/js/script.js?ver=3.1">
</script>
```

script.js 中的 JavaScript 函数现在可以轻松访问动态变量，这里分别是 boj_myplugin_params.option1 和 boj_myplugin_params.home。

使用函数 wp_localize_script()（在第 5 章“国际化”中介绍）起初可能有点出乎意料，因为您这里并未进行本地化，但它确实有几个好处：

- 您可以使用完全静态的脚本，因此可被浏览器完全缓存且无需服务器进行任何处理。
- 内联 JavaScript 绑定到 wp_enqueue_script() 中定义的主脚本：您可以精确定位页面，如果需要取消排队主脚本，则不会留下不必要的内联 JavaScript。

