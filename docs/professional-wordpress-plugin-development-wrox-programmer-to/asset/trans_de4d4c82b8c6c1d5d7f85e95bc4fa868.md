

```php
$categories = array();
foreach ( $terms as $term )
    $categories[] = $term->term_id;

/* Query posts with the same categories from the database. */
$loop = new WP_Query(
    array(
        'cat__in' => $categories,
        'posts_per_page' => 5,
        'post__not_in' => array( get_the_ID() ),
        'orderby' => 'rand'
    )
);

/* Check if any related posts exist. */
if ( $loop->have_posts() ) {

    /* Open the unordered list. */
    $content .= '<ul class="related-posts">';

    while ( $loop->have_posts() ) {
        $loop->the_post();

        /* Add the post title with a link to the post. */
        $content .= '<li><a href="' . get_permalink() . '">' . $title . '</a></li>';
    }
}

/* Close the unordered list. */
$content .= '</ul>';

/* Reset the query. */
wp_reset_query();

/* Return the content. */
return $content;
}
?>
```

## the_title

文章标题与文章内容几乎同样重要，这使得 the_title 成为一个常用的过滤器钩子。你可以使用此钩子来添加信息或完全覆盖。

用于 the_title 的一个有用过滤器是用于从中剥离 HTML 标签的函数。用户有时会在此处添加标签，这些标签可能会破坏输出时标题的格式。使用以下代码，你可以剥离用户在撰写文章标题时可能使用的所有标签。

```php
<?php
add_filter( 'the_title', 'boj_strip_tags_from_titles' );
function boj_strip_tags_from_titles( $title ) {
    $title = strip_tags( $title );
    return $title;
}
?>
```

## comment_text

comment_text 钩子通常是一个有用的过滤器钩子，因为评论通常在博客和其他类型的网站中扮演重要角色。

使用下一个代码示例，你可以检查评论是否由网站上的注册用户发表。如果用户已注册，你可以附加一个段落，打印用户在网站上的角色（参见第 8 章，“用户”）。

```php
<?php
add_filter( 'comment_text', 'boj_add_role_to_comment_text' );
function boj_add_role_to_comment_text( $text ) {
    global $comment;
    /* Check if comment was made by a registered user. */
    if ( $comment->user_id > 0 ) {
        /* Create new user object. */
        $user = new WP_User( $comment->user_id );
        /* If user has a role, add it to the comment text. */
        if ( is_array( $user->roles ) )
            $text .= '<p>User Role: ' . $user->roles[0] . '</p>';
    }
    return $text;
}
?>
```

## template_include

template_include 是一种用于许多其他更具体过滤器钩子的兜底过滤器钩子。

- front_page_template
- home_template
- single_template
- page_template
- attachment_template
- archive_template
- category_template
- tag_template
- author_template
- date_template
- archive_template
- search_template
- 404_template
- index_template

它在为当前页面选择主题模板文件后使用。WordPress 根据读者当前查看的页面选择模板。你可以为每个单独的过滤器钩子添加过滤器，或在最后使用 template_include 钩子一次性过滤它们全部。

假设你想构建一个自定义模板层次结构，以允许主题基于你的插件的条件而不是正常的 WordPress 模板层次结构来使用模板。template_include 和前面列表中的其他钩子使你能够做到这一点。

使用下一个示例代码，你可以检查按分类是否存在用于单篇文章的模板。默认情况下，WordPress 首先查找 single.php 文件，如果不存在则回退到 index.php。你的函数会查找名为 single-category-$slug.php 的文件（$slug 是分类别名），因此如果用户有一个别名为“art”的分类，并且其主题中有一个名为 single-category-art.php 的模板，则将使用此文件而非 single.php。

```php
<?php
add_filter( 'single_template', 'boj_single_template' );
function boj_single_template( $template ) {
    global $wp_query;

    /* Check if viewing a singular post. */
    if ( is_singular( 'post' ) ) {
        /* Get the post ID. */
        $post_id = $wp_query->get_queried_object_id();
    }

    /* Get the post categories. */
    $terms = get_the_terms( $post_id, 'category' );

    /* Loop through the categories, adding slugs as part of the file name. */
    foreach ( $terms as $term ) {
        $templates[] = "single-category-{$term->slug}.php";
    }

    /* Check if the template exists. */
    $locate = locate_template( $templates );

    /* If a template was found, make it the new template. */
    if ( !empty( $locate ) )
        $template = $locate;
    }

    /* Return the template file name. */
    return $template;
}
?>
```

![](img/faa0d738571cb7845db4182d73d9a51c_71_0.png)

代码片段 boj-single-template.php

## 在类中使用钩子

在本章中，你已经看到了许多将动作钩子和过滤器钩子与 PHP 函数一起使用的示例。当将类的方法作为动作或过滤器添加时，add_action() 和 add_filter() 调用的格式略有不同。

一般来说，插件最常使用函数作为动作和过滤器，而不是类方法。但是，在某些情况下，使用类对你的插件有好处，你需要知道如何从类内部为钩子注册方法。

请看一个为动作钩子注册的基本函数，本章前面的动作部分已详细介绍过。

```php
<?php
add_action( $tag, $function_to_add );
?>
```

当从类内部使用诸如 $function_to_add 之类的方法时，你必须将 $function_to_add 更改为一个数组，以 @this 作为第一个参数，方法名作为第二个参数。

```php
<?php
add_action( $tag, array( &$this, $method_to_add ) );
?>
```

过滤器钩子也是如此。添加到过滤器钩子的函数通常如下所示：

```php
<?php
add_filter( $tag, $function_to_add );
?>
```

当将类方法用作过滤器时，你也必须更改 $function_to_add 参数。

```php
<?php
add_filter( $tag, array( &$this, $method_to_add ) );
?>
```

在以下示例中，你将构建一个类，该类具有一个构造方法、一个用作动作的方法和一个用作过滤器的方法。add_filters() 方法检查读者当前是否正在查看单篇文章视图。如果为 true，content() 方法将文章的最后修改日期附加到文章内容中。

![](img/faa0d738571cb7845db4182d73d9a51c_73_0.png)

```php
<?php
class BOJ_My_Plugin_Loader {
	/* Constructor method for the class. */
	function BOJ_My_Plugin_Loader() {
		/* Add the 'singular_check' method to the 'template_redirect' hook. */
		add_action( 'template_redirect', array( &$this, 'singular_check' ) );
	}
	/* Method used as an action. */
	function singular_check() {
		/* If viewing a singular post, filter the content. */
		if ( is_singular() )
			add_filter( 'the_content', array( &$this, 'content' ) );
	}
	/* Method used as a filter. */
	function content( $content ) {
		/* Get the date the post was last modified. */
		$date = get_the_modified_time( get_option( 'date_format' ) );
		/* Append the post modified date to the content. */
		$content .= '<p>Post last modified: ' . $date . '</p>';
		/* Return the content. */
		return $content;
	}
}

$boj_myplugin_loader = new BOJ_My_Plugin_Loader();
?>
```

代码片段 boj-class-books.php

## 创建自定义钩子

插件不仅可以利用核心代码的内置钩子，还可以创建自定义钩子供其他插件和主题使用。当可以更改代码输出时，这样做尤其有益。

你的插件将使用四个可用函数之一来创建自定义动作钩子。

- do_action()
- do_action_ref_array()
- apply_filters()
- apply_filters_ref_array()

你将使用前两个函数来创建自定义动作钩子，使用后两个函数来创建自定义过滤器钩子。

## 创建自定义钩子的好处

自定义钩子使你的插件更加灵活，允许他人对其进行扩展，并使你能够在插件内部钩入插件中各种进程的执行。使用自定义钩子还可以防止用户直接编辑你的工作。这一点的重要性在于，当你为插件提供更新时，用户不会丢失他们所做的任何修改。

## 自定义动作钩子示例

在此自定义动作钩子示例中，你将创建一个插件设置函数。该函数定义一个可更改的常量。其他插件也可以在钩子上执行任何它们想要的代码。你提供它，以便它们有机会在该点运行代码。

```php
<?php
add_action( 'plugins_loaded', 'boj_myplugin_setup' );

function boj_myplugin_setup() {
    /* Allow actions to fire before anything else. */
    do_action( 'boj_myplugin_setup_pre' );

    /* Check if the root slug is defined. */
    if ( !defined( 'BOJ_MYPLUGIN_ROOT_SLUG' ) )
        define( 'BOJ_MYPLUGIN_ROOT_SLUG', 'articles' );
}
?>
```

其他插件或主题可以挂钩到 boj_myplugin_setup_pre 并执行任何函数。假设你想将 BOJ_MYPLUGIN_ROOT_SLUG 常量从 "articles" 更改为 "papers"。你可以创建一个自定义动作来添加到钩子。

```php
<?php
add_action( 'boj_myplugin_setup_pre', 'boj_define_myplugin_constants' );

function boj_define_myplugin_constants() {
    define( 'BOJ_MYPLUGIN_ROOT_SLUG', 'papers' );
}
?>
```

