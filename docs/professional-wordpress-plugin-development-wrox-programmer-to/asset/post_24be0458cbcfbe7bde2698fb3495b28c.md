
Inline documentation is an ongoing process. All new functions added to WordPress are documented using this process. Helping to document existing functions is a great way to dive into core contributing to WordPress.

## Finding Functions

Now that you understand how to use inline documentation to learn functions in WordPress, you need to know how to find those functions. To start make sure you have downloaded the latest version of WordPress to your local computer. You will be searching through these code files for functions.

Every core file, excluding images, can be viewed in a text editor program. When choosing a text editor to use, make sure it supports searching within files. You can find an extensive list of text editors on the Codex at http://codex.wordpress.org/Glossary#Text_editor.

When searching through the core WordPress files for a specific function, you need to make sure calls to that function are filtered out, or you may get hundreds of results. The easiest way to do this is include the word “function” at the start of your search. For example, to find wp_insert_post() simply search for “function wp_insert_post().”

> Remember not everything in WordPress is a function. If you don’t get any results, remove the word “function” from your search. Also remember to search all files (*.*) and not just .txt files, which many text editors default to.

## Common Core Files

Many of the functions you use in your plugins are located in specific core files. Exploring these files is a great way to find new and exciting functions to use in your plugins.

The wp-includes folder features many of the files used for public side functions — that is, functions used on the public side of your Web site.

### Formatting.php

The formatting.php file contains all WordPress API formatting functions, such as the following:

- `esc_*()` — Includes all escaping functions in this file
- `is_email()` — Verifies an email address is valid
- `wp_strip_all_tags()` — Strips all HTML tags, including script and style, from a string

### Functions.php

The functions.php file contains the main WordPress API functions. Plugins, themes, and the WordPress core use these functions, for example:

- `_option()` — Adds, updates, deletes, and retrieves options
- `current_time()` — Retrieves the current time based on the time zone set in WordPress
- `wp_nonce_*()` — Creates nonce values for forms and URLs
- `wp_upload_dir()` — Retrieves array containing the current upload directory’s path and URL

### Pluggable.php

The pluggable.php file contains core functions that you can redefine in a plugin. This file is full of useful functions for your plugins, for example:

- `get_userdata()` — Retrieves all user data from the specified user ID
- `get_currentuserinfo()` — Retrieves user data for the currently logged in user
- `get_avatar()` — Retrieves a user’s avatar
- `wp_mail()` — Is the main function for sending email in WordPress
- `wp_redirect()` — Redirects to another page
- `wp_rand()` — Generates a random number

### Plugin.php

The plugin.php file contains the WordPress Plugin API functions, such as the following:

- `add_action()` — Executes this hook at a defined point in the execution of WordPress
- `add_filter()` — Uses this hook to filter prior to saving in the database or displaying on the screen
- `plugin_dir.*()` — Functions to determine a plugin’s path and URL
- `register_activation_hook()` — Is called when a plugin is activated
- `register_deactivation_hook()` — Is called when a plugin is deactivated
- `register_uninstall_hook()` — Is called when a plugin is uninstalled and uninstall.php does not exist in the plugin directory

### Post.php

The post.php file contains the functions used for posts in WordPress, as follows:

- `wp_*_post()` — Functions for creating, updating, and deleting posts
- `get_posts()` — Returns a list of posts based on parameters specified
- `get_pages()` — Returns a list of pages based on parameters specified
- `*_post_meta()` — Functions to create, update, delete, and retrieve post meta data
- `register_post_type()` — Registers custom post types in WordPress
- `get_post_types()` — Retrieves a list of all registered post types

This is just a list of the more popular functions and their locations. Many more functions are available to use when developing your plugins. When a new version of WordPress is released, it’s always fun to explore these files to see what functions have been added and are available for use in your plugins.

## CODEX

One of the most important online resources for plugin development is the WordPress Codex. The Codex is an online wiki for WordPress documentation and is located at http://codex.wordpress.org.

The Codex is packed full of information about the use of, and developing with, WordPress. It includes an extensive function reference with some helpful tutorials and examples demonstrating the more common functions in WordPress.

## Searching the Codex

You can search the Codex in a few different ways. The most common way is to use the Codex search located at http://wordpress.org/search/ or by entering your search terms in the search box located in your header of WordPress.org. The default search for the Codex is documentation, but you can also search the Support Forums, WPorg Blogs, and the Bug Database, as shown in Figure 18-1.

![](img/faa0d738571cb7845db4182d73d9a51c_520_0.png)

The Codex also features an extensive glossary. This can help you become familiar with terms used in the Codex, as well as in WordPress. You can access the glossary at http://codex.wordpress.org/Glossary

The Codex home page also features an index of articles organized by topic. The articles are ordered by level of difficulty, with an article specific to the latest version of WordPress near the top. This article details new features, functions, changes, and so on in the latest version of WordPress. It's always helpful to read this article to become familiarized with any changes to functions and methods for developing plugins in WordPress.

## Function Reference

As a plugin developer, the biggest benefit of the Codex is the function reference section located at http://codex.wordpress.org/Function_Reference. This section lists all functions in the Codex for the more popular WordPress API functions. This page is a must-bookmark for any WordPress plugin developer.

Each individual function reference page contains a description of the function, basic usage example, parameters required for the function, and also the return values. Think of these function reference pages as quick-and-easily-readable inline documentation on a function. Most function pages also feature an example, or more, demonstrating practical uses of that particular function.

> The Codex is a great resource, but by no means is guaranteed to be accurate or up to date. Remember the WordPress core is the only resource that is always 100% up to date.

## TOOL WEB SITES

Many different Web sites are available to help in researching and understanding specific functionality in WordPress. These sites can help as new versions of WordPress are released with new functionality that can be used in your plugins.

## PHPXref

PHPXref is a cross-referencing documentation generator. Quite simply it is a developer tool that can scan a project directory and translate the files processed into readable cross-referenced HTML files. It automatically processes PHPDoc commenting to produce documentation for the functions included.

An online hosted version of PHPXref is also available, which is more specifically for WordPress. The online version is located at http://phpxref.ftwr.co.uk/wordpress/.

Visiting the WordPress PHPXref site, you'll be confronted with what looks like a Windows Explorer layout, as shown in Figure 18-2.

![](img/faa0d738571cb7845db4182d73d9a51c_521_0.png)

As you can see, the standard WordPress folder displays on the left with the core subdirectories and root files listed. As an example, click into the wp-includes directory and click the `plugin.php` file. Clicking this link brings up a summary view of the current file selected, in this case `plugin.php`. This summary view has useful information including a list of every function in the file, as shown in Figure 18-3.

Seeing a top-level glance of all functions in a WordPress core file is a great way to find new functions, and even locate existing functions for reference. Clicking any listed function takes you to the section of the page detailing the usage of the function. This information is extracted from the inline documentation saved in the WordPress core file. If the function is not documented in WordPress, this section will be empty. You can also easily view the source of any file by clicking the Source View link near the header of the page.

It's easy to see how useful the WordPress PHPXref site is for a developer. This is another required tool to add to your resource arsenal.

![](img/faa0d738571cb7845db4182d73d9a51c_522_0.png)

## Hooks Database

The WordPress hooks database, which was created and is supported by Adam Brown, is the essential resource for discovering hooks in WordPress. Adam built a system that digs through all WordPress core files and extracts every action and filter hook that exists in WordPress. He has been indexing these values since WordPress 1.2.1 and updates the hooks database with each new major version of WordPress.

One of the best features of the hooks database is you can view all new hooks added in each version of WordPress. As a plugin developer, hooks are one of the most powerful features that you can use when creating plugins in WordPress. Clicking any hook name produces a hook detail screen showing where the hook is defined in the WordPress core code.

To visit the hooks database visit http://adambrown.info/p/wp_hooks.

## COMMUNITY RESOURCES

There are also many different community resources available to help with WordPress development. These resources can help you expand your knowledge on plugin development, troubleshoot plugin issues, and work with new features in WordPress.

## Support Forums

WordPress.org features a large support forum for topics ranging from using WordPress to plugin development. You can visit the support forums at http://wordpress.org/support/.
