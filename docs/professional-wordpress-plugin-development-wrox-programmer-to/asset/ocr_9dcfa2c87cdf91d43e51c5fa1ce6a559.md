```
//display the widget
function widget( $args, $instance ) {
    extract( $args );

    echo $before_widget;

    // Load the widget options
    $title = apply_filters( 'widget_title', $instance['title'] );
    $siteid = empty( $instance['siteid'] ) ? 1 : $instance['siteid'];
    $disp_number = empty( $instance['disp_number'] ) ? 5 : $instance['disp_number'];

    //display the widget title
    if ( !empty( $title ) ) { echo $before_title . $title . $after_title . };

    echo '<ul>';
```

First, extract the `$args` variable to gain access to the global theme values like `$before_widget` and `$after_widget`. Next load the widget settings. The `$siteid` and `$disp_number` variables are both using a ternary operator to set their values. This means if the option value is empty it will be set to a default value. `$siteid` would default to 1, and `$disp_number` would default to 5.

Now display the `$title`, surrounded by the `$before_title` and `$after_title` global theme values. Now it's time to display the recent posts from the site saved in the widget.

```
//switch to site saved
switch_to_blog( absent( $siteid ) );

//create a custom loop
$recentPosts = new WP_Query();
$recentPosts->query( 'posts_per_page=' .
    absint( $disp_number ) );

//start the Custom Loop
while ( $recentPosts->have_posts() ) :
    $recentPosts->the_post();

//display the recent post title with link
    echo '<li><a href="' . get_permalink() . '">'
    . get_the_title() . '</a></li>';

endwhile;

//restore the current site
restore_current_blog();

echo '</ul>';
echo $after_widget;

}
}
```