
```php
$categories = array();
foreach ( $terms as $term )
    $categories[] = $term->term_id;

/* Query posts with the same categories from the database. */
$loop = new WP_Query(
    array(
        'cat__in' => $categories,
        'posts_per_page' => 5,
        'post__not_in' => array( get_the_ID() ),
        'orderby' => 'rand'
    )
);

/* Check if any related posts exist. */
if ( $loop->have_posts() ) {

    /* Open the unordered list. */
    $content .= '<ul class="related-posts">';

    while ( $loop->have_posts() ) {
        $loop->the_post();

        /* Add the post title with a link to the post. */
        $content .= '<li><a href="' . get_permalink() . '">' . $title . '</a></li>';
    }
}

/* Close the unordered list. */
$content .= '</ul>';

/* Reset the query. */
wp_reset_query();

/* Return the content. */
return $content;
}
?>
```

## the_title

Post titles are almost as important as the post content, which makes the_title a popular filter hook for use. You can use this hook to add information or overwrite completely.

One useful filter to use for the_title is a function to strip HTML tags from it. Users sometimes add tags here that can mess up the formatting of title on output. Using the following code, you can strip all tags a user might use when writing a post title.

```php
<?php
add_filter( 'the_title', 'boj_strip_tags_from_titles' );
function boj_strip_tags_from_titles( $title ) {
    $title = strip_tags( $title );
    return $title;
}
?>
```

## comment_text

The comment_text hook is often a useful filter hook because comments typically play a large role for blogs and other types of sites.

With the next code example, you check if a comment was made by a registered user on the site. If the user is registered, you can append a paragraph that prints the user's role for the site (see Chapter 8, "Users").

```php
<?php
add_filter( 'comment_text', 'boj_add_role_to_comment_text' );
function boj_add_role_to_comment_text( $text ) {
    global $comment;
    /* Check if comment was made by a registered user. */
    if ( $comment->user_id > 0 ) {
        /* Create new user object. */
        $user = new WP_User( $comment->user_id );
        /* If user has a role, add it to the comment text. */
        if ( is_array( $user->roles ) )
            $text .= '<p>User Role: ' . $user->roles[0] . '</p>';
    }
    return $text;
}
?>
```

## template_include

template_include is a sort of catchall filter hook for many other, more specific filter hooks.

- front_page_template
- home_template
- single_template
- page_template
- attachment_template
- archive_template
- category_template
- tag_template
- author_template
- date_template
- archive_template
- search_template
- 404_template
- index_template

It is used after the theme template file for the current page has been chosen. WordPress chooses a template based on the page currently viewed by a reader. You can add a filter for each of the individual filter hooks or filter them all at the end with the template_include hook.

Suppose you wanted to build a custom template hierarchy to allow themes to use templates based on your plugin’s criteria instead of the normal WordPress template hierarchy. The template_include and the other hooks in the previous list enable you to do this.

Using the next example code, you check if a template exists for single posts by category. By default, WordPress looks for a single.php file first and then falls back to index.php if it doesn’t exist. Your function looks for a file called single-category-$slug.php ($slug is the category slug), so if a user has a category with the slug of “art” and a template named single-category-art.php in their theme, this file will be used in lieu of single.php.

```php
<?php
add_filter( 'single_template', 'boj_single_template' );
function boj_single_template( $template ) {
    global $wp_query;

    /* Check if viewing a singular post. */
    if ( is_singular( 'post' ) ) {
        /* Get the post ID. */
        $post_id = $wp_query->get_queried_object_id();
    }

    /* Get the post categories. */
    $terms = get_the_terms( $post_id, 'category' );

    /* Loop through the categories, adding slugs as part of the file name. */
    foreach ( $terms as $term ) {
        $templates[] = "single-category-{$term->slug}.php";
    }

    /* Check if the template exists. */
    $locate = locate_template( $templates );

    /* If a template was found, make it the new template. */
    if ( !empty( $locate ) )
        $template = $locate;
    }

    /* Return the template file name. */
    return $template;
}
?>
```

![](img/faa0d738571cb7845db4182d73d9a51c_71_0.png)

Code snippet boj-single-template.php

## USING HOOKS FROM WITHIN A CLASS

Throughout this chapter, you've seen many examples of using action and filter hooks with PHP functions. When adding a method of a class as an action or filter, the format of the calls to add_action() and add_filter() is slightly different.

In general, plugins most often use functions as actions and filters rather than class methods. However, there will be cases in which using a class will be beneficial to your plugin, and you will need to know how to register methods for hooks from within the class.

Take a look at a basic function registered for an action hook, which was covered in detail in the section on actions earlier in the chapter.

```php
<?php
add_action( $tag, $function_to_add );
?>
```

When using a method such as $function_to_add from within a class, you must change $function_to_add to an array with @this as the first argument and the method name as the second argument.

```php
<?php
add_action( $tag, array( &$this, $method_to_add ) );
?>
```

The same is true for filter hooks as well. A function added to a filter hook would normally look like this:

```php
<?php
add_filter( $tag, $function_to_add );
?>
```

When using a class method as a filter, you must also change the $function_to_add parameter.

```php
<?php
add_filter( $tag, array( &$this, $method_to_add ) );
?>
```

In the following example, you build a class that has a constructor method, a method used as an action, and a method used as a filter. The add_filters() method checks if the reader is currently viewing a singular post view. If true, the content() method appends the last modified date of the post to the post content.

![](img/faa0d738571cb7845db4182d73d9a51c_73_0.png)

```php
<?php
class BOJ_My_Plugin_Loader {
	/* Constructor method for the class. */
	function BOJ_My_Plugin_Loader() {
		/* Add the 'singular_check' method to the 'template_redirect' hook. */
		add_action( 'template_redirect', array( &$this, 'singular_check' ) );
	}
	/* Method used as an action. */
	function singular_check() {
		/* If viewing a singular post, filter the content. */
		if ( is_singular() )
			add_filter( 'the_content', array( &$this, 'content' ) );
	}
	/* Method used as a filter. */
	function content( $content ) {
		/* Get the date the post was last modified. */
		$date = get_the_modified_time( get_option( 'date_format' ) );
		/* Append the post modified date to the content. */
		$content .= '<p>Post last modified: ' . $date . '</p>';
		/* Return the content. */
		return $content;
	}
}

$boj_myplugin_loader = new BOJ_My_Plugin_Loader();
?>
```

Code snippet boj-class-books.php

## CREATING CUSTOM HOOKS

Not only can plugins take advantage of the core code’s built-in hooks, but they can also create custom hooks for use by other plugins and themes. Doing so can be especially beneficial with code when it’s okay to change the output of that code.

Your plugin would use one of four available functions for creating custom action hooks.

- do_action()
- do_action_ref_array()
- apply_filters()
- apply_filters_ref_array()

You would use the first two functions for creating custom action hooks and the next two functions for creating custom filter hooks.

## Benefits of Creating Custom Hooks

Custom hooks make your plugin more flexible, allow it to be extended by others, and gives you the ability to hook into the execution of various processes throughout your plugin within the plugin itself. Using custom hooks also keep users from editing your work directly. The importance of this is that when you provide an update for the plugin, users won't lose any modifications they've made.

## Custom Action Hook Example

In this custom action hook example, you create a plugin setup function. The function defines a constant that can be altered. Other plugins may also execute any code they want on the hook. You provide it so that they have an opportunity to run code at that point.

```php
<?php
add_action( 'plugins_loaded', 'boj_myplugin_setup' );

function boj_myplugin_setup() {
    /* Allow actions to fire before anything else. */
    do_action( 'boj_myplugin_setup_pre' );

    /* Check if the root slug is defined. */
    if ( !defined( 'BOJ_MYPLUGIN_ROOT_SLUG' ) )
        define( 'BOJ_MYPLUGIN_ROOT_SLUG', 'articles' );
}
?>
```

Other plugins or themes may hook into boj_myplugin_setup_pre and execute any function. Suppose you want to change the BOJ_MYPLUGIN_ROOT_SLUG constant from "articles" to "papers." You can create a custom action to add to the hook.

```php
<?php
add_action( 'boj_myplugin_setup_pre', 'boj_define_myplugin_constants' );

function boj_define_myplugin_constants() {
    define( 'BOJ_MYPLUGIN_ROOT_SLUG', 'papers' );
}
?>
```
