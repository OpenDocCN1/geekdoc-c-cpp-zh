can simply send in the PHP constant __FILE__. The preceding code would generate the HTML img tag as follows:

```
<img src="http://example.com/wp-content/plugins/my-custom-plugin/images/icon.png">
```

Following are some of the advantages to using the plugins_url() function to determine plugin URLs:

+   > Supports the mu-plugins plugin directory.
+   > Auto detects SSL, so if SSL is enabled in WordPress, the URL returned would contain https.
+   > Uses the WP_PLUGIN_URL constant, meaning it can detect the location of the plugin even if the user has moved it to a custom location.
+   > Supports Multisite using the WPMU_PLUGIN_URL constant.

# ACTIVATE/DEACTIVATE FUNCTIONS

WordPress features some common functions you can use in all plugins that you develop. This section covers the activate and deactivate functions.

# Plugin Activation Function

The plugin activation function is triggered when, you guessed it, a plugin is activated in WordPress. This function is called register_activation_hook(). Using this function is a great way to set some default options for your plugin. It can also verify that the version of WordPress is compatible with your plugin. The function accepts two parameters as shown here:

```
<?php register_activation_hook( $file, $function ); ?>
```

# Parameters:

+   > $file - (string) (required) — Path to the primary plugin file
+   > $function - (string) (required) — The function to be executed when the plugin is activated

Now look at an example of this function in action:

```
<?php
register_activation_hook( __FILE__, 'boj_myplugin_install' );

function boj_myplugin_install() {
    //do cool activation stuff
}
?>
```

The first parameter you send the function is the path to your file, using the __FILE__ constant. This is a PHP constant that always contains the absolute path to the file it is called from. The second parameter is the unique function you want to call when your plugin is activated.