
called shared.php (Example 13.70). This also gives us a chance to do error-handling with a try/catch statement.

Lastly, if there are any results, we will iterate through them dynamically building an unordered list. If there are no results, we will let the user know by displaying a message. The resulting function is shown in Example 13.67.

```
$languages = "" . implode("", ",", $_GET["languages"]) . "";
$countries_query = "SELECT DISTINCT c.name
FROM countries c
JOIN languages l ON c.code = l.country_code
WHERE c.continent = "". $_GET["continent"] . ""
AND l.language IN ($languages) AND l.official = 'T'
AND ((c.gnp * 1000000) / c.population) < 10000
OR c.life_expectancy < 70)
ORDER BY c.name";
$rows = perform_query($query);
if ($rows) { ?>
<h2>Countries that fit your preferences for your next adventure are:</h2>
<ul>
<?php foreach ($rows as $row) { ?>
<li><?= $row["name"] ?> </li>
<?php } ?>
</ul>
}
```

Example 13.67 PHP code to print recommendations

### 13.5.3 Final File Contents

The last small step we perform is to clean up the code a bit to try to move all PHP code to the top of our files, separate from any HTML output in the same file. After all the changes discussed in the preceding sections, we end up with the final four page files shown in Example 13.69 through Example 13.72. These files, plus the world.jpg image, comprise the entire finished two-page site.

```
<!DOCTYPE HTML>
<html>
<head>
<title>Developing World Adventure Recommender</title>
<link href="adventure.css" type="text/css" rel="stylesheet" />
</head>
<body>
<div class="logo">
<h1>
Developing <img src="world.jpg" alt="World" /> Adventure Recommender
</h1>
</div>
```

Example 13.68 Final content of top.html

```
<?php
include("top.html");
include("shared.php");
$continent_query = "SELECT DISTINCT continent FROM countries ORDER BY
continent";
$language_query = "SELECT DISTINCT language FROM languages
WHERE official = 'T' ORDER BY language";
?>
<p>Choose characteristics of a developing nation you'd like to visit.</p>
<form action="recommendations.php" method="get">
<div>
<h2>Which continent and language(s) do you prefer?</h2>
<select name="continent" size="5">
<?php foreach (perform_query($continent_query) as $row) { ?>
<option value=<?= $row["continent"] ?>><?= $row["continent"] ?></option>
<?php } ?>
</select>
<select name="languages[]" size="5" multiple="multiple">
<?php foreach (perform_query($language_query) as $row) { ?>
<option value=<?= $row["language"] ?>><?= $row["language"] ?></option>
<?php } ?>
</select>
</div>
<div><input type="submit" value="Submit" /></div>
</form>
</body>
</html>
```

Example 13.69 Final contents of index.php

```
<?php
# Performs the given SQL query using PDO and returns the resulting rows.
# Displays an error message if the query fails.
function perform_query($query) {
try {
$db = new PDO("mysql:host=localhost;dbname=world", "jessica", "guiness");
$rows = $db->query($query);
return $rows;
} catch (PDOException $ex) {
?>
<p>Sorry, a database error occurred.</p>
<?php
return NULL;
}
}
```

Example 13.70 Final content of shared.php

```
body {
    font-family: "Helvetica", sans-serif;
    font-size: 14px;
    margin-left: auto;
    margin-right: auto;
    width: 60%;
}
h1 {
    margin: 0em;
    text-align: center;
}
.logo {
    height: 75px;
    margin-left: auto;
    margin-right: auto;
    width: 80%;
}
.logo img {
    height: 63px;
    vertical-align: middle;
    width: 69px;
}
```

Example 13.71 Final contents of adventure.css

```
<?php
include("top.html");
include("shared.php");
$languages = "" . implode("'", "", $_GET["languages"]) . "'";
$countries_query = "SELECT DISTINCT c.name
    FROM countries c
    JOIN languages l ON c.code = l.country_code
    WHERE c.continent = '" . $_GET["continent"] . "'
    AND l.language IN ($languages)
    AND l.official = 'T'
    AND ((c.gnp * 1000000) / c.population) < 10000
    OR c.life_expectancy < 70)
    ORDER BY c.name";
$rows = perform_query($countries_query);
if ($rows) { ?>
<h2>Countries that fit your preferences for your next adventure are:</h2>
<ul>
<?php foreach ($rows as $row) { ?>
<li><?= $row["name"] ?></li>
<?php } ?>
</ul>
<?php } else { ?>
<p>Sorry, there were no countries matching your preferences.</p>
<?php } ?>
</body>
</html>
```

Example 13.72 Final contents of recommendations.php

## Chapter Summary

- Databases are frequently used for applications that heavily rely on data and need concurrency, speed, reliability, and abstraction.
- Relational databases organize data into tables where columns represent attributes of objects and rows represent single objects.
- SQL is a declarative programming language that allows the user to define, manage, and search for data in relational database management systems.
- A SQL statement is made up of clauses. Each clause begins with a SQL keyword.
- The SQL SELECT statement is used to perform queries on a database.
- The SQL WHERE clause is used filter out rows that are affected by SQL statements.
- Joins are used to make queries that involve multiple tables.
- Database design is the process that decides the schema of a database. During this process, system objects and their attributes are identified, those objects and attributes are mapped into tables, and data types for those attributes are chosen.
- PDO is a PHP library of objects that a web programmer can use to connect to and query a MySQL database from inside a web page.

## References

- FirstSQL.com SQL tutorial: http://www.firstsql.com/tutor1.htm
- Wikipedia - SQL: http://en.wikipedia.org/wiki/SQL.
- SQL for Web Nerds: http://philip.greenspun.com/sql/
- Tutorials Point, MySQL tutorial: http://www.tutorialspoint.com/mysql/
- MySQL home page: http://www.mysql.com/
- MySQL documentation: http://dev.mysql.com/doc/
- MySQL operators and function reference: 
  - http://dev.mysql.com/doc/refman/6.0/en/funct-op-summary-ref.html
- MySQL precedence: 
  - http://dev.mysql.com/doc/refman/6.0/en/operator-precedence.html
- PHP PDO manual: http://www.php.net/manual/en/book.pdo.php
- PHP MySQL manual: http://www.php.net/mysql/
- PHP error handling: http://www.w3schools.com/php/php_error.asp
- PHP MySQL functions: http://www.php.net/manual/en/ref.mysql.php

## Chapter 14 Cookies and Sessions

![](img/b9238616310716971170a44e5b96fc70_556_0.png)

## Introduction

Most interesting web sites implement some kind of "stateful" interaction with their users where the site seems to remember information about the client across several pages. For example, the site might allow you to log in and remember who you are on future visits. Or the site might know how many times you have visited in the past or the time of your last visit, even if you did not explicitly log in.

The mechanism underneath these kinds of sites is called the cookie. Cookies are small pieces of data that enable sophisticated patterns of interaction between a site and a user. You may have heard of cookies while surfing the web, outside the context of programming.

In this chapter we will explore cookies in detail. We will discuss what cookies really are, common ways cookies are used, misconceptions about cookies, and how to use cookies to improve the web sites you develop. Later in the chapter we'll explore how to create sessions, which represent a higher abstraction built on top of cookies for even more advanced client/server interaction.

- 14.1 Cookie Basics
- 14.1.1 What is a Cookie?
- 14.1.2 Myths about Cookies
- 14.1.3 Lifecycle of a Cookie
- 14.1.4 How Cookies Are Stored
- 14.2 Programming with Cookies
- 14.2.1 Cookies in PHP
- 14.2.2 Cookies in JavaScript
- 14.2.3 A JavaScript Cookie Library
- 14.3 Sessions
- 14.3.1 Lifecycle of a Session
- 14.3.2 Sessions in PHP
- 14.4 Case Study: User Login System
- 14.4.1 Basic HTML/CSS Content
- 14.4.2 User Login Page
- 14.4.3 Grades and Teachers Pages
- 14.4.4 Restricting Access
- 14.4.5 Logging Out
- 14.4.6 Adding "Flash" Messages
- 14.4.7 Final File Contents

### 14.1 Cookie Basics

HTTP, the communication protocol that powers the web, is designed for a simple pattern of interaction for requesting individual documents. A client sends a request to a server, and the server sends back a response page. The server doesn't generally retain any memory about which clients have requested which pages, how many pages a given client has requested, or whether a given client has been to the site in the past. Since HTTP does not remember anything about the history or state of its communication, HTTP is called a stateless protocol.

![](img/b9238616310716971170a44e5b96fc70_557_0.png)

Figure 14.1 Web site remembering user information
