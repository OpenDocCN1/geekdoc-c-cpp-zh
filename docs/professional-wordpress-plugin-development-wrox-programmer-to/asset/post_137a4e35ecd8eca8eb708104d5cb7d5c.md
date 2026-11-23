
add_menu_page( 'Multisite Switch', 'Multisite Switch',
'manage_options',
'boj-network-switch', 'boj_multisite_switch_page' );
}

function boj_multisite_switch_page() {
    if ( is_multisite() ) {
        //switch to blog ID 3
        switch_to_blog( 3 );

        //create a custom Loop
        $recentPosts = new WP_Query();
        $recentPosts->query( 'posts_per_page=5' );

        //start the custom Loop
        while ( $recentPosts->have_posts() ) :
            $recentPosts->the_post();

            //store the recent posts in a variable
            echo '<p><a href="' . get_permalink() . '">' .
                get_the_title() . '</a></p>';
        endwhile;

        //restore the current site
        restore_current_blog();
    }
}
?>

Code snippet boj-multisite-switch.php

This is a basic example that demonstrates the power of the `switch_to_blog()` functionality in Multisite.

The `switch_to_blog()` function is not just limited to site content. You can also retrieve other WordPress data including widgets, sidebars, menus, and more. Basically any data stored in the content database tables (`wp_ID_tablename`) is available when using the `switch_to_blog()` function. Now look at a few examples. In the following example, you can assume you have a site with an ID of 3 and you want to retrieve a navigation menu from the site.

<?php
//switch to blog ID 3
switch_to_blog( 3 );

//display the nav menu Main Menu
wp_nav_menu( 'Main Menu' );

//restore the current site
restore_current_blog();
?>

First run switch_to_blog() to switch to blog ID 3. Next use the wp_nav_menu() function to display a menu named Main Menu from the site. Finally run the restore_current_blog() function to reset back to the blog you are viewing. The end result displays the nav menu Main Menu created on site 3 anywhere you run this code in your network.

As another example you can also easily load a site's sidebar using the same method.

<?php
//switch to blog ID 34
switch_to_blog( 34 );

//load the primary sidebar
get_sidebar();

//restore the current site
restore_current_blog();
?>

It's important to note that switch_to_blog() is database-only. This means a site's plugins are not included in a switch. So if site 2 has the Halloween Revenge plugin running, and you switch to site 2, Halloween Revenge will not be available for use unless it is also activated on the site performing the switch.

## Network Content Shortcode Examples

Now take the switch example and integrate shortcode support. This plugin enables you to add a shortcode to a post, define what blog ID you want posts from, and display on your post or page.

First create a new shortcode using the add_shortcode() function, introduced in Chapter 10, “The Shortcode API.”

<?php
add_shortcode( 'network_posts', 'boj_multisite_network_posts' );
?>

The new shortcode will be [network_posts]. Next create the function to generate the network posts to display when the shortcode is used in a post or page.

<?php
function boj_multisite_network_posts( $attr ) {
    extract( shortcode_atts( array(
        'blogid' => '1',
        'num' => '5'
    ), $attr ) );

    if ( is_multisite() ) {
        $return_posts = '';

        //switch to site set in the shortcode
        switch_to_blog( absint( $blogid ) );

        //create a custom Loop
        $recentPosts = new WP_Query();
        $recentPosts->query( 'posts_per_page=' . absint( $num ) );

        //start the custom Loop
        while ( $recentPosts->have_posts() ) :
            $recentPosts->the_post();

            //store the recent posts in a variable
            $return_posts .= '<p><a href="' . get_permalink() . '">' . get_the_title() . '</a></p>';
        endwhile;

        //restore the current site
        restore_current_blog();

        //return the results to display
        return $return_posts;
    }
}
?>

The shortcode can accept two parameters: blogid and num. This enables the user to set which site in the network to pull the posts from and how many to display. As always check to verify Multisite is enabled on the site before proceeding.

$return_posts is the variable that stores all the posts to return to the shortcode for display, so start by setting that variable to nothing to flush it out. Next use the switch_to_blog() function to switch to the site specified in the shortcode. If the user did not set a specific blog ID, it will default to 1.

Now it's time to create a custom loop to retrieve the posts to display. You can see the posts_per_page parameter is set to $num, which is set in the shortcode. If the user does not set the number of posts to display, it defaults to 5. Next loop through the posts loaded and store them in $return_posts.

After the custom loop finishes running, you need to execute restore_current_blog(). This resets the site back to the site you are viewing, and not the site you switched earlier. The final step is to return $return_posts. This replaces the shortcode in a post or page with the custom loop results.

Now you can easily retrieve posts from any site in your network using the shortcode such as [network_posts blogid='3' num='10']. Review the full plugin:

![](img/faa0d738571cb7845db4182d73d9a51c_456_0.png)

<?php
/**
Plugin Name: Multisite Switch Shortcode Plugin
Plugin URI: http://example.com/wordpress-plugins/my-plugin
Description: A plugin to aggregating content using a shortcode
Version: 1.0
Author: Brad Williams
Author URI: http://wrox.com
Network: true
License: GPLv2
*/

add_shortcode( 'network_posts', 'boj_multisite_network_posts' );

function boj_multisite_network_posts( $attr ) {
    extract( shortcode_atts( array(
        "blogid" => '1',
        "num" => '5'
    ), $attr ) );

    if ( is_multisite() ) {
        $return_posts = '';

        //switch to site set in the shortcode
        switch_to_blog( absint( $blogid ) );

        //create a custom Loop
        $recentPosts = new WP_Query();
        $recentPosts->query( 'posts_per_page=' . absint( $num ) );

        //start the custom Loop
        while ( $recentPosts->have_posts() ) :
            $recentPosts->the_post();

            //store the recent posts in a variable
            $return_posts .= '<p><a href="' . get_permalink() .
                '">' . get_the_title() . '</a></p>';
        endwhile;

        //restore the current site
        restore_current_blog();

        //return the results to display
        return $return_posts;
    }
}
?>

Code snippet boj-multisite-shortcode.php

Now take the switch shortcode example to the next level and retrieve posts from multiple sites in the network and display based on the latest post date. As in the previous example, use the add_shortcode() function to register the shortcode in your plugin:

<?php
add_shortcode( 'latest_network_posts',
           'boj_multisite_latest_network_posts' );
?>

Next create your custom boj_multisite_latest_network_posts() function:

<?php
function boj_multisite_latest_network_posts() {
    if ( is_multisite() ) {
        $return_posts = '';
```

As always check to verify Multisite is enabled using the is_multisite() function. You can also set $return_posts to nothing to flush it out. Now it's time to retrieve the posts:

//get posts from current site
$local_posts = get_posts( 'numberposts=5' );

//switch to blog ID 3
switch_to_blog( 3 );

//get posts from another site
$network_posts = get_posts( 'numberposts=5' );

//restore the current site
restore_current_blog();

Use the get_posts() function to retrieve the latest five posts from the current site. Next switch to blog ID 3 and run the same get_posts() function to retrieve the five latest posts from that site. Notice you are storing the returned array values in separate variables: $local_posts and $network_posts. Finally call restore_current_blog() to reset back to the current site you are on.

Now that you have the five posts from each site stored in separate arrays, you need to merge them into a single array.

//merge the two arrays
$posts = array_merge( $local_posts, $network_posts );

Now that you have a single array of posts, you need to sort the posts based on post date so that they are in proper reverse chronological order with the latest post first. Use the PHP usort() function to sort the array based on a custom comparison function you will create later on.

//sort the post results by date
usort( $posts, 'boj_multisite_sort_posts_array' );
