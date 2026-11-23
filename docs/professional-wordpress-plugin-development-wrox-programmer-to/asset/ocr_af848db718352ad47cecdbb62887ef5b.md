```
'ID' => 1

);

$formats_values = array( '%s', '%d' );

$formats_where = array( '%d' );

$wpdb->update( $wpdb->custom, $values, $where, $formats_values, $formats_where );
?>
```

As you can see, this method grants a structured way to declare the SQL query, in particular the format of the data to sanitize. The method returns either false on error, or an integer with the number of rows affected by the update.

> Do not hardcode the WordPress database table prefix (usually “wp_”) into your plugins. Be sure to use the $wpdb->prefix variable instead. Not only will it use the proper prefix, but it will also include the proper blog ID in a multisite environment.

# $wpdb->insert()

You can use this method to insert data in a similar operation, with three parameters:

+   - A table name
+   - An array of data to insert, in unescaped column => value pairs
+   - An optional array of formats to be mapped to these values, otherwise treated and sanitized as strings

Use this method to insert in a row in the same $wpdb->custom table, the first field being a string and the second one being an integer:

```
<?php

$values = array(
    'column1' => 'new string',
    'column2' => 44
);

$formats_values = array( '%s', '%d' );

$wpdb->insert( $wpdb->custom, $values, $formats_values );
?>
```

Similarly to the update() method, this function also returns false on error or an integer for the number of rows inserted.