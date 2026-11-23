+   Users are given an “update nag” at the top of their WordPress admin screens, which prompts them to update.

+   There is a multitude of ways to update. Users can even do this with a couple of mouse clicks from their WordPress admin.

+   WordPress core release cycles are frequent, usually every three to four months.

+   WordPress doesn’t maintain security updates for older versions. Using the latest version is the only way to be sure you use the most secure version of WordPress.

For those reasons, a developer should expect users to be as updated as possible when developing publicly available plugins.

Being too far ahead of users can also be a bad thing. Some backward compatibility to give users time to transition between new WordPress versions is good practice. A good rule of thumb is to maintain backward compatibility for one major release cycle. This way, you stay current with new WordPress functionality and allow a three-to-four-month window for users to update.

Some plugins will simply be backward compatible because they use no new functions. However, if your plugin takes advantage of a function in a new release, you can use the PHP function function_exists() to check if the user is using the latest version before executing the specific function.

Suppose you want to use the WordPress 3.1 function get_users() but also wanted to maintain compatibility with users still using WordPress 3.0. Your code would look like this.

```
<?php
/* If the get_users() function is available. */
if ( function_exists( 'get_users' ) ) {
    /* Use the get_users() function. */
    $users = get_users();
}
/* If the get_users() function is not available. */
else {
    /* Perform alternate functionality. */
}
?>
```

The code snippet uses function_exists() to check if the get_users() function exists. If it does exist, this means the user is using WordPress 3.1 or a newer version and the plugin can use the get_users() function. If the function does not exist, the plugin can fall back to an alternative way to handle the functionality.

# Keeping Current with WordPress Development

To be a great plugin developer for the WordPress platform, it’s paramount that you keep up with WordPress development. WordPress is constantly being developed. Not a day will go by without