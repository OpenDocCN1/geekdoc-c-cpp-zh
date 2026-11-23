
## rewrite

The rewrite argument creates unique permalinks for this post type. Valid values for it are true, false, or an array. If set to true, it will create permalinks from the query_var argument and the individual post title. If set to false, no permalink structure will be created.

If using an argument, you may set several values:

- with_front — Whether to prefix permalinks with the permalink front base. By default, this is set to true.
- slug — A unique string to use before the post title in the permalink. This defaults to the query_var argument.
- feeds — Whether the post type should have feeds for its posts. The has_archive argument needs to be set to true for this to take effect. Its value will default to the has_archive value if neither is set.
- pages — Whether post type archive pages should be paginated. By default, it is set to true. This feature is only useful if the has_archive argument is also set to true.

## taxonomies

This argument enables you to add support for preexisting taxonomies to the post type. It accepts an array of taxonomy names as its value. See the “Attaching Existing Taxonomies” section for more details on how to do this.

## menu_position

menu_position enables you to set the position in which the administration menu item shows in the admin menu. By default, new post types are added after the Comments menu item.

## menu_icon

This argument accepts an image filename to use as the menu icon in the admin menu.

## show_in_nav_menus

If you want to allow posts of this type to appear in WordPress nav menus, set this to true; otherwise, set it to false. By default, it is set to the value of the public argument.

## can_export

WordPress has an import/export feature that enables users to import or export posts. This argument enables you to set whether users can export posts of this type. It is set to true by default.

## register_meta_box_cb

Plugins can add meta boxes to the edit post screen. This argument enables plugins to set a custom callback function for adding custom meta boxes within the add_meta_box() function for this post type (see Chapter 4, “Integrating in WordPress,” for details on using meta boxes).

## permalink_epmask

This is the rewrite endpoint bitmask used for posts of this type. By default, this is set to EP_PERMALINK.

## Registering the Music Album Post Type

Now that you've reviewed the arguments of the register_post_type() function, it's time to create your first post type, which is the chapter of this chapter.

The first step is to create a new plugin file called boj-music-collection-post-types.php to hold your new plugin called “Music Collection Post Types.” Using the following code, you register a post type called music_album.

![](img/faa0d738571cb7845db4182d73d9a51c_325_0.png)

```php
<?php
/**
Plugin Name: Music Collection Post Types
Plugin URI: http://example.com
Description: Creates the music_album post type.
Version: 0.1
Author: WROX
Author URI: http://wrox.com
*/
/* Set up the post types. */
add_action( 'init', 'boj_music_collection_register_post_types' );

/* Registers post types. */
function boj_music_collection_register_post_types() {
/* Set up the arguments for the 'music_album' post type. */
$album_args = array(
'public' => true,
'query_var' => 'music_album',
'rewrite' => array(
'slug' => 'music/albums',
'with_front' => false,
),
'supports' => array(
'title',
'thumbnail'
),
'labels' => array(
'name' => 'Albums',
'singular_name' => 'Album',
'add_new' => 'Add New Album',
'add_new_item' => 'Add New Album',
'edit_item' => 'Edit Album',
'new_item' => 'New Album',
'view_item' => 'View Album',
'search_items' => 'Search Albums',
'not_found' => 'No Albums Found',
'not_found_in_trash' => 'No Albums Found In Trash'
        }),
    });

    /* Register the music album post type. */
    register_post_type( 'music_album', $album_args );
    ?>
```

Code snippet boj-music-collection-post-types.php

This creates a new top-level menu item in the WordPress admin called Albums, as shown in Figure 11-1. The new menu item also has two submenu items: Albums and Add New Album. The former links to a page that lists the albums (after they’re created) in the order that they’ve been published. The latter adds a new page for publishing new albums.

![](img/faa0d738571cb7845db4182d73d9a51c_326_0.png)

FIGURE 11-1

> The function your plugin uses to create post types must be added to the init action hook. Otherwise, your post type won’t be properly registered.

## Setting Post Type Labels

In the WordPress admin, several text strings are shown for the post type. Each piece of text typically represents a link, button, or extra information about the post. By default, hierarchical post types have the term “page” in these strings, and nonhierarchical post types have the term “post” in them.

These strings are placeholders for your plugin to change depending on the post type it creates. For example, you wouldn’t want to show View Post when you intend to display View Album. By setting these strings, you can create a much nicer experience for your plugin users.

When you set up your initial music album post type, you set the labels array for the $args parameter with multiple values as shown in this excerpt from the code in the previous section:

```php
<?php
'labels' => array(
    'name' => 'Albums',
    'singular_name' => 'Album',
    'add_new' => 'Add New Album',
    'add_new_item' => 'Add New Album',
    'edit_item' => 'Edit Item',
    'new_item' => 'New Album',
    'view_item' => 'View Album',
    'search_items' => 'Search Albums',
    'not_found' => 'No Albums Found',
    'not_found_in_trash' => 'No Albums Found In Trash'
),
?>
```

Each of these labels is shown in some way within the admin to make for a better user experience:

- name — The plural name of the post type, which is sometimes used in the WordPress admin and by other plugins and themes.
- singular_name — The singular version of the name of the post type. It is also sometimes used in the WordPress admin and by other plugins and themes.
- add_new — The label used for the add new submenu item. The text defaults to Add New.
- add_new_item — Used as the button text on the main post listing page to add a new post. By default, the text is Add New Post/Page.
- edit_item — Used as the text for editing an individual post. Defaults to Edit Post/Page.
- new_item — Text for creating a new post. By default, it is set to New Post/Page.
- view_item — The text for viewing an individual post. It defaults to View Post/Page.
- search_items — Text displayed for searching the posts of this type. It defaults to Search Posts/Pages.
- not_found — The text shown when no posts were found in a search. By default, it displays No Posts/Pages Found.
- not_found_in_trash — The text shown when no posts are in the trash. Defaults to No Posts/Pages Found in Trash.
- parent_item_colon — Text shown when displaying a post’s parent. This text is used only with hierarchical post types and displays Parent Page: by default.

## Using Custom Capabilities

On some WordPress installations, there are several users, each with their own tasks to perform on the site. You need to keep this in mind when developing custom post types because site administrators often assign different user roles to editing and publishing content to specific sections of the site. Chapter 8, “Users,” covers how to manipulate roles and capabilities. However, when registering custom post types, you’ll likely want to set up custom capabilities for handling content.

The capability_type and capabilities arguments for the $args array in the register_post_type() function enable you to control this. capability_type gives you global control over the capabilities. The capabilities argument is an array that gives you specific control over individual capabilities.

Suppose you want to create custom capabilities for permission to these types of posts. The first option is to simply define the capability_type argument, which can automatically set each option in the capabilities array.

```php
<?php
 'capability_type' => 'album',
 ?>
```

This can create several default capabilities for editing, reading, deleting, and publishing posts of this type:

- edit_album
- edit_albums
- edit_others_albums
- publish_albums
- read_album
- read_private_albums
- delete_album

If you want full control over how each of these capabilities is named, you would use the capabilities argument instead of the capability_type argument as shown in the following code.

```php
<?php
 'capabilities' => array(
 'edit_post' => 'edit_album',
 'edit_posts' => 'edit_albums',
 'edit_others_posts' => 'edit_others_albums',
 'publish_posts' => 'publish_albums',
 'read_post' => 'read_album',
 'read_private_posts' => 'read_private_albums',
 'delete_post' => 'delete_album',
 ),
 ?>
