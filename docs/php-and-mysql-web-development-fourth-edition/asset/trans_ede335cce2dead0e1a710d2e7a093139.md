

如果你的查询包含计算列怎么办？例如，你可能会发出一个查询，该查询返回作为表达式结果计算的值：

```
SELECT CONCAT(first_name, ' ', last_name) FROM president
```

以这种方式编写的查询在以对象形式获取行时不合适。所选列的名称就是表达式本身，这不是一个合法的属性名。不过，你可以通过为列指定别名来提供一个合法的名称。以下查询将列别名设为 full_name：

```
SELECT CONCAT(first_name, ' ', last_name) AS full_name FROM president
```

如果你从该查询中以对象形式获取每一行，别名允许列作为 $row->full_name 来访问。

前面的示例使用这种形式的行获取循环，将每一行分配给 $row 变量：

```
while ($row = $sth->fetch ([{fetch_mode}]))
... handle row ...
```

不过，还有其他获取行的方法。一种是获取一个数组并将结果分配给一组变量。例如，要将 last_name 和 first_name 列分配给名为 $ln 和 $fn 的变量，并按 first name, last name 顺序打印姓名，请执行以下操作：

```
$stmt = 'SELECT last_name, first_name FROM president';
$sth = $dbh->query ($stmt);
while (list ($ln, $fn) = $sth->fetch (PDO::FETCH_NUM))
print ("$fn $ln\n");
```

变量可以使用你喜欢的任何合法名称，但它们在 list() 中的顺序必须与查询所选列的顺序对应。

还可以直接将单个列值检索到 PHP 变量中。为此，请使用 bindColumn() 将结果集的列绑定到变量，并使用 PDO::FETCH_BOUND 获取模式获取行。这会导致 fetch() 在还有行时返回 TRUE，并为每个获取的行将列值分配给绑定的变量：

```
$stmt = 'SELECT last_name, first_name FROM president';
$sth = $dbh->query ($stmt);
$sth->bindColumn (1, $ln);
$sth->bindColumn (2, $fn);
while ($sth->fetch (PDO::FETCH_BOUND))
printf ("$fn $ln\n", $fn, $ln);
```

要一次性将所有行获取到数组中，请使用 fetchAll()：

```
$rows = $sth->fetchAll ();
```

与 fetch() 类似，fetchAll() 使用默认获取模式，或接受显式获取模式参数。

语句句柄可以用作迭代器，而无需显式调用 fetch()：

```
foreach ($sth as $row)
printf ("%s %s\n", $row['first_name'], $row['last_name']);
```

默认获取模式决定行的返回方式。

## 9.1.5 测试查询结果中的 NULL 值

PHP 在结果集中使用 PHP NULL 值来表示 SQL NULL 值。检查 SELECT 查询返回的列值中是否为 NULL 的一种方法是使用 `is_null()` 函数。以下示例从 member 表中选择姓名并打印姓名和电子邮件地址，如果地址为 NULL，则打印“没有可用的电子邮件地址”：

```
$stmt = "SELECT last_name, first_name, email FROM member";
$sth = $dbh->query ($stmt);
while (list ($last_name, $first_name, $email) = $sth->fetch (PDO::FETCH_NUM))
{
    printf ("Name: %s, Email: ", $first_name, $last_name);
    if (is_null ($email))
        print ("No email address available");
    else
        print ($email);
    print ("\n");
}
```

你还可以通过使用 === 完全相等运算符将值与 PHP NULL 常量进行比较来测试 SQL NULL 值：

```
if ($email === NULL)
    print ('No email address available');
else
    print ($email);
```

PHP NULL 与未设置的值相同，因此 `isset()` 提供了另一种测试 NULL 值的方法：

```
if (!isset ($email))
    print ('No email address available');
else
    print ($email);
```

## 9.1.6 使用预处理语句

前面描述的 `exec()` 和 `query()` 方法执行 SQL 语句并立即返回结果。PDO 还可以分步准备和执行语句。使用数据库句柄配合 `prepare()` 获取语句句柄，并使用语句句柄执行语句：

```
$sth = $dbh->prepare ($stmt);
$sth->execute ();
```

执行语句后，如果它修改了行，可以通过调用 rowCount() 获取受影响的行数：

```
$count = $sth->rowCount ();
```

如果语句返回行，请在获取时对其进行计数。（rowCount() 仅适用于修改行的语句。）

预处理语句提供了一些重要功能：

- 语句字符串可以包含占位符，而非字面数据值。准备语句后，在执行前将特定数据值绑定到占位符，PDO 将处理转义或引用特殊字符或 NULL 值所需的任何操作。将值绑定到占位符有多种方法，如第 9.1.7 节“使用占位符处理数据引用问题”中所述。

- 预处理语句可以重复执行。这避免了每次执行的准备开销，对于你计划多次执行的语句非常有用，因为它可以提供增强的性能。例如，要插入多行，可以只 prepare() 一次 INSERT 语句。然后在循环中 execute() 它，每次循环为单行提供数据值，使用占位符将值绑定到语句。

## 9.1.7 使用占位符处理数据引用问题

在 PHP 中构建 SQL 语句字符串时，有必要了解引用问题，这与在 C 和 Perl 等其他语言中一样。假设你正在构建一个向表中插入新行的语句。在语句字符串中，你可能会为要插入到字符串列中的每个值加上引号：

```
$last = "O'Malley";
$first = "Brian";
$expiration = "2013-09-01";
$stmt = "INSERT INTO member (last_name,first_name,expiration)
VALUES('$last','$first','$expiration')";
```

这里的问题是，一个带引号的值本身包含一个引号（O'Malley），如果将语句发送到 MySQL 服务器，会导致语法错误。在 C 中处理此问题，我们可以调用 mysql_real_escape_string() 或 mysql_escape_string()。在 Perl DBI 脚本中，我们可以使用 quote()。PDO 有一个数据库句柄 quote() 方法，可实现几乎相同的目标。例如，调用 quote("O'Malley") 将返回值 ‘O’Malley’。要使用 quote() 构建语句，请将其返回的值直接插入语句字符串，而无需自己添加任何额外引号：

```
$last = $dbh->quote ("O'Malley");
$first = $dbh->quote ("Brian");
$expiration = $dbh->quote ("2013-09-01");
$stmt = "INSERT INTO member (last_name,first_name,expiration)
VALUES($last,$first,$expiration)";
```

不幸的是，quote() 存在一些缺点，与其同名的 DBI 版本相比，降低了其实用性：

- 并非所有驱动程序都实现了它，在这种情况下，它返回 FALSE 而不是带引号的字符串。

- 对于 NULL 值，你希望将单词 "NULL" 插入语句字符串，而不带任何周围引号。但是，如果将 NULL 传递给 quote()，它将返回空字符串（''）。要处理此问题，你必须以某种方式知道值是什么，或者对其进行测试，并根据它是否表示 NULL 值以不同方式处理。这会很快变得混乱。

由于这些缺陷，我建议避免使用 quote()，除非你知道你将仅处理非 NULL 字符串值数据。更好的方法是使用预处理语句。然后，你可以在 SQL 语句中指定占位符，并让 PDO 为你处理所有引用。要指示准备 SQL 语句时数据值应放置的位置，请使用 '?' 字符作为占位符标记。然后在执行语句时，将数据值作为参数数组提供：

```
$stmt = "INSERT INTO member (last_name,first_name,expiration) VALUES(?,?,?)";
$sth = $dbh->prepare ($stmt);
$sth->execute (array ('O'Malley', 'Brian', '2003-09-01'));
```

PDO 将处理字符串中特殊字符所需的任何操作，并正确处理数字和 NULL 等非字符串值。

提供数据值的另一种方法是在调用 execute() 之前使用 bindValue() 将它们单独绑定到占位符：

```
$stmt = "INSERT INTO member (last_name,first_name,expiration) VALUES(?,?,?)";
$sth = $dbh->prepare ($stmt);
$sth->bindValue (1, 'O'Malley');
$sth->bindValue (2, 'Brian');
$sth->bindValue (3, '2003-09-01');
$sth->execute ();
```

前面的示例使用位置 '?' 标记，它们都相同，仅由其在语句字符串中的位置区分。PDO 还支持命名占位符样式，其中占位符由冒号开头的名称组成。准备要执行的语句，然后将一个关联数组的值传递给 execute()，该数组将每个值绑定到相应的名称：

```
$stmt = "INSERT INTO member (last_name,first_name,expiration)
VALUES(:last_name,:first_name,:expiration)";
$sth = $dbh->prepare ($stmt);
$sth->execute (array
    ':last_name' => 'O'Malley',
    ':first_name' => 'Brian',
    ':expiration' => '2003-09-01'
);
```

