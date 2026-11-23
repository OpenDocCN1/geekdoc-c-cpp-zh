# Test Running Your SQL Statement

Function dbDelta() accepts two parameters: a mandatory SQL statement and an optional Boolean that can prevent the statement from actually executing if set to false:

```
<?php
// Execute statement and print execution result
var_dump( dbDelta( $sql ) );

// Test-run statement without executing it, and print result
var_dump( dbDelta( $sql, false ) );
?>
```

You will probably never use this optional parameter in a production situation (on a client’s site or within a released plugin) but this can be an insightful debugging option in a sandbox as just shown.

# Accessing Your Custom Table

Now that your custom table is created, you can access it using the global $wpdb object. The following code snippet shows standard SQL queries:

```
<?php
$tablename = $wpdb->prefix . "hits";

// Insert a record
$newdata = array(
    'hit_ip' => '127.0.0.1',
    'hit_date' => current_time( 'mysql' ),
    'post_id' => '123'
);

$wpdb->insert(
    $tablename,
    $newdata
);

// Update a record
$newdata = array( 'post_id' => '456' );
$where = array( 'post_id' => '123', 'hit_id' => 1 );
$wpdb->update( $tablename, $newdata, $where );

?>
```

Refer to Chapter 6 to learn how to use the wpdb class in detail.

# SUMMARY

Saving data is a key part of writing plugins: It enables your plugin to be customized and personally set by your users, who will appreciate the ability to fine-tune new features. Using the functions described here, you can integrate your plugins seamlessly into WordPress with efficient, compact, and future-proof code.