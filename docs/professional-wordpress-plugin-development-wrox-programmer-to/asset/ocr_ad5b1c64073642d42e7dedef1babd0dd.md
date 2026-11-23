```
<?php
/* Remove the forum moderator role. */
remove_role( 'forum_moderator' );
?>
```

If you want to check if a user has the role before deleting it, you need to use the get_users() function outlined earlier. If the function doesn't return any users, delete the role. If it does, simply skip the role deletion.

```
<?php
add_action( 'admin_init', 'boj_remove_forum_moderator' );
function boj_remove_forum_moderator() {
    /* Get at least one user with the forum moderator role. */
    $users = get_users( array( 'role' => 'forum_moderator', 'number' => 1 ) );

    /* Check if there are no forum moderators. */
    if ( empty( $users ) ) {
        /* Remove the forum moderator role. */
        remove_role( 'forum_moderator' );
    }
}
?>
```

For the purposes of this example, your code is executing on the admin_init hook, which WordPress executes on every admin page. In real-world use, it should be executing only once, most likely on a plugin deactivation hook. This is the hook you will use when creating your plugin in the “A Custom Role and Capability Plugin” section later.

# Adding Capabilities to a Role

Like creating custom roles, you can create custom capabilities. You can also add WordPress capabilities to new or existing roles. A capability doesn’t technically exist if it’s not given to a role. Your plugin should add capabilities to a role only once. Most likely, it will run this code on the plugin activation hook (see Chapter 2, “Plugin Foundation”).

# get_role()

To add a capability to a role, you must first get the role object, which requires the get_role() function. This function accepts a single parameter of $role, which is the name of the role. After you get the role object, you would use the add_cap() method to grant a capability to the role.

Suppose you want to grant the default WordPress Contributor role the ability to publish posts. Using this code, you can make the change.