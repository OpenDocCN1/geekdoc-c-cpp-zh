

## TextMate

TextMate 是一款适用于 Mac OS X 的 GUI 文本编辑器。它在开发者中很受欢迎，因为它具备一些面向编程的功能。这些功能包括嵌套作用域、捆绑包（代码片段、宏和命令分组）、项目管理等。你可以在 http://macromates.com/ 下载 TextMate。

## Coda

Coda 是另一款专注于 Web 开发功能的 Mac 编辑器。它不仅是一款编辑器，还具备文件传输和 SVN 支持。Coda 的目标是成为你进行 Web 开发时所需的唯一程序。你可以访问 Coda 的官方网站 http://www.panic.com/coda/。

## 使用 FTP、SFTP 和 SSH 部署文件

开发插件时，你需要决定是打算在本地计算机上运行 WordPress 的本地实例，还是使用外部 Web 服务器。如果使用外部服务器，你需要使用某种方法将文件推送到你的服务器。最流行的方法是使用 FTP。

FTP，即文件传输协议，是一种标准网络协议，用于将文件从你的计算机复制到另一台计算机，或在此情况下的 Web 服务器。对于 FTP，FileZilla 是一款免费开源的 FTP 客户端，适用于 Windows、Mac 和 Linux。你可以在 http://filezilla-project.org/ 了解更多关于 FileZilla 的信息并下载客户端。

SFTP，即安全文件传输协议，也是部署文件到服务器的流行方法。FTP 和 SFTP 之间的主要区别在于 SFTP 是加密的。这意味着你传输的任何账户信息、用户名、密码和文件都通过加密传输发送。许多流行的 FTP 客户端（包括 FileZilla）也支持 SFTP。

SSH，即安全外壳协议，是向 Web 服务器传输文件的第三种选择。SSH 不仅仅是一种传输文件的方式。例如，你可以使用 SSH 与 MySQL 交互。一个流行的 SSH 客户端是 PuTTY，它运行在 Windows 和 UNIX 平台上，可在 http://www.putty.org/ 找到。Mac 用户在使用 SSH 时可以使用名为 Terminal 的内置 shell。

## phpMyAdmin

偶尔你可能需要直接处理 WordPress 数据库。最常见的方法是使用 phpMyAdmin，这是一个用 PHP 编写的免费工具，提供了一个简单的 Web 界面来查看和管理 MySQL 数据库。大多数 Web 主机默认安装了此工具。

使用 phpMyAdmin，你可以轻松查看插件向 WordPress 表中添加了哪些数据。这可以显著帮助加快调试过程。你也可以通过下载 http://www.phpmyadmin.net/home_page/downloads.php 的软件包在计算机上运行 phpMyAdmin。

> MySQL 也可以通过 SSH 进行管理；但是，SSH 是命令行界面，比使用 phpMyAdmin 的 Web 界面要高级一些。

## 总结

作为插件开发者，你需要在开发者工具箱中拥有一套可靠的工具。每个开发者的工具箱都是独特的，并根据你的喜好和服务器设置进行定制。熟悉你的开发工具可以帮助你在 WordPress 中创建专业插件时感到自如。如果你没有一套偏好的工具，你应该多打听一下，看看其他开发者使用什么。与其他程序员交流他们使用和推荐的工具总是很有趣的。

开发时，新闻和社区网站与你的工具同样重要。这些网站可以帮助你扩展插件开发知识，了解新功能及这些功能的正确用法，并成为 Web 上最伟大社区的一部分：WordPress 社区。继续编码！

## $

（美元符号）
jQuery 对象，336
函数快捷方式，336

## A

abs( ) PHP 函数，129
absint( ) 函数，131, 442
动作钩子，2
动作钩子，29
add_action( )，38
自定义示例，53
did_action( ) 函数，36
do_action( )，30
do_action_ref_array( )，32–33
remove_action( )，33–34
remove_all_actions( )，34
has_action( )，35
init，37
参数，多个，30
插件已加载，36–37
pre_get_posts，32–33
save_post，82, 85
标签，30
template_redirect，38
template_include，64, 440
wp_dashboard_setup，74
wp_head，30, 59
动作，31–32
创建函数，18–20
激活，18–19
活动插件，9
add_action( ) 函数，31, 82
博客选项，9
add_blog_option( ) 函数，403
add_feed( ) 函数，421
add_filter( ) 函数，40
add_menu_page( ) 函数，60
add_meta_box( ) 函数，79–80
add_options_page( ) 函数，164
add_options_page( ) 函数，62

add_permastruct( ) 函数，415–416
add_post_meta( ) 函数，314–315
add_rewrite_tag( ) 函数，414–415
add_settings_error( ) 函数，176
add_settings_field( ) 函数，171–172
add_settings_section( ) 函数，171–172
add_theme_page( ) 函数，434, 437
add_shortcode( ) 函数，276–277
admin_menu_page( ) 函数，61
admin_user_meta( ) 函数，183
add_user_to_blog( ) 函数，458–459
管理员代码，条件，13
Admin Lang 插件，188–190
管理员页面，脚本，351–352
admin_menu 动作钩子，38
admin_init( ) 函数，362
Ajax
最佳实践，341
代码示例，338–340
调试，372–373
流程，338
简介，337
请求，338
客户端，358–359
创建，359–360
脚本，nonce，127
安全性
nonces，370
权限，370
Akismet 插件，4
album_artist 分类法，321–323
album_genre 分类法，321–323
all-in-one pack 插件，151–152
All in One SEO Pack 插件，4
替代 API
构建，268–269
从插件轮询，264–268

[amazon asin="12345*"]
[booktitle=/amazon]
短代码，275–276
antispambot( ) 函数，297
Apache
mod_rewrite URL，404–405
API（应用程序编程接口）
替代
构建，268–269
从插件轮询，264–268
数据库小部件，2, 75
数据库，2
Google 地理编码，287–288
Google 地图，290–295
HTTP，2
选项，2, 163–168
插件，2
远程
读取，JSON 和，255–259
发送数据，259–261
远程数据，288–289
重写，2, 403
自托管，269
设置，2, 169–180
短代码，2, 271–272
暂存数据，2, 180–183
小部件，2
apply_filters( ) 函数，39–40, 53
apply_filters_ref_array( ) 函数，41, 53
任意内容，262–263
数组
$clean，129
数据，清理，144
选项
加载，166
保存，164–165
附件，300
作者 URI，14
权威性，意图和，120–121
autoload 参数，167
隔离的插件选项，168
切换，168

## B

- 向后兼容性，463-464
- BB 代码，283-285
- bbPress
    - 最佳实践
        - Ajax，341
        - $clean 数组，129
        - 每用户元数据，190
        - 角色，160-161
- 博客（多站点），428-429
- 博客骚扰插件，391-395
- $blog_id 全局变量，429
- 博客
    - get_blog_details() 函数，430
    - get_blog_post() 函数，429
    - 文章
        - 检索，429-430
    - restore_current_blog()，431
- boj_add_excerpts_to_pages() 函数，37
- boj_addfeed_add_feed() 函数，421
- boj_add_related_posts_to_content() 函数，47
- boj_admin_comment_text() 函数，49
- boj_admin_settings_page() 函数，38
- boj_ajax_button() 函数，显示，112
- boj_alert_box_load_script() 函数，111
- boj_alt_block() 函数，265-266, 266
- boj_aw_ajax() 函数，364
- boj_aw_register_widget() 函数，69
- boj_cache_related_posts() 函数，476
- boj_count_published_posts() 函数，105
- boj_create_user() 函数，205
- boj_cron_delete_init() 函数，396
- boj_cron_days_old() 函数，397
- boj_cron_delete_comments() 函数，399
- boj_function_reminder() 函数，377
- boj_cron_hook()，376
- boj_cron_menu() 函数，376
- boj_cron_purge_cache() 函数，391, 392
- boj_cron_rev_admin_init() 函数，388
- boj_cron_rev_delete() 函数，386, 387, 389
- boj_cron_settings() 函数，376, 377
- boj_display_home_page_posts() 函数，42
- boj_dashboard_example() display() 函数，76
- boj_dashboard_example() widget() 函数，74
- boj_display_blog_list() 函数，119
- boj_display_blog_news() 函数，108
- boj_display_user_website() 函数，208
- boj_feed_reminder() 函数，376
- boj_ep_add_rules() 函数，419
- boj_error_plugin_author_box() 函数，469
- boj_example_farewell_message() 函数，31
- boj_footer_message() 函数，100
- boj_footer_user_logged_in() 函数，198
- boj_force_admin_color() 函数，206
- boj_Forum_Roles() 函数，234
- boj_Forum_Roles_eta() description() 函数，39
- boj_get_favorite_food() 函数，104
- boj_get_image() 函数，104
- boj_gmap_generate_map() 函数，292
- boj_gmap_generate_map() 函数，287-288, 289
- boj_installer_counter() 函数，204
- boj_install() 函数，19
- boj_ja_add_script() 函数，19
- boj_list_users_of_blog() 函数，201
- boj_lightbox_log_request() 函数，251
- boj_lightbox_log_request() 函数，80
- boj_mbe_function() 函数，80
- boj_mbe_image_admin_scripts() 函数，87
- boj_mbe_image_admin_styles() 函数，88
- boj_mbe_image_create() 函数，84
- boj_mbe_image_function() 函数，85
- boj_mbe_save_meta() 函数，82
- boj_menu_example_create_menu() 函数，60
- boj_multisite_add_user_to_site() 函数，454
- boj_multisite_create_menu() 函数，44
- boj_multisite_alert_network() 函数，437
- boj_multisite_switch_menu() 函数，431
- boj_multisite_switch_page() 函数，433
- boj_my_plugin_shortcode() 函数，310
- boj_myplugin_create_options() 函数，168
- boj_myplugin_page_title() 函数，182
- boj_My_Plugin_Loader_class，52
- boj_myplugin_process_ajax() 函数，359
- boj_options_create() 函数，168
- boj_myplugin_section_text() 函数，172, 175
- boj_myplugin_setting_input() 函数，172
- boj_myplugin_setup() 函数，53
- boj_myplugin_uninstall() 函数，22
- boj_myplugin_validate() 函数，173
- boj_myplugin_display_post_link() 函数，103
- boj_myplugin_comments() 函数，54
- boj_private_content_register_shortcodes() 函数，228
- boj_products_display() 函数，416
- boj_products_rewrite() 函数，415
- boj_randomly_order_blog() 函数，33
- boj_retrieve_blog_array() 函数，46
- boj_rss_activate() 函数，410
- boj_rss_add_query_var() 函数，410
- boj_rss_add_rules() 函数，409
- boj_acs_24hours() 函数，296
- boj_last_alert_box() 函数，111
- boj_single_template() 函数，50-51
- boj_singular_post_css() 函数，38
- boj_abt_blogpost() 函数，260
- boj_super_function() 函数，23
- boj_terms_of_service_link() 函数，101

