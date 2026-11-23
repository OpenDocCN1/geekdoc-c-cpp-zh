```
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
        $content .= '<li><a href="' . get_permalink() . '">' .
            '<>' . $title . '</>' .
            '<a></li>',
        false
    );
}

/* Close the unordered list. */
$content .= '</ul>';

/* Reset the query. */
wp_reset_query();
}

/* Return the content. */
return $content;
}
?>
```

# the_title

Post titles are almost as important as the post content, which makes the_title a popular filter hook for use. You can use this hook to add information or overwrite completely.

One useful filter to use for the_title is a function to strip HTML tags from it. Users sometimes add tags here that can mess up the formatting of title on output. Using the following code, you can strip all tags a user might use when writing a post title.