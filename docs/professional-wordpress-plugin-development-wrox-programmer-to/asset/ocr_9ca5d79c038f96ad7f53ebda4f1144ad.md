```
<?php wpmu_create_blog( $domain, $path, $title,
$user_id, $meta, $blog_id ); ?>
```

This function accepts six parameters:

+   - $domain — The domain of the new site.
+   - $path — The path of the new site. This is the subdirectory or subdomain name depending on which setup you use.
+   - $title — The title of the new site.
+   - $user_id — The user ID of the user account who will be the site admin.
+   - $meta — Additional meta information.
+   - $blog_id — The blog ID of the site to be created.

The only required parameters are the first four; the last two are optional. If the new site is created successfully, the function returns the newly created blog ID.

As you noticed, the function begins with wpmu_. Many of the Multisite functions were once a part of WordPress MU, prior to the merging of the two code bases. These function names can contain wpmu_ or blog, to support backward compatibility.

As an example create a plugin that enables users to create sites in WordPress Multisite. First, create a custom top-level menu for the plugin page.

```
<?php
add_action( 'admin_menu', 'boj_multisite_create_menu' );
function boj_multisite_create_menu() {
//create custom top-level menu
add_menu_page( 'Multisite Create Site Page',
'Multisite Create Site',
'manage_options', 'boj-network-create',
'boj_multisite_create_sites_page' );
}
?>
```

Now create the function to display a form for creating a new site.

```
<?php
function boj_multisite_create_sites_page() {
//check if multisite is enabled
if ( is_multisite() ) {
```

As always you need to verify Multisite is enabled before using any Multisite-specific functions. Next add the code to retrieve the form fields submitted and create a new site in the network with the values:

```
<?php
//if the form was submitted lets process it
```