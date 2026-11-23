
- offset — Number of users to skip over in the query before getting the users from the database.

- number — An integer that limits the user query to a set number of users. By default, all users that match the given arguments will be returned.

It's time to put the get_users() function to some good use. In this section, you build a small plugin that displays the avatar (photo of the user) of all users based on a given role. This plugin will be a simple function that enables the plugin user to input the role they want to show the user avatars for.

![](img/faa0d738571cb7845db4182d73d9a51c_221_0.png)

```php
<?php
/*
Plugin Name: User Avatars
Plugin URI: http://example.com
Description: Displays user avatars based on role.
Author: WROX
Author URI: http://wrox.com
*/

function boj_user_avatars( $role = 'subscriber' ) {
/* Get the users based on role. */
$users = get_users(
array(
'role' => $role
)
);

/* Check if any users were returned. */
if ( is_array( $users ) ) {
/* Loop through each user. */
foreach ( $users as $user ) {
/* Display the user's avatar. */
echo get_avatar( $user );
}
}
}
?>
```

Code snippet boj-user-avatars.php

To use this plugin on a live site, the plugin user needs to use the following code and input a role name. This example uses the editor as the role.

```php
<?php
boj_user_avatars( 'editor' );
?>
```

## get_users_of_blog()

If you need to get all the users of the blog, you don't have to use the `get_users()` function from the previous section. The `get_users_of_blog()` function returns an array of all user IDs registered for the current blog being viewed.

```php
<?php
get_users_of_blog( $id );
?>
```

The function takes in a single parameter: `$id`. This parameter is only useful in multisite setups where `$id` would be a specific site ID.

In the next example, you create a function that lists of all the users for the blog. This list displays the user's name and links to the user's archive page.

```php
<?php
function boj_list_users_of_blog() {

    /* Get the users of the current blog. */
    $users = get_users_of_blog();

    /* Check if users are returned. */
    if ( !empty( $users ) ) {

        /* Open the users list. */
        echo '<ul class="users-list">';

        /* Loop through each user returned. */
        foreach ( $users as $user ) {

            /* Create a list item linking to the user archive page. */
            echo "<li><a href=" . get_author_posts_url( $user->ID ) . ">";
            echo get_the_author_meta( 'display_name', $user->ID );
            echo "</a></li>";
        }

        /* Close the users list. */
        echo '</ul>';
    }
}
?>
```

You now have a function for creating a nice list of all the users for a blog. You can build this functionality into a shortcode (see Chapter 10, “The Shortcode API”) or a widget (refer to Chapter 4) by calling the `boj_list_users_of_blog()` function. You can also have plugin users input the following code where they want the users list to appear within their theme.

```php
<?php boj_list_users_of_blog(); ?>
```

## count_users

The count_users() function enables you to count users of the site. It keeps track of the count of all users and the number of users for each role. It takes in a single parameter called $strategy, which determines how the users are counted and can be one of two values.

- time — This value is CPU-intensive and is the default.
- memory — This value is memory-intensive.

With the next code example, you get the user count for the site. You then list the total number of users for the site, followed by the user count for each role.

```php
<?php
/* Get the user counts. */
$user_count = count_users();

/* Open an unordered list. */
echo '<ul class="user-counts">';

/* List the total number of users. */
echo '<li>Total users: ' . $user_count['total_users'] . '</li>';

/* Loop through each of the roles. */
foreach ( $user_count['avail_roles'] as $role => $count ) {
    /* List the role and its number of users. */
    echo '<li>' . $role . ': ' . $count . '</li>';
}

/* Close the unordered list. */
echo '</ul>';
?>
```

## Creating, Updating, and Deleting Users

WordPress has a built-in user interface for creating, updating, and deleting users that most people will use. However, you may find yourself in a situation where you would need to create a plugin that handles these things outside of the normal WordPress interface.

Following are some examples of reasons why you need to code a plugin to handle this:

- A client needs to import thousands of users from a different system into WordPress, and creating these users individually would be out of the question.
- You’re building a social networking plugin that needs a front-end interface for registering user accounts.
- A plugin that enables administrators to bulk edit/update various forms of user data in a quick and efficient manner.
- You need to create a sidebar widget for use in multiple WordPress themes to handle user registration.

As you should see by now, there can be many reasons for stepping outside of the standard WordPress interface for handling users. Although you won't be using the standard interface, you will be using standard functions that WordPress has conveniently provided for doing these types of things.

## wp_insert_user

The wp_insert_user() function inserts new users into the database. It also handles the update of currently registered user accounts if a user ID is passed into the function.

The function has a single parameter: $userdata. This is an array of arguments for inputting data into the $wpdb->users and $wpdb->usermeta tables for the specific user.

```php
<?php
wp_insert_user( $userdata );
?>
```

- ID — A current user's ID. You should use this only if you're updating a user. WordPress automatically creates new user IDs.
- user_pass — A password for the new user account.
- user_login — This is the "username" for the user. This is a required argument and returns an error if not unique.
- user_nicename — An alternative name to use in things such as permalinks to user archives. This defaults to the user_login argument.
- user_url — A link to the user's personal web site.
- user_email — The email address of the user. This is a required argument and returns an error if not given or if the email address is already in use.
- display_name — The name to display for the user. This defaults to the user_login argument.
- nickname — A nickname for the user. This defaults to the user_login argument.
- first_name — The first name of the user.
- last_name — The last name (surname) of the user.
- description — A biographical information argument that describes the user.
- rich_editing — Whether to use the visual editor when writing posts. This is set to true by default.
- user_registered — The date and time of the user registration. WordPress automatically sets this to the current date and time if no argument is given.
- role — The role the user should have. This defaults to the default role the site administrator has set in the WordPress options.
- admin_color — The color scheme for the WordPress administration area.
- comment_shortcuts — Whether the user should use keyboard shortcuts when moderating comments. This defaults to false.

Now, you can take these arguments and create a new user with the `wp_insert_user()` function. You can mix and match the preceding arguments but make sure you use the required arguments (`user_login`, `user_pass`, and `user_email`). The user you create next has the “editor” role and is named Wrox. You also make sure the user was created by displaying a WordPress-generated error message in the instance that something went wrong.

Create a new plugin file named `boj-insert-user.php` and use the following code to create a plugin that will insert a new user into your database using the `wp_insert_user()` function.

![](img/faa0d738571cb7845db4182d73d9a51c_225_0.png)

```php
<?php
/**
 * Plugin Name: Insert User
 * Plugin URI: http://example.com
 * Description: Plugin that inserts a user.
 * Version: 0.1
 * Author: WROX
 * Author URI: http://wrox.com
 */
/* Insert the new user on the 'init' hook. */
add_action( 'init', 'boj_insert_user' );

/* Inserts a new user. */
function boj_insert_user() {
/* Do nothing if the 'wrox' username exists. */
if ( username_exists( 'wrox' ) )
return;

/* Set up the user data. */
$user_data = array(
'user_login' => 'wrox',
'user_email' => 'wrox@example.com',
'user_pass' => '123456789',
'user_url' => 'http://example.com',
'display_name' => 'Wrox',
'description' => 'Loves to publish awesome books on WordPress!',
'role' => 'editor'
);

/* Create the user. */
$user = wp_insert_user( $user_data );

/* If the user wasn't created, display the error message. */
if ( is_wp_error( $user ) )
echo $user->get_error_message();
}
?>
```
