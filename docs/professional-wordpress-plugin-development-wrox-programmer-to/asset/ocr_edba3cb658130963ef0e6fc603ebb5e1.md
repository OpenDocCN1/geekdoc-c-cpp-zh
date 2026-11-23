# SELECT a Column

This method can select an entire column, or part of a column, and return a dimensional array. It needs a query as first parameter and an optional column offset as second parameter, used if more than one column is returned. (The default value is zero.)

Imagine you want to send an email to all registered users of your WordPress setup, telling them the site will go temporarily offline for maintenance.

First, query the $wpdb->users table and get column 'user_email':

```
<?php

$sql = "SELECT 'user_email' FROM $wpdb->users*";

$emails = $wpdb->get_col( $sql );

?>
```

Now, send the short email notice to each of these registered users:

```
<?php

$subject = 'Blog maintenance';
$message = 'Dear user, the blog will be offline for 15 minutes.';

foreach( $emails as $email ) {
	wp_mail( $email, $subject, $message );
}

?>
```

# SELECT Generic Results

If you need to fetch generic multiple row results, you can use method get_results(). This function needs a SQL statement parameter of course, and like get_row() an optional output format between OBJECT, ARRAY_N or ARRAY_A (as discussed earlier in the “Select a Row” section).

As an example of a more complex query, use this method to get the number of posts you have published each year on your blog:

```
<?php

$sql = "SELECT YEAR(post_date) AS 'year', count(ID) as posts
FROM $wpdb->posts
WHERE post_type = 'post' AND post_status = 'publish'
GROUP BY YEAR(post_date)
ORDER BY post_date DESC";

$results = $wpdb->get_results( $sql, ARRAY_A );

?>
```