

## 如何创建和验证随机数

WordPress 使用两个不同的函数在表单中、作为隐藏字段或在 URL 中作为 GET 参数创建随机数。

要熟悉随机数，你可以编写一个有用的插件来增强 WordPress 原生标签管理功能。该插件识别未在任何文章中使用的文章标签，并允许你重命名或删除它们。将此插件命名为“未使用的标签”（Unused Tags），并使用前缀 boj_utags。

### 创建 URL 随机数

要创建并向 URL 添加随机数，就像之前删除文章的链接示例一样，使用函数 wp_nonce_url()，如下所示：

```php
<?php
$url = wp_nonce_url( $url, $action );
?>
```

第一个参数 $url 是你想在查询字符串中追加随机数的 URL 地址字符串。Unused Tags 插件中用于删除链接的链接形式为 http://example.com/wp-admin/edit.php?page=boj_utags&boj_action=deletes&id=6；在此 URL 中，请注意参数 boj_action 和标签 ID。

第二个参数 $action 是用于使随机数特定于一个操作和一个对象的字符串。你想用随机数保护的链接与操作“删除”和标签 ID 6 相关联，因此 $action 参数可以是 'boj_utags-delete_tag6'。

> 随机数操作可以是任何字符串，但为了使其对你的插件和一个对象上的一个操作（除了当前用户和 24 小时窗口）保持唯一，最好遵循 plugin-action_object 模型。

总而言之，在你的插件中，给定标签 ID $id，生成删除此标签的受随机数保护的 URL 的代码如下：

```php
<?php
$delete_url = add_query_arg( array( 'boj_action' => 'delete', 'id' => $id ) );
$nonce_url = wp_nonce_url( $delete_url, 'boj_utags-delete_tag' . $id );
?>
<a href="<?php echo $nonce_url; ?>">delete</a> this tag
```

要构建删除链接，你使用了方便的函数 add_query_arg()，它将数组参数中定义的查询参数添加到当前 URL。换句话说，它添加 ?boj_action=delete&id=6，或者如果当前 URL 已经有查询字符串，则添加 &boj_action=delete&id=6。

### 创建表单随机数

随机数也保护表单，使用函数 `wp_nonce_field()`。此函数需要一个字符串参数，即随机数操作 `plugin-action_object`。

给定文章标签的 `$name` 和 `$id`，允许重命名它的适当表单如下：

```html
<form action="" method="post">
    <?php wp_nonce_field( 'boj_utags-rename_tag', $id ); ?>
    <input type="hidden" name="boj_action" value="rename" />
    <input type="hidden" name="id" value="<?php echo $id; ?>" />
    <input type="text" name="name" value="<?php echo esc_attr($name); ?>" />
    <input type="submit" value="Rename" />
</form>
```

请注意，你在此处使用了名为 `esc_attr()` 的新函数：它用于确保，如果 `$name` 包含引号，则不会破坏显示和表单。你将在下一节关于数据清理的内容中了解所有相关知识。

### 验证随机数

向 URL 或表单添加随机数只是工作的第一部分：在另一端，执行预期操作的函数需要先验证随机数是否有效且与该操作相关联。

你使用的函数名为 `check_admin_referer()`：它对随机数进行身份验证，如果有效则静默不做任何操作，或者显示“您确定吗”错误屏幕并终止，如图 6-2 所示。此函数必须在任何输出发送到屏幕之前调用。

在你的插件中，诸如操作或标签 ID 等参数要么通过 GET（URL 查询字符串）传递，要么通过 POST（提交的表单）传递：与其检查两个数组 `$_GET` 和 `$_POST`，不如直接检查 `$_REQUEST` 以获取参数值。

检查随机数然后重命名或删除文章标签的完整代码块如下：

```php
<?php
if ( !current_user_can( 'manage_options' ) )
    wp_die( 'Insufficient privileges!' );

$id = $_REQUEST['id'];
$action = $_REQUEST['boj_action'];

check_admin_referer( 'boj_utags-'.$action.'_tag'.$id );

switch ( $action ) {
    case 'rename':
        $newtag = array( 'name' => $_POST['name'], 'slug' => $_POST['name'] );
        wp_update_term( $id, 'post_tag', $newtag );
        break;
    case 'delete':
        wp_delete_term( $id, 'post_tag' );
        break;
}
?>
```

请注意，你首先检查用户权限：随机数检查用户的意图，但你仍然需要验证他们的权限。

### 总结：完整的“未使用的标签”插件

要使插件完全可操作，你现在需要一个适当的插件标头、一个带有菜单新条目的完整管理页面，当然还有列出未使用标签的函数。

![](img/faa0d738571cb7845db4182d73d9a51c_145_0.png)

```php
<?php
/**
* Plugin Name: Unused Tags
* Plugin URI: http://example.com/
* Description: Find unused tags and rename or delete them
* Author: WROX
* Author URI: http://wrox.com
*/
// Add an entry for our option page to the Posts menu
add_action('admin_menu', 'boj_utags_add_page');
function boj_utags_add_page() {
    add_posts_page( 'Unused Tags', 'Unused Tags', 'manage_options',
        'boj_utags', 'boj_utags_option_page' );
}
// Catch any boj_utags parameter in query string
add_action( 'admin_init', 'boj_utags_do_action' );
// Proceed to requested boj_utags action if applicable
function boj_utags_do_action() {
    if ( !isset( $_REQUEST['boj_utags-action'] ) )
        return;
    if ( !current_user_can( 'manage_options' ) )
        wp_die( 'Insufficient privileges!' );
    $id = $_REQUEST['id'];
    $action = $_REQUEST['boj_action'];
    if ( $action == 'done' ) {
        add_action( 'admin_notices', 'boj_utags_message' );
        return;
    }
    check_admin_referer( 'boj_utags-' . $action . '_tag.' . $id );
    switch( $action ) {
        case 'rename':
            $newtag = array( 'name' => $_POST['name'], 'slug' => $_POST['name'] );
            wp_update_term( $id, 'post_tag', $newtag );
            break;
        case 'delete':
            wp_delete_term( $id, 'post_tag' );
            break;
    }

    wp_redirect( add_query_arg( array( 'boj_action' => 'done' ) ) );
}

// Admin notice
function boj_utags_message() {
    echo '<div class="updated"><p>Action completed</p></div>';
}

// Draw the tag management page
function boj_utags_option_page() {
    ?>
    <div class="wrap">
    <h2><?php screen_icon(); ?></h2>
    <h2>Unused Tags</h2>

    <?php

    if ( $tags = boj_utags_find_orphans() ) :

    echo '<p>You currently have ' . count( $tags ) . ' unused tags:</p>';
    echo '<ol>';

    foreach( $tags as $tag ) {
        $id = $tag->term_id;
        $name = esc_attr( $tag->name );

        $delete_url = add_query_arg( array( 'boj_action' => 'delete', 'id' => $id ) );
        $nonced_url = wp_nonce_url( $delete_url, 'boj_utags-delete_tag' . $id );
        ?>
        <li>
        <form action="" method="post">
        <?php wp_nonce_field( 'boj_utags-rename_tag', $id ); ?>
        <input type="hidden" name="boj_action" value="rename" />
        <input type="hidden" name="id" value="<?php echo $id; ?>" />
        <input type="text" name="name" value="<?php echo $name; ?>" />
        <input type="submit" value="Rename" /> or
        <a href="<?php echo $nonced_url; ?>">delete</a> this tag
        </form>
        </li>
        <?php
    }

    else: ?>
    <p>You have no unused tags.</p>
    <?php endif; ?>

    </ol>
    </div>
```

```php
<?php
}
// Find unused tags, return them in an array
function boj_utags_find_orphans() {
    global $wpdb;

    $sql = "SELECT terms.term_id, terms.name FROM {$wpdb->terms} terms
            INNER JOIN {$wpdb->term_taxonomy} taxo
            ON terms.term_id=taxo.term_id
            WHERE taxo.taxonomy = 'post_tag'
            AND taxo.count=0";

    return $wpdb->get_results( $sql );
}
?>
```

代码片段 plugin-unused-tags.php

复制或下载此插件，激活它，你可以在文章菜单下访问一个类似图 6-3 的新页面：

![](img/faa0d738571cb7845db4182d73d9a51c_147_0.png)

图 6-3

在此插件中发现更多良好实践：

- 1. 函数 `boj_utags_do_action()` 检查查询字符串或 POST 数据中是否存在 `boj_action` 参数，并挂钩到操作 `admin_init`。这样一来，插件仅在用户位于管理区域时才会实际执行操作。在查看公共部分（博客本身）时，不会触发任何事件。由于插件很简单，这里的收益微乎其微，但将此技术应用于复杂插件确实能加快执行速度。

