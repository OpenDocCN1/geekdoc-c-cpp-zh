+   > offset — Number of users to skip over in the query before getting the users from the database.

+   > number — An integer that limits the user query to a set number of users. By default, all users that match the given arguments will be returned.

It's time to put the get_users() function to some good use. In this section, you build a small plugin that displays the avatar (photo of the user) of all users based on a given role. This plugin will be a simple function that enables the plugin user to input the role they want to show the user avatars for.

![](bbox=[0.04, 0.28, 0.1, 0.35])

```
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

```
<?php
boj_user_avatars( 'editor' );
?>
```