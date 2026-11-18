

```javascript
// function show the departments retrieved
function showDepartments(tx, rs) {
  // get reference to the department select
  var selectObj = document.getElementById('department');

  // loop through department recordset and add to select
  for (var i=0; i < rs.rows.length; i++) {
    row = rs.rows.item(i);
    selectObj.options[selectObj.options.length] =
      new Option(row.deptname, row.deptid, false, false);
  }
}
```

```javascript
// function to get the grocery items
function getGroceryItems() {
  // start our database transaction
  shoppingDb.readTransaction(function(tx) {
    // retrieve the list of items
    tx.executeSql('SELECT * FROM groceryitems, departments WHERE groceryitems.deptid=departments.deptid ORDER BY deptname ASC',
    [], showGroceryItems, onDBError);
  });
}
```

```javascript
// function to show the grocery item list
function showGroceryItems(tx, rs) {
  var myShoppingList = document.getElementById('myShoppingList');
  var tableRow = '<table>';
  var row = null;

  // set table headings
  tableRow +=
    '<tr><td>Quantity</td><td>Item</td><td>Department</td><td>Delete</td></tr>';

  // loop through record set returned
  for (var i=0; i < rs.rows.length; i++) {
    // retrieve our row
    row = rs.rows.item(i);

    // build our table row
    tableRow += '<tr><td>' + row.quantity + '</td>' +
      '<td>' + row.itemname + '</td>' +
      '<td>' + row.deptname + '</td>' +
      '<td><button onclick="deleteItem(' +
      row.itemid + '")">X</button></td></tr>';
  }
  tableRow += '</table>';

  // set our info in the div
  myShoppingList.innerHTML = tableRow;
}
```

```javascript
// add a grocery item to our database groceryitems table
function addGroceryItem() {
    // open our database transaction async call
    shoppingdb.transaction(function(tx) {
        // retrieve our data for the grocery item
        var itemname = document.getElementById('item').value;
        var quantity = parseInt(document.getElementById('quantity').value);
        var deptid = parseInt(document.getElementById('deptid').value);
        // perform our executeSql insert
        tx.executeSql('INSERT INTO groceryitems(quantity, itemname, deptid) VALUES (?,?,?)',
            [quantity, itemname, deptid], getGroceryItems, onDbError);
    });
}

// function remove an item from the list
function deleteItem(id) {
    // start our transaction
    shoppingdb.transaction(function(tx) {
        // execute sql to delete the item from the database
        tx.executeSql('DELETE FROM groceryitems WHERE itemid=?',
            [id], getGroceryItems, onDbError);
    });
}

// function reset grocery list
function resetGroceryList() {
    // start our transaction
    shoppingdb.transaction(function(tx) {
        // execute our sql to drop the grocery item table
        tx.executeSql('DROP TABLE groceryitems', [], nullHandler, onDbError);
    });
}

// function remove DATABASE
function removeDatabase() {
    // start our transaction
    shoppingdb.transaction(function(tx) {
        // drop our tables
        tx.executeSql('DROP TABLE departments', [], nullHandler, onDbError);
        tx.executeSql('DROP TABLE groceryitems', [], nullHandler, onDBError);
    });
}

// call init on load
window.addEventListener('load', init, false);
```

</script>
</head>
<body>
<section>
Quantity:<input type="number" id="quantity" />
Item:<input type="text" id="item" placeholder="Milk" />
Department:<select id="department"><option>select</option></select>
<button id="addGroceryItem">Add Item</button>
</section>
<section id="myShoppingList"></section>
<section>
<button id="resetGroceryList">Reset Grocery List</button>
<button id="removeDatabase">Remove Database</button>
</section>
</body>
</html>

当页面在浏览器中加载时，init 函数将通过验证 window.openDatabase 方法是否可用来检查 Web SQL 数据库 API 是否可用。如果可用，则使用数据库参数调用 openDatabase 方法。在此示例中，脚本将大小设置为大约 5MB，因为浏览器似乎不会针对此大小或更小的数据库创建向用户确认。如果数据库在创建时或之后超过此大小，浏览器将向用户确认以分配更多空间。如果这是您第一次运行代码，则将创建数据库并返回句柄；否则，将打开数据库。由于该示例使用 departments 表的值来加载部门列表，您需要确保如果这是新的数据库实例，则使用查找信息填充 departments 表。为了检查是否需要创建表，脚本通过执行简单查询来检查数据库表的存在，并在 dbPresent 方法中尝试选择部门表中的第一行。如果表尚不存在，则脚本将创建两个表，并在 initShoppingDb 方法中将部门值插入 departments 表。加载数据库后，脚本将从数据库加载部门到选择列表，并通过调用 getGroceryItems 方法显示任何存储的杂货项目。getGroceryItems 方法将打开另一个事务以请求 groceryitems 表中的所有项目，如果成功，则将结果行集传递给 showGroceryItems 方法。show 方法将随后循环遍历杂货项目，并在页面的 myShoppingList 部分中显示它们。

## 注意

transaction 方法用于需要数据库写入权限的 SQL 命令。通过要求写入权限，事务会在数据库上放置写入锁，防止其他人在此时向数据库写入。如果您仅对数据库执行读取命令，则应使用 readTransaction 方法。readTransaction 方法的调用方式与 transaction 方法相同。

页面初始化完成且数据库和部门已填充后，访客可以输入数量和物品，并为购物清单中的新项目选择部门。addGroceryItem 将获取这些信息，创建数据库事务，并在内联函数调用中执行 SQL 插入以添加项目。如果插入失败，您将调用错误处理程序 onDbError，它将显示错误。如果成功，脚本将调用 getGroceryItems，随后调用 showGroceryItems 以显示从 groceryitems 表返回的结果行集。图 11.3 显示了输入多个项目后的输出。

![](img/cb29a75fb3c38f9caf4e6aa4d9216b2c_324_0.png)

图 11.3 添加多个杂货项目后的示例输出

调用 getGroceryItems 函数时，脚本将使用内联函数调用 readTransaction 方法来执行 executeSql。SQL 命令从 groceries 表中选择所有记录，按部门分组，并按部门字母顺序排序。此外，SQL 命令通过 deptid 将 groceries 表和 departments 表连接，以便结果集还包含要显示的部门名称。如果 executeSql 调用成功，脚本将事务引用和结果记录集传递给 showGroceryItems。为了显示记录集中的结果，脚本将循环遍历记录集行。每一行表示 SQL 查询返回的记录，您可以通过点号表示法引用每个字段。

要删除项目，访客单击 X 按钮，该按钮会传递项目 ID 调用 deleteItem 方法。页面随后使用传递的项目 ID 从 groceries 表中删除该项目。如果调用成功，则通过获取和显示杂货项目函数刷新列表。最后，访客可以重置杂货清单，这将从 groceries 表中删除所有项目。

本示例是将客户端 Web 数据库集成到网站和应用程序中的快速示例。该示例涵盖了记录的写入、检索、更新和删除，以及数据库的初始创建。此功能提供了实现您自己的数据库存储所需的基础模块。

## 摘要

在本章中，您了解了在客户端浏览器上存储数据的一些激动人心的新方法。以前，客户端浏览器技术仅限于使用 cookie。随着会话存储、本地存储和 Web 数据库的加入，现在有一个功能强大（尽管还很年轻）的平台，您可以在其中存储简单的键/值对或复杂的数据结构。利用这些存储选项，您可以创建功能强大的脱机应用程序，减少为获取数据而与服务器的往返次数，并在客户端跨浏览器会话存储强大的信息。

