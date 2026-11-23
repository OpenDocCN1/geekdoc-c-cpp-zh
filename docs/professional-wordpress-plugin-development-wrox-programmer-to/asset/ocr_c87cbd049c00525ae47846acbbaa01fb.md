# wp_get_current_user

The `wp_get_current_user()` function gets the user data from the `users` table for the currently logged-in user. It can be useful for displaying information when a specific user is logged into the site. The function takes no parameters and returns an object of the user data.

In the next example, you display a welcome message based on the user’s display name in the WordPress admin footer.

```
<?php
/** Display user welcome message in the admin footer. */
add_action( 'in_admin_footer', 'boj_user_welcome_message' );

function boj_user_welcome_message() {
    /* Get the current user's data. */
    $data = wp_get_current_user();

    /* Display a message for the user. */
    echo "Hello, {$data->display_name}.<br />";
}
?>
```

# get_currentuserinfo

The `get_currentuserinfo()` function is similar to the function from the previous section. `wp_get_current_user()` actually calls it to get the user’s information. The big difference between the two functions is that `get_currentuserinfo()` doesn’t return a variable. It sets a global variable of `$current_user` instead.

In most scenarios, the `wp_get_current_user()` function is preferable. However, both functions are pluggable (you can create your own versions of the functions), so this needs to be taken into consideration when building plugins that do overwrite the functions.

Following is the code you can use to display the current user’s registration date. Create a new plugin file named `boj-user-registration-date.php` and use the code to display the user’s registration date for the site in the admin footer.

![](bbox=[0.11, 0.745, 0.16, 0.805])

```
<?php
/** Plugin Name: User Registration Date
Plugin URI: http://example.com
Description: Displays user's registration date in admin footer.
Version: 0.1
Author: WROX
Author URI: http://wrox.com
*/

/** Display user registration date in the admin footer. */
```