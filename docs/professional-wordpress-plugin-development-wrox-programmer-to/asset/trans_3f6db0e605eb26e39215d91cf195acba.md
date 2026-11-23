

> 菜单是 WordPress 插件的常见功能，用户通常也期望有此功能。在插件描述和文档中说明插件设置的位置是个好主意。

## 添加子菜单

现在你已经创建了一个新的顶级菜单，为它创建一些子菜单，这些子菜单是列在顶级菜单下方的菜单项。例如，设置是一个顶级菜单，而列在设置下方的常规是设置菜单的一个子菜单。要注册子菜单，请使用 add_submenu_page() 函数。

```php
<?php add_submenu_page( parent_slug, page_title, menu_title, capability,
 menu_slug, function ); ?>
```

add_submenu_page() 函数接受以下参数：

- parent_slug: 父级菜单的别名（之前已定义的 menu_slug）
- page_title: 页面标题，如在 <title> 标签中所示
- menu_title: 在仪表盘上显示的子菜单名称
- capability: 查看子菜单所需的最小权限
- menu_slug: 用于引用子菜单的别名；应为唯一名称
- function: 用于显示该菜单项页面内容的函数

现在你知道子菜单是如何定义的，可以将一个子菜单添加到你的自定义顶级菜单中：

```php
<?php
add_action( 'admin_menu', 'boj_menuexample_create_menu' );

function boj_menuexample_create_menu() {

    //create custom top-level menu
    add_menu_page( 'My Plugin Settings Page', 'Menu Example Settings',
        'manage_options', 'boj_menuexample_settings_page',
        plugins_url( 'images/wp-icon.png', __FILE__ ) );

    //create submenu items
    add_submenu_page( __FILE__, 'About My Plugin', 'About', 'manage_options',
        __FILE__ . '_about', 'boj_menuexample_about_page' );
    add_submenu_page( __FILE__, 'Help with My PlugIn', 'Help', 'manage_options',
        __FILE__ . '_help', 'boj_menuexample_help_page' );
    add_submenu_page( __FILE__, 'Uninstall My Plugin', 'Uninstall', 'manage_options',
        __FILE__ . '_uninstall', 'boj_menuexample_uninstall_page' );
}
?>
```

前面的代码为你的自定义顶级菜单创建了三个子菜单：关于、帮助和卸载，如图 4-2 所示。这些子菜单项中的每一个都链接到不同的自定义函数，该函数可以包含你希望用于该子菜单页面的任何代码。

## 将菜单项添加到现有菜单中

如果你的插件只需要一个选项页面，则无需创建自定义顶级菜单。相反，你可以直接将子菜单添加到现有菜单中，例如“设置”菜单。

WordPress 提供了许多不同的函数，用于将子菜单添加到 WordPress 的现有默认菜单中。其中一个函数是 add_options_page() 函数。现在来探讨 add_options_page() 函数如何用于向“设置”菜单添加子菜单项。

```php
<?php add_options_page( page_title, menu_title, capability, menu_slug, function ); ?>
```

add_options_page() 函数接受以下参数：

- page_title — 页面标题，如在 <title> 标签中所示
- menu_title — 在仪表盘上显示的子菜单名称
- capability — 查看子菜单所需的最小权限
- menu_slug — 用于引用子菜单的别名；应为唯一名称
- function — 用于显示该菜单项页面内容的函数

现在向“设置”菜单添加一个子菜单项：

```php
<?php
add_action( 'admin_menu', 'boj_menuexample_create_menu' );

function boj_menuexample_create_menu() {
    //create a submenu under Settings
    add_options_page( 'My Plugin Settings Page', 'Menu Example Settings',
        'manage_options', __FILE__, 'boj_menuexample_settings_page' );
}
?>
```

![](img/faa0d738571cb7845db4182d73d9a51c_83_0.png)

图 4-2

![](img/faa0d738571cb7845db4182d73d9a51c_83_1.png)

Code snippet boj-options-page-plugin.php

前面的代码在“设置”菜单下添加了一个标记为“Menu Example Settings”的子菜单，如图 4-3 所示。将页面标题设置为 My Plugin Settings Page，将权限设置为 manage_options，以便只有管理员可以查看它，并将函数 boj_menuexample_settings_page() 设置为在单击子菜单时调用。

以下是 WordPress 中所有可用子菜单函数的列表。

- add_dashboard_page — 向“仪表盘”菜单添加子菜单
- add_posts_page — 向“文章”菜单添加子菜单
- add_media_page — 向“媒体”菜单添加子菜单
- add_links_page — 向“链接”菜单添加子菜单
- add_pages_page — 向“页面”菜单添加子菜单
- add_comments_page — 向“评论”页面添加子菜单
- add_theme_page — 向“外观”菜单添加子菜单
- add_plugins_page — 向“插件”菜单添加子菜单
- add_users_page — 向“用户”菜单添加子菜单
- add_management_page — 向“工具”菜单添加子菜单
- add_options_page — 向“设置”菜单添加子菜单

要使用其中任何函数，只需将前面代码中的函数名替换掉即可。

> 如果你的插件只需要一个选项页面，最好将其作为子菜单添加到现有菜单中。如果需要多个，则创建自定义顶级菜单。

## 创建小工具

小工具是为插件用户提供显示插件信息或数据的简便方法的绝佳方式。WordPress 提供了用于创建和与小工具交互的小工具 API。在本节中，你将探讨如何创建小工具、添加和保存小工具选项，以及在小工具中显示插件信息。

### 创建小工具

在 WordPress 中，你使用 WP_Widget 类创建所有小工具。要了解小工具类的工作原理，查看该类的概览会很有帮助：

```php
<?php
class My_Widget extends WP_Widget {
    function My_Widget() {
        // processes the widget
    }
    function form($instance) {
        // displays the widget form in the admin dashboard
    }

    function update($new_instance, $old_instance) {
        // process widget options to save
    }

    function widget($args, $instance) {
        // displays the widget
    }
}
?>
```

如你所见，WP_Widget 类为你的小工具提供了多个函数，每个函数都有特定的用途。

现在是为你的插件创建小工具的时候了。对于这个第一个小工具，你将创建一个简单的基于文本的小工具，用于保存和显示你最喜欢的电影和歌曲。这是一个简单示例，演示如何在 WordPress 小工具中保存文本数据。

首先，你使用 widgets_init 动作钩子。该钩子在 WordPress 注册完默认小工具后触发。

```php
<?php
//use widgets_init action hook to execute custom function
add_action( 'widgets_init', 'boj_widgetexample_register_widgets' );

//register our widget
function boj_widgetexample_register_widgets() {
    register_widget( 'boj_widgetexample_widget_my_info' );
}
?>
```

widgets_init 钩子触发自定义函数来注册你的小工具，在此例中为 boj_widgetexample_register_widgets()。接下来，你使用 register_widget() 函数来注册新小工具；在此示例中，你注册的类名为 boj_widgetexample_widget_my_info()。该函数接受一个参数，即将扩展 WP_Widget 的类名。小工具类名可以是任何名称，但必须是唯一的，并且应始终描述你的小工具。你也可以使用此函数根据需要注册任意数量的小工具。

现在你已注册小工具，是时候设置小工具类了。

```php
<?php
//boj_widgetexample_widget_my_info class
class boj_widgetexample_widget_my_info extends WP_Widget {
    //process the new widget
    function boj_widgetexample_widget_my_info() {
        $widget_ops = array( 'classname' => 'boj_widgetexample_widget_class',
            'description' => __( 'Display a user\'s favorite movie and song.' ),
        );
        $this->WP_Widget( 'boj_widgetexample_widget_my_info', 'My Info Widget',
            $widget_ops );
    }
}
?>
```

首先，创建一个名为 $widget_ops 的新数组来存储你的小工具选项。该数组可以保存 classname 和 description 选项。classname 选项是添加到小工具 <li> 元素的类名。默认情况下，所有小工具都显示在无序列表中。每个单独的小工具都是该列表中的一个列表项，因此通过添加自定义类名和 ID，你可以轻松为小工具创建自定义样式和设计。description 在“外观 ➞ 小工具”屏幕下方显示，用于描述你的小工具功能。

构建好选项数组后，你将这些值传递给 WP_Widget。你传递的第一个值是小工具列表项的 ID，在此例中为 boj_widgetexample_widget_my_info()。第二个传递的值是在小工具屏幕上显示的小工具名称。小工具名称应是一个简短且描述你的小工具的名称。最后传递的值是你之前设置的选项数组。

接下来，你需要创建小工具的设置表单。此小工具接受三个值：标题、最喜欢的电影和最喜欢的歌曲。

```php
<?php
//build the widget settings form
function form($instance) {
    $defaults = array( 'title' => 'My Info', 'movie' => '', 'song' => '' );
    $instance = wp_parse_args( (array) $instance, $defaults );
    $title = $instance['title'];
    $movie = $instance['movie'];
    $song = $instance['song'];
    ?>
    <p>Title: <input class="widefat" name="<?php echo $this->get_field_name( 'title' ); ?>" type="text" value="<?php echo esc_attr( $title ); ?>" /></p>
    <p>Favorite Movie: <input class="widefat" name="<?php echo $this->get_field_name( 'movie' ); ?>" type="text" value="<?php echo esc_attr( $movie ); ?>" /></p>
    <p>Favorite Song: <input class="widefat" name="<?php echo $this->get_field_name( 'song' ); ?>" value="<?php echo esc_attr( $song ); ?>" /></p>
    <?php
}
?>
```

首先，你创建一个 $defaults 变量来设置每个选项的默认值。在此示例中，你仅将默认标题设置为 My Info。接下来，提取实例值；即，小工具设置的

