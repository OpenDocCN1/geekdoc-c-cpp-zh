Nearly each of these functions has at least one variable that you'll use: $domain. This is the unique variable used in the “Getting Your Plugin Ready for Translation” section: boj-plugin. The value of this variable enables WordPress to recognize it as a part of your plugin's translation files.

When viewing the core WordPress files, you'll likely notice that $domain is never set. WordPress uses the default, so your plugin should have a unique string to set it apart from the core.

# The __() Function

The __() function works by making your text ready for translation and returning it for use in PHP. In this example, you will assign the return value of __() to a PHP variable. Note that this function uses a double underscore, not a single underscore.

```
```php
<?php
$text = __( 'WordPress is a wonderful publishing platform.', 'boj-plugin' );
?>
```
```

# The _e() Function

_e() makes your text ready for localization. It works similarly to echo in PHP by displaying text on the screen. The $text variable is the content you want translated. Now add a fun message to the site’s footer using an action hook (see Chapter 3, “Hooks”).

```
```php
<?php
/* Hook our message function to the footer. */
add_action( 'wp_footer', 'boj_footer_message' );

/* Function that outputs a message in the footer of the site. */
function boj_footer_message() {
    /* Output the translated text. */
    _e( 'This site runs off the coolest platform ever &mdash; WordPress.',
    'boj-plugin' );
}
?>
```
```

# The esc_attr__() Function

esc_attr__() is the internationalization equivalent of the esc_attr() WordPress function (see Chapter 6, “Plugin Security”). It escapes HTML attributes, so anything passed to it won’t break HTML validation standards or open a site up to potential security vulnerabilities.

esc_attr__() returns the translation for use in PHP. Now create a function that returns a link to a terms of service page on an example site and display it.