```
/* Close the author box. */
$author_box .= '</div>';
}

/* Append the author box to the content. */
if ( isset( $author_box ) )
    $content .= $content . $author_box;

/* Return the content. */
return $content;
}
?>
```

Code snippet boj-error-plugin-fixed.php

# ERROR LOGGING

WordPress offers another useful tool for debugging your site: error logging. This feature is an extension of the debugging process previously described. It creates an error log file that keeps track of issues as they happen on your WordPress installation.

This feature is useful for debugging issues with plugins because it logs each error into a specific file, which enables you to easily read through all issues at once. However, perhaps more important, this is useful for live sites. Generally, you wouldn't display debug messages on a live site, but you might want to keep track of them in a file that's hidden from the eyes of site visitors.

# Enabling Logging

By enabling error logging, you gain an easy way to keep track of all debug messages on your site. This can give you an exact debug message and the date/time the error occurred. Error log messages are saved in a debug.log file within the WordPress install's wp-content directory by default.

To enable error logging, you need to edit your WordPress install's wp-config.php file as you did in the debugging section. You turned wp_debug mode on in that section. Now, you need to turn on wp_debug_log by adding the following code to the file.

```
define( 'WP_DEBUG_LOG', true );
```

The debugging section of your wp-config.php file would now look like this:

```
define( 'WP_DEBUG', true );
define( 'WP_DEBUG_LOG', true );
```

What these two lines do is tell WordPress that you want to enable debugging and that debug messages should also be saved in an error log file.

You can also optionally disable the display of debug messages on the site and save them only in the debug file. This is a useful technique if you want to keep track of debug messages on a live site rather than a development install. To do this, you need to add two new lines to your wp-config.php file.