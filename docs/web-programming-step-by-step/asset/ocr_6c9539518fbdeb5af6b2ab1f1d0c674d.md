```
<h1>Actors whose names begin with &quot;Del&quot;</h1>
<ul>
<?php
$db = new PDO("mysql:dbname=imdb_small", "jessica", "guinness");
$rows = $db->query("SELECT * FROM actors WHERE last_name LIKE 'Del%'");
foreach ($rows as $row) {
?>
<li> First name: <?= $row["first_name"] ?>,
Last name: <?= $row["last_name"] ?> </li>
<?php
}
?>
</ul>
```

# Actors whose names begin with "Del"

+   * First name: Bencic, Last name: Del Toro
+   * First name: Michael, Last name: Delano
+   * First name: Brian, Last name: Delate
+   * First name: Charlie, Last name: Dell
+   * First name: Michael, Last name: DeLorenzo
+   * First name: Maria, Last name Del Rosario Gutierrez

# Example 13.48 Using a foreach loop over query results

It is easy to make mistakes in the query sent to the query method. The first kind of mistake is sending a query with incorrect SQL syntax. This can be caused by any number of things including misspelling keywords, table or column names, forgetting a clause, ordering clauses incorrectly (e.g., putting the WHERE clause before the FROM clause), or forgetting quotes around string parameters. Recall that when you send a malformed query to the query method, FALSE is returned. If you try to do a foreach loop over a FALSE value, you get an error like the following in your browser:

> Common Error
> Malformed queries

> Warning: Invalid argument supplied for foreach() in myfile.php on line 27

Even if the syntax of the query is correct, the query may be logically incorrect. In this case, you will get a valid MySQL resource object, but the results won't contain the data you expect. Suppose we are trying to find all movies released in the year 2000. We could use the following query:

```
$rows = $db->query("SELECT id FROM movies WHERE year = 2000");
```

The query results are rows that contain only a single index, $row["id"], storing each id number matched. But suppose we try to display the name of each movie on the web page. When we try to access $row["name"], we will get an error like the following:

> Notice: Undefined index: name in myfile.php on line 34

To avoid these kinds of errors, before inserting SQL queries into a PHP page, construct your query in the MySQL console and make sure it is correct there first. Once your query works in the console, then insert it into your page replacing any parameters with variables where necessary.

When you have a long query, you can store your query string into a variable first and then call the query method with the string as a parameter. Having readable queries will help you and others who