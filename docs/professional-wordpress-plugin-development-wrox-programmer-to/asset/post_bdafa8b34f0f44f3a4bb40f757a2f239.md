
## author_can

The author_can() function works similarly to current_user_can() function. It enables you to check if a post author (not the author role) can perform a specific task based on the capability for a given post. This function checks for the author of the post. It does not extend to other users.

```php
author_can( $post, $capability );
```

- $post — A post object or the ID of a post
- $capability — The capability to check against the author of the post

In most scenarios, you would use the current_user_can() function. However, this function has its place and should be used when you want to specifically check if the post author has permission to perform a specific task.

With this next code, you can check if the author of a post with the ID of 100 has permission to publish posts and display a message depending on the result.

```php
<?php
/* Check if the post author can publish posts. */
if ( author_can( 100, 'publish_posts' ) ) {
    /* Display a message. */
    echo 'The author of this post has publishing access.';
}
/* If the author can't publish posts. */
else {
    /* Display a message. */
    echo 'The author of this post cannot publish this post.';
}
?>
```

This can be a useful function if you want to build a notification system for editors or administrators of the site to let them know when a post has been written but not published. That way, users with the publish_posts capability could come in and press the Publish button.

## user_can

The user_can() function works similarly to the previous functions. The difference is that you can check if any user on the WordPress install has a specific capability.

```php
user_can( $user, $capability );
```

- $user_id — A user ID or object to check the capability for
- $capability — A capability to check against the given user

You use this function when you only need to check for a capability against a specific user rather than the currently logged-in user or the author of a post. It returns true if the user has the capability and false if not.

## map_meta_cap

The map_meta_cap filter hook is applied to the return value of the map_meta_cap() function, which is a function that maps role capabilities to the meta capability of a given object. For example, it's called when current_user_can() is used to check a meta capability. The function returns an array of role capabilities the user's role must have based on the meta capability and object.

To simplify that description, imagine that you're checking if a specific user can edit a specific post. The map_meta_cap() function determines this for you. However, plugins have the option of overwriting this using the map_meta_cap filter hook.

```php
apply_filters( 'map_meta_cap', $caps, $cap, $user_id, $args );
```

- $caps — Array of capabilities the user must have. The user must have each of the capabilities in the array for the current_user_can() function to return true.
- $cap — The meta capability to check if the user can perform the given check.
- $user_id — The user's ID to check the capabilities against.
- $args — Array of additional arguments passed to the map_meta_cap() function. Generally, the object ID will be the first argument in the array.

Imagine you want to create a plugin that restricted other users from editing or deleting an admin's blog posts. Remember, because roles are not hierarchical, any user with the edit_others_posts capability can edit the admin's posts, or any user with the delete_others_posts capability can delete them.

You're going to create a plugin that limits the editing of admin posts to only users that are admins by checking for an admin-related capability: delete_users. Therefore, a user with the edit_others_posts capability cannot edit admin posts, and a user with the delete_others_posts cannot delete admin posts.

You're overwriting the default WordPress functionality to present more of a hierarchical-type role system by doing this.

![](img/faa0d738571cb7845db4182d73d9a51c_246_0.png)

```php
<?php
/**
Plugin Name: Restrict Admin Post Editing
Plugin URI: http://example.com
Description: Only admins can edit posts made by admins.
Version: 0.1
Author: WROX
Author URI: http://wrox.com
*/
/* Filter the 'map_meta_cap' hook. */
add_filter( 'map_meta_cap', 'boj_restrict_admin_post_editing', 10, 4 );

/* Function for restricting users from editing admin posts. */
function boj_restrict_admin_post_editing( $caps, $cap, $user_id, $args ) {

/* If user is trying to edit or delete a post. */
if ( 'edit_post' == $cap || 'delete_post' == $cap ) {

/* Get the post object. */
$post = get_post( $args[0] );

/* If an admin is the post author. */
if ( $post->post_author == $user_id ) {

/* Add a capability that only admins might have to the caps array. */
$caps[] = 'delete_users';
}
}

/* Return the array of capabilities. */
return $caps;
}
?>
```

Code snippet boj-restrict-admin-post-editing.php

Ideally, if you were creating a plugin that made a hierarchical system like this, you'd create custom capabilities and check for those. Custom capabilities are outlined later in this chapter.

## Is the User an Admin?

Sometimes, your plugin might need to check if a user is an admin on the site. This can be confusing as a plugin developer because roles are not hierarchical. Remember, users with the “administrator” role are not always in full control of the site. However, they will be in most cases.

Generally, you wouldn't check whether a user is an admin. It's nearly always better to check for a capability based on the specific task the user might be performing.

Determining admin status can be dangerous territory without understanding how roles and capabilities work because there is no single capability that defines a user as an admin. WordPress does provide a function for checking if a user is an admin, but it should be used only if a specific capability isn't evident.

## is_super_admin

The is_super_admin() function was added as part of the multisite package of features, but it works great for single-site installs of WordPress as well. It gives an accurate view of who is an admin on the site.

The function accepts a single parameter of $user_id, which is the ID of the user you want to check admin status for. It returns true if the user is an admin or false if the user is not an admin.

is_super_admin() works a bit differently for multisite installs and single-site installs. A super admin in a multisite setup has full control over the site. You can read more about how super admins work within a multisite environment in Chapter 15.

On single-site installations, the is_super_admin() function checks if the current user has the delete_users capability because it’s a capability that would essentially give the user the most power on the site. This could just as easily be done with the current_user_can() function. It almost seems silly to check if someone is an admin by checking if they have the delete_users capability, especially if the task to be performed has nothing to do with deleting users.

Suppose your plugin needed to check if a user with the ID of 100 was an admin before performing a specific task. You would use the following code to handle that check.

```php
<?php
/* Check if the user is an admin. */
if ( is_super_admin( 100 ) ) {
    /* Display a message. */
    echo 'User 100 is an admin.';
}
?>
```

> Keep in mind that being an admin and having the administrator role is not the same thing in some custom setups.

## Allowing Custom Permissions

WordPress ships with many default capabilities that extend all the control average users will ever need. Most plugins will never need custom capabilities. However, some plugins may want to use custom capabilities to control permissions related to their functionality.

Suppose you want to create a plugin that allows users to create private sections of content within their posts with a simple shortcut (see Chapter 10, “The Shortcode API”). You would need to create a custom capability to control who could see that particular content and use the current_user_can() function to check for that capability.

```php
<?php
/*
Plugin Name: Private Content
Plugin URI: http://example.com
Description: Shortcode for hiding private content.
Version: 0.1
