After you create the blogs.dir directory, you need to add the following code to your wp-config.php file. Note that this is example code and the DOMAIN_CURRENT_SITE constant would contain your Web site's domain in place of example.com:

```
define( 'MULTISITE', true );
define( 'SUBDOMAIN_INSTALL', false );
$base = '/';
define( 'DOMAIN_CURRENT_SITE', 'example.com' );
define( 'PATH_CURRENT_SITE', '/' );
define( 'SITE_ID_CURRENT_SITE', 1 );
define( 'BLOG_ID_CURRENT_SITE', 1 );
```

The final step is to modify your .htaccess file in the root directory of your WordPress installation. Replace the existing WordPress rules with the following code:

```
RewriteEngine On
RewriteBase /
RewriteRule ^index\.php$ - [L]
# uploaded files
RewriteRule ^([_0-9a-zA-Z-]+/)?files/(.+) wp-includes/ms-files.php?file=$2 [L]
# add a trailing slash to /wp-admin
RewriteRule ^([_0-9a-zA-Z-]+/)?wp-admin$ $1wp-admin/ [R=301,L]
RewriteCond %{REQUEST_FILENAME} -f [OR]
RewriteCond %{REQUEST_FILENAME} -d
RewriteRule ^ - [L]
RewriteRule ^([_0-9a-zA-Z-]+/)?(wp-(content|admin|includes).*) $2 [L]
RewriteRule ^([_0-9a-zA-Z-]+/)?(.*\.php)$ $2 [L]
RewriteRule . index.php [L]
```

After making the required changes, you may be required to log back in to WordPress. WordPress Multisite is now enabled and installed and ready to use!

# MULTISITE FUNCTIONS

When Multisite is enabled an entire new set of features and functions become available for plugin developers to take advantage of. Understanding what functions are available can help you include Multisite-specific functionality in the plugins you create. It can also help to understand how you can make your plugins Multisite-compatible from the start.

# The Power of Blog ID

Each site in your WordPress Multisite network has a unique ID, or blog ID. This blog ID will be used in just about every Multisite-specific function you use. This is how WordPress determines what site you want to work with. The blog ID is also used in the prefix of the database tables for your site.