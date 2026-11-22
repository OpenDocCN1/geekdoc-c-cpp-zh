
(unless you want to). When using SELECT queries, you have a few options for displaying the data retrieved by your query. After an important message about avoiding SQL injection, we start with the basics and insert some data so that you'll have something to retrieve later.

## Avoiding SQL Injection

In the table-creation script in Listing 18.3, the data used in the SQL statement was hard-coded into the script. However, in the types of dynamic websites or web-based applications that you are likely to build, you will most often be inserting (INSERT) data into a table or selecting (SELECT) from a table based on user input from a form or other process. If you do not pay attention to this type of user input and do not sanitize it before using it in your queries, you are vulnerable to SQL injection–based security issues.

SQL injection happens when nefarious individuals take the opportunity to type full or partial SQL statements and queries in your form fields, with the assumption that when the script executes these statements and queries, security will be breached and data potentially exposed.

> NOTE
>
> A famous XKCD comic strip, informally known as the “Little Bobby Tables” strip, perfectly illustrates the issue of SQL injections. This comic strip is often referenced in discussion forums and other programming-related help sites, with respondents saying “Don’t forget Little Bobby Tables!” when providing answers to form input and query-related questions. You can see the comic strip at http://xkcd.com/327/.

Take the following example, which attempts to gather user information from a table called users where the name field matches a value completed in a form; this is much like a web-based login process:

```
$sql = SELECT * FROM users
WHERE name = ".$_POST['username_from_form'].";
```

Imagine the value entered in the username_from_form field is something like this:

```
' or '1'='1
```

This results in a full query, as follows:

```
SELECT * FROM users
WHERE name = '' or '1'='1';
```

This query always results in a valid response, because 1 = 1 always returns true.

You probably get the idea, but if not, the PHP Manual has several more examples on the SQL Injection page at http://www.php.net/manual/en/security.database.sql-injection.php. Throughout this book, the code examples limit vulnerability to SQL injection, with one exception: displaying error messages. While you are learning, and operating in a development rather than production environment, I support the printing of error messages to the screen so that you understand what is happening (or not happening). In a production environment, you should suppress error messages, especially when they show the names of database users or tables, to further limit the ability for SQL injection attacks.

## TJP

After you have mastered the concepts involved with working with MySQL and PHP in the procedural ways indicated in this chapter, we'll take a look at the PDO (PHP Data Objects) abstraction layer for further hardening of your production applications, as described here: http://www.php.net/manual/en/book.pdo.php.

## Inserting Data with PHP

The easiest (and safest) method for inserting data at this stage in the game is to simply hard-code the INSERT statement, as shown in Listing 18.4.

### LISTING 18.4 A Script to Insert a Record

```
1: <?php
2: $mysqli = mysqli_connect("localhost", "testuser", "somepass", "testDB");
3:
4: if (mysqli_connect_errno()) {
5: printf("Connect failed: %s\n", mysqli_connect_error());
6: exit();
7: } else {
8: $sql = "INSERT INTO testTable (testField) VALUES ('some value')";
9: $res = mysqli_query($mysqli, $sql);
10:
11: if ($res == TRUE) {
12: echo "A record has been inserted.";
13: } else {
14: printf("Could not insert record: %s\n", mysqli_error($mysqli));
15: }
16: }
17: mysqli_close($mysqli);
18: }
19: ?>
```

The only changes between this script—for record insertion—and the script in Listing 18.3 for table creation are the $sql variable on line 8 and the text modifications on lines 12 and 14. The connection code and the structure for issuing a query remain the same. In fact, most procedural code for accessing MySQL falls into this same type of code template.

Call this script mysqlinsert.php and place it on your web server. Running this script results in the addition of a row to the testTable table. To enter more records than the one shown in the script, either you can make a long list of hard-coded SQL statements and use mysqli_query() multiple times to execute these statements (an atypical use in real-world applications) or you can create a form-based interface to the record-addition script, which we do next.

To create the form for this script, you need only one field, because the id field can automatically increment based on the table definition. The action of the form is the name of the record-addition script; let’s call it insert.php. Your HTML form might look something like Listing 18.5.

### LISTING 18.5 An Insert Form

```
<!DOCTYPE html>
<html lang="en">
<head>
<title>Record Insertion Form</title>
</head>
<body>
<form action="insert.php" method="post">
<p><label for="testfield">Text to Add:</label><br>
<input type="text" id="testfield" name="testfield" size="30"></p>
<button type="submit" name="submit" value="insert">Insert Record</button>
</form>
</body>
</html>
```

Save this file as insert_form.html and put it in the document root of your web server. Next, create the insert.php script shown in Listing 18.6. The value entered in the form replaces the hard-coded values in the SQL query with a variable called $_POST['testfield'] (guarded against SQL injection, of course).

### LISTING 18.6 An Insert Script Used with the Form

```
<?php
$mysqli = mysqli_connect("localhost", "testuser", "somepass", "testDB");
if (mysqli_connect_errno()) {
    printf("Connect failed: %s\n", mysqli_connect_error());
    exit;
}
else {
    $clean_text = mysqli_real_escape_string($mysqli, $_POST['testfield']);
    $sql = "INSERT INTO testTable (testField)
    VALUES ('.$clean_text.');";
    $res = mysqli_query($mysqli, $sql);
    if ($res == TRUE) {
        echo "A record has been inserted.";
    } else {
        printf("Could not insert record: %s\n", mysqli_error($mysqli));
    }

    mysqli_close($mysqli);
}
?>
```

The only changes between this script and the script in Listing 18.4 are in line 8, where the form input is sanitized to avoid SQL injection, and in line 10, where we use the sanitized string $clean_text in place of the hard-coded text string from the previous example. To sanitize the input, we use the mysqli_real_escape_string() function; this function requires that a connection has already been made, and so it is placed in this position within the else portion of the if..else statement.

Save the script as insert.php and put it in the document root of your web server. In your web browser, access the HTML form that you created. It should look something like Figure 18.1.

![](img/fd1a045802321d7c8ab685a617971216_511_0.png)

FIGURE 18.1 The HTML form for adding a record.

Enter a string in the Text to Add field, as shown in Figure 18.2.

![](img/fd1a045802321d7c8ab685a617971216_511_1.png)

FIGURE 18.2 Text typed in the form field.

Finally, click the Insert Record button to execute the insert.php script and insert the record. If successful, you will see results similar to Figure 18.3.

![](img/fd1a045802321d7c8ab685a617971216_512_0.png)

### FIGURE 18.3
The record has been successfully added.

To verify the work that has been done with PHP, you can use the MySQL command-line interface to view the records in the table using a SELECT query:

```
SELECT * FROM testTable;
```

The output should be as follows:

| id | testField |
|----|-----------|
| 1 | some value |
| 2 | Little Bobby Tables |

2 rows in set (0.00 sec)

Next, you learn how to retrieve and format results with PHP, and not just through the MySQL command-line interface as you have previously.

## Retrieving Data with PHP

Because you have a few rows in your testTable table, you can write a PHP script to retrieve that data. Starting with the basics, we write a script that issues a SELECT query but doesn't overwhelm you with result data. Let's just get the number of rows. To do this, use the mysqli_num_rows() function; see line 12 of Listing 18.7.

### LISTING 18.7 A Script to Retrieve Data

```
1: <?php
2: $mysqli = mysqli_connect("localhost", "testuser", "somepass", "testDB");
3:
4: if (mysqli_connect_errno()) {
5: printf("Connect failed: %s\n", mysqli_connect_error());
6: exit();
7: } else {
```
