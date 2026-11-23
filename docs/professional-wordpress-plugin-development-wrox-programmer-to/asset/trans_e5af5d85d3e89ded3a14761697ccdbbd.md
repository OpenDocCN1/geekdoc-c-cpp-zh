
- $user_id — 要获取其元数据的用户 ID。
- $meta_key — 要更新元数据值的元数据键。
- $meta_value — 元数据键的新值。
- $prev_value — 要覆盖的先前元数据值。如果未设置此项，所有元数据值都将被单个新的 $meta_value 参数覆盖。

假设你想将用户的某本喜爱图书 *WordPress Dev Champ* 更改为新图书 *WordPress Design Champ*。你需要将 `$meta_value` 参数设置为新图书名称，并将 `$prev_value` 参数设置为旧图书名称。

```php
<?php
update_user_meta(
    100,
    'favorite_books',
    'WordPress Design Champ',
    'WordPress Dev Champ'
);
?>
```

如果你想用单本书覆盖所有喜爱图书，可以传递 `$meta_value` 参数并将 `$prev_value` 参数留空。

```php
<?php
update_user_meta( 100, 'favorite_books', 'WordPress Design Champ' );
?>
```

## delete_user_meta

`delete_user_meta()` 函数允许你删除给定元数据键的所有元数据值和元数据键，或单个元数据值。

```php
<?php
delete_user_meta( $user_id, $meta_key, $meta_value = '' );
?>
```

- $user_id — 要为其删除元数据的用户 ID。
- $meta_key — 要删除的元数据键，或要删除其元数据值的键。
- $meta_value — 要删除的特定元数据值。如果留空，将为用户删除所有元数据值和元数据键。

如果你想从用户的喜爱图书列表中删除单本书，你需要将 `$meta_value` 参数设置为图书名称。使用以下代码，你将从用户的喜爱图书中删除 *WordPress Lazy Coder* 图书。

```php
<?php
delete_user_meta( 100, 'favorite_books', 'WordPress Lazy Coder' );
?>
```

如果你想删除用户的所有喜爱图书，请将 $meta_value 参数留空。

```php
<?php
delete_user_meta( 100, 'favorite_books' );
?>
```

## user_contactmethods

user_contactmethods 是一个钩子（第 3 章，“钩子”），而不是本章重点介绍的函数。它很重要，因为它是为替代联系方式（如 Twitter 用户名、Facebook 个人资料或电话号码）添加用户元数据的快速方法。

它允许你通过几行代码在用户编辑屏幕上创建额外字段。默认情况下，WordPress 添加五种方法。最后三种是本章节中介绍的元数据：

- 电子邮件
- 网站
- AIM
- Yahoo IM
- Jabber/Google Talk

user_contactmethods 过滤器钩子返回一个包含元数据键及其标签的数组。要添加新元数据键，你需要向数组中添加新值，如下一段代码所示。

![](img/faa0d738571cb7845db4182d73d9a51c_237_0.png)

```php
<?php
/*
Plugin Name: User Contact Methods
Plugin URI: http://example.com
Description: Additional user contact methods.
Author: WROX
Author URI: http://wrox.com
*/
```

```php
/** Add a filter to the hook. */
add_filter( 'user_contactmethods', 'bobj_user_contactmethods' );
```

```php
/** Function for adding new contact methods. */
function bobj_user_contactmethods( $user_contactmethods ) {
```

```php
/** Add the Twitter contact method. */
$user_contactmethods['twitter'] = 'Twitter Username';
```

```php
/** Add the phone number contact method. */
$user_contactmethods['phone'] = 'Phone Number';

/* Return the array with the new values added. */
return $user_contactmethods;
}
?>
```

这会将额外字段添加到用户个人资料屏幕的联系信息部分，如图 8-1 所示。

| 联系信息 | |
|---|---|
| 电子邮件（必填） | example@example.com |
| 网站 | http://example.com |
| AIM | example |
| Yahoo IM | example |
| Jabber / Google Talk | example |
| Twitter 用户名 | example |
| 电话号码 | 555-555-5555 |

图 8-1

WordPress 在后台处理添加、更新和删除元数据的所有繁重工作。要检索这些值，请使用本节前面介绍的 get_user_meta() 函数。

## 使用用户元数据创建插件

既然你已经学习了如何操作用户元数据，是时候将这些知识用于实际测试了。在许多情况下，插件可能需要的自定义用户元数据需要由用户从用户个人资料页面设置。

你将构建一个插件，在 WordPress 后台的用户编辑屏幕上添加一个额外部分。该表单将包含网站博客文章的下拉选择框。用户可以从中选择一篇作为他们喜爱的文章。

第一步是在插件目录中创建一个名为 boj-user-favorite-post.php 的新文件。然后，你需要创建插件标头并将表单添加到用户编辑页面。

```php
<?php
/*
Plugin Name: User Favorite Post
Plugin URI: http://example.com
Description: Allows users to select their favorite post from the site.
Version: 0.1
Author: WROX
Author URI: http://wrox.com
*/

/* Add the post form to the user/profile edit page in the admin. */
add_action( 'show_user_profile', 'boj_user_favorite_post_form' );
add_action( 'edit_user_profile', 'boj_user_favorite_post_form' );

/* Function for displaying an extra form on the user edit page. */
function boj_user_favorite_post_form( $user ) {

    /* Get the current user's favorite post. */
    $favorite_post = get_user_meta( $user->ID, 'favorite_post', true );

    /* Get a list of all the posts. */
    $posts = get_posts( array( 'numberposts' => -1 ) );
    ?>

    <h3>Favorites</h3>

    <table class="form-table">

    <tr>
    <th><label for="favorite_post">Favorite Post</label></th>

    <td>
    <select name="favorite_post" id="favorite_post">
    <option value=""><option>

    <?php foreach ( $posts as $post ) { ?>
    <option value="<?php echo esc_attr( $post->ID ); ?>"
    <?php selected( $favorite_post, $post->ID ); ?>>
    <?php echo esc_html( $post->post_title ); ?>
    </option>
    <?php } ?>
    </select>

    <br />

    <span class="description">Select your favorite post.</span>
    </td>
    </tr>

    </table>
    <?php }
```

## 代码片段 boj-user-favorite-post.php

这会在用户编辑页面上提供一个额外部分，如图 8-2 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_239_0.png)

## 图 8-2

![](img/faa0d738571cb7845db4182d73d9a51c_240_0.png)

```php
/* Add the update function to the user update hooks. */
add_action( 'personal_options_update', 'boj_user_favorite_post_update' );
add_action( 'edit_user_profile_update', 'boj_user_favorite_post_update' );

/* Function for updating the user's favorite post. */
function boj_user_favorite_post_update( $user_id ) {
    /* Check if the current user has permission to edit the user. */
    if ( !current_user_can( 'edit_user', $user_id ) )
        return false;

    /* Only accept numbers 0-9 since it's a post ID. */
    $favorite_post = preg_replace( "/[^0-9]/", "", $_POST["favorite_post"] );

    /* Update the user's favorite post. */
    update_user_meta( $user_id, 'favorite_post', $favorite_post );
}
?>
```

代码片段 boj-user-favorite-post.php

此时插件已完成。但是，这些信息仅保存在数据库中，并在后台的用户个人资料屏幕上显示。如果你想显示用户喜爱的文章，需要使用 get_user_meta() 函数从数据库中提取信息。

使用以下代码，你可以获取 ID 为 100 的用户选择的喜爱文章并显示其标题。因为文章 ID 是保存的元数据值，你需要使用 get_post() 函数来检索文章的其他信息，例如文章标题。

```php
<?php
/* Get the user's favorite post (ID). */
$favorite_post = get_user_meta( 100, 'favorite_post', true );

/* Check if the favorite post is set. */
if ( !empty( $favorite_post ) ) {
    /* Get the post object based on the post ID. */
    $post = get_post( $favorite_post );

    /* Display the post title. */
    echo $post->post_title;
}
?>
```

## 角色和功能

WordPress 提供了一个灵活的用户系统，正如你在本章前半部分所见。但是，这个系统代表的是关于单个用户的数据。单独来看，它并不定义用户在站点内可以执行什么操作。为此，WordPress 拥有一个角色和功能系统，可完全控制用户拥有的权限。
