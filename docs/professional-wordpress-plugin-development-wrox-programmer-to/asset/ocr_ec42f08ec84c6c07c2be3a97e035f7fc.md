# count_users

The count_users() function enables you to count users of the site. It keeps track of the count of all users and the number of users for each role. It takes in a single parameter called $strategy, which determines how the users are counted and can be one of two values.

+   - time — This value is CPU-intensive and is the default.
+   - memory — This value is memory-intensive.

With the next code example, you get the user count for the site. You then list the total number of users for the site, followed by the user count for each role.

```
<?php
/* Get the user counts. */
$user_count = count_users();

/* Open an unordered list. */
echo '<ul class="user-counts">';

/* List the total number of users. */
echo '<li>Total users: . $user_count['total_users'] . </li>';

/* Loop through each of the roles. */
foreach ( $user_count['avail_roles'] as $role => $count ) {
    /* List the role and its number of users. */
    echo '<li>' . $role . ': ' . $count . '</li>';
}

/* Close the unordered list. */
echo '</ul>';
?>
```

# Creating, Updating, and Deleting Users

WordPress has a built-in user interface for creating, updating, and deleting users that most people will use. However, you may find yourself in a situation where you would need to create a plugin that handles these things outside of the normal WordPress interface.

Following are some examples of reasons why you need to code a plugin to handle this:

+   - A client needs to import thousands of users from a different system into WordPress, and creating these users individually would be out of the question.
+   - You’re building a social networking plugin that needs a front-end interface for registering user accounts.
+   - A plugin that enables administrators to bulk edit/update various forms of user data in a quick and efficient manner.
+   - You need to create a sidebar widget for use in multiple WordPress themes to handle user registration.