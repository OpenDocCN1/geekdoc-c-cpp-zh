

我在接下来的 smartRToEdit() 函数中修复这些缺陷，但首先要研究这个更简单的函数，因为 smartRToEdit() 是基于 rToEdit() 的。

```php
function rToEdit( $query){
    //given a one-record query, creates a form to edit that record
    //works on any table, but allows direct editing of keys
    //use smartRToEdit instead if you can

    global $dbConn;
    $output = "";
    $result = mysql_query($query, $dbConn);
    $row = mysql_fetch_assoc($result);

    //get table name from field object
    $fieldObj = mysql_fetch_field($result, 0);
    $tableName = $fieldObj->table;

    $output .= <<< HERE
<form action = "updateRecord.php"
    method = "post">

<fieldset>

    <input type = "hidden"
        name = "tableName"
        value = "$tableName" />

HERE;

    foreach ($row as $col=>$val){
    $output .= <<<HERE
    <label>$col</label>
    <input type = "text"
        name = "$col"
        value = "$val" />

HERE;
    } // end foreach
    $output .= <<< HERE
<button type = "submit">
update this record
</button>
</fieldset>
</form>
HERE;
return $output;
} // end rToEdit;
```

![](img/0491b556bd59d854a92ff3f00714cc3a_477_0.png)

如果普通的 rToEdit() 函数如此危险，你可能会好奇我为什么要包含它。答案很简单。rToEdit 可以用于数据库中绝对任何表。接下来更高级的 smartRToEdit() 更安全，但它依赖于对数据设计的一些假设。如果你需要构建自己的数据访问函数，可以以更简单的 rToEdit() 为基础，并根据你的数据设计实现自己的安全功能。

## 构建更智能的编辑表单

smartRToEdit() 函数在 rToEdit() 的基本设计基础上构建，但弥补了 rToEdit() 设计中的几个主要缺陷。请看更智能的代码：

```php
function smartRToEdit( $query){
    //given a one-record query, creates a form to edit that record
    //Doesn't let user edit first (primary key) field
    //generates dropdown list for foreign keys
    //MUCH safer than ordinary rToEdit function

    // --restrictions on table design--
    //foreign keys MUST be named tableID where 'table' is table name 
    // (because mySQL doesn't recognize foreign key indicators)
    // I also expect a 'name' field in any table used as a foreign key
    // (for same reason)

    global $dbConn;
    $output = "";
    $result = mysql_query($query, $dbConn);
    $row = mysql_fetch_assoc($result);

    //get table name from field object
    $fieldObj = mysql_fetch_field($result, 0);
    $tableName = $fieldObj->table;
    $output .= <<< HERE
<form action = "updateRecord.php"
method = "post">
<fieldset>
<input type = "hidden"
name = "tableName"
value = "$tableName" />
<dl>
HERE;

    $fieldNum = 0;
    foreach ($row as $col => $val){
    if ($fieldNum == 0){
    //It's primary key. don't make textbox,
    //but store value in hidden field instead
    //user shouldn't be able to edit primary keys
    $output .= <<< HERE
<dt>$col</dt>
<dd>$val
<input type = "hidden"
name = "$col"
value = "$val" /></dd>
HERE;
    } else if (preg_match("/(.*)ID$/", $col, $match)) {
    //it's a foreign key reference
    // get table name (match[1])
    //create a listbox based on table name and its name field
    $valList = fieldToList($match[1], $col, $fieldNum, "name");

    $output .= <<<HERE
<dt>$col</dt>
<dd>$valList</dd>
HERE;
    } else {
        $output .= <<<HERE
<dt>$col</dt>
<dd>
<input type = "text"
    name = "$col"
    value = "$val" /></dd>
HERE;
    } // end if
    $fieldNum++;
    } // end foreach
    $output .= <<< HERE
</dl>
<button type = "submit">
    update this record
</button>
</fieldset>
</form>

HERE;
return $output;
} // end smartRToEdit
```

使这个函数变得“智能”的，是它能够检查记录中的每个字段，并猜测该字段的类型。图 12.13 显示了 smartRToEdit() 程序的结果，以便你可以将其与图 12.12 中不那么聪明的函数进行比较。

## 确定字段类型

就此函数而言，记录中有三种字段类型需要以不同方式处理。

- 主键。如果一个字段是主键，其值需要传递给下一个程序，但用户不应能够编辑它。

![](img/0491b556bd59d854a92ff3f00714cc3a_480_0.png)

图 12.13 smartRToEdit 函数防止了许多可能的错误。

- 外键。如果一个字段是对另一张表的外键引用，用户只能间接编辑其值。最佳方法是提供一个下拉列表框，显示用户能够识别的值。这些值中的每一个都对应次要记录中的一个键。例如，在图 12.13 中，operationID 字段有一个列表框。operationID 字段是 agent 表中的一个外键引用。普通的 rToEdit() 函数允许用户在文本框中输入任何索引编号，而没有任何真正的指示说明哪些数据与该索引相关。此版本构建一个显示操作名称的下拉列表。与这些名称关联的键值存储在每个 option 的 value 属性中。（详情将在 fieldToList() 函数中介绍。）用户不需要知道任何关于外键引用或关系结构的知识——他只需从列表中选择一个操作即可。每次用户选择添加记录时，该列表都会动态生成，因此它始终反映机构中的所有操作。

- 既不是主键也不是次要键。在这种情况下，我打印一个简单的文本框，以便用户可以输入字段的值。在所有情况下，输出都将反映字段的当前值。

### 处理主键

主键值对程序来说比对用户更重要。我决定显示它，但绝不使其以任何方式可编辑。主键不应被编辑，而应仅通过添加或删除记录来更改。

我依赖一些约定来确定一个字段是否是主键。我假设记录中的第一个字段（字段编号 0）是主键。这是一个非常常见的约定，但并非通用。由于在此示例中我创建了数据设计，我可以确定每个表中的字段编号 0 都是主键。对于该字段，我只是在普通的 HTML 表格行中打印了字段名和值。我在一个隐藏字段中添加了键的值，以便下一个程序可以访问它。

你可以使用第 9 章中描述的 mysql_fetch_field() 函数来确定一个字段是否是主键。每个字段都有一个 "primary_key" 标识符，如果该字段是主键则为 1，否则为 0。我曾在所有数据库上使用此技术时遇到问题，因此我改用这里描述的技术。

### 识别外键

不幸的是，没有可靠的方法（至少在 MySQL 中）来确定一个字段是否是外键引用。我不得不依赖命名约定，以确保我的程序将字段识别为外键引用。我决定，数据库中所有外键字段都将带有外表的名称，后跟值 ID。例如，对 operation 表的外键引用在我的数据库中将始终称为 operationID。

遵循这个约定本身就是明智的，因为它使字段名易于记忆。在 smartRToEdit() 中，这变得至关重要，因为这是判断字段是否为外键引用的唯一方法。我使用了一个 else if 子句来检查任何不是主键（已在 if 子句中检查）的字段的名称。preg_match() 函数让我可以使用强大的正则表达式匹配来确定字段的名称。

我使用以下语句来确定一个字段是否是外键：

```php
} else if (preg_match("/(.*)ID$/", $col, $match)) {
```

它使用一个简单但强大的正则表达式：/(.*)ID$/。这个表达式查找任何以 ID 结尾的行。（回顾，$ 表示字符串的结尾。）".*" 表示任意数量的字符。.* 两边的括号告诉 PHP 将 ID 之前的所有字符存储在一个名为 $match 的特殊数组中。由于该表达式中只有一个要匹配的模式，ID 之前的所有字符都包含表名。因此，这个正则表达式获取字段名并确定它是否以 ID 结尾。如果是，字段名的开头部分（除 ID 之外的所有内容）将存储在 $match[1] 中。如果 $col 包含 operationID，此行返回 TRUE（因为 operationID 以 ID 结尾），表名（operation）将存储在 $match[1] 中。

