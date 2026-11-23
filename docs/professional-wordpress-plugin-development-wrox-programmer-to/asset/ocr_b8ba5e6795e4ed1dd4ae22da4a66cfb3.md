```
<?php
// In wp-includes/shortcodes.php
add_filter( 'the_content', 'do_shortcode', 11 );
?>
```

# Recursive Shortcodes

It can happen that the content enclosed in a shortcode may contain other shortcodes. For instance, you can register [b] and [i] to display bold and italic text, and it should work with a nested structure such as "[b]some [i]text[/i] here[/b]".

This is no problem because the callback function of a shortcode can recursively call `do_shortcode()` :

![](bbox=[0.1, 0.33, 0.15, 0.38])

```
<?php
// add shortcodes [b] and [i]
add_shortcode( 'b', 'boj_sc5_italic' );
add_shortcode( 'i', 'boj_sc5_bold' );

// callback function: return bold text
function boj_sc5_bold( $attr, $content ) {
    return '<strong>' . do_shortcode( $content ) . '</strong>';
}

// callback function: return italic text
function boj_sc5_italic( $attr, $content ) {
    return '<em>' . do_shortcode( $content ) . '</em>';
}
?>
```

Code snippet plugin_boj_sc5.php

Each callback function applies shortcodes to its enclosed text to make sure each shortcode is processed.

# A “bb code” for Comments Plugin

You can now code a new plugin to enable BB-like tags in comments: Instead of using regular HTML tags such as <a> or <b>, commenters need to use [url] and [b] like in most forums.

The plugin will also have the following traits:

+   It should not change how authors write their posts (with HTML tags as usual).

+   It should not apply to comments shortcodes otherwise registered for posts, such as [amazonimage] in your previous plugin or [gallery].