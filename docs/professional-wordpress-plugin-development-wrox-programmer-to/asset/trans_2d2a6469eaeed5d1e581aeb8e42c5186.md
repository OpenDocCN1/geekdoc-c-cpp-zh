

## wp_head

在网站前端，WordPress 主题会调用 `wp_head()` 函数，该函数会触发 `wp_head` 钩子。插件使用此钩子在开头 `<head>` 标签和其闭合 `</head>` 标签之间添加 HTML。

在以下示例中，您将使用网站描述在网站首页添加一个元描述。

```php
<?php
add_action( 'wp_head', 'boj_front_page_meta_description' );
function boj_front_page_meta_description() {
    /* Get the site description. */
    $description = esc_attr( get_bloginfo( 'description' ) );
    /* If a description is set, display the meta element. */
    if ( !empty( $description ) )
        echo "<meta name=\"description\" content=\"" . $description . " />";
}
?>
```

> 许多插件错误地使用 `wp_head` 动作钩子将 JavaScript 添加到标题中，而实际上应该使用 `wp_enqueue_script()` 函数（参见第 12 章，“JavaScript 和 AJAX”）。只有当 JavaScript 不位于单独的 JavaScript 文件中时，才应该将其添加到此钩子。

## 筛选器钩子

筛选器钩子与动作钩子有很大不同。它们使您能够操作代码的输出。与动作钩子使您能够插入代码不同，筛选器钩子使您能够覆盖 WordPress 通过钩子传递的代码。您的函数将“筛选”输出。

要理解筛选器钩子的概念，您首先必须了解 WordPress `apply_filters()` 函数的工作原理。

```php
<?php
apply_filters( $tag, $value );
?>
```

- $tag — 筛选器钩子的名称。
- $value — 传递给添加到钩子的任何筛选器的参数。该函数还可以接受任意数量的额外 $value 参数以传递给筛选器。

需要注意的是，在编写筛选器时，$value 必须返回给 WordPress。

以下是 WordPress 核心代码中的一个筛选器钩子示例。

```php
<?php
apply_filters( 'template_include', $template );
?>
```

在此示例中，template_include 是筛选器钩子的名称。$template 是一个文件名，可以通过为筛选器钩子注册的筛选器进行更改。

### 什么是筛选器？

筛选器是为筛选器钩子注册的函数。该函数本身至少接受一个参数，并在执行其代码后返回该参数。如果没有筛选器，筛选器钩子不会执行任何操作。它们存在是为了让插件开发者可以更改不同的变量。这可以是从简单的文本字符串到多维数组的任何内容。

当筛选器钩子由 apply_filters() 函数调用时，为钩子注册的任何筛选器都会被执行。要添加筛选器，请使用 add_filter() 函数。

```php
<?php
add_filter( $tag, $function, $priority, $accepted_args );
?>
```

- $tag — 您想要为其注册筛选器的钩子的名称。
- $function — 您创建用于操作输出的筛选器的函数名称。
- $priority — 一个整数，表示应用筛选器的顺序。如果未添加值，则默认为 10。
- $accepted_args — 您的筛选器函数可以接受的参数数量。默认情况下为 1。您的函数必须至少接受一个参数，该参数将被返回。

您可以向同一筛选器钩子添加多个筛选器。其他插件和 WordPress 也可以向钩子添加筛选器。筛选器钩子不限于单个筛选器。需要注意的是，每个筛选器必须始终返回一个值以供其他筛选器使用。如果您的函数不返回值，则有可能破坏 WordPress 和其他插件的功能。

现在来看看 WordPress 中的 wp_title 筛选器钩子，它是负责页面 <title> 元素的筛选器钩子。

```php
<?php
apply_filters( 'wp_title', $title, $sep, $seplocation );
?>
```

- wp_title — 钩子的名称。
- $title — 一个字符串，即您想要筛选并返回给 WordPress 的值。
- $sep — 一个字符串，告诉您 <title> 元素中元素之间的分隔符应该是什么。
- $seplocation — 分隔符的位置。在下一个示例中，您不使用它。

您现在将编写一个函数，通过将网站名称追加到页面标题末尾来筛选 `{$title}` 的输出。

```php
<?php
add_filter( 'wp_title', 'boj_add_site_name_to_title', 10, 2 );

function boj_add_site_name_to_title( $title, $sep ) {
    /* Get the site name. */
    $name = get_bloginfo( 'name' );

    /* Append the name to the $title variable. */
    $title = $sep . ' ' . $name;

    /* Return the title. */
    return $title;
}
?>
```

查看告诉 WordPress 向 wp_title 添加筛选器的那一行。

```php
<?php
add_filter( 'wp_title', 'boj_add_site_name_to_title', 10, 2 );
?>
```

它表示您想要向 wp_title 筛选器钩子添加名为 boj_add_site_name_to_title 的筛选器。您设置优先级为 10，并告诉您的筛选器接受两个参数。

boj_add_site_name_to_title() 函数操作 $title 参数并将其返回给 WordPress。$sep 参数可以在函数中使用，但不会被返回。

### 筛选器钩子函数

除了本章前面几节介绍的 apply_filters() 和 add_filter() 函数之外，WordPress 还有几个其他用于处理筛选器钩子的函数。

#### apply_filters_ref_array

apply_filters_ref_array() 函数的工作方式与 apply_filters() 几乎相同。一个主要区别在于传递的参数。它不接受多个值，而是接受一个参数数组。两个参数都是必需的。还需要注意的是，$args 参数应按引用传递而不是按值传递。

```php
<?php
apply_filters_ref_array( $tag, $args );
?>
```

- $tag — 筛选器钩子的名称。
- $args — 要传递给为钩子注册的筛选器的参数数组。

假设您有一个复杂的数据库查询需要执行，以加载常规 WordPress 函数无法实现的网站首页的文章。WordPress 有一个名为 posts_results 的筛选器钩子，可让您更改此行为。以下是它在 WordPress 核心代码中的样子。

```php
<?php
$this->posts = apply_filters_ref_array(
    'posts_results', array( &$this->posts, &$this )
);
?>
```

此筛选器钩子将一组文章对象数组传递给为其注册的任何筛选器。使用以下示例，您可以完全覆盖此文章对象数组，并将其替换为自定义集。默认情况下，WordPress 查询 post 文章类型的文章。您可以更改此行为，以在网站首页上列出 page 文章类型的文章。

代码示例使用了 wpdb 类，该类将在第 6 章“插件安全”中详细介绍。

![](img/faa0d738571cb7845db4182d73d9a51c_63_0.png)

```php
<?php
add_filter( 'posts_results', 'boj_custom_home_page_posts' );

function boj_custom_home_page_posts( $results ) {
    global $wpdb, $wp_query;

    /* Check if viewing the home page. */
    if ( !is_home() ) {

    /* Posts per page. */
    $per_page = get_option( 'posts_per_page' );

    /* Get the current page. */
    $paged = get_query_var( 'paged' );

    /* Set the $page variable. */
    $page = ( 0 == $paged ) ? 1 : $paged;

    /* Set the number of posts to offset. */
    $offset = ( $page - 1 ) * $per_page . ',';

    /* Set the limit by the $offset and number of posts to show. */
    $limits = 'LIMIT ' . $offset . $per_page;

    /* Get results from the database. */
    $results = $wpdb->get_results( "
    SELECT SQL_CALC_FOUND_ROWS $wpdb->posts.*
    FROM $wpdb->posts
    WHERE 1=1
    AND post_type = 'page'
    AND post_status = 'publish'
    ORDER BY post_title ASC
    $limits
    " );
}
return $results;
}
?>
```

代码片段 boj-custom-home-page.php

### remove_filter

remove_filter() 函数使插件能够移除先前为筛选器钩子注册的筛选器。要成功移除筛选器，必须在使用 add_filter() 函数注册筛选器后调用此函数。

```php
<?php
remove_filter( $tag, $function_to_remove, $priority, $accepted_args );
?>
```

- $tag — 要从中移除筛选器的筛选器钩子的名称。
- $function_to_remove — 要从筛选器钩子移除的函数。
- $priority — add_filter() 中先前用于注册筛选器的优先级。此参数默认为 10。
- $accepted_args — 在用于注册筛选器的 add_filter() 调用中先前声明的接受参数的数量。此参数默认为 1。

当筛选器成功移除时，该函数返回 true；当移除不成功时，返回 false。$tag、$function_to_remove 和 $priority 参数还必须与 add_filter() 中设置的参数完全匹配。否则，筛选器不会被移除。

现在来看看定义在 wp-includes/default-filters.php 中的 WordPress 默认筛选器。一个有趣的筛选器是名为 wpautop() 的函数，它将双行转换为 HTML 段落。它在核心代码中的多个钩子上执行。以下是它在核心 WordPress 代码中的一个实例。

```php
<?php
add_filter( 'the_content', 'wpautop' );
?>
```

这将 wpautop() 筛选器应用于文章内容，将文章中的每个双行转换为一个段落。您可能有一个客户项目，要求遵循特定的语言和格式规则。例如，客户可能不希望其内容自动格式化为段落。您将使用 remove_filter() 函数从 the_content 钩子移除该筛选器。

