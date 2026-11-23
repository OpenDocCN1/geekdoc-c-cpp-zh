```
else {
	$output = '<p>No albums have been published.';
}
/* Return the music albums list. */
return $output;
}
?>
```

Code snippet boj-post-type-loop.php

This custom loop can output a list of items similar to the list shown in Figure 11-3 if any new albums have been published.

The most important part of the previous code is the post_type argument in the array passed to WP_Query. It must be set to the name of your post type. In this case, you used music_album for this value because it is your post type's name.

The only limit to how you can display posts of custom post types is your PHP development skills. You can use The Loop to display posts in any manner you want. You can display them in widgets (refer to Chapter 4) or create a shortcode as you did in the previous code (see Chapter 10, “The Shortcode API”). It’s entirely dependent on what you want your plugin to do.

+   • Gettin’ Funky With WordPress
+   • In Love With Plugins
+   • Lovin’ WordPress
+   • Rockin’ WordPress
+   • The WordPress Blues
+   • WordPress Redneck

FIGURE 11-3

# Retrieving Custom Post Type Content

WordPress has several functions for retrieving content of posts. This section focuses on the most common functions for retrieving post data; however, other functions exist for getting other data about the post. You should always use these functions within The Loop, which is what you created in the previous section. Typically, WordPress themes use these functions to display content on the front end of the site; however, your plugin may need them to display posts.

# the_title

This function displays the title of the post. It displays something only if a title is given for the post. For example, if your plugin doesn’t set title in the supports argument for register_post_type(), you wouldn’t use this function to display a title. It accepts three parameters.

```
<?php
the_title( $before, $after, $echo );
?>
```

+   ▶ $before — Content to display before the post title. This defaults to an empty string.
+   ▶ $after — Content to display after the post title. This defaults to an empty string.
+   ▶ $echo — Whether to print the title to the screen or return it for use in PHP code. By default, it is set to true.