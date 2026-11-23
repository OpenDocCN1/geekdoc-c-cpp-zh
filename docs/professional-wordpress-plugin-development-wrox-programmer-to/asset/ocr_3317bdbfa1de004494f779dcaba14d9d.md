```
/* Display the HTML. */
echo $out;
}
?>
```

To filter the arguments, add a filter to `boj_posts_by_comments_args`. Suppose you want to change the default number of 10 posts to 15. You add a custom filter for this.

```
<?php
add_filter( 'boj_posts_by_comments_args', 'boj_change_posts_by_comments_args' );
function boj_change_posts_by_comments_args( $args ) {
    /* Change the value of the posts_per_page array key. */
    $args['posts_per_page'] = 15;
    /* Return the $args parameter. */
    return $args;
}
?>
```

To filter the final HTML output, add a filter to `boj_posts_by_comments`. Suppose you want to change the unordered list to an ordered list with a custom filter.

```
<?php
add_filter( 'boj_posts_by_comments', 'boj_change_posts_by_comments' );
function boj_change_posts_by_comments( $out ) {
    /* Change the opening <ul> to an <ol>. */
    $out = str_replace( '<ul', '<ol', $out );
    /* Change the closing </ul> to an </ol>. */
    $out = str_replace( '</ul>', '</ol>', $out );
    /* Return the filtered HTML. */
    return $out;
}
?>
```

# HOW TO FIND HOOKS

It would be nearly impossible to give a complete list of all the available hooks in WordPress. In earlier sections of this chapter, you learned about some of the more common action and filter hooks, but these sections cover only a small sampling of what WordPress has to offer.