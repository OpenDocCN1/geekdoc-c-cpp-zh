# TABLE 7-2: Data Set Structure and Type

| HIT_ID | HIT_IP | HIT_DATE |
| :--- | :--- | :--- |
| int(11) NOT NULL AUTO_INCREMENT | varchar(100) NOT NULL | datetime |

The SQL statement to create such a table structure follows:

```
CREATE TABLE `wp_hits` (
 `hit_id` INT( 11 ) NOT NULL AUTO_INCREMENT ,
 `chitin` VARCHAR( 100 ) NOT NULL ,
 `hit_date` DATETIME
);
```

You now can use a powerful built-in WordPress tool: function `dbDelta()`. This function is not loaded by default, so you need to manually include it in your plugin. Now create your custom table:

```
<?php
$tablename = $wpdb->prefix . 'hits',
$sql = "CREATE TABLE '$tablename' (
 `hit_id` INT( 11 ) NOT NULL AUTO_INCREMENT ,
 `hit_ip` VARCHAR( 100 ) NOT NULL ,
 `hit_date` DATETIME
);";
require_once( ABSPATH . 'wp-admin/includes/upgrade.php' );
dbDelta($sql);
?>
```

What you have just done follows:

+   1. Got the database table prefix and used it to name your custom table.
+   2. Defined a SQL statement, one field per line.
+   3. Included the file that defines function `dbDelta()`.
+   4. Ran this function.

In wp-config.php a WordPress site owner can define a custom database table prefix, which is by default `wp_`. When you create a custom table, don't hardcode its full name, and always use the `$wpdb->prefix`.