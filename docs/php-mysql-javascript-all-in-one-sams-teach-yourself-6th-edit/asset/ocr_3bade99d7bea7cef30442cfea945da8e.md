Finally, click the Insert Record button to execute the insert.php script and insert the record. If successful, you will see results similar to Figure 18.3.

![](bbox=[0.078, 0.185, 0.645, 0.285])

# FIGURE 18.3
The record has been successfully added.

To verify the work that has been done with PHP, you can use the MySQL command-line interface to view the records in the table using a SELECT query:

```
SELECT * FROM testTable;
```

The output should be as follows:

```
+----+------------+
| id | testField  |
+----+------------+
|  1 | some value |
|  2 | Little Bobby Tables |
+----+------------+
2 rows in set (0.00 sec)
```

Next, you learn how to retrieve and format results with PHP, and not just through the MySQL command-line interface as you have previously.

# Retrieving Data with PHP

Because you have a few rows in your testTable table, you can write a PHP script to retrieve that data. Starting with the basics, we write a script that issues a SELECT query but doesn't overwhelm you with result data. Let's just get the number of rows. To do this, use the mysqli_num_rows() function; see line 12 of Listing 18.7.

# LISTING 18.7 A Script to Retrieve Data

```
1: <?php
2: $mysqli = mysqli_connect("localhost", "testuser", "somepass", "testDB");
3:
4: if (mysqli_connect_errno()) {
5: printf("Connect failed: %s\n", mysqli_connect_error());
6: exit();
7: } else {
```