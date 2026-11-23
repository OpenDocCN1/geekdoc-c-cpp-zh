# # All-in-One Methods

As in the previous example #3, all-in-one methods are foolproof functions that exempt you from memorizing the boring parts (SQL syntax, sanitization functions) and manage everything for you. Count on `update()` and `insert()`.

# ## $wpdb->update()

This method needs three parameters:

+   - A table name. (Remember to use `$wpdb->prefix`.)
+   - An array of data to update, in column => value pairs, unescaped.
+   - An array of WHERE clauses, in unescaped column => value pairs. If there are several clauses, they will be joined with an AND.

You can optionally pass two other parameters:

+   - An array of formats to be mapped to each of the data to update (or a string instead of an array) if the same format is to be used for all the values. A format can be '%d' for decimal, '%s' for string, or '%f' for float. If omitted, all values will be treated as strings, unless otherwise specified in WordPress standard table definitions.
+   - An array of formats (or a string if one format applies) to be mapped to each of the values in the WHERE clause. If omitted, they get a string treatment.

To exemplary the usage of this function, imagine a table named `wp_custom` with a simple structure, as in Table 6-1:

# ### TABLE 6-1: table wp_custom Structure

| COL_ID | COL_STRING | COL_INTEGER |
| :--- | :--- | :--- |
| int(11) NOT NULL AUTO_INCREMENT | varchar(100) NOT NULL | int(11) |

You can now update a row of table `wp_custom`, where the ID is 1, the value in the second column is a string, and the value in the third column is an integer:

```
```php
<?php
$values = array(
    'column1' => 'some string',
    'column2' => 43
);
$where = array(
```
```