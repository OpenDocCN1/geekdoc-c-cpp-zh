

/** Append the author box to the content. */
$content = $content . $author_box;

/** Return the content. */
return $content;
}
?>

代码片段 boj-error-plugin.php

此插件存在多个问题。由于您在 WordPress 安装中启用了调试，您可能正在查看带有三条调试消息的屏幕，如图 16-2 所示。实际上存在四个问题，但其中一个问题未被揭示，因为其余代码糟糕到根本没有机会执行。

![](img/faa0d738571cb7845db4182d73d9a51c_490_0.png)

图 16-2

此代码中最大的问题是这一行。

```
if ( 'post' == $post->post_type ) {
```

它试图检查是否正在查看 post 类型的文章。第一个问题是“未定义变量”问题。$post 变量在任何地方都未定义。由于它未定义，它肯定不是对象。在这种情况下，您会收到 Trying to Get Property of Nonobject 错误。前两个问题都可以通过获取全局 $post 变量来修复，方法是在前一行之前添加一行。

```
global $post;
```

修复这些问题后，查看博客文章时第三条调试消息会消失，但对于页面等其他 post 类型会重新出现。此消息由插件的下一行引起，导致 Undefined Variable 通知。

```
$content = $content . $author_box;
```

此行的问题在于 $author_box 变量并非总是已设置。此通知是您最常遇到的问题之一，也是最容易修复的问题之一。良好的做法是要么在函数早期显式设置变量，要么在尝试在代码其他部分使用它们之前检查它们是否已设置。在此示例中，您使用 PHP isset() 函数检查 $author_box 变量是否已设置，然后再将其追加到 $content 变量。

```php
if ( isset( $author_box ) ) {
    $content = $content . $author_box;
}
```

修复前三个问题后，您会注意到第四个问题出现。调试消息会告知您使用了已弃用的函数：get_the_author_description()。该消息还告诉您，它已被 get_the_author_meta( 'description' ) 取代。此调试消息由插件的这一行引起：

```php
$author_box .= '<p>' . get_the_author_description() . '</p>';
```

同样，这是一个简单的更改。您只需用新函数替换已弃用的函数。您的新代码如下所示。

```php
$author_box .= '<p>' . get_the_author_meta( 'description' ) . '</p>';
```

做这些小更改可以完全清除插件中的调试消息。它还可以使插件的预期功能正常工作。完成每个更改后，您的代码如下所示的插件所示。

![](img/faa0d738571cb7845db4182d73d9a51c_491_0.png)

```php
<?php
/*
Plugin Name: Error Plugin Fixed
Plugin URI: http://example.com
Description: Errors fixed in the "Error Plugin."
Version: 0.1
Author: WROX
Author URI: http://wrox.com
*/
/* Filter 'the_content'. */
add_filter( 'the_content', 'boj_error_plugin_author_box' );
/* Appends an author box to the end of posts. */
function boj_error_plugin_author_box( $content ) {
    global $post;
    /* If viewing a post with the 'post' post type. */
    if ( 'post' == $post->post_type ) {
        /* Open the author box div>. */
        $author_box = '<div class="author-box">';
        /* Display the author name. */
        $author_box .= '<h3>' . get_the_author_meta( 'display_name' ) . '</h3>';
        /* Display the author description. */
        $author_box .= '<p>' . get_the_author_meta( 'description' ) . '</p>';
        /* Close the author box. */
        $author_box .= '</div>';
    }
}

/* Append the author box to the content. */
if ( isset( $author_box ) )
    $content .= $content . $author_box;

/* Return the content. */
return $content;
}
?>
```

代码片段 boj-error-plugin-fixed.php

## 错误日志记录

WordPress 为调试您的网站提供了另一个有用的工具：错误日志记录。此功能是先前描述的调试过程的扩展。它会创建一个错误日志文件，用于跟踪 WordPress 安装中发生的问题。

此功能对于调试插件问题很有用，因为它将每个错误记录到特定文件中，使您可以一次轻松阅读所有问题。不过，更重要的是，这对于实时网站很有用。通常，您不会在实时网站上显示调试消息，但您可能希望将它们保存在对网站访问者隐藏的文件中。

### 启用日志记录

启用错误日志记录后，您可以轻松跟踪网站上的所有调试消息。这可以为您提供确切的调试消息以及错误发生的日期/时间。默认情况下，错误日志消息会保存在 WordPress 安装的 wp-content 目录中的 debug.log 文件里。

要启用错误日志记录，您需要编辑 WordPress 安装的 wp-config.php 文件，就像在调试部分所做的那样。您在该部分中打开了 wp_debug 模式。现在，您需要通过向文件添加以下代码来打开 wp_debug_log。

```
define( 'WP_DEBUG_LOG', true );
```

您的 wp-config.php 文件中的调试部分现在如下所示：

```
define( 'WP_DEBUG', true );
define( 'WP_DEBUG_LOG', true );
```

这两行代码的作用是告诉 WordPress 您要启用调试，并且调试消息也应保存在错误日志文件中。

您还可以选择禁用网站上调试消息的显示，仅将其保存在调试文件中。如果您希望在实时网站（而非开发安装）上跟踪调试消息，此技术很有用。要执行此操作，您需要向 wp-config.php 文件添加两行新代码。

```
define( 'WP_DEBUG_DISPLAY', false );
ini_set( 'display_errors', 0 );
```

### 设置日志文件位置

启用错误日志记录后，WordPress 会在 wp-content 文件夹中创建一个 debug.log 错误文件。在大多数情况下，此位置和文件名都可以正常工作。但是，如果您想将其更改为其他内容，可以选择这样做。

启用错误日志记录后，您可以选择添加以下行来更改路径和文件名。

```
ini_set( 'error_log', '/example/example.com/wp-content/logs/debug.log' );
```

这告诉 WordPress 您希望调试日志位于 logs 文件夹中。需要注意的是，此处需要使用正确的目录路径，而不是 URI 路径。

### 了解日志文件

启用错误日志记录后创建的 debug.log 文件可以使用任何基本文本编辑器读取，因此您不应该在打开它并读取其内容时遇到任何问题。

在“调试”部分，您创建了一个错误插件。您还学习了如何纠正屏幕上显示的调试消息。错误日志文件是查看这些调试消息的另一种方式，日志文件中保存的消息将与您在屏幕上看到的非常相似。以下是您首次使用创建的错误插件时会生成的日志文件视图。

```
[27-Oct-2010 16:07:37] PHP Notice: Undefined variable: post in C:\xamppite\htdocs\wp-content\plugins\boj-error-plugin.php on line 18

[27-Oct-2010 16:07:37] PHP Notice: Trying to get property of non-object in C:\xamppite\htdocs\wp-content\plugins\boj-error-plugin.php on line 18

[27-Oct-2010 16:07:37] PHP Notice: Undefined variable: author_box in C:\xamppite\htdocs\wp-content\plugins\boj-error-plugin.php on line 34
```

如您所见，每条消息在文件中创建一行新内容（或条目）。该消息与您在“调试”部分查看的几乎相同。唯一的例外是，您拥有问题发生的确切时间和日期。

阅读完错误日志消息后，您需要重新访问“调试”部分来处理这些问题。关于错误日志的一点是，在网站上修复问题后，消息不会从文件中清除。在清除问题时，请注意时间戳，以免您查找已经修复的问题。

## 缓存

缓存是一种为以后使用而存储数据的方法。人们使用多种不同类型的缓存和不同的方法来缓存其网站上的数据。您通常会保存生成成本高昂的数据，以便在需要时可以快速加载。这是一种优化页面加载时间的方法。

