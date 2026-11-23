Using __return_empty_array is important here. WordPress will expect the value returned to be an array, so returning something other than an array would result in a PHP error.

The WordPress functions for quickly returning values can come in handy when developing plugins. It's always important to check the core code to see what value is expected after filters have been applied. Each scenario will call for a specific return value type:

+   - __return_false — Returns the Boolean value of false.
+   - __return_true — Returns the Boolean value of true.
+   - __return_empty_array — Returns an empty PHP array.
+   - __return_zero — Returns the integer 0.

These are simply a few functions WordPress makes available for use within plugins. If you find yourself writing one-line functions just to return a single value to a filter hook, you have the option of creating your own functions for handling this if the previous list of functions doesn't cover your use case.

# Commonly Used Filter Hooks

WordPress has hundreds of filter hooks for use by plugin developers. Narrowing these down to a small list of some commonly used hooks doesn't come close to accurately representing what a plugin can accomplish by using the hook system. In this section, you learn how to use some of the more common filter hooks that plugin developers use in their plugins.

# the_content

If there's one filter hook that plugin authors use more than any other, it is the_content. Without content, a site would be essentially useless. It is the most important thing displayed on the site, and plugins use this hook to add many features to a site.

The the_content hook passes a post's content to any filters registered for it. Filters then manipulate the content, usually for extra formatting or to append additional information about the post.

With the next code example, you append a list of related posts by post category to the_content for a reader to see when viewing a single post.

![](bbox=[0.11, 0.71, 0.16, 0.76])

```
<?php
add_filter( 'the_content', 'boj_add_related_posts_to_content' );

function boj_add_related_posts_to_content( $content ) {
    /* If not viewing a singular post, just return the content. */
    if ( ! is_singular( 'post' ) )
        return $content;

    /* Get the categories of current post. */
    $terms = get_the_terms( get_the_ID(), 'category' );

    /* Loop through the categories and put their IDs in an array. */
```