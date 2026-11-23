# # URL Paths

Functions are also available to help determine URLs in WordPress. Following is a list of those functions:

+   - `plugins_url()` — Full plugins directory URL (for example, http://example.com/wp-content/plugins)
+   - `includes_url()` — Full includes directory URL (for example, http://example.com/wp-includes)
+   - `content_url()` — Full content directory URL (for example, http://example.com/wp-content)
+   - `admin_url()` — Full admin URL (for example, http://example.com/wp-admin/)
+   - `site_url()` — Site URL for the current site (for example, http://example.com)
+   - `home_url()` — Home URL for the current site (for example, http://example.com)

The `site_url()` and `home_url()` functions are similar and can lead to confusion in how they work. The `site_url()` function retrieves the value as set in the wp_options table value for siteurl in your database. This is the URL to the WordPress core files. If your core files exist in a subdirectory /wordpress on your web server, the value would be http://example.com/wordpress.

The `home_url()` function retrieves the value for home in the wp_options table. This is the address you want people to visit to view your WordPress web site. If your WordPress core files exist in /wordpress, but you want your web site URL to be http://example.com the home value should be http://example.com.

The `plugins_url()` function will be one of your best friends when building plugins in WordPress. This function can help you easily determine the full URL to any file within your plugin directory.

```
<?php plugins_url( $path, $plugin ); ?>
```

# ### Parameters:

+   - `$path` - (string) (optional) — Path relative to the plugins URL
+   - `$plugin` - (string) (optional) — Plugin file that you want to be relative (that is, pass in `__FILE__`)

For example, say you want to reference an image file to use as an icon in your plugin. You could easily accomplish this using the following example:

```
<?php
echo '<img src="' . plugins_url( 'images/icon.png', __FILE__ ) . '">';
?>
```

The first parameter value you pass to the function is the relative path to the image file you want to include. The second parameter is the plugin file that you want to be relative, which in this case you