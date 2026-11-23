

描述：允许在管理区域中选择英语或西班牙语
作者：WROX
作者 URI：http://wrox.com
/*

```
// Return user's locale
function boj_adminlang_set_user_locale() {
    $user = wp_get_current_user();
    $userid = $user->ID;
    $locale = get_user_meta( $userid, 'boj_adminlang_lang', true );
    return $locale;
}

// Trigger this function every time WP checks the locale value
add_filter( 'locale', 'boj_adminlang_set_user_locale' );

// Add and fill an extra input field to user's profile
function boj_adminlang_display_field( $user ) {
    $userid = $user->ID;
    $lang = get_user_meta( $userid, 'boj_adminlang_lang', true );
    ?>

    <tr>
    <th scope="row">Language</th>
    <td>
    <select name="boj_adminlang_lang">
    <option value=""
    <?php selected( '', $lang ); ?>English</option>
    <option value="es_ES"
    <?php selected( 'es_ES', $lang ); ?>Spanish</option>
    </select>
    </td>
    </tr>
    <?php
}

add_action( 'personal_options', 'boj_adminlang_display_field' );

// Monitor form submits and update user's setting if applicable
function boj_adminlang_update_field( $userid ) {
    if( isset( $_POST['boj_adminlang_lang'] ) ) {
    $lang = $_POST['boj_adminlang_lang'] == 'es_ES' ? 'es_ES' : '';
    update_user_meta( $userid, 'boj_adminlang_lang', $lang );
    }
}

add_action( 'personal_options_update', 'boj_adminlang_update_field' );
?>
```

现在激活插件，选择西班牙语选项……¡olé！，你的博客现在会说西班牙语了，如图 7-7 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_211_0.png)

图 7-7

> 要使此插件正常工作，WordPress 安装需要包含可从 http://es.wordpress.org/ 获取的西班牙语翻译文件。将 es_ES 文件放在 wp-content/languages 目录中（您可能需要先创建该目录）。

## 每用户设置：最佳实践

如果要让插件存储每用户设置，请确保它包含以下属性：

- 在 WordPress 中视觉上集成良好
- 实现明智

视觉集成——因为您要向个人资料页面添加内容，此类内容必须与原始 WordPress 界面的外观和感觉相匹配。使用适当的 HTML 和类，如插件示例所示。比以往任何时候都更需要，您的插件设置看起来会像核心设置，因为您不会创建额外的管理页面，因此请务必使其完美集成。

明智的实现——有时，拥有一个独立的插件选项页面，或向 WordPress 设置页面添加一些选项（使用全局设置而非每用户设置）更有意义。大多数 WordPress 博客都是单用户博客，用户可能不会前往个人资料页面查看新设置。

## 在自定义表中存储数据

在本章中，您迄今已学习如何存储和管理标准选项、过期选项和用户元数据。WordPress 自带若干数据库表，在大多数情况下，您想要存储的任何内容都可以完美地适配这些表。不过，仍可能存在需要创建自定义表以保存和获取数据的情况。

### 数据类型

您可以存储以下两种类型的记录：

- 设置信息
- 收集的数据

设置信息通常是插件选项：用户首次安装插件时会配置并保存一些设置；未来可能会修改这些设置，但记录数量不会增长。这通常是需要存储在选项表中的内容。

收集的数据是用户继续使用您的博客时添加的信息。此数据可能与帖子、评论或任何 WordPress 组件相关。随时间扩展的数据可能适合存储在自定义表中。

### WordPress 的标准表

WordPress 安装 11 个表，特别是更有可能存储大量自定义数据的表；默认名称如下：

- `wp_posts` — 站点的内容
- `wp_postmeta` — 帖子元数据
- `wp_commentmeta` — 评论元数据
- `wp_usermeta` — 用户元数据
- `wp_options` — 选项

这些表不仅可以存储您需要存储的几乎所有内容，而且都带有用于保存和获取数据的便捷 API 函数。尝试将您想要存储的信息与元数据表关联起来。

有时您需要跳出常规思维，才能意识到某个特定表完全适合存储您的数据。例如，考虑存储自定义菜单的 `wp_posts` 表，起初您可能不会将其视为一种特定的文章类型。

这一点无论如何强调都不为过：在 99% 的情况下，这些表就足够了，大多数时候您都会将数据存储在选项表中。

### 创建自定义表

想象一个统计插件，它可以存储博客中每位访客的 IP 地址和时间戳。该插件需要一个包含三个字段的自定义表，如表 7-2 所示。

### 表 7-2：数据集结构和类型

| HIT_ID | HIT_IP | HIT_DATE |
| :--- | :--- | :--- |
| int(11) NOT NULL AUTO_INCREMENT | varchar(100) NOT NULL | datetime |

创建此类表结构的 SQL 语句如下：

```
CREATE TABLE `wp_hits` (
 `hit_id` INT( 11 ) NOT NULL AUTO_INCREMENT ,
 `hit_ip` VARCHAR( 100 ) NOT NULL ,
 `hit_date` DATETIME
);
```

您现在可以使用一个强大的内置 WordPress 工具：函数 `dbDelta()`。此函数默认未加载，因此您需要在插件中手动包含它。现在创建您的自定义表：

```
<?php
$tablename = $wpdb->prefix . 'hits';
$sql = "CREATE TABLE `$tablename` (
 `hit_id` INT( 11 ) NOT NULL AUTO_INCREMENT ,
 `hit_ip` VARCHAR( 100 ) NOT NULL ,
 `hit_date` DATETIME
);";
require_once( ABSPATH . 'wp-admin/includes/upgrade.php' );
dbDelta($sql);
?>
```

您刚刚完成了以下操作：

1. 获取数据库表前缀，并使用它为自定义表命名。
2. 定义一条 SQL 语句，每个字段占一行。
3. 包含定义函数 `dbDelta()` 的文件。
4. 运行此函数。

在 wp-config.php 中，WordPress 站点所有者可以定义自定义数据库表前缀，默认值为 `wp_`。创建自定义表时，不要硬编码其全名，而应始终使用 `$wpdb->prefix`。

### 检查表是否已存在

在创建表之前，您可能需要先检查其是否存在。为此，请将 SQL 命令 SHOW TABLE 的结果与实际表名进行比较：

```
<?php
$tablename = $wpdb->prefix . 'hits';
if ( $wpdb->get_var( "SHOW TABLES LIKE '$tablename'" ) != $tablename ) {
    // table does not exist!
}
?>
```

函数 dbDelta() 在尝试创建或更新表之前包含表存在性检查。自行执行此操作有时很有意义，例如用于确定您的插件是否需要包含一个原本不需要的、包含升级函数的文件。

### 更新自定义表的结构

函数 dbDelta() 的强大之处在于它能够使用与创建表相同的语法来更新表：如果找到表，它会检查当前表结构，将其与所需的表结构进行比较，并根据需要添加或修改表。

这可以使您的代码更易于维护：安装和升级函数实际上共享这一个函数调用。

回到您的统计插件：您现在可以添加第四个字段来存储已访问的 WordPress 帖子 ID。您还可以通过在第一个字段 hit_id 上设置主键来改进表结构。

以下是完整的创建和升级函数：

```
<?php
// Create / Update the custom table
function boj_hits_create_table() {
    global $wpdb;

    $tablename = $wpdb->prefix . 'hits';

    $sql = "CREATE TABLE `$tablename` (
        `hit_id` int(11) NOT NULL AUTO_INCREMENT,
        `hit_ip` varchar(100) NOT NULL,
        `hit_date` datetime NOT NULL,
        `post_id` int(11) NOT NULL,
        PRIMARY KEY (`hit_id`)
        );";

    require_once( ABSPATH . 'wp-admin/includes/upgrade.php' );
    dbDelta( $sql );
}
?>
```

