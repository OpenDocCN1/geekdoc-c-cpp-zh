For illustration, you can delete all comments from your blog if they point to an unwanted website:

```
```php
<?php
$sql = "DELETE from wp_comments
        WHERE comment_author_url
        LIKE '%evil.example.com%'";
$deleted = $wpdb->query( $sql );
?>
```
```

Now the variable $deleted is either false if there were an error (for instance if the table prefix is not 'wp_' and table 'wp_comments' does not exist) or an integer of the number of records deleted.

You can also use the query() method in place of any other method when you need more flexibility in the syntax and parameters. In this practical example, you can disable comments on all posts older than 90 days:

```
```php
<?php
$sql = "UPDATE $wpdb->posts
        SET comment_status = 'closed'
        WHERE post_date < DATE_SUB( NOW(), INTERVAL 90 DAY )
        AND post_status = 'publish'";
$wpdb->query( $sql );
?>
```
```

As a last example, imagine a friend of yours who is also a frequent commentator on your site just moved his personal blog to another URL. You can hopefully update all comment author URLs with a single query:

```
```php
<?php
$sql = "UPDATE $wpdb->comments
        SET comment_author_url =
        REPLACE( comment_author_url, 'http://oldsite/', 'http://newsite/' )"
;
$wpdb->query( $sql );
?>
```
```

# Protecting Queries Against SQL Injections

You may have noticed that the previous queries are not sanitized. This was indeed not needed because they are completely hardcoded and do not contain any dynamic and potentially unsanitary or malformed data.

If you need to create a dynamic custom query where you cannot hardcode every component, you already know that you need to sanitize and escape it with function esc_sql() before you run it. This preparation step can be handily done with the prepare() method, which enables the same kind of format strict validation as insert() or update().