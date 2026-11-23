

```
// Append link to comment text
 return $text.'<p><admin: $1link</p>';
}
?>
```

代码片段 boj_deletecomment/plugin.php

函数 boj_idc_addjs_ifcomments() 不言自明。然而，在修改评论文本的函数 boj_idc_add_link() 中，你可以注意到 wp_nonce_url() 的使用（有关此函数的详细信息，请参阅第 6 章）。

添加到每条评论的链接具有类属性 boj_idc_link，并遵循以下位置模式：http://example.com/wp-admin/comment.php?action=trash&c=1&_wpnonce=551ea407bc1。单击时，此链接通过 Ajax 发布参数 c（评论 ID）和 nonce 值。

## 服务器端 Ajax 处理程序：安全检查和 XML 响应解析

服务器端 Ajax 处理程序将是以下函数：

![](img/faa0d738571cb7845db4182d73d9a51c_390_0.png)

```php
<?php
 // Ajax handler
 add_action( 'wp_ajax_boj_idc_ajax_delete', 'boj_idc_ajax_delete' );
 function boj_idc_ajax_delete() {
 $cid = absint( $_POST['cid'] );

 $response = new WP_Ajax_Response;

 if(
 current_user_can( 'moderate_comments' ) &&
 check_ajax_referer( 'boj_idc_delete-'.$cid, 'nonce', false ) &&
 wp_delete_comment( $cid )
 ) {
 // Request successful
 $response->add( array(
 'data' => 'success',
 'supplemental' => array(
 'cid' => $cid,
 'message' => 'this comment has been deleted'
 ),
 ),
 );
 } else {
 // Request failed
 $response->add( array(
 'data' => 'error',
 'supplemental' => array(
 'cid' => $cid,
 'message' => 'an error occurred'
 ),
 ),
 );
 }
 $response->send();
 exit();
 }
?>
```

代码片段 boj_deletecomment/plugin.php

首先，请注意安全措施，然后是新类的使用：WP_Ajax_Response。

## Ajax 安全：Nonces 和权限

与您在第 6 章中练习的类似，在执行此处的任何请求之前，您首先要验证用户的权限和意图。

函数 check_ajax_referer() 与 check_admin_referer() 类似，最多接受三个参数：

- 1. $action — 一个字符串，对应于用于计算 nonce 字符串的唯一操作，此处为 'boj_idc_delete-' . $comment_id。
- 2. $query_arg — 传递给 Ajax 请求并包含 nonce 字符串的参数名称。如果省略此参数，函数将在 $_REQUEST 中查找 _ajax_nonce 或 _wpnonce。在此示例中，您正在参数 nonce 中查找 nonce 字符串。
- 3. $die — 一个布尔值，默认值为 true，告诉 WordPress 带有消息 -1 终止，客户端 JavaScript 可将其解释为失败。在此插件中，您自行处理错误检查；因此，传递的值为 false。

## WP_Ajax_Response 类

请注意函数 boj_idc_ajax_delete() 如何使用此新类的实例：

```php
<?php
// New class instance
$response = new WP_Ajax_Response;

// Add data to the response
$response->add( array(
    'data' => 'success',
    'supplemental' => array(
        'cid' => $cid,
        'message' => 'this comment has been deleted'
    ),
) );

// Output the response
$response->send();
?>
```

此类的目的是输出格式良好的 XML 响应，以便 jQuery 可以轻松解析。其方法 add() 将参数追加到 XML 响应中。它期望元素 data 中为字符串，并将任意数组传递给 supplemental。例如，您在此可以轻松地将翻译后的字符串返回到前端的静态 JavaScript。

其方法 send() 将数据作为 XML 文档打印，然后终止以防止进一步输出。例如，前面代码片段的结果将是以下 XML：

```xml
<?xml version="1.0" standalone="yes"?>
<wp_ajax>
<response action="boj_idc_ajax_delete_0">
<object id="0" position="1">
<response_data>success</response_data>
<supplemental>
<cid>12</cid>
<message>this comment has been deleted</message>
</supplemental>
</object>
</response>
</wp_ajax>
```

现在编写客户端 JavaScript，以查看您将如何解析此 XML 响应。

## 客户端 XML 响应解析

脚本如下：

![](img/faa0d738571cb7845db4182d73d9a51c_392_0.png)

```javascript
jQuery(document).ready(function($) {
$('.boj_idc_link').click(function(){
var link = this;
// get comment id and nonce
var href = $(link).attr( 'href' );
var id = href.replace(/^.*c=(\d+).*$/, '$1');
var nonce = href.replace(/^.*_wpnonce=([a-z0-9]+).*$/, '$1');
var data = {
action: 'boj_idc_ajax_delete',
cid: id,
nonce: nonce
}
$.post(boj_idc_ajaxurl, data, function(data){
var status = $(data).find('response_data').text();
var message = $(data).find('supplemental message').text();
if( status == 'success' ) {
$(link).parent().after( '<p><b>'+message+'</b></p>' ).remove();
} else {
alert( message );
}
});
return false;
});
});
```

与前一个插件一样，此函数修改点击行为并解析链接的 href 属性，以获取随后在 Ajax 请求中发布的评论 ID 和 nonce 值。

Ajax 函数的回调显示了使用 jQuery 解析 XML 响应是多么容易，使用 $.find() 可以在文档树中查找元素，就像您在 HTML 页面中选择元素一样。

## 调试 Ajax

编写 PHP 代码时，您会立即注意到代码是否有错误：服务器会以粗体打印错误，您可以使用 var_dump() 等函数来检查变量或对象包含的内容。Ajax 的困难在于一切都在后台发生，因此如果脚本在客户端或服务器端失败，诊断可能更加困难。

浏览器 Firefox 有一个名为 Firebug 的宝贵且免费的插件，可用于检查 Ajax 请求，证明必不可少。例如，您可以检查传递的参数和 XML 响应，如图 12-7 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_393_0.png)

您可以从 http://getfirebug.com/ 下载适用于 Firefox 的 Firebug。浏览器 Chrome 具有内置的检查工具，提供相同类型的功能。

Firefox 配合 Firebug 和 Chrome 还可以让您轻松检查 JavaScript 变量、数组或对象，就像您在 PHP 中使用 var_dump() 一样，使用函数 console.log()：

```javascript
if ( typeof(console) == 'object' ) {
    console.log( 'script loaded' );
    console.log( an_array, an_object, some_string );
}
```

## 摘要

如果您要从本章中记住一件事，那应该是：在向 WordPress 页面添加 JavaScript 时，应始终使用适当的 wp_enqueue_script() 调用来定位您需要脚本的位置。

本章还应该向您展示的另一件事是，向 WordPress 添加 Ajax 相当容易，这要归功于专用操作 wp_ajax_ 和 wp_ajax_nopriv_。此处唯一的困难将是掌握 JavaScript 和出色的 jQuery 库。

## 13

## Cron

## 本章内容

- 了解 cron
- 管理计划和单次事件
- 取消计划的 cron 事件
- 查看所有计划的 cron 作业
- 在 cron 中创建自定义间隔
- 创建实际用例

按计划执行某些函数是 WordPress API 的关键功能。在本章中，您将学习如何在 cron 中安排事件、取消安排事件以及设置自定义 cron 计划间隔。您还将使用 cron 创建更高级、实用的示例插件。

## 什么是 cron？

Cron 是 WordPress 处理计划事件的方式。术语 cron 来源于 UNIX 中的基于时间的作业调度程序。WordPress 将 cron 用于各种核心功能。这些计划作业包括检查 WordPress 新版本、检查插件和主题更新以及发布计划文章。

## 如何执行 cron？

关于 WordPress 中 cron 的一个常见误解是 cron 始终在运行，寻找要执行的任务。这实际上并不正确。当您的网站上的前端或管理页面加载时，会运行 cron。每次请求页面时，WordPress 都会检查是否有要运行的 cron 作业。无论来自访问者还是搜索引擎机器人，对您网站的任何访问都可以触发 cron。

