The other important benefit of a prepared statement is that it allows you to "lock down" the structure of a query so that it cannot be tampered with by malicious user input. You supply the entire text of the query, leaving markers where pieces of user input will be inserted. The database server will build the entire query for execution and leave a blank spot for those specific input values to be inserted. The idea is that even if you later try to insert a long piece of input such as SQL syntax and UNION statements, the prepared statement has already compiled and locked down its query structure and is not willing to add any more large statements to itself such as UNIONs, only simple values.

The concept becomes clearer with an example. In PHP with the PDO library, a prepared statement is created using the prepare method of the DBO object. The method accepts a string parameter representing the complete or partial query, and returns an object of type PDOStatement. This statement object has methods of its own that will allow you to execute it with given values for any parameters left missing in the originally prepared query.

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