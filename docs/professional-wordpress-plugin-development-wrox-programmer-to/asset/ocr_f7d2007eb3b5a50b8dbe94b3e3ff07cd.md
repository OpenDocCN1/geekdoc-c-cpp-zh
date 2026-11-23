```
<?php
/* Get the contributor role. */
$role =& get_role( 'contributor' );

/* Check if the role exists. */
if ( !empty( $role ) ) {
    /* Add the 'publish_posts' capability to the role. */
    $role->add_cap( 'publish_posts' );
}
?>
```

Going back to the idea of a forum plugin and the custom roles you added in the previous section, you can easily use this method for adding extra capabilities to those roles. Suppose you want to give two custom capabilities to the forum administrator role called publish_forum_topics and delete_forum_topics.

```
<?php
/* Get the forum administrator role. */
$role =& get_role( 'forum_administrator' );

/* Check if the role exists. */
if ( !empty( $role ) ) {
    /* Add the 'publish_forum_topics' capability to the role. */
    $role->add_cap( 'publish_forum_topics' );

    /* Add the 'delete_forum_topics' capability to the role. */
    $role->add_cap( 'delete_forum_topics' );
}
?>
```

# Removing Capabilities from a Role

WordPress has you covered when it comes to deleting capabilities from a role. Any time you create a plugin that assigns custom capabilities for use with just your plugin, your plugin needs to clean up after itself and remove the capabilities it added. Your plugin should remove capabilities from a role only once instead of on every page load. Most likely, it will run this code on the plugin activation or deactivation hook (see Chapter 2, “Plugin Foundation”).

Like with adding capabilities, you must first get the role you want to remove capabilities from using the get_role() function. The difference is that you would use the remove_cap() method for removing the capability from the role.

In the previous section, you added the publish_posts capability to the contributor role. In your plugin's uninstall method or on its deactivation hook (See Chapter 2, “Plugin Foundation”), you would remove this capability.