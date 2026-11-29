
## Countries that fit your preferences for your next adventure are:

- kevin twomeythree@kidoo
- mary password

### Example 15.28 Malicious SQL query that exposes data

## Sanitizing User Input

| PDO Method | Description |
| :--- | :--- |
| query($sql) | Query the database (SELECT) and return the rows matched |
| exec($sql) | Modify database (e.g. UPDATE) and return # of rows matched |
| quote(str) | Escape characters in a string for usage in a SQL query |
| prepare($sql) | Generates a SQL prepared statement |

### Table 15.7 PHP PDO object methods

Luckily, the solution to the vulnerabilities in our Adventure Recommender is quite simple: Never put user input directly into a SQL statement. There are several ways to achieve this. We'll first look at the simplest way, by encoding or sanitizing our user input.

The main problem with inserting user-supplied strings into our SQL queries is that they can contain characters such as ' and -- that affect the query. We could write code to scan over the user input and strip out any such characters. Since we may not know all SQL syntax, though, we might not know of all possible characters that have the potential for abuse. This is a task best left to the experts.

Database libraries like PHP's PDO library generally include some kind of function that will encode or quote a given string to make it safe for inclusion in a SQL query. Such a function will strip out, or escape with a backslash, any unsafe characters from the string passed to it. Every untrusted value to be inserted into a SQL query should first be passed to such an encoding function.

In PDO the function for performing this task is the quote method of the PDO object, which accepts a string as its parameter and returns a safely SQL-quoted version of this string. Importantly in our case, it escapes apostrophes, to prevent users from getting out of SQL strings we build from user input. It also surrounds your parameter's value with quotation marks unless you specify otherwise. For example, $db->quote("'oh no', 'quotes'!") returns "'oh no', 'quotes'!".

Example 15.29 shows a corrected version of the code to perform your query. This version is not subject to SQL injection attacks and will not display user data if malicious input is passed to it.

```
$db = new PDO("mysql:dbname=imdb_small", "jessica", "guinness");
...
$languages = array();
foreach ($_POST["languages"] as $language) {
    $languages[] = $db->quote($language);
}
$languages = implode(", ", $languages);
$continent = $db->quote($_POST["continent"]);
$countries_query = "SELECT DISTINCT c.name"
FROM countries c
JOIN languages l ON c.code = l.country_code
WHERE c.continent = $continent
AND l.language IN ($languages)
AND l.official = 'T'
AND ((c.gnp * 1000000) / c.population) < 10000
OR c.life_expectancy < 70)
ORDER BY c.name";
$rows = perform_query($countries_query);
```

### Example 15.29 SQL query with escaped user input

If your app uses the MySQL-specific database functions such as mysql_connect and mysql_query rather than PDO, you should instead look up the mysql_real_escape_string function, which is largely the same as the PDO object's quote method. But we highly recommend PDO over such functions for reasons outlined in the database chapter.

The importance of sanitizing user input in database queries was the punch line of a well-known web comic strip called xkcd entitled, "Exploits of a Mom." The particular strip depicts a mother answering a phone call from her son's school administrator. The administrator is upset because the son has attacked the school's database and erased their student data by exploiting an SQL injection vulnerability. The mother, rather than being upset with her son or apologetic, chastises the administrator for failing to sanitize the school's database inputs. The comic in question can be found at http://xkcd.com/327/.

## Prepared Statements

It is very difficult to ensure that you have done a perfect job of sanitizing every piece of user input before it is inserted into a SQL query in your PHP code. This technique is generally considered error-prone and likely to have mistakes and leaks that leave openings for SQL injection attacks.

**prepared statement**
A pre-compiled SQL query template that can be filled with parameter values and executed multiple times.

A more reliable technique for creating robust queries is to use what are called prepared statements. To understand prepared statements, it may be helpful to think for a moment about how a database server application such as MySQL operates. Generally when it is given a query in SQL format, it must parse that query to understand its meaning. After doing so, the server generally tries to optimize the query so that it will execute as efficiently as possible. At this point the query is said to be "compiled" and ready to execute, so the server executes the query and returns the results. If you submit the same query again, the entire process must be repeated, parsing, optimizing, compiling, and executing the query.

A prepared statement is when you submit a (mostly or entirely) complete SQL query to the database server and have the server perform the steps of parsing, optimizing, and compiling the query ahead of time, before it is actually executed. There are several reasons that this can be useful. For one, it is more efficient; the query is compiled once and then can be executed quickly many times afterward.

The other important benefit of a prepared statement is that it allows you to "lock down" the structure of a query so that it cannot be tampered with by malicious user input. You supply the entire text of the query, leaving markers where pieces of user input will be inserted. The database server will build the entire query for execution and leave a blank spot for those specific input values to be inserted. The idea is that even if you later try to insert a long piece of input such as SQL syntax and UNION statements, the prepared statement has already compiled and locked down its query structure and is not willing to add any more large statements to itself such as UNIONs, only simple values.

The concept becomes clearer with an example. In PHP with the PDO library, a prepared statement is created using the prepare method of the PDO object. The method accepts a string parameter representing the complete or partial query, and returns an object of type PDOStatement. This statement object has methods of its own that will allow you to execute it with given values for any parameters left missing in the originally prepared query.

The idea is that anywhere you would have inserted user input, you should instead place special parameter markers. One way to specify a parameter marker is with a question mark, ?.

```
$stmt = $db->prepare("SELECT * FROM user WHERE name=? AND password=?");
```

Calling the prepare method does not actually run the query; it merely pre-compiles the prepared statement. To actually run the query, call the execute method on the PDOStatement object. The execute method accepts an array in which you pass in the values to supply in place of the question mark markers. In our example below, we supply "kevin" for the first parameter (the name) and "twentythreeskidoo" for the second parameter marker (the password).

```
$stmt->execute(array("kevin", "twentythreeskidoo"));
```

More likely the values in the array come from your user input; that's the whole point. So the query execution would look more like this:

```
$stmt->execute(array($_POST["name"], $_POST["pw"]));
```

Another way to specify parameter markers is with names preceded by colons. The names can be any identifier you choose.

```
$stmt = $db->prepare("SELECT * FROM user WHERE name=:name AND password=:pw");
```

When executing the query, you now pass an associative array, with "name" => "value" pairs.

```
$stmt->execute(array(":name" => $_POST["name"], ":pw" => $_POST["pw"]));
```

This style behaves the same way as the question-mark style, but it is more explicit about which value is mapped to which parameter marker. We recommend this second style because it is less prone to mistakenly passing the wrong value for the wrong parameter.

Another style is to bind each parameter's value individually before calling execute by calling the bindParam method on the PDOStatement object. The method accepts two parameters: the parameter marker name and the value to bind to that parameter. If you bind the parameters one at a time in this way, you don't need to pass anything when you call execute.

```
$stmt->bindParam(":name", $_POST["name"]);
$stmt->bindParam(":pw", $_POST["pw"]);
$stmt->execute();
```

You can pass an optional third parameter of a constant representing the data type to use. The type constant helps PDO know whether to put quotes or other markers around the parameter's value (such as if it is a string). Common types include PDO::PARAM_STR for a string (the default) or PDO::PARAM_INT for an integer. If you don't supply a type, the database server tries its best to infer the type from the database's table column types.
