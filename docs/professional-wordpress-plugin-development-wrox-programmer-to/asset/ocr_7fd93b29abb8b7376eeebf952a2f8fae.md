New hooks are always added with new versions of WordPress. Keeping track of changes in the core code from version to version can help you stay on top of new hooks that you can use within your plugins.

# Searching for Hooks in the Core Code

As a plugin developer, you should become familiar with the core WordPress code. Looking for hooks is a great way to start familiarizing yourself with how WordPress works. There’s no better process for understanding how PHP code works than actually looking at the code and following each statement made within the code.

An easy way to search for hooks is to open a file from the wordpress folder in your preferred text editor and run a text search for one of four function names.

+   - do_action
+   - do_action_ref_array
+   - apply_filters
+   - apply_filters_ref_array

Those are the functions you learned to use earlier in the chapter. Each function creates a hook, so by searching for one of those strings, you can find new hooks in WordPress.

# Variable Hooks

When searching for hooks throughout the core WordPress code, you will come across what’s known as “variable hooks.” Normally, hook names are a static string of text. However, variable hook names change based on a specific variable.

A good example of this is the load-$pagenow action hook. The $pagenow variable changes depending on the WordPress admin page currently viewed. The hook looks like the following in the core code.

```
```php
<?php
do_action( 'load-$pagenow' );
?>
```
```

The $pagenow variable will become the page name being viewed. For example, the hook for the new post page in the admin would be load-post-new.php and the hook on the edit posts screen would be load-post.php. This enables plugins to run code only for specific page views in the admin.

WordPress has several action and filter hooks with variables as part of the hook name. Generally, these hook names change to provide context to plugin developers so that they can execute code only when specific circumstances are met. It is important to keep this in mind when searching for just the right hook to use in your plugin.

# Hook Reference Lists

Although searching for hooks within the core code can be beneficial to your learning experience, sometimes you may find it easier to access some of the publicly available reference lists on the Web. These lists can sometimes save you time and may also have descriptions about the hook.