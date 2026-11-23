```
echo strip_shortcodes( $content );

/* Result:
   Some existing shortcodes:
   These don't exist: [bleh] [123]
   */
   ?>
```

# shortcode_atts()

This function can be used to compare user attributes against a list of supported attributes and fill in defaults when needed.

For instance, look at how the built-in shortcode [gallery] works. Its callback function is gallery_shortcode(), which processes the shortcode attributes like so:

```
<?php
function gallery_shortcode( $attr ) {
    // Define supported attributes and their default values
    $defaults = array(
        'order'     => 'ASC',
        'orderby'   => 'menu_order ID',
        'id'        => post+ID,
        'itemtag'   => 'dl',
        'icontag'   => 'dt',
        'captiontag' => 'dd',
        'columns'   => 3,
        'size'      => 'thumbnail',
        'include'   => '',
        'exclude'   => ''
    );
    // Filter user entered attributes and set default if omitted
    $atts = shortcode_atts( $defaults, $attr );
    // [...] code continues ...
    // File: wp-includes/media.php
}
?>
```

After the exhaustive list of supported attributes and their default values is set in array $defaults, it is combined with the user input attributes in array $attr, and any unknown attribute is ignored.

# do_shortcode()

The function do_shortcode() searches the string content passed as its parameter for shortcodes, and processes them. When WordPress initializes, it hooks the filter 'the_content' to this function, so that post contents are taken care of: