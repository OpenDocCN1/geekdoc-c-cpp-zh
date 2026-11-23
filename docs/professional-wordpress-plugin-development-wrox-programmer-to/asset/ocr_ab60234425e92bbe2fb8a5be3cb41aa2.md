```
<?php
function boj_display_blog_name() {
    printf(
        __( 'The name of your blog is %s.', 'boj-plugin' ),
        get_bloginfo( 'name' )
    );
}
?>
```

Now create a function that returns the tagline of the site in a sentence using the sprintf() function.

```
<?php
function boj_get_blog_tagline() {
    return sprintf(
        __( 'The tagline of your site is %s.', 'boj-plugin' ),
        get_bloginfo( 'description' )
    );
}
?>
```

Sometimes you need multiple placeholders in one text string. Luckily, both printf() and sprintf() handle this wonderfully. The big difference here is that you shouldn't use %s. It's best to use numbered placeholders instead because the order of words in other languages may be different than your own.

In the following example, you use multiple placeholders to display a sentence depending on the number of posts published on the blog, along with the blog title.

```
<?php
function boj_display_blog_name_and_post_count() {
    /* Get the number of posts. */
    $count_posts = wp_count_posts();

    /* Get the number of published posts. */
    $count = $count_posts->publish;

    /* Get the site name. */
    $site_name = get_bloginfo( 'name' );

    /* Display a sentence based on the number of posts published. */
    printf(
        _n(
            'There is %1$s post published on %2$s.',
            'There are %1$s posts published on %2$s.',
            $count,
            'boj-plugin'
        ),
        $count, $site_name
    );
}
?>
```