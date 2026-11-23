
Now you can enqueue it anytime needed:

```php
<?php
wp_enqueue_script( $handle );
?>
```

## Managing Styles in WordPress

This is outside the scope of this chapter but simply too similar not to be mentioned: You can add, register, and enqueue style sheets (that is, CSS files) the same way you add scripts, with similar functions accepting the same parameters:

- Core styles are defined in wp_default_styles() in file wp-includes/script-loader.php.
- Add styles with wp_enqueue_style().

## Where to Include Scripts

You now know that using wp_enqueue_script() you can elect to insert your script in the document header or at the end of the document body. How does this matter?

You've also read that it is important to insert your scripts only when needed, for instance on your plugin's settings page. How can you do this?

## Head? Footer? Inline?

The function wp_enqueue_script() can insert scripts in the <head> or near the closing </body> tag. But you can also insert them manually, echoing <script src="http://example.com/script.js"></script> in your code. Finally, you can also insert your script inline in your document.

Each situation has its preferred method:

## In the Head

The typical script inclusion adds a JavaScript library in the document <head>, as wp_enqueue_script() does by default:

```
<head>
<script type="text/javascript" src="/js/library.js"></script>
</head>
```

Doing so, the page elements may not be available to the script because they are not loaded yet. You can typically include here libraries and function definitions that can then be used later in the page.

## Near the Footer

The opposite alternative is to add the <script> tag near the end of the HTML document, hence usually in the footer of the page:

```
<script type="text/javascript" src="/js/script.js"></script>
</body>
</html>
```

This technique has been widely advocated by Yahoo! in its “Best Practices for Speeding Up Your Web Site” (see http://developer.yahoo.com/performance/rules.html). This rule can be effective if you need to include a third-party script that can potentially slow down or halt the rendering of your page while it loads and executes, for instance a widget hosted on another site. By adding it late in the page, the reader has a chance to actually view some page content before the widget halts the page rendering, making the overall experience less clunky.

## In the Page Content

Another way to add JavaScript in the page is to insert its <script> tag in an arbitrary location within the page:

```
<script type="text/javascript" src="/js/script.js"></script>
```

There are situations when you won't want to always load a script in the head or the footer. Back to Chapter 10, “The Shortcode API,” for a moment: In this chapter you’ve created a plugin that adds a Google map script only if the post contains the appropriate shortcode. Doing this, you load the script only if a post in the page needs it, instead of systematically loading it with wp_enqueue_script().

## Inline

The last option to add JavaScript is to add it inline in the document, instead of specifying the src attribute of the <script> tag:

```
<script type="text/javascript">
var something = 123;
doSomething();
</script>
```

You can also add small chunks of JavaScript inline, typically when it won’t clutter the page with too much inline content and does not justify making an external JavaScript file.

If you want to pay attention to HTML or XHTML code validation, remember to use the following syntax:

## VALID XHTML SYNTAX

```
<script type="text/javascript">
/* <![CDATA[ */
// content of your JavaScript goes here
/* ]]> */
</script>
```

## VALID HTML 5 SYNTAX

```
<script>
// content of your Javascript goes here
</script>
```

## Pondering the Best Option

The preferred JavaScript library to develop with WordPress is jQuery, which has a convenient method to state that a script should start executing only when the DOM (that is, the page elements) is ready. If you use jQuery's document ready method, it becomes rather unimportant if the script is loaded in the header, the footer, or anywhere in the page.

For scripts that you did not author and do not rely on such a DOM ready technique, it is still relevant to consider the best spot to load them.

## Adding Scripts Only When Needed

More important than where in the page to load a script is to load it only when needed. Doing so, you not only reduce site load, page rendering time, and bandwidth usage, but you also decrease the chances of having your scripts conflict with another script they don't relate with.

You can now code a plugin that performs this important task of adding a given script where needed and only where needed. Because the objective of this section is to learn how to target in WordPress specific pages for JavaScript inclusion, the scripts are simple `alert()` boxes to instantly identify which script has loaded.

## Getting the Location of Your Plugin's Scripts

Your plugin has to guess its own URL on the user install before it can add to pages the JavaScript it ships with. In Chapter 2, “Plugin Foundation,” you learned about an appropriate plugin folder structure, with a subdirectory for each type of file, as shown in Figure 12-3.

![](img/faa0d738571cb7845db4182d73d9a51c_371_0.png)

FIGURE 12-3

Assuming you follow this sane advice, the following snippet includes a file named `script.js` located within the `/js` subdirectory of your plugin directory:

```php
<?php
// guess current plugin directory URL
$plugin_url = plugin_dir_url( __FILE__ );

// Enqueue script
wp_enqueue_script( 'boj_script', $plugin_url . 'js/script.js' );
?>
```

This is a great snippet to reuse: It does not hardcode anything related to the user install specifics (location of the wp-content directory, for instance). The function plugin_dir_url() returns the URL directory path (with a trailing slash) for the plugin file passed as a parameter. (It will, for instance, return http://example.com/wp-content/plugins/bj_insertjs/).

> Never hardcode the path or URL of your plugin: You cannot assume where the wp-content folder will be on a user's install because it does not necessarily exist within the main WordPress directory. Instead, opt for this always safe snippet to guess your plugin's location, which works even if the user renames your plugin folder.

For this plugin you can use boj_insertjs as a prefix, and the plugin starts with defining its own script location:

```php
<?php
/*
Plugin Name: Add JavaScript
Plugin URI: http://example.com/
Description: Demonstrates how to properly insert JS into different pages
Author: Ozh
Author URI: http://wrox.com
*/

// URL to the /js directory of the plugin
define( 'BOJ_INSERTJS', plugin_dir_url( __FILE__ ) . 'js' );
```

Code snippet boj_insertjs/plugin.php

## Adding in Admin Pages

The general rule is that wp_enqueue_script() needs to be called early and before any content has been printed to the page. The hook and technique to use depends on where exactly you need the script.

The plugin can add a different script on various pages:

- One script on all admin pages
- One script only on the plugin settings page
- One script only on another plugin generated page under the Users menu
- One script only on the Edit Comments page

Because the script you want to add here concerns only the admin area, you can rely on a hook that occurs only in this context. Since you add a few pages in the admin menu, the hook admin_menu is a perfect candidate:

```
// Add new admin pages
add_action( 'admin_menu', 'boj_insertjs_add_page' );

// Add new admin pages
function boj_insertjs_add_page() {
```

Within this function you will now sequentially add the four scripts, as detailed in the following snippets:

```
// 1. Add JS to all the admin pages
wp_enqueue_script( 'boj-insertjs-1', BOJ_INSERTJS . '/admin.js' );
```

You enqueued a script that can load in all pages of the admin area, either built-in such as the dashboard or created by plugins:

```
// 2. Add a page under Settings
$settings = add_options_page( 'Insert JS', 'Insert JS', 'manage_options',
'boj_insertjs_settings', 'boj_insertjs_options_page' );
```

Now you added a menu entry using add_options_page(). Using the return value of this function call, you can hook into an interesting hook that is “load-$pagename” where the page name is a variable part:

```
// Add JS to the plugin setting page only
add_action( 'load-' . $settings, 'boj_insertjs_add_settings_script' );
```

This action fires only when loading the plugin settings page. Now create another plugin page, and use a different hook to also fire an action only on that page:

```
// 3. Add a page under Users
$users = add_users_page( 'Insert JS', 'Insert JS', 'manage_options',
'boj_insertjs_users', 'boj_insertjs_users_page' );

// 4. Add JS to the users page, with a different hook
add_action( 'admin_print_scripts-' . $users, 'boj_insertjs_add_users_script' );
// end of function boj_insertjs_add_page()
```

These two admin page specific actions now need to be defined: They will be regular wp_enqueue_script() calls:
