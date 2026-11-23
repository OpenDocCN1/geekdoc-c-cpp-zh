# admin_menu

The admin_menu hook is called only when an administration page loads. Whenever your plugin works directly in the admin, you would use this hook to execute your code.

The next example adds a sub-menu item labeled BOJ Settings to the Settings menu in the WordPress admin (for more on this, see Chapter 7, “Plugin Settings”).

```
<?php
add_action( 'admin_menu', 'boj_admin_settings_page' );

function boj_admin_settings_page() {
    add_options_page(
        'BOJ Settings',
        'BOJ Settings',
        'manage_options',
        'boj_admin_settings',
        'boj_admin_settings_page'
    );
}
?>
```

# template_redirect

The template_redirect action hook is important because it’s the point where WordPress knows which page a user is viewing. It is executed just before the theme template is chosen for the particular page view. It is fired only on the front end of the site and not in the administration area. This is a good hook to use when you need to load code only for specific page views.

In the next example, you load a style sheet file only for a singular post view.

```
<?php
add_action( 'template_redirect', 'boj_singular_post_css' );

function boj_singular_post_css() {
    if ( is_singular( 'post' ) ) {
        wp_enqueue_style(
            'boj-singular-post',
            'boj-example.css',
            false,
            0.1,
            'screen'
        );
    }
}
?>
```