
```php
echo '<p>Total users: ' . $user_count . '</p>';

$blog_count = get_blog_count();
echo '<p>Total sites: ' . $blog_count . '</p>';

$network_stats = get_sitestats();
print_r( $network_stats );
?>
```

## MULTISITE DATABASE SCHEMA

WordPress Multisite features a different database schema from standard WordPress. When updating or enabling Multisite, WordPress creates the necessary tables in your database to support Multisite functionality.

### Multisite-Specific Tables

WordPress stores global Multisite settings in centralized tables. These tables are installed only when Multisite is activated and installed, excluding _wp_users_ and _wp_usermeta_.

- wp_blogs — Stores each site created in Multisite.
- wp_blog_versions — Stores the current database version of each site in the network.
- wp_registration_log — Keeps a log of all users registered and activated in WordPress.
- wp_signups — Stores users and sites registered using the WordPress registration process.
- wp_site — Stores the primary site's address information.
- wp_sitecategories — If global terms are enabled, they are stored in this table.
- wp_sitemeta — Stores various option data for the primary site including super admin accounts.
- wp_users — Stores all users registered in WordPress.
- wp_usermeta — Stores all meta data for user accounts in WordPress.

You'll probably notice we're missing some important WordPress tables in this list. The rest of the tables created for Multisite are site-specific tables.

### Site-Specific Tables

Each site in your network features site-specific database tables. These tables hold the content and setting specific to that individual site. Remember these tables are prefixed with the $table_prefix defined in wp-config.php, followed by $blog_id and then the table name.

- wp_1_commentmeta
- wp_1_comments
- wp_1_links
- wp_1_options
- wp_1_postmeta
- wp_1_posts
- wp_1_terms
- wp_1_term_relationships
- wp_1_term_taxonomy

As you can see these tables can make your database quickly grow in size. That's why the only limitation to WordPress Multisite is the server resources available to power your network of sites. If your network contains 1,000 sites, your database would have more than 9,000 tables. Obviously this wouldn't be ideal to host on a small shared hosting account.

## SUMMARY

WordPress Multisite features limitless possibilities. Enabling Multisite opens the door to creating an amazing network of sites. This also opens up new doors for your plugins with the additional Multisite features and functions.

When developing plugins for WordPress, you need to test your plugins in a Multisite setup to verify they are compatible. Now that Multisite is included in every WordPress download by default, more and more users are converting their standard site to Multisite to take advantage of the rapid site deployment features and network capabilities.

## 16
### Debugging and Optimizing

### WHAT'S IN THIS CHAPTER?

- Keeping updated with WordPress
- Debugging your plugins
- Logging debug errors
- Caching data for optimal speed

You can debug and optimize code in many ways. WordPress provides several simple-to-use tools that make plugin developers’ lives easier. One of the largest problems in the community is that many plugin developers simply don’t use these basic techniques, leaving loads of room for improvement.

Throughout this chapter, you learn how to deal with outdated versions of WordPress, debug issues with your plugins, and cache (store) data for later use. The topics presented in this chapter are all simple features that you can use to make a better plugin.

### SUPPORTING OLD VERSIONS (NOT)

As a developer, it’s easy to think that you should maintain backward compatibility with older versions of software. It usually makes sense to do this to capture the largest possible audience and please users.

However, the WordPress philosophy on maintaining compatibility with old versions is quite different. In the WordPress development community, backward compatibility may sometimes even be looked down upon. Users are expected to stay updated with the latest version of the software. This philosophy comes down to a few key points.

- Users are given an “update nag” at the top of their WordPress admin screens, which prompts them to update.
- There is a multitude of ways to update. Users can even do this with a couple of mouse clicks from their WordPress admin.
- WordPress core release cycles are frequent, usually every three to four months.
- WordPress doesn’t maintain security updates for older versions. Using the latest version is the only way to be sure you use the most secure version of WordPress.

For those reasons, a developer should expect users to be as updated as possible when developing publicly available plugins.

Being too far ahead of users can also be a bad thing. Some backward compatibility to give users time to transition between new WordPress versions is good practice. A good rule of thumb is to maintain backward compatibility for one major release cycle. This way, you stay current with new WordPress functionality and allow a three-to-four-month window for users to update.

Some plugins will simply be backward compatible because they use no new functions. However, if your plugin takes advantage of a function in a new release, you can use the PHP function function_exists() to check if the user is using the latest version before executing the specific function.

Suppose you want to use the WordPress 3.1 function get_users() but also wanted to maintain compatibility with users still using WordPress 3.0. Your code would look like this.

```
<?php
/* If the get_users() function is available. */
if ( function_exists( 'get_users' ) ) {
    /* Use the get_users() function. */
    $users = get_users();
}
/* If the get_users() function is not available. */
else {
    /* Perform alternate functionality. */
}
?>
```

The code snippet uses function_exists() to check if the get_users() function exists. If it does exist, this means the user is using WordPress 3.1 or a newer version and the plugin can use the get_users() function. If the function does not exist, the plugin can fall back to an alternative way to handle the functionality.

### Keeping Current with WordPress Development

To be a great plugin developer for the WordPress platform, it’s paramount that you keep up with WordPress development. WordPress is constantly being developed. Not a day will go by without a core code committer or contributor thinking about or coding solutions for old problems, new features, or proposing different ideas about the direction of WordPress. It's a large community with many moving parts and avenues of information.

At minimum, you need to keep up with the development of the core WordPress code. Some benefits for plugin developers follow:

- Keeping up with new features and functions for use
- Finding out when old functions are deprecated or removed
- Knowing when there's a WordPress bug that affects your plugins

Staying current with WordPress development is crucial for developing the best plugins. You can sometimes cut out many lines of code when new features or functions are introduced. You can clean out old functionality and replace it with new functionality when functions are deprecated. And you can make your own life easier by not putting in workarounds for WordPress bugs that have been holding back development of your plugin.

You should also know how releases are handled within WordPress. Understanding this simple concept can enable you to know when you need to do an overview of your plugins to see if an update is needed. The two types of releases are major releases and point (or minor) releases.

- Major releases come in the form of 3.0, 3.1, and 3.2. These releases are made available every few months with new features, new functions, and bug fixes. Many code changes are made between major releases.
- Point releases are minor releases between major releases. Between the version 3.1 and 3.2 major releases, you might have versions 3.1.1, 3.1.2, and so on. These releases are generally bug fixes and security releases. New functions are rarely added.

Being involved in the WordPress community can help your plugin development. Many sites and blogs keep up with development and trends in WordPress. However, the most important place to keep track of development is the WordPress issue and development tracker: http://core.trac.wordpress.org. This is where the latest development takes place.

It may take a little time to understand how the system works, but when you do, you'll probably even find yourself getting involved in WordPress development. The best way to start learning the system is to simply start reading each ticket placed on the site and follow the development flow.

> It'll be tough to find better ways of becoming a good plugin developer than getting involved in core WordPress development. It helps you stay on top of new functionality and gives you an intimate understanding of the core code.

### Deprecated Functions

A deprecated function is a function being phased out of WordPress. It has been explicitly marked as something that developers should no longer use in their plugins. Typically, deprecated functions have a replacement function. PHP functions aren't the only things deprecated in WordPress. Sometimes files and function parameters or arguments are deprecated.
