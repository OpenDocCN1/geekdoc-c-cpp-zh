
## Easier to Share and Reuse

Plugins are easy to share with others. It's much easier to share a plugin than tell someone to modify specific lines of code in your theme or WordPress. Using plugins also makes it easy to use the same functionality across multiple sites. If you find a group of plugins that you like, you can easily install them on every WordPress web site you create.

## Plugin Sandbox

When you activate a broken plugin in WordPress, it won't break your site. If the plugin triggers a fatal error, WordPress automatically deactivates the plugin before it has a chance to. This fail-safe feature makes it less risky when activating and testing out new plugins. Even if the plugin does cause a white screen of death (error message), you can easily rename the plugin folder, and WordPress deactivates the plugin. This makes it impossible for a rogue plugin to lock you out of your own site because of an error.

On the other hand, if you were to hack the WordPress core, you can most certainly cause fatal errors that will crash your web site. This can also include making unrecoverable damage to WordPress.

## Plugin Community

A huge community is centered around plugin development, sharing knowledge and code, and creating wonderful plugins. Getting involved in the community is a great way to take your plugin development skills to the next level. Chapter 18, “The Developer Toolbox,” covers many of these resources.

## INSTALLING AND MANAGING PLUGINS

All plugin management in WordPress happens under the Plugins screen in the WordPress Dashboard, as shown in Figure 1-2.

The menu shown in Figure 1-2 is available only to administrators in WordPress, so nonadministrators cannot see this menu. If you use the Multisite feature of WordPress, the Plugins menu is hidden by default. You need to enable the menu under Network Admin → Settings.

![](img/faa0d738571cb7845db4182d73d9a51c_28_0.png)

## Installing a Plugin

WordPress features three different methods for installing a new plugin. Your server setup dictates which method is the best to use.

The first method uses the built-in auto installer. This method enables you to search the Plugin Directory on WordPress.org directly from the admin dashboard of your WordPress web site. After you find a plugin to install, simply click the Install link, and the plugin automatically downloads and installs.

The second method uses the zip uploader. Zipped plugin files can be uploaded, extracted, and installed by WordPress. To use this method click the Upload link at the top of the Install Plugins page. Click the Browser button and select the plugin zip file you want to install. After you select the plugin, click the Install Now button, as shown in Figure 1-3.

![](img/faa0d738571cb7845db4182d73d9a51c_29_0.png)

FIGURE 1-3

The third and final method to install a plugin in WordPress uses File Transfer Protocol (FTP). Using FTP is simply connecting to your web server using an FTP client and manually uploading the plugin to your WordPress installation. To use this method upload the uncompressed plugin folder or file to the wp-content/plugins directory on your web server.

## Managing Plugins

After you install a plugin in WordPress, you can manage it, along with all other plugins, under the Plugins > Plugins screen. Here you can find a list of all plugins, active or not, available in your WordPress installation. You can easily activate, deactivate, edit, update, and delete plugins from this screen.

The Plugin screen also features bulk actions for activating, deactivating, updating, and deleting plugins. Check all the plugins you want to manage and then select the appropriate bulk action from the drop-down menu. This process makes managing multiple plugins a breeze!

## Editing Plugins

WordPress features a built-in plugin editor under the Plugins > Editor screen. The plugin editor enables you to view and edit the source code of any plugin installed in WordPress. Keep in mind you can only edit the source code if the plugin file is writeable by the web server, otherwise you can only view the code.

To use the editor, select the plugin from the drop-down menu on the top-left portion of the Edit Plugins page. The editor lists all files associated with the selected plugin. There is also a documentation lookup feature making it easy to research a specific function's purpose in the plugin you are reviewing.

> A word of caution when using the built-in plugin editor: A browser doesn't have an Undo button. There is also no code revision history, so one bad code edit can crash your entire site with no way to revert the changes back. It's best to use the code editor for reference only and never use it to edit your plugin files.

## Plugin Directories

A lesser known fact is WordPress actually features two plugin directories. The primary plugin directory is located under wp-content/plugins in a standard WordPress installation. The second, lesser known, plugin directory is located under wp-content/mu-plugins. The mu-plugins directory, which stands for Must-Use, is not auto-created by WordPress, so it must be manually created to be used.

The primary difference between the two is the mu-plugins directory is for plugins that are always executed. This means any plugin included in this directory will automatically be loaded in WordPress and across all sites in the network if you run Multi-site.

> The mu-plugins directory will not read plugins in a subfolder, so all plugins must be individual files or must include additional files that exist in a subdirectory. Any plugin files in a subfolder will be ignored unless included in the primary plugin file.

## Types of Plugins

WordPress features a few different types and statuses for plugins, as shown in Figure 1-4.

![](img/faa0d738571cb7845db4182d73d9a51c_30_0.png)

FIGURE 1-4

- Active — Plugin is active and running in WordPress.
- Inactive — Plugin is installed but not active. No code from the plugin is executed.
- Must-Use — All plugins installed in the wp-content/mu-plugins directory. All Must-Use, or MU, plugins are loaded automatically. The only way to deactivate an MU plugin is to remove it completely from the directory.
- Drop-ins — Core functionality of WordPress can be replaced by Drop-in plugins. These plugins are a specifically named PHP files located in the wp-content directory. If WordPress detects one of these files, it will be auto-loaded and listed under the Drop-in filter on the Plugin screen. Currently ten Drop-in plugins are available:
  - advanced-cache.php — Advanced caching plugin
  - db.php — Custom database class
  - db-error.php — Custom database error message
  - install.php — Custom installation script
  - maintenance.php — Custom maintenance message
  - object-cache.php — External object cache
  - sunrise.php — Advanced domain mapping
  - blog-deleted.php — Custom blog deleted message
  - blog-inactive.php — Custom blog inactive message
  - blog-suspended.php — Custom blog suspended message

The last four drop-in plugins are specific to the WordPress Multisite feature. A standard WordPress installation will have no use for these plugins.

When developing a new plugin, determine what type of plugin you want to create before you start the development process. Most plugins will be standard WordPress plugins, but occasionally you might need to create a Must-Use or Drop-in specific plugin.

## Testing Plugin Functionality

On occasion you may want to test some plugin functionality without actually creating a plugin to do so. Many developers will place code directly in the wp-config.php file to do so. This is a bad technique and should not be used because when the config file is parsed and loaded, WordPress is not wholly instantiated yet.

Instead of hacking wp-config.php, make a test.php file with the following code snippet and place it in your WordPress root directory:

![](img/faa0d738571cb7845db4182d73d9a51c_31_0.png)

```
<?php
// Load the WordPress Environment
// define( 'WP_DEBUG', true ); /* uncomment for debug mode */
require( './wp-load.php' );
// require_once( './wp-admin/admin.php' ); /* uncomment for is_admin() */
?>
<pre>
<?php
/* test stuff here */
var_dump( is_admin() );
?>
</pre>
```

Code snippet test.php

This is a quick way to load all of the required WordPress functions to test plugin functionality without actually creating a plugin. As you can see wp-load.php is included at the beginning of the file. You can also include wp-admin/admin.php if you want to test admin side functionality. Once you have included the required WordPress core files, you want to test any code that would otherwise exist reside in your plugin. Don't forget to remove your test.php file when you are done testing.

## SUMMARY

In this chapter you learned what about plugins and how they can interact with WordPress using the available APIs. The major advantages to using plugins and why plugin functionality shouldn't always be included in a theme was discussed. Installing and managing plugins in the WordPress admin dashboard was covered.

Now that you understand how plugins work in WordPress, it's time to create the plugin foundation!
