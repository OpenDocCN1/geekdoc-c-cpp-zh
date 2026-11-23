```
$user = wp_get_current_user();

/* Get the current user rating. */
/*$rating = get_user_meta( $user->ID, 'user_rating', true );

/* If user already has 'gold' rating, do nothing. */
if ( 'gold' == $rating )
{
    return;
}

/* Get the user's post count. */
/*$posts = count_user_posts( $user->ID );

/* Check if the number of posts is equal to or greater than 50. */
if ( 50 <= $posts )
{
    /* Give the user a 'gold' rating. */
    update_user_meta( $user->ID, 'user_rating', 'gold' );
}

/* Check if the number of posts is equal to or greater than 25. */
elseif ( 25 <= $posts )
{
    /* Give the user a 'silver' rating. */
    update_user_meta( $user->ID, 'user_rating', 'silver' );
}

?>

```

Code snippet boj-user-ratings.php

# count_many_users_posts

Sometimes you may want to count the number of posts for multiple users rather than a single user. Any time you need post counts from multiple users, you should use this function instead of using the count_user_posts() function multiple times so that you're not querying the database multiple times.

The count_many_users_posts() function accepts a single parameter of $users, which should be an array of user IDs. It returns an array with the user IDs as the array keys and the post counts as the array values.

In this next example, you create a function that accepts an array of user IDs and lists the number of posts each user has written.

```
<?php
function boj_list_users_posts_counts( $user_ids = array() ) {

    /* Make sure user IDs were given. */
    if ( empty( $user_ids ) )

```