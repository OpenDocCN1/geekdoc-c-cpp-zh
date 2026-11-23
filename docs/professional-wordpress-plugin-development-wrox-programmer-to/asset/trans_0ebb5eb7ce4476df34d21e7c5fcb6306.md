

每个功能权限授予此类型文章内容发布流程中特定任务的权限：

- edit_post — 用于确定用户是否可以编辑特定文章的元功能权限。
- edit_publish — 授予创建和编辑文章权限但不允许发布的功能权限。
- edit_others_posts — 允许编辑其他用户创建的文章。
- publish_posts — 授予用户发布此类型任何文章的发布权限。
- read_post — 用于确定用户是否可以阅读特定文章的元功能权限。
- read_private_posts — 允许用户阅读私密发布的文章。
- delete_post — 用于确定用户是否可以删除特定文章的元功能权限。

不过，使用自定义文章类型时，你不必拘泥于特定公式。你的插件可以混合使用这些权限。它可以为多个功能选项设置相同的功能权限。或者，它可以为每个选项设置相同的功能权限。例如，如果你知道只有特定用户才有权管理所有音乐专辑文章，则可以将这些功能权限中的每一个都设置为 manage_music_collection。

你还可以设置的另一个功能权限是 do_not_allow，如果你不想允许访问特定任务。通常你不会使用它，但某些情况可能需要，例如将 edit_others_posts 设置为 do_not_allow，这样就没有用户可以编辑其他用户创建的文章。

## 附加现有分类法

如果你的文章类型可以使用现有分类法，你可以轻松在 register_post_type() 的 $args 数组中的 taxonomies 参数里设置这一点。例如，WordPress 有两个通用分类法，非常适合其他文章类型：category 和 post_tag。不过，你并不局限于 WordPress 创建的分类法。你的文章类型也可以使用其他插件和主题创建的分类法。

假设你想为你的音乐专辑文章类型添加文章标签。你可以按以下代码所示进行设置：

```php
<?php
'taxonomies' => array( 'post_tag' ),
?>
```

将此内容添加到 register_post_type() 的 $args 数组后，后台的“专辑”菜单项下方将添加一个新的“文章标签”子菜单项，如图 11-2 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_330_0.png)

图 11-2

## 使用自定义文章类型

现在你已经学习了如何创建自定义文章类型，接下来需要使用它们。它们的使用方式高度取决于你的自定义文章类型应提供什么功能，但获取此类型文章创建的内容几乎总是依赖 WordPress 的文章相关函数。

要查找获取文章信息的函数，可以查看 WordPress 安装目录中的以下两个文件之一：

- wp-includes/post.php — 文章函数和文章实用函数
- wp-includes/post-template.php — 用于显示文章内容的模板函数

每个函数在 WordPress 中都执行特定任务。通过学习和使用这些文件中的函数，你可以开始理解文章函数的工作原理。

通常，在网站前端显示文章是 WordPress 主题的工作。不过，并非所有自定义文章类型都需要以相同方式显示。这取决于自定义文章类型用于什么功能。要使用自定义文章类型，你需要学习一些通常被视为主题范畴的函数。

### 创建自定义文章类型循环

当你想要获取单篇或多篇文章的内容时，可以通过初始化一个新的 WP_Query 对象并遍历检索到的每篇文章，从数据库中查询这些文章。在此循环中，你将使用文章模板函数来输出单个文章对象的特定部分。

假设你想为你的音乐收藏插件创建一个按字母顺序排列的所有专辑标题列表，并附有指向各个专辑的链接。你正在创建所谓的“循环”（The Loop），在其中使用 PHP while 循环来遍历每篇文章。

以下代码展示了如何使用短代码显示 The Loop，用户可以将该短代码放置在支持短代码的区域中，例如页面编辑器（参见第 10 章，“短代码 API”）。用户只需在此区域放置 [music_albums]。你可以将以下代码添加到本章前面的“音乐收藏文章类型”插件中，以提供此功能。

```php
<?php
add_action( 'init', 'boj_music_album_register_shortcodes' );

function boj_music_album_register_shortcodes() {
    /* Register the [music_albums] shortcode. */
    add_shortcode( 'music_albums', 'boj_music_albums_shortcode' );
}

function boj_music_albums_shortcode() {
    /* Query albums from the database. */
    $loop = new WP_Query(
        array(
            'post_type' => 'music_album',
            'orderby' => 'title',
            'order' => 'ASC',
            'posts_per_page' => -1,
        )
    );

    /* Check if any albums were returned. */
    if ( $loop->have_posts() ) {
        /* Open an unordered list. */
        $output = '<ul class="music-collection">';

        /* Loop through the albums (The Loop). */
        while ( $loop->have_posts() ) {
            $loop->the_post();

            /* Display the album title. */
            $output .= '<li><a href="' . get_permalink() . '" >' .
                '</a></li>';
        }

        /* Close the unordered list. */
        $output .= '</ul>';
    } else {
        $output = '<p>No albums have been published.';
    }
    /* Return the music albums list. */
    return $output;
}
?>
```

代码片段 boj-post-type-loop.php

如果已发布任何新专辑，此自定义循环可以输出类似图 11-3 所示列表的项目列表。

前面代码中最重要的部分是传递给 WP_Query 的数组中的 post_type 参数。它必须设置为你的文章类型名称。在此示例中，你为此值使用了 music_album，因为它是你的文章类型名称。

你能以何种方式显示自定义文章类型的文章，唯一限制就是你的 PHP 开发技能。你可以使用 The Loop 按任意方式显示文章。你可以在小工具中显示它们（参见第 4 章），或像前面代码中那样创建一个短代码（参见第 10 章，“短代码 API”）。这完全取决于你希望插件做什么。

- 与 WordPress 一起放肆
- 爱上插件
- 热爱 WordPress
- 摇滚 WordPress
- WordPress 蓝调
- WordPress 乡村佬

图 11-3

## 检索自定义文章类型内容

WordPress 有几个用于检索文章内容的函数。本节重点介绍用于检索文章数据的最常用函数；不过，还有其他函数可用于获取关于文章的其他数据。你应始终在 The Loop 中使用这些函数，即你在上一节中创建的循环。通常，WordPress 主题使用这些函数在网站前端显示内容；不过，你的插件可能需要它们来显示文章。

### the_title

此函数显示文章的标题。只有当文章有标题时，它才会显示内容。例如，如果你的插件在 register_post_type() 的 supports 参数中未设置 title，则你不会使用此函数来显示标题。它接受三个参数。

```php
<?php
the_title( $before, $after, $echo );
?>
```

- $before — 在文章标题前显示的内容。默认值为空字符串。
- $after — 在文章标题后显示的内容。默认值为空字符串。
- $echo — 是将标题打印到屏幕上，还是将其返回以在 PHP 代码中使用。默认值为 true。

### the_content

此函数允许你显示用户在文章编辑器中撰写的内容。要显示任何内容，必须撰写文章内容。此外，需要将 editor 值添加到 register_post_type() 的 $args 的 supports 数组中，用户才能添加内容。如果未设置此项，你可能不需要此函数。

```php
<?php
the_content( $more_link_text, $stripteaser );
?>
```

- $more_link_text — 如果用户在文章编辑器中设置了 <!--more--> 快速标签，则显示“继续阅读”链接的文本。
- $stripteaser — 是否显示在使用 <!--more--> 快速标签之前撰写的内容。默认值为 false。

### the_excerpt

此函数显示文章内容的摘要。如果你的文章类型在 register_post_type() 的 $args 参数的 supports 参数中设置了 excerpt，则可以创建一个摘要框，供用户编写自定义摘要。如果未设置此项或用户未编写自定义摘要，则将从文章内容自动生成一个摘要。

```php
<?php
the_excerpt();
?>
```

### the_permalink

此函数显示指定文章的永久链接（URL）。它链接到文章的单独视图。你会将其用作 HTML 超链接中的 href 属性。

```php
<?php
the_permalink();
?>
```

## 检查文章类型是否存在

在某些场景中，你可能需要在运行特定代码之前检查文章类型是否存在。例如，你可能想在注册自己的 music_album 文章类型之前检查 music_album 文章类型是否存在。或者，你可能希望你的插件与其他插件的文章类型进行集成。

### post_type_exists

post_type_exists() 函数检查文章类型是否已在 WordPress 中注册。它接受单个参数 $post_type，该参数应为表示文章类型名称的字符串。如果文章类型存在，则返回 true；如果不存在，则返回 false。

