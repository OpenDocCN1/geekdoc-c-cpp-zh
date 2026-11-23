```
} else {
    $content = 'this book';
}
}
return '<a href="http://www.amazon.com/dp/$asin">$Content</a>';
}
?>
```

Code snippet plugin_boj_sc3.php

What just happened?

+   1. You have registered another shortcode, using the tag `[amazon]` .
+   2. Your callback function, `boj_sc3_amazon()` , now expects two optional parameters: an array of attribute => value pairs, and a text string enclosed between the opening and the closing shortcodes.
+   3. The callback function can deal with all the combinations of missing ASIN attribute (Amazon Standard Identification Number) and/or book title: `[amazon]`, `[amazon asin="123*"]`, and `[amazon]awesome book[/amazon]` would flawlessly work.
+   4. Your shortcode can return arbitrary content, so remember to apply techniques you have learned in Chapter 6, "Plugin Security": Sanitize the ASIN to be only digits and make sure the book title can be safely displayed and your blog and won't break the `<a>` tag in which it is enclosed.

# Wrap Up: add_shortcode() and the callback Function

When you register a new shortcode, the two parameters define the square bracket tag pattern and the callback function:

```
<?php
add_shortcode( 'boj', 'boj_my_shortcode' );
?>
```

The callback function receives two parameters, empty if omitted: an array of attribute => value pairs, and a string of content enclosed within the opening and closing shortcode. Just as in HTML, the attributes are case-insensitive.

You can define default values just as in any other PHP function, and in the end the function must return something.

```
<?php
function boj_my_shortcode( $attr = array( 'var' => 'val' ), $content = 'book' ) {
    // $attr is an associate array
```