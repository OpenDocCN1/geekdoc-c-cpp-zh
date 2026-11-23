

```php
// date is valid
} else {
// date is invalid
}
?>
```

正则表达式是一种功能极其强大的工具，旨在匹配任何结构化模式。有关此主题的更多信息，请访问 http://php.net/pcre。

## 电子邮件字符串

电子邮件是一种模式文本字符串，在 WordPress 中易于验证或清理，这要归功于函数 is_email() 和 sanitize_email()：

```php
<?php
$email = 'wrox@example.com';
// Validate:
return is_email( $email );
// Sanitize:
return( sanitize_email( $email ) );
?>
```

函数 is_email() 如果有效则返回 false 或电子邮件地址。请参考以下示例：

```php
<?php
var_dump( is_email( 'wrox@example' ) );
// bool(false)
var_dump( is_email( 'wrox@example.com' ) );
// string(11) "wrox@example.com"
?>
```

要使用此函数，您需要将电子邮件与 is_email() 的结果进行严格比较：

```php
<?php
if ( is_email( $email ) == $email ) {
// email seems valid
} else {
// email is invalid
}
?>
```

请注意，在局域网环境和某些企业网络中，admin@localhost 或 webmaster@server 等可能功能正常的电子邮件地址可能不被视为有效。在这种情况下，您可以简单地检查 @ 字符的存在，或者如果可能，针对有效电子邮件地址的有限列表进行测试。

函数 `sanitize_email()` 根据输入的畸形程度，返回空字符串或清理后的电子邮件地址。请参考以下示例输出：

```php
<?php
var_dump( sanitize_email( 'oz@ozh' ) );
// string(0) ""

var_dump( sanitize_email( 'ozh@ozh.org' ) );
// string(0) ""

var_dump( sanitize_email( ' (ozh)@(ozh).org' ) );
// string(11) "ozh@ozh.org"

var_dump( sanitize_email( 'ozh@ozh.org' ) );
// string(11) "ozh@ozh.org"
?>
```

无论如何，您都应该将清理后的电子邮件与原始输入进行比较，如果不同，请要求用户确认其地址。

请注意，这些函数并不检查电子邮件是否为实际存在的地址，而仅检查模式是否正确：一个或多个允许的字符、一个 at 符号 @、更多字符、一个点号，以及用于顶级域的几个字符。像 kk@kk.kk 这样明显虚假的电子邮件地址也会通过测试。

> 测试电子邮件地址是否存在的唯一方法是向该地址发送一封邮件，并要求收件人通过完成某个操作（通常是点击包含唯一标识符的链接）来确认已收到。

## HTML（或 XML）

本节中的 HTML 可以是完整的 HTML 片段（例如博客文章上的评论），也可以是单个节点，即带有文本和属性的 HTML 元素。

### HTML 片段

HTML 片段可以在输入时使用 WordPress 函数 `force_balance_tags()` 进行清理，尽管这不能被视为 HTML 验证器，而更多是实现有效性的辅助函数。该函数查找嵌套不正确或缺少的闭合标记并修复标记：

```php
<?php
// 1. Fixing missing closing tags:

$html = '<p>Please close my <strong>tags!';
var_dump( force_balance_tags( $html ) );
// string(45) "<p>Please close my <strong>tags!</strong></p>"
// 2. Fixing incorrectly nested tags:
$html = '<p>Please <strong><em>fix!</strong></em> nesting!</p>';
var_dump( force_balance_tags( $html ) );
// string(52) "<p>Please <strong><em>fix!</em></strong> nesting!</p>"
?>
```

WordPress 自带一个名为 KSES（递归缩写：KSES Strips Evil Scripts）的脚本，用于处理和清理所有不受信任的 HTML，无论是在输入还是输出时。包装函数 wp_kses() 可对 HTML 片段进行高级过滤，例如使用自定义授权标记集。

您现在可以编写一个函数，除 <strong> 和 <a href="" title=""> 外剥离所有 HTML 标记。所有其他标记（<em>、<b> ...）或属性（class="", style="", ...）都需要移除。

首先，定义允许的标记和属性数组：

```php
<?php
$allowed = array(
 'strong' => array(),
 'a' => array(
 'href' => array(),
 'title' => array()
 )
 );
?>
```

您现在可以过滤和清理 HTML 片段了：

```php
<?php
$html = '<a href="#" class="external">site</a>
<b>bold?</b> <strong>bold!</strong>';
var_dump( wp_kses( $html, $allowed ) );
// string(58) "<a href="#">site</a> <b>bold?</b> <strong>bold!</strong>"
?>
```

请注意，此函数在移除您定义的标记和属性时是多么有选择性。例如，此函数用于过滤评论并仅启用最小通用 HTML 标记集。

请注意，WordPress 中的 KSES 库定义了默认的 HTML 标记和属性集，如文件 wp-includes/kses.php 开头所示。全局变量 $allowedtags 包含一组相当限制性的标记，通常是您希望在评论或用户输入中接受的标记。

使用函数 wp_kses_data() 并将要清理的 HTML 块作为单个参数传递，即可使用此默认列表：

```php
<?php
$html = '<a href="http://site.com">site</a>'
    . '<script src="script.js"></script>'
    . '<img src="image.png" />'
    . '<junk>random</junk>';
var_dump( wp_kses_data( $html ) );
// string(41) "<a href="http://site.com">site</a> random"
?>
```

### HTML 节点

节点是 HTML（或 XML）文档的一部分。它由三部分组成，如图 6-7 所示。

- 元素节点（span、h1、em... 或任何自定义 XML 元素）
- 属性节点（class、style、title、alt...）
- 文本节点（属性和元素之外的任何文本）

![](img/faa0d738571cb7845db4182d73d9a51c_160_0.png)

在输出时，您需要清理属性节点和文本节点，以确保它们有效且不会破坏显示。

请考虑以下代码块，并在继续阅读前尝试找出其弱点：

```html
<h1><?php echo $page_title; ?></h1>
<a href="#anchor" title="<?php echo $link_title; ?>">link</a>
```

与之前的示例 Bad Form 可被破坏的方式类似，这里的问题是文本节点 $page_title 和属性节点 $link_title 未针对显示进行清理，使用以下值时可能会产生意外且潜在可怕的结果：

```php
<?php
$page_title = 'break</h1><h1>The tag';
$link_title = '" onmouseover="alert(\'XSS\')';
?>
```

WordPress 包含两个专门用于清理 HTML 属性和文本节点、转义非法字符并在需要时转换为 HTML 实体的函数：esc_attr() 和 esc_html()。同样的代码块，现在万无一失，应如下所示：

```html
<h1><?php echo esc_html( $page_title ); ?></h1>
<a href="#anchor" title="<?php echo esc_attr( $link_title ); ?>">link</a>
```

在本地化环境中，函数 `esc_html()` 和 `esc_attr()` 有可以同时翻译和转义的变体（例如 `esc_html_e()`）。第 5 章“国际化”详细介绍了这些函数。

## URL

无论它们是作为 HTML 属性节点中的输出（`<a href="...">`）还是独立信息（例如表单中要求站点 URL 的字段），URL 都应使用 WordPress 函数 `esc_url()` 对输入和输出进行清理。该函数通过删除不可接受的字符并可选地过滤协议来检查和清理 URL。

对于输出，请按以下方式使用该函数：

```php
<?php
// dangerous URL
$url = 'javascript:alert("XSS");';
?>
<a href="<?php echo esc_url( $url ); ?>">"Link Text</a>
```

在此示例中，链接将带有空 `href` 属性安全显示。对于输入，传递一个参数（URL）或两个参数（URL 和允许协议数组）以在存储或返回前清理数据。

在以下示例中，查看各种 URL 如何被清理：

```php
<?php
$url1 = 'http://example.com/<script>alert( 'XSS' )</script>';
var_dump( esc_url( $url1 ) );
// string(54) "http://example.com/scriptalert( 'XSS' )/script"

$url2 = 'http://example.com/<lt;script&gt;alert( \'XSS\' )&lt;/script&gt;';
var_dump( esc_url( $url2 ) );
// string(90) "http://example.com/&lt;script&gt;alert( 'XSS' )&lt;/script&gt;"

$url3 = 'onmouseover=alert("\'XSS\'");';
var_dump( esc_url( $url3 ) );
// string(41) "http://onmouseover=alert( 'XSS' )"

$url4 = 'c:\\dir\\dir\\dir\\dir\\';
var_dump( esc_url( $url4 ) );
// string(0) ""

$url5 = 'http://ex\\amp\\le.co\\m/';
var_dump( esc_url( $url5 ) );
// string(19) "http://example.com/"
?>
```

如您所见，函数 `esc_url()` 的目的不是确保 URL 有效（例如，`http://onmouseover=alert( 'XSS' )` 看起来不像一个有效 URL），而是彻底清理它，以便在使用时无害。

