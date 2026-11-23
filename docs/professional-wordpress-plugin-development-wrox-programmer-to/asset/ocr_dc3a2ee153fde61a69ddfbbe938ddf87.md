Following is the complete plugin:

```
<?php
/**
Plugin Name: Simple Debug
Plugin URI: http://example.com/
Description: Append ?debug=1 to display debug info if you are an admin
Author: WROX
Author URI: http://wrox.com
*/

add_action( 'init', 'boj_debug_check' );

function boj_debug_check() {
    if ( isset( $_GET['debug'] ) && current_user_can( 'manage_options' ) ) {
        if ( !defined( 'SAVEQUERIES' ) )
            define( 'SAVEQUERIES', true );
        add_action( 'wp_footer', 'boj_debug_output' );
    }
}

// Print debug information
function boj_debug_output() {
    global $wpdb;
    echo '<pre>';
    print_r($wpdb->queries);
    echo '</pre>';
}
?>
```

Code snippet plugin-simple-debug.php

> In your plugins, always hook function calls to an appropriate action, such as 'init' or 'plugins_loaded'. This way you can ensure that all WordPress functions have been declared and your function won't be triggered too soon.

# NONCES

In the previous section about user permissions, you learned how to check that people have authority before they can perform an operation, and doing so, you protect their blog against nonprivileged users. But you also need to protect users from ... themselves.

# Authority Versus Intention

When you are logged into your WordPress install, you can click links that perform various actions, such as delete a post, update plugin settings, or create a category. Before proceeding, all these