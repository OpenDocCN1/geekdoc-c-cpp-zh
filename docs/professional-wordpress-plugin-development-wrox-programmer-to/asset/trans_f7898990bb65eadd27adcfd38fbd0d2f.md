

现在，在页面编写界面中，在页面属性元框内，您将有选项在下拉列表中选择此页面模板，如图 14-1 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_432_0.png)

### 图 14-1

页面模板的代码和布局取决于您的主题是如何编写的，例如 `<div>` 元素的使用和命名方式。在本示例中，您可以假设客户的网站运行的是 WordPress 默认主题 TwentyTen，因此您的 store.php 页面模板将与原始 page.php 具有相同的结构：

```php
<?php
/**
Template Name: Store
*/
?>
<?php get_header(); ?>
<div id="container">
    <div id="content" role="main">
        <!-- content -->
    </div><!-- #container -->
<?php get_sidebar(); ?>
<?php get_footer(); ?>
```

现在，`<div id="content">` 内部包含的代码要么列出所有商店（如果请求 http://example.com/stores/），要么显示特定商店的信息（当请求的页面例如为 http://example.com/stores/miami/ 时）。为此，您只需执行以下操作：

- 定义一个存储商店数据的数组：每个现有商店的商店名称、经理姓名、地址和电话号码。
- 检查 `get_query_var( 'store_id' )` 的值，如果它与现有商店的 ID 匹配，则显示该商店的数据。
- 如果 `get_query_var( 'store_id' )` 不匹配现有商店或为空，则列出所有商店。

您可以将完整的页面模板 store.php 保存到主题目录中，代码如下：

![](img/faa0d738571cb7845db4182d73d9a51c_432_1.png)

```php
<?php
/**
Template Name: Store
*/
?>
<?php get_header(); ?>
<div id="container">
    <div id="content" role="main">
    </div>
<?php
// define all stores
$stores = array();
'milwaukee' => array(
    'name' => 'Milwaukee Store',
    'manager' => 'Ritchie Cunningham',
    'address' => '556 N Clinton Drive, Milwaukee',
    'phone' => '555-31337-1337',
),
'springfield' => array(
    'name' => 'Springfield Store',
    'manager' => 'Bart Simpson',
    'address' => 'Evergreen Terrace, Springfield',
    'phone' => '555-666-69696',
),
'fairview' => array(
    'name' => 'Fairview Store',
    'manager' => 'Susan Mayer',
    'address' => '4353 Wisteria Lane, Fairview',
    'phone' => '4-8-15-16-23-42',
)
);

// Get store id
$store = get_query_var( 'store_id' );

// if store exists, display info
if ( array_key_exists( $store, $stores ) ) {
    extract( $stores[$store] );
    echo '<p>Store: $name</p>';
    echo '<p>Manager: $manager</p>';
    echo '<p>Location: $address</p>';
    echo '<p>Contact us: $phone</p>';
}
// if store does not exist, list them all
else {
    // Get current page URL
    global $post;
    $page = untrailingslashit( get_permalink( $post->ID ) );

    echo '<p>Our stores:</p>';
    echo '<ul>';
    foreach ( $stores as $store => $info ) {
        $name = $info['name'];
        echo '<li><a href="' . $page . '/' . $name . '">' . $name . '</a></li>\n';
    }
    echo '</ul>';
}
?>

<div id="content">
    <div id="container">
        <?php get_sidebar(); ?>
        <?php get_footer(); ?>
```

现在，您可以在 WordPress 中创建一个常规页面，使用此页面模板，如图 14-2 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_434_0.png)

### 图 14-2

在网站前端，您现在可以访问位于 http://example.com/stores/ 的主商店页面，该页面列出所有商店并链接到每个单独的商店页面，例如 http://example.com/stores/fairview/，如图 14-3 所示：

![](img/faa0d738571cb7845db4182d73d9a51c_434_1.png)

### 图 14-3

## 创建新的永久链接结构并集成非 WordPress 页面

在之前的插件中，您创建了一个 WordPress 页面来处理重定向到它的 URL。您现在可以使用不同的方法创建其他重写规则。

您现在正在合作的客户已经有一个产品列表脚本，并希望您将其集成到为他们创建的新网站中。您可以让 WordPress 处理所有指向 http://example.com/shop/something/ 的请求，并使用现有的列表脚本。

### 创建重写标记

在永久链接选项设置页面中，您可以使用 %year% 或 %monthnum% 等标记定义自定义永久链接。您现在可以定义一个新标记 %product% 并在网站的永久链接结构中使用它：

```php
<?php
// Create new tag %product% and handle /shop/%product% URLs
add_action('init', 'boj_products_rewrite');
function boj_products_rewrite() {
    add_rewrite_tag( '%product%', '([^/]+)' );
    add_permastruct( 'product', 'shop/%product%' );
}
?>
```

第一个函数调用 `add_rewrite_tag()` 定义标记及其可匹配的内容。在这里，标记 %product% 使用正则表达式 `([^/]+)` 匹配一个或多个非正斜杠字符。此函数调用还会注册一个名为 product 的新查询变量。

定义标记后，函数 `add_permastruct()` 描述一个新的永久链接结构，包含两个参数：结构的任意名称，以及 URL 和标记应如何形成。

现在查看已添加到 `$wp_rewrite` 对象及其 rules 属性的重写规则：

```
[shop/([^/]+)/feed/(feed|rdf|rss|rss2|atom)/?]
    >> index.php?product=$matches[1]&feed=$matches[2]
[shop/([^/]+)/(feed|rdf|rss|rss2|atom)/?]
    >> index.php?product=$matches[1]&feed=$matches[2]
[shop/([^/]+)/page/?([0-9]{1,})/?]
    >> index.php?product=$matches[1]&paged=$matches[2]
[shop/([^/]+)/?]
    >> index.php?product=$matches[1]
```

匹配这些重写规则的示例 URL 可能如下：

- http://example.com/shop/something/feed/rss2/
- http://example.com/shop/stuff/atom/
- http://example.com/shop/thing/page/3/
- http://example.com/shop/item/

这些 URL 可在内部重定向到以下地址：

- http://example.com/index.php?product=something&feed=rss2
- http://example.com/index.php?product=stuff&feed=atom
- http://example.com/index.php?product=things&paged=3
- http://example.com/index.php?product=item

恭喜：仅使用两个函数调用，您就创建了一个完整的新永久链接结构，可以处理分页和 feed 生成！

### 显示商店产品

现在，对 /shop/something/ 的请求已成功重定向到 /index.php?product=something，您可以集成现有的产品列表脚本。此处实际的脚本集成已被注释，并替换为简单的输出：

```php
<?php
// If query var product as a value, include product listing
add_action( 'template_redirect', 'boj_products_display' );
function boj_products_display() {
    if ( $product = get_query_var( 'product' ) ) {
        // include 'display_product.php';
        echo "Here goes information for product <strong>$product</strong>";
        exit;
    }
}
?>
```

通过挂钩到早期操作 'template_redirect'，您可以劫持正常的页面显示，如果查询变量 product（由之前的 `add_rewrite_tag()` 函数调用注册）有值，则包含商店列表脚本。不要忘记调用 `exit()`，以免 WordPress 尝试进一步处理页面显示，找不到帖子时输出 404 错误。

要测试分页或 feed 生成，您还可以检查 `get_query_var( 'paged' )` 和 `get_query_var( 'feed' )` 的值。

首次创建重写规则时刷新它们，您的插件现在就完整且功能正常了。

### 功能性插件

您现在可以查看整个插件。

```php
<?php
/*
Plugin Name: Products Permalink Structure
Plugin URI: http://example.com/
Description: Create a whole permalink structure
Version: 1.0
Author: Ozh
Author URI: http://wrox.com
*/
// Add permalink structure and flush on plugin activation
register_activation_hook( __FILE__, 'boj_products_activate' );
function boj_products_activate() {
    boj_products_rewrite();
    flush_rewrite_rules();
}

// Flush on plugin deactivation
register_deactivation_hook( __FILE__, 'boj_products_deactivate' );
function boj_products_deactivate() {
    flush_rewrite_rules();
}

// Create new tag & handle /shop/$product$ URLs
add_action('init', 'boj_products_rewrite');
function boj_products_rewrite() {
    add_rewrite_tag( '%product%', '([^/]+)' );
    add_permastruct( 'product', 'shop/%product%' );
}

// If query var product as a value, include product listing
add_action( 'template_redirect', 'boj_products_display' );
function boj_products_display() {
    if ( $product = get_query_var( 'product' ) ) {
        // Include( 'display.product.php' );
        echo "searching for product $product";
        exit;
    }
}
```

代码片段 boj_rewrite_products/plugin.php

### 添加端点并更改输出格式

URL 端点定义了一个新服务，例如 WordPress 单页 URL 上的 /trackback/。您可以编写一个插件来添加 "format" 端点，以便用户在任何 URL 中添加 /format/xxx/ 并将您的网站变成一个有趣的 API：

- 将 /format/qr/ 附加到 URL 时，将显示当前 URL 的二维码。
- 在单页 URL（帖子、页面）上使用 /format/json/ 将以 JSON 编码字符串形式返回帖子数据。

> 二维码（QR Code），有时在移动应用中也称为闪码，是一种黑白方形图案，可由二维码扫描仪、手机和配备摄像头的智能手机读取。它包含编码信息，可以是文本、URL 或其他数据，例如电话号码。二维码在日本很常见，正被越来越多的主流品牌采用。

