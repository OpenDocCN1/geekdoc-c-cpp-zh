

## 数据库

IndexedDB 是一种与您可能以前使用过的数据库（例如 MySQL 或 Web SQL 数据库）类似的数据库。最大的区别是，IndexedDB 使用对象存储而不是表来跟踪数据。IndexedDB 数据库只是在一个通用名称下分组的对象存储集合。

使用数据库的第一步是使用 indexedDB.open() 打开它，并传入要打开的数据库名称。如果给定名称的数据库已存在，则会发出打开请求；如果数据库不存在，则会发出创建并打开它的请求。对 indexedDB.open() 的调用返回一个 IDBRequest 实例，您可以向其附加 onerror 和 onsuccess 事件处理程序。示例如下：

![](img/aa3758c8bb399783ef1ddf650540c2c3_828_0.png)

```javascript
var request;
request = indexedDB.open("admin");
request.onerror = function(event) {
    alert("Something bad happened while trying to open: " +
    event.target.errorCode);
};
request.onsuccess = function(event) {
    database = event.target.result;
};
```

IndexedDBExample01.htm

在两个事件处理程序中，event.target 指向 request，因此两者可以互换使用。如果调用了 onsuccess 事件处理程序，则数据库实例对象（IDBDatabase）可在 event.target.result 中使用，并存储在 database 变量中。从这一点开始，所有与数据库交互的请求都通过数据库对象本身进行。如果发生错误，event.target.errorCode 中存储的错误代码指示问题的性质，如下所示（这些错误代码适用于所有操作）：

- IDBDatabaseException.UNKNOWN_ERR (1) — 错误是意外的，不属于任何可用类别。
- IDBDatabaseException.NON_TRANSIENT_ERR (2) — 不允许该操作。
- IDBDatabaseException.NOT_FOUND_ERR (3) — 未找到要执行操作的数据库。
- IDBDatabaseException.CONSTRAINT_ERR (4) — 违反了数据库约束。
- IDBDatabaseException.DATA_ERR (5) — 为事务提供的数据不满足要求。
- IDBDatabaseException.NOT_ALLOWED_ERR (6) — 不允许该操作。
- IDBDatabaseException.TRANSACTION_INACTIVE_ERR (7) — 尝试重用已完成的事务。
- IDBDatabaseException.ABORT_ERR (8) — 请求已中止，因此未成功。
- IDBDatabaseException.READ_ONLY_ERR (9) — 尝试在只读模式下写入或以其他方式更改数据。
- IDBDatabaseException.TIMEOUT_ERR (10) — 操作无法在可用时间内完成。
- IDBDatabaseException.QUOTA_ERR (11) — 剩余磁盘空间不足。

默认情况下，数据库没有关联的版本，因此在开始时设置初始版本是个好主意。为此，请调用 setVersion() 方法并将版本作为字符串传入。同样，这会创建一个请求对象，您需要为其分配事件处理程序：

```javascript
if (database.version != "1.0") {
    request = database.setVersion("1.0");
    request.onerror = function(event) {
        alert("Something bad happened while trying to set version: " +
        event.target.errorCode);
    };
    request.onsuccess = function(event) {
        alert("Database initialization complete. Database name: " + database.name +
        ", Version: " + database.version);
    };
} else {
    alert("Database already initialized. Database name: " + database.name +
    ", Version: " + database.version);
}
```

IndexedDBExample01.htm

此示例尝试将数据库版本设置为“1.0”。第一行检查 version 属性，以查看数据库版本是否已设置。如果没有，则调用 setVersion() 来创建版本更改请求。如果该请求成功，则会显示一条消息，指示版本更改已完成。（在实际实现中，您将在此处设置对象存储。有关详细信息，请参见下一节。）

如果数据库版本已经是“1.0”，则会显示一条消息，指出数据库已初始化。这就是您可以判断要使用的数据库是否已设置适当对象存储的基本模式。在 Web 应用程序的生命周期中，随着数据结构的更新和修改，您可能会有多个不同版本的数据库。

## 对象存储

一旦建立与数据库的连接，下一步就是与对象存储进行交互。如果数据库版本与您预期的不匹配，那么您可能需要创建一个对象存储。但是，在创建对象存储之前，考虑要存储的数据类型非常重要。

假设您想要存储包含用户名、密码等的用户记录。存储单条记录的对象可能如下所示：

```javascript
var user = {
    username: "007",
    firstname: "James",
    lastname: "Bond",
    password: "foo"
};
```

查看此对象，您可以轻松看出，此对象存储的适当键是 username 属性。用户名必须是全局唯一的，并且这很可能是您大多数时间访问数据的方式。这一点很重要，因为您在创建对象存储时必须指定键。为这些用户创建对象存储的方法如下：

```javascript
var store = db.createObjectStore("users", { keyPath: "username" });
```

第二个参数的 keyPath 属性指示应作为键使用的存储对象的属性名称。

既然您现在有了对象存储的引用，就可以使用 add() 或 put() 将其填充数据。这两个方法都接受一个参数，即要存储的对象，并将对象保存到对象存储中。这两者之间的区别仅在对象存储中已存在具有相同键的对象时才会出现。在这种情况下，add() 会导致错误，而 put() 只会覆盖该对象。更简单地说，可以将 add() 视为用于插入新值，而 put() 用于更新值。因此，要首次初始化对象存储，您可能需要执行类似以下的操作：

![](img/aa3758c8bb399783ef1ddf650540c2c3_830_0.png)

```javascript
// where users is an array of new users
var i = 0,
    len = users.length;
while(i < len){
    store.add(users[i++]);
}
```

每次调用 add() 或 put() 都会为对象存储创建一个新的更新请求。如果您想验证请求是否成功完成，可以将请求对象存储在变量中，并分配 onerror 和 onsuccess 事件处理程序：

```javascript
// where users is an array of new users
var i = 0,
    request,
    requests = [],
    len = users.length;
while(i < len){
    request = store.add(users[i++]);
    request.onerror = function(){
        //handle error
    };
    request.onsuccess = function(){
        //handle success
    };
    requests.push(request);
}
```

一旦对象存储被创建并填充数据，就可以开始查询了。

## 事务

在对象存储创建步骤之后，所有后续操作都通过 _事务_ 完成。事务是使用数据库对象上的 `transaction()` 方法创建的。任何时候您想要读取或更改数据时，都会使用事务将所有更改组合在一起。以最简单的形式，您可以按如下方式创建新事务：

```javascript
var transaction = db.transaction();
```

如果不指定参数，您将对数据库中的所有对象存储具有只读访问权限。为了更加优化，您可以指定要访问的一个或多个对象存储名称：

```javascript
var transaction = db.transaction("users");
```

这确保了仅在事务期间加载和可用 `users` 对象存储的信息。如果您想访问多个对象存储，第一个参数也可以是字符串数组：

```javascript
var transaction = db.transaction(["users", "anotherStore"]);
```

如前所述，这些事务中的每一个都以只读方式访问数据。要更改这一点，您必须传入第二个参数以指示访问模式。这些常量可在 `IDBTransaction` 上作为 `READ_ONLY` (0)、`READ_WRITE` (1) 和 `VERSION_CHANGE` (2) 使用。虽然 Internet Explorer 10+ 和 Firefox 4+ 实现了 `IDBTransaction`，但 Chrome 通过 `webkitIDBTransaction` 支持它，因此需要以下代码来规范接口：

```javascript
var IDBTransaction = window.IDBTransaction || window.webkitIDBTransaction;
```

![](img/aa3758c8bb399783ef1ddf650540c2c3_831_0.png)

IndexedDBExample03.htm

进行此设置后，您可以指定 `transaction()` 的第二个参数：

```javascript
var transaction = db.transaction("users", IDBTransaction.READ_WRITE);
```

IndexedDBExample03.htm

此事务能够读取和写入 `users` 对象存储。

一旦您有了事务的引用，就可以使用 `objectStore()` 方法并传入要操作的存储名称来访问特定的对象存储。然后，您可以像以前一样使用 `add()` 和 `put()`，以及使用 `get()` 检索值、`delete()` 删除对象和 `clear()` 删除所有对象。`get()` 和 `delete()` 方法都接受对象键作为参数，所有这五个方法都会创建一个新的请求对象。例如：

