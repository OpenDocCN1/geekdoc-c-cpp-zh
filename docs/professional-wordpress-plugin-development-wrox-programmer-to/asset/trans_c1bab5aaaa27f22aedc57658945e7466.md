

} else {
    $content = 'this book';
}
}
return '<a href="http://www.amazon.com/dp/$asin">$Content</a>';
}
?>

Code snippet plugin_boj_sc3.php

### 刚刚发生了什么？

- 你已使用标签 `[amazon]` 注册了另一个短代码。
- 你的回调函数 `boj_sc3_amazon()` 现在期望两个可选参数：一个属性 => 值对的数组，以及一个位于开始和结束短代码之间的文本字符串。
- 回调函数可以处理缺少 ASIN 属性（Amazon 标准识别号）和/或书名的所有组合：`[amazon]`、`[amazon asin="123*"]` 和 `[amazon]awesome book[/amazon]` 均可完美工作。
- 你的短代码可以返回任意内容，因此请记住应用你在第 6 章“插件安全”中学到的技术：将 ASIN 过滤为仅包含数字，并确保书名可以安全显示，且不会破坏其所在的 `<a>` 标签。

## 总结：add_shortcode() 和回调函数

当你注册一个新短代码时，这两个参数定义了方括号标签模式和回调函数：

```php
<?php
add_shortcode( 'boj', 'boj_my_shortcode' );
?>
```

回调函数接收两个参数，如果省略则为空：一个属性 => 值对的数组，以及一个位于开始和结束短代码之间的内容字符串。与 HTML 一样，属性不区分大小写。

你可以像其他 PHP 函数一样定义默认值，并且函数最终必须返回某个内容。

```php
<?php
function boj_my_shortcode( $attr = array( 'var' => 'val' ), $content = 'book' ) {
    // $attr is an associate array
    // $content is a string
    return $something;
}
?>
```

短代码属性不区分大小写，可以有任意值或没有值，并支持带引号或不带引号。以下示例显示回调函数中数组 `$attr` 的值，具体取决于短代码的使用方式：

- [boj] : $attr 将是一个空字符串。
- [boj hello] : $attr 将是 array ( 'hello' )。
- [boj name=ozh skillz='1337' MAP='q3dm6'] : $attr 将是 array ( 'name' => 'ozh', 'skillz' => '1337', 'map' => 'q3dm6' )。

## 短代码技巧

短代码是用复杂且动态的内容丰富文章内容的绝佳方式。为了保证最佳的最终用户体验，作为插件作者，你应牢记两个原则：

- 使事物简单且防傻。
- 请记住它是动态的。

### 为用户着想，保持简单

作为插件用户，为自己的博客添加新功能并被允许编写一个可以显示更复杂内容的简单短代码，这很棒。但要记住短代码参数语法很麻烦：你最终会觉得自己必须学习一种新的标记语言。

回到带有 [amazon] 短代码的插件：你现在可以编写一个配套插件，添加 [amazonimage] 短代码以显示 Amazon 的产品图片。你可以指定 ASIN 编号、图片类型（书籍或 CD 封面）及其大小。

功能正常时，该插件允许诸如 [amazonimage asin='123456' type='CD' imagesize='small'] 之类的短代码。

当用户安装此插件很长时间后，他们可能会忘记属性名称和语法。是 [amazonimage] 还是 [amazoning]？至于属性，是 isbn 还是 asin？imagesize='large' 还是 'big'？type='CD' 还是 type='disc'？

提供大量选项很不错，但你不希望用户不得不查阅插件文档并获得糟糕的体验。相反，要使事物简单且防傻，以便用户能直觉地使用你的插件。

现在来看插件：

```php
<?php
/*
Plugin Name: Shortcode Example 4
Plugin URI: http://example.com/
Description: Replace [amazonimage] with images from Amazon
Version: 1.0
Author: Ozh
Author URI: http://wrox.com/
*/

// Register two shortcodes [amazonimage] and [amazoning]
add_shortcode( 'amazonimage', 'boj_sc4_amazonimage' );
add_shortcode( 'amazoning', 'boj_sc4_amazonimage' );

// Callback function for the shortcode
function boj_sc4_amazonimage( $attr, $content ) {

    // Get ASIN or set default
    $possible = array( 'asin', 'isbn', );
    $asin = boj_sc4_find( $possible, $attr, '0470560541' );

    // Get affiliate ID or set default
    $possible = array( 'aff', 'affiliate' );
    $aff = boj_sc4_find( $possible, $attr, 'aff_id' );

    // Get image size if specified
    $possible = array( 'size', 'image', 'imagesize' );
    $size = boj_sc4_find( $possible, $attr, '' );

    // Get type if specified
    if( isset( $attr['type'] ) ) {
        $type = strtolower( $attr['type'] );
        $type = ( $type == 'cd' || $type == 'disc' ) ? 'cd' : '';
    }

    // Now build the Amazon image URL
    $img = 'http://images.amazon.com/images/P/';
    $img .= $asin;

    // Image option: size
    if( $size ) {
        switch( $size ) {
            case 'small':
                $size = '_AA100';
                break;
            case 'large':
                $size = '_SCLZZZZZZZ';
                break;
            default:
                $size = '_AA175';
                break;
        }
    }
}

// Image option: type
if( $type == 'cd' ) {
    $type = '_PF';
}

// Append options to image URL, if any
if( $type || $size ) {
    $img = '.01.' . $type . $size;
}

// Finish building the image URL
$img = '.jpg';

// Now return the image
return '<a href="http://www.amazon.com/dp/$asin"><img src="$img" /></a>';
}

// Helper function:
// Search $find_keys in array $in_array, return $default if not found
function boj_sc4_find( $find_keys, $in_array, $default ) {
    foreach( $find_keys as $key ) {
        if( isset( $in_array[$key] ) )
            return $in_array[$key];
    }

    return $default;
}
?>
```

你首先会注意到，你使用相同的回调函数注册了两个短代码：这样，用户可以使用 [amazonimage] 或 [amazoning]。

然后看看插件如何将多个属性视为同义词：使用名为 boj_sc4_find() 的辅助函数，主回调函数检查 $attr['asin'] 或 $attr['isbn'] 的值，如果省略，则设置默认值。

作为非 WordPress 信息，还值得一提的是，这个插件有趣的部分在于利用 Amazon 构建图片 URL 的方式。基础 URL 是 http://images.amazon.com/images/P/，你在其后追加以下内容：

- > ASIN 编号，例如 'B0020E8MN4'。
- > 如果要添加选项，请追加 '.01'。
- > 这里使用的第一个可能选项是大小：例如，追加 '_AA100' 表示 100 像素宽，或追加 '_SL2ZZZZZZ' 表示大图片。
- > 另一个使用的可能选项是在封面下方添加 CD 图片：将 '_PF' 追加到图片 URL。
- > 最后，使图片 URL 以 '.jpg' 结尾。

激活插件，撰写一篇包含“Currently listening to [amazonimage asin= “B00008WT5E” type=”cd” size=”small”]”的文章，查看结果，它应该如图 10-2 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_301_0.png)

图 10-2

## 请记住动态性

短代码输出是动态生成的：每次 WordPress 显示页面（单篇文章、归档页）时，都会解析文章内容，并用回调函数返回的结果替换短代码。

迄今为止你在本章中编写的此类替换速度极快，注册新短代码时无需担心 WordPress 的性能问题。

但是，如果你的短代码要么从数据库获取信息，要么从远程网站获取信息，性能将变得至关重要：

- 在第一种情况下，你的代码会发出额外的 SQL 查询，这可能会妨碍慢速网络主机的性能。
- 在第二种情况下，你的短代码会执行外部 HTTP 请求，这可能会减慢整个页面渲染速度，而 WordPress 正在等待远程服务器响应以进行解析。

在这种情况下，你应该考虑缓存短代码的结果，例如在文章元数据中。在下一个插件中，你将实现这种缓存技术。

