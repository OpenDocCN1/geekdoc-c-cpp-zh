
Roles are what define users in the WordPress system. More precisely, they grant users a set of permissions called capabilities.

## What Are Roles and Capabilities?

Roles are what users are grouped by in WordPress. They're a way of giving a label to various sets of users. One of the most important things to note is that roles are not hierarchical. For example, an administrator is not necessarily “higher” than an editor. Roles are merely defined by what the role can and can't do. It's a permissions system.

Capabilities are the permissions system. Roles are assigned capabilities that define what that role can or can't do. These can be set up with the WordPress defaults or be completely custom, depending on the site. As a plugin developer, you can't make too many assumptions about what certain roles have permission to do.

Imagine having to define what individual users could do on a site with thousands of users, each user having a custom set of permissions. It'd be nearly impossible to maintain. Roles enable you to group users into distinguishable sets, each group with its own permissions.

Understanding how users, roles, and capabilities work and their relationship to one another is an important aspect of plugin development.

- > Users are registered accounts on a site. Each user's role determines what the user can do on a site.
- > Roles are sets of capabilities assigned to users. Multiple roles may be given to users, although this is not evident in the WordPress interface.
- > Capabilities are the permissions for roles, which are extended to the users of that role.

In general, most plugins won't need to know what roles users have. Most plugins work directly with capabilities because they are what define whether a user has permission to perform a task within the site.

> A common mistake many plugin authors make is to check a user's role before executing code. There is rarely a good reason to do this. Your plugin should check for a capability because capabilities determine a user's permission to do something on the site.

## Default Roles

WordPress ships with five default roles, which work well for most installs. Although roles are not hierarchical, the default roles do set up what appears to be a hierarchical system.

- > Administrator — Has control over everything on the site
- > Editor — Has publishing permission and editing access over everyone's posts
- > Author — Has publishing access and can edit its own posts but doesn’t have control over others’ content
- > Contributor — Can submit posts but not publish them
- > Subscriber — Enables access to edit its user profile and the WordPress dashboard

This list is a general overview of the default roles. Even though these are the defaults, plugin users can install role management plugins that enable them to change what each role can do.

> You should note the context in which the term “author” is used because it might refer to either the default author role or a post author. It’s usually not an issue, but it is one of those WordPress quirks you have to learn to live with.

## Custom Roles

WordPress allows custom roles, which can be created by plugins and themes. There is no user interface in WordPress for creating custom roles; however, several role management plugins exist that enable users to create new roles for their site.

Therefore, as a plugin developer, you can never know exactly what roles exist or might exist for a site unless you have direct access to the install, such as when doing client work. Keep this in mind when developing your plugins.

You may be faced with the task of creating custom roles in your plugins as well. Imagine that you were creating a plugin that implemented a forum within a WordPress install. Because WordPress wouldn’t know how to manage a forum, you would have to define these custom roles within your plugin. Some example roles for a forum might include the following:

- Forum Administrator
- Forum Moderator
- Forum Member
- Forum Suspended

See the “Customizing Roles” section later in this chapter for more details on creating custom roles.

## LIMITING ACCESS

“Limiting access” is a way to describe the process of working with WordPress capabilities to see if a user has permission to access something or perform a specific task within a WordPress install.

By default, most access in WordPress is restricted within the admin. The admin can expose potentially vital information about a site, so making sure only users with the correct permissions have access to particular parts of it is important. WordPress can handle this when it needs to. Security issues arise when your plugin doesn’t take into account a user’s capabilities.

WordPress has two types of capabilities:

- Role capabilities — Added to individual roles, which are extended to the role’s users
- Meta capabilities — Based on a specific object (user, post, link, and so on)

A good way to differentiate between the two is to consider this example. User A has the `edit_posts` capability (given to his role). This capability enables the user to edit posts. However, this user shouldn’t be able to edit User B’s posts based on that capability. That’s where meta capabilities come into play. If User A is trying to edit User B’s post, the `edit_post` meta capability is called, but it’s not the actual capability checked for. The `map_meta_cap()` function in WordPress decides whether the user can edit the post by returning an array of role capabilities to check against based on the user and post.

When adding settings pages for your plugin, you input a capability. However, WordPress handles the capability checks for you, so you don’t need to worry about limiting access to those pages with custom code. See Chapter 7, “Plugin Settings,” for more information on adding settings pages.

This chapter reviews only a few of the possible capabilities. For an in-depth list of the available capabilities, reference the Roles and Capabilities page on the WordPress Codex: http://codex.wordpress.org/Roles_and_Capabilities.

## Checking User Permissions

When you check a user’s permissions, you’re checking if a user’s role has been granted a specific capability or if the user is given a meta capability for a specific object. Plugins won’t need to deal with meta capabilities in most cases, but there are instances in which meta capabilities are needed.

## current_user_can

The `current_user_can()` function enables you to check if the currently logged-in user has permission to perform a given capability. If the user has permission, the function returns `true`. If the user is not logged in or doesn’t have permission, it returns `false`.

```php
<?php
current_user_can( $capability, $args );
?>
```

- $capability — A single capability to check against a user’s role.
- $args — Extra argument that’s usually an object ID (like a post ID) when checking if the user has a meta capability.

You will most likely use this function when checking for permissions within your plugin. You can use it to check for default WordPress capabilities or custom capabilities implemented by your plugin.

Suppose you wanted to check if a user has permission to edit posts before creating a link to the posts page in the admin on the front end of the site. You would use the `current_user_can()` function and the `edit_posts` capability.

```php
<?php
/* Check if the current user can edit posts. */
if ( current_user_can( 'edit_posts' ) ) {
    /* Link to the edit posts page in the admin. */
    echo '<a href="' . admin_url( 'edit.php' ) . '">Edit Posts</a>';
}
?>
```

If you want to check for a meta capability, you would use the same technique. However, you need to insert the second parameter of the object ID into the current_user_can() function. For example, suppose you want to save some post metadata for a post with the ID of 100 but need to check if the user can edit the post before updating the metadata (see Chapter 11, “Extending Posts”).

```php
<?php
/* Check if the current user can edit the specific post. */
if ( current_user_can( 'edit_post', 100 ) ) {
    /* Update the post meta. */
    update_post_meta( 100, 'bj_example_meta', 'Example' );
}
?>
```

> Your plugin shouldn’t check for permissions based on role. Remember, roles are not hierarchical, so you cannot assume a role has permission to perform a specific task. Always check for permission by capability.

## current_user_can_for_blog

This function is specifically for use with multisite installations. It works almost exactly the same as current_user_can() with the added expectation of the blog ID parameter.

```php
<?php
current_user_can_for_blog( $blog_id, $capability );
?>
```

- $blog_id — The ID of the blog in the multisite install to check the capability against
- $capability — The capability to check if the user has, for the given blog ID

You can learn more about working within a multisite environment in Chapter 15, “Multisite.”
