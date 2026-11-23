

在创建 blogs.dir 目录后，您需要将以下代码添加到 wp-config.php 文件中。请注意，这是示例代码，DOMAIN_CURRENT_SITE 常数将包含您网站的域名，以替换 example.com：

```
define( 'MULTISITE', true );
define( 'SUBDOMAIN_INSTALL', false );
$base = '/';
define( 'DOMAIN_CURRENT_SITE', 'example.com' );
define( 'PATH_CURRENT_SITE', '/' );
define( 'SITE_ID_CURRENT_SITE', 1 );
define( 'BLOG_ID_CURRENT_SITE', 1 );
```

最后一步是修改 WordPress 安装根目录中的 .htaccess 文件。使用以下代码替换现有的 WordPress 规则：

```
RewriteEngine On
RewriteBase /
RewriteRule ^index\.php$ - [L]
# uploaded files
RewriteRule ^([_0-9a-zA-Z-]+/)?files/(.+) wp-includes/ms-files.php?file=$2 [L]
# add a trailing slash to /wp-admin
RewriteRule ^([_0-9a-zA-Z-]+/)?wp-admin$ $1wp-admin/ [R=301,L]
RewriteCond %{REQUEST_FILENAME} -f [OR]
RewriteCond %{REQUEST_FILENAME} -d
RewriteRule ^ - [L]
RewriteRule ^([_0-9a-zA-Z-]+/)?(wp-(content|admin|includes).*) $2 [L]
RewriteRule ^([_0-9a-zA-Z-]+/)?(.*\.php)$ $2 [L]
RewriteRule . index.php [L]
```

完成所需更改后，您可能需要重新登录 WordPress。WordPress Multisite 现已启用、安装并可供使用！

## 多站点功能

启用多站点后，一整套新的功能和函数将可供插件开发者利用。了解有哪些函数可用，可以帮助您在创建的插件中包含多站点特定功能。这也能帮助您了解如何从一开始就使插件与多站点兼容。

## 博客 ID 的威力

您 WordPress 多站点网络中的每个站点都有一个唯一 ID，即博客 ID。您使用的几乎每个多站点特定函数都会用到这个博客 ID。WordPress 正是通过此来确定您要操作的站点。博客 ID 还用于站点数据库表的前缀中。

例如，如果您启用多站点并在网络中创建第二个站点，WordPress 会创建几个前缀类似于 wp_2_posts 的数据库表，其中 wp_ 是您安装 WordPress 时定义的表前缀，_2 是新站点的博客 ID。随着您创建更多站点，WordPress 会以同样的方式创建额外的数据库表。

博客 ID 存储在全局变量 $blog_id 中，如下所示：

```
<?php
global $blog_id;
echo 'Current blog ID: ' . $blog_id;
?>
```

$blog_id 全局变量在标准 WordPress 中也存在，但始终为 1。在多站点模式下，博客 ID 将是当前用户正在查看的博客的 ID。

## 常用函数

使用 WordPress 多站点时，您可以利用一些常用函数。第一个函数称为 is_multisite()，用于确定是否启用了多站点支持。请看示例：

```
<?php
if ( is_multisite() ) {
    echo 'Multisite is enabled';
}
?>
```

如您所见，此函数不接受任何参数。它只是检查 WordPress 中是否启用了多站点，如果是则返回 true。每当您计划在 WordPress 中使用多站点特定函数时，必须使用此函数来验证多站点是否正在运行。如果多站点未运行，默认的多站点函数将无法在 WordPress 中使用，您的插件将出现错误。

另一个用于检索网络站点文章的有用函数是 get_blog_post()。此函数从网络中的任何站点检索一篇文章。

```
<?php get_blog_post( $blog_id, $post_id ); ?>
```

该函数接受两个参数：$blog_id 和 $post_id。请看示例：

```
<?php
//set blog and post ID
$multisite_blog_id = 3;
$multisite_post_id = 4;

//load the post data
$post_details = get_blog_post(
    $multisite_blog_id, $multisite_post_id );

//display the post title and content
echo 'Post Title: ' . $post_details->post_title . '<br />';
echo 'Post Content: ' . $post_details->post_content . '<br />';
?>
```

此示例假设您有一个 ID 为 3 的站点，并要检索文章 ID 4。这是从网络中任何站点检索文章的快速简便方法。

检索您正在使用的站点的特定信息也很有用。要检索站点信息，可以使用 `get_blog_details()` 函数。

```
<?php get_blog_details( $fields, $getall ); ?>
```

该函数接受两个参数：

- $fields — 博客 ID、博客名称，或要查询的字段数组
- $getall — 是否检索所有详细信息

此函数返回一个对象，包含 `wp_blogs` 表中存储的所有公共变量。您也可以检索单个特定变量。

```
<?php
$blog_details = get_blog_details( 1 );
print_r( $blog_details );
?>
```

运行前面的代码将生成以下对象输出：

```
stdClass Object
(
    [blog_id] => 1
    [site_id] => 1
    [domain] => example.com
    [path] => /
    [registered] => 2010-10-31 19:14:59
    [last_updated] => 2010-11-11 14:19:34
    [public] => 1
    [archived] => 0
    [mature] => 0
    [spam] => 0
    [deleted] => 0
    [lang_id] => 0
    [blogname] => Example Website
    [siteurl] => http://example.com
    [post_count] => 420
)
```

如您所见，关于指定站点返回了大量有价值的数据。您也可以通过指定要返回的名称来检索单个选项值：

```
<?php
echo 'Total post count: ' . get_blog_details( 1 )->post_count;
?>
```

## 切换和恢复站点

使用 WordPress 多站点的一大优势是，在网络中不同站点之间聚合内容和其他数据非常容易。

您可以使用两个主要函数从网络中的站点提取数据。第一个函数是 `switch_to_blog()`。此函数使您能够切换到网络中的任何站点。

```
<?php switch_to_blog( $blog_id, $validate ); ?>
```

该函数接受两个参数：

- `$blog_id` — 您要切换到的站点 ID
- `$validate` — 是否在继续之前检查站点是否存在

第二个函数是 `restore_current_blog()`。此函数将用户恢复到当前站点。您应始终在调用 `switch_to_blog()` 后执行此函数。否则，切换后处理的所有内容都将从您切换到的站点提取，而不是当前站点。这可能会弄乱您的小工具、站点设置等。

现在看一个示例。在此示例中，您将创建一个自定义设置页面并显示博客 ID 3 的文章。

```
<?php
add_action( 'admin_menu', 'boj_multisite_switch_menu' );

function boj_multisite_switch_menu() {
	//create custom top-level menu
	add_menu_page( 'Multisite Switch', 'Multisite Switch',
		'manage_options', 'boj-network-switch', 'boj_multisite_switch_page' );
}
?>
```

首先创建一个自定义顶级菜单。它将指向 `boj_multisite_switch_page()` 函数，该函数将是站点 3 文章的显示页面。

```
<?php
function boj_multisite_switch_page() {
	if ( is_multisite() ) {
		//switch to blog ID 3
		switch_to_blog( 3 );

		//create a custom Loop
		$RecentPosts = new WP_Query();
		$RecentPosts->query( 'posts_per_page=5' );

		//start the custom Loop
		while ( $RecentPosts->have_posts() ) :
			$recentPosts->the_post();

			//store the recent posts in a variable
			echo '<p><a href="' . get_permalink() . '">' .
			     get_the_title() . '</a></p>';

			endwhile;

			//restore the current site
			restore_current_blog();
		}
	}
?>
```

您始终需要使用 `is_multisite()` 函数检查来验证多站点是否启用。如果未启用多站点，`switch_to_blog()` 和 `restore_current_blog()` 函数将无法在您的插件中使用。接下来，使用 `switch_to_blog()` 函数切换到博客 ID 3。在此示例中，您硬编码了博客 ID，但这始终可以是由用户设置的动态变量。现在您已切换到要提取内容的站点，需要创建自定义循环来检索内容。

要创建自定义循环，您需要定义一个名为 `$recentPosts` 的变量并实例化 `wp_Query` 的一个实例。接下来设置查询参数；在此示例中，您将 `posts_per_page` 设置为 5。这将返回找到的五篇最新文章。现在 `wp_Query` 已定义，是时候执行循环并检索结果了。您可以使用 `have_posts()` 和 `the_post()` 函数来完成此操作。自定义循环将输出查询找到的文章。

最后一步是执行 `restore_current_blog()`。如果您未运行此函数，WordPress 将停留在您切换到的站点上。如果您在此之后执行其他循环，它们都将从博客 ID 3 提取内容，而不是从您当前查看的站点提取。

现在，当您访问插件设置页面时，将显示博客 ID 3 的最新五篇文章。查看整个插件：

![](img/faa0d738571cb7845db4182d73d9a51c_452_0.png)

```
<?php
/**
 * Plugin Name: Multisite Switch Example Plugin
 * Plugin URI: http://example.com/wordpress-plugins/my-plugin
 * Description: A plugin to demonstrate Multisite site switching
 * Version: 1.0
 * Author: Brad Williams
 * Author URI: http://wrox.com
 * License: GPLv2
 */
add_action( 'admin_menu', 'boj_multisite_switch_menu' );
function boj_multisite_switch_menu() {
//create custom top-level menu
```

