# # Switching and Restoring Sites

One major advantage to using WordPress Multisite is how easy it is to aggregate content, and other data, between different sites in your network.

You can use two primary functions to pull data from sites in your network. The first of these functions is `switch_to_blog()`. This function enables you to switch to any site in your network.

```
<?php switch_to_blog( $blog_id, $validate ); ?>
```

The function accepts two parameters:

+   - `$blog_id` — The ID of the site you want to switch to

+   - `$validate` — Whether to check if the site exists before proceeding

The second function is `restore_current_blog()`. This function restores the user back to the current site. You should always execute this function after calling `switch_to_blog()`. If not, everything that processes after the switch will pull from the site you switched to, and not the current site. This can mess up your widgets, site settings, and more.

Now look at an example. In this example, you create a custom settings page and display posts from the blog ID 3.

```
<?php
add_action( 'admin_menu', 'boj_multisite_switch_menu' );

function boj_multisite_switch_menu() {
	//create custom top-level menu
	add_menu_page( 'Multisite Switch', 'Multisite Switch',
		'manage_options', 'boj-network-switch', 'boj_multisite_switch_page' );
}
?>
```

First create a custom top-level menu. This will point to the `boj_multisite_switch_page()` function, which will be the display page for the posts from site 3.

```
<?php
function boj_multisite_switch_page() {
	if ( is_multisite() ) {
		//switch to blog ID 3
		switch_to_blog( 3 );

		//create a custom Loop
		$RecentPosts = new WP_Query();
		$RecentPosts->query( 'posts_per_page=5' );

		//start the custom Loop
		while ( $RecentPosts->have_posts() ) :
```