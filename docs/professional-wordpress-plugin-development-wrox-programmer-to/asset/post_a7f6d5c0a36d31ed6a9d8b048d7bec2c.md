
'http://example.com/script2.js',
 array( 'jquery-ui-tabs', 'jquery-ui-draggable' )
 });
 ?>

Here you have specified that the script depends on other scripts, which therefore need to be loaded before. These scripts are included in WordPress, so their handle is enough information. This single line outputs in the HTML document the following set of script includes :

```
<script type="text/javascript">
 <script src='http://example.com/wp-includes/js/jquery/jquery.js?ver=1.4.2'></script>
 <script type="text/javascript">
 <script src='http://example.com/wp-includes/js/jquery.ui.core.js?ver=1.7.3'></script>
 <script type="text/javascript">
 <script src='http://example.com/wp-includes/js/jquery.ui.tabs.js?ver=1.7.3'></script>
 <script type="text/javascript">
 <script src='http://example.com/wp-includes/js/jquery.ui.draggable.js?ver=1.7.3'></script>
 <script type="text/javascript">
 <script src='http://example.com/script2.js?ver=3.1'></script>
```

## Adding a Custom Script with a Version Number

Including version numbers with your scripts is often practical, and it is easy to accomplish.

```
<?php
 // Example 4: Add a custom script with version number
 function boj_js_add_script4() {
 wp_enqueue_script( 'boj3', 'http://example.com/script3.js', '', '1.3.3.7' );
 }
 ?>
```

This inserts the following bits to the document <head>:

```
<script type="text/javascript"
 src="http://example.com/script3.js?ver=1.3.3.7"></script>
```

If you maintain a plugin and update its JavaScript, keeping track of the version included is a good idea to avoid browser caching issues. Typically, you would, for instance, define a constant that holds the current plugin version and use this constant anywhere needed in your plugin.

## Adding Scripts in the Footer

By default, wp_enqueue_script() will output the corresponding <script> tag within the <head> of the resulting HTML document. Instead, you can elect to add it near the end of document with passing true as a last parameter:

```
<?php
 // Example 5: Add a custom script in the footer
 function boj_js_add_script5() {
 wp_enqueue_script( 'boj4', 'http://example.com/script4.js', '', '', true );
 }
 ?>
```

Example 5 adds the script near the closing `</body>` tag. The potential interest of adding a script to the page footer is discussed later in this chapter, in the section titled “Where To Include Scripts.”

> Injecting a script in the footer is possible if WordPress knows that it is currently rendering the footer. In the admin area, this always works, but for the blog part it requires the theme to use the `wp_footer()` function in its footer. Any good theme should do this, but be warned that bad themes exist!

## All Parameters at Once

As a wrap-up, you will now review a call to the function `wp_enqueue_script()` with all parameters used at once.

```
<?php
// Example 6: All parameters specified
function boj_js_add_script6() {
    wp_enqueue_script(
        'boj5',
        'http://example.com/script5.js',
        array( 'boj1' ),
        '6.6.6',
        true
    );
}
?>
```

This function call includes the script with version 6.6.6 in the footer. Notice how you have declared a dependency to script boj1, which is feasible because the script is now known by WordPress since example 2. Stating dependency to an unknown script would result in nothing being eventually included in the page.

## Default Core Scripts

As you’ve read in this chapter and may already know, WordPress comes with numerous core scripts. You will find these scripts in the following:

- /wp-includes/js and subdirectories for scripts either used on the public part (the site itself) or the admin backend
- /wp-admin/js and subdirectories for scripts WordPress uses in the admin area

All these core scripts exist in two versions: a minified .js file and a readable (commented and indented) .dev.js version. By default, the minified files are included to save bandwidth, but you can toggle this behavior for debugging purpose by adding the following line to your wp-config.php:

```
<?php
define( 'SCRIPT_DEBUG', true );
?>
```

Handles for all the core scripts are defined in the function wp_default_scripts() to be found in wp-includes/script-loader.php. Refer to this function source if you need to include a core script and need to know its handle. The most frequently used in plugins follow:

- 'jquery' for the jQuery framework
- jQuery components such as 'jquery-ui-core', 'jquery-ui-tabs', 'jquery-ui-sortable' or 'jquery-ui-draggable'
- 'thickbox' for the floating iframe (such as the one popping over when you want to upload an image in a post for instance), also known as a 'thickbox'

## Removing a Queued Script

If you want to prevent a script from loading, you can use function wp_dequeue_script() to remove it from the queue as follows:

```
<?php
add_action( 'init', 'boj_js_remove_queued' );

function boj_js_remove_queued() {
  // Don't include PrototypeJS
  wp_dequeue_script( 'prototype' );

  // Don't include a script added by another plugin
  wp_dequeue_script( 'some_script' );
}
?>
```

You can also use function wp_script_is( $handle ) to check if a script is registered and enqueued. This trick can be useful in the following, and unfortunately not hypothetical, scenario:

Imagine you've authored a new plugin with a neat settings page that makes good use of JavaScript and Ajax. Quickly, you start to receive support requests about JavaScript functionalities broken when another particular plugin is activated.

Indeed, it is not uncommon that plugin authors incorrectly add their scripts to all admin pages when it's actually needed only on their plugin settings page. (You'll see later in this chapter in the section "Adding Script Only When Needed" how to add scripts to selected particular pages.) Doing so, they can involuntarily break other plugins' settings pages.

At this point, you have two options to make your plugin compatible with the culprit:

- Either contact the other plugin authors and tell them to correctly insert their script only where needed; if you're lucky, they will update it.
- Or on your own plugin settings page, dequeue the conflicting script.

## Replacing a Core Script with Your Own

WordPress comes with its own scripts, but that does not mean you cannot replace them. For instance, instead of using the built-in jQuery framework, you can tell your sites to load it from Google’s Content Delivery Network (CDN). By doing so the end user will download the framework from a highly reliable server that is possibly geographically closer to your own server thanks to Google’s data centers. You will also increase the chances that the user already has the file in their cache and thus save bandwidth on your own server.

To do this, simply cut and paste the following snippet into all your plugins:

![](img/faa0d738571cb7845db4182d73d9a51c_368_0.png)

```
<?php
// Replace in-house jQuery with Google's one
add_action( 'init', 'boj_jquery_from_cdn' );
if ( !function_exists( 'boj_jquery_from_cdn' ) ) {
    function boj_jquery_from_cdn() {
    wp_deregister_script( 'jquery' );
    wp_register_script( 'jquery',
        'http://ajax.googleapis.com/ajax/libs/jquery/1.4.3/jquery.min.js'
    );
    }
}
?>
```

Code snippet boj_jquery_cdn.php

This snippet does the following:

- Early in the WordPress instantiation process (on action 'init'), the function boj_jquery_from_cdn() is called.
- This function (defined only if it does not already exist because you may have pasted this snippet in several plugins) deregisters jQuery as known by WordPress and then registers it again, this time with another script location.

The function wp_register_script() does not enqueue the script for inclusion in the page; it just “introduces” it to WordPress for later use if required.

## Registering and Enqueuing Scripts

If you need to enqueue the same script several times in a plugin, you can use the shorthand function wp_register_script() introduced in the previous paragraph.

First, define your script, using the same parameters as with function wp_enqueue_script():

```
<?php
wp_register_script( $handle, $src, $deps, $ver, $in_footer );
?>
