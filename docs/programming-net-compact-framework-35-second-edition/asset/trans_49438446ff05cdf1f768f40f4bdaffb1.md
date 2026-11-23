

需要 SQL Server CE，DataSet 对象仍然是向用户显示数据并将所有数据（或其子集）作为 XML 文件持久化的最佳方式。

## DataSet 类限制

DataSet 对象不具备临时查询功能。相反，DataSet 对象中的数据是以编程方式访问的，而不是通过 SELECT 语句。使用数据对象的属性和方法来访问数据。因此，你可以通过使用 For Each 语句遍历其 Rows 集合来访问数据表中的所有行；可以通过表的 Select 方法访问满足特定条件的数据表中的所有行；还可以通过使用父行的 GetChildRows 方法来访问关系中的行。

## 6.2.1 创建和访问 DataSet、DataTable 和 DataView 对象

创建 DataSet 对象非常简单：你只需使用“new”实例化它，并可选择指定一个名称，如下所示：

```
dsDB = new DataSet("AnyName");
```

在 DataSet 对象内，你可以创建 DataTable 对象并从头开始填充它，如清单 6.1 所示。

### 清单 6.1：从头开始构建 DataTable 对象

```
private void CreateTable() {
    // Create an empty table.
    DataTable dtabCustomers = new DataTable("Customers");

    // Create three columns.
    DataColumn dcolID = new DataColumn("ID");
    dcolID.DataType = typeof(int);
    dcolID.AutoIncrement = true;
    dcolID.AutoIncrementSeed = 1;
    dcolID.AutoIncrementStep = 1;

    DataColumn dcolName = new DataColumn("Name");
    dcolName.DataType = typeof(string);

    DataColumn dcolAddress = new DataColumn("Address");
    dcolAddress.DataType = typeof(string);

    // Add the columns to the table.
    dtabCustomers.Columns.Add(dcolID);
    dtabCustomers.Columns.Add(dcolName);
    dtabCustomers.Columns.Add(dcolAddress);

    // Add a primary key constraint.
    dtabCustomers.Constraints.Add("PKCust", dcolID, true);

    // Add two rows to the table
    DataRow drowCust;
    drowCust = dtabCustomers.NewRow();
    drowCust["Name"] = "Amalgamated United";
    drowCust["Address"] = " PO Box 123, 98765";
    dtabCustomers.Rows.Add(drowCust);
    drowCust = dtabCustomers.NewRow();
    drowCust["Name"] = "United Amalgamated";
    drowCust["Address"] = " PO Box 987, 12345";
    dtabCustomers.Rows.Add(drowCust);
}
```

然而，创建和填充数据表最常见的方式是针对数据库执行 SELECT 语句，并将结果放入 DataTable 对象中。这些 SELECT 语句可以简单到 SELECT * FROM Products，也可以复杂到包含聚合函数和分组的多表连接。同一数据集中的不同数据表可以来自不同的数据库。我们将在本章后面的 Microsoft SQL Server CE 和 Microsoft SQL Server 部分中介绍在数据集与数据库之间移动数据的详细信息。目前，我们只关心访问驻留在数据集中的数据，以及数据在数据集与用户之间的移动。

### 6.2.1.1 了解数据表

数据表由列集合和行集合组成。DataRow 对象是 Items 的集合，即行的字段。要访问数据表中的值，必须指定行号和列标识符（列名或列号），如下面的代码所示，该代码将 dtabCategories 数据表中第二行的 CategoryName 列设置为 Muzzy：

```
dtabCategories.Rows[1]["CategoryName"] = "Muzzy";
```

你也可以使用 DataTable 类的 Select 方法按值访问行。下面的代码返回 CategoryName 为 Widgets 的行数组：

```
dsDB.Tables["Categories"].Select("CategoryName = 'Widgets'");
```

要保存对数组中第一行的引用，请编写以下行。（请记住，数组是从零开始索引的；此数组的第一行是行 0。）

```
drowx = dsDB.Tables["Categories"].Select("CategoryName = 'Widgets'")[0];
```

按名称访问列可以使代码更具可读性，但按索引值而非名称访问列可使代码执行速度更快。一种良好的性能策略是只查找一次名称对应的索引值，之后按索引值访问列。

我们常将数据表视为二维对象，但应将其视为三维对象。数据表中的每个数据元素（即每个字段）最多可有四个值，称为版本：Current、Original、Proposed 和 Default。

每个字段有四个可能的值并不一定会使数据表变大四倍，因为值仅在必要时才存在。例如，Default 版本应用于列级别，而非单个字段级别。每个列最多有一个 Default 值，而不是每个字段一个。

除了字段可能有多个版本外，各行还具有状态值，例如 Unchanged、Modified、Added 或 Deleted。在对数据集进行编程时，理解版本和状态代码的含义以及它们之间的关系至关重要。

为说明这一点，我们关注两个字段版本（Original 和 Current）以及两个行状态（Unchanged 和 Modified）。

当向数据表添加新行时，Original 和 Current 值相等，状态设置为 Unchanged。当数据表中的字段值发生更改（无论是由于你的代码所做的更改，还是用户对数据绑定控件的操作）时，新值将成为 Current 值，旧值保持为 Original 值，状态设置为 Modified。

在程序执行的某个时刻，你决定已“完成”更改，新值不再是“新”值。也就是说，你希望丢弃 Original 值并用 Current 值替换它，并将行状态重新设置为 Unchanged。通常，这种“重排”版本和状态的愿望是因为你已将更改推送回底层数据库，但也可能出于各种其他原因。

你通过调用 DataRow 类的 AcceptChanges 方法来完成版本的同步和状态的更改。DataSet 和 DataTable 类也具有 AcceptChanges 方法，它们通过将 AcceptChanges 调用级联到各个行来工作。在更新数据库之前，绝不要调用 AcceptChanges 方法。用于将数据从数据表传输到数据库的类（即数据适配器类）会先检查行的状态。状态标记为 Unchanged 的行中的数据不会导致数据库更新。（有关详细信息，请参阅本章后面的 SqlCeDataAdapter 类小节。）

在提及数据行的 Current、Original 和 Default 版本后，我们还需要说明第四个版本，即 Proposed 版本。Proposed 版本用于提供事务提交和回滚功能，且仅在事务生命周期内存在。

### 6.2.1.2 使用数据行

如前所述，数据行包含实际数据，可以通过指定行和行中的列来访问或修改数据。列可以通过名称或索引来指定。

数据行具有基于数据集中定义的数据关系访问其他行的方法。最常用的两种方法是 GetChildRows 和 GetParentRow。例如，清单 6.2 中的代码在 Categories 和 Products 表之间创建关系，然后检索包含 Widgets 类别中所有产品的所有行的数组，前提是 dsDB 数据集已包含 Categories 和 Products 表。

### 清单 6.2：创建和使用 DataRelation 对象

```
// Define the relationship
// between Products and Categories data tables.

dsDB.Relations.Add(
    "FKProdCat",
    .Tables["Categories"].Columns["CategoryID"],
    .Tables["Products"].Columns["CategoryID"],
    true);

// Select the Widgets row in the Categories data table.
// Use it to retrieve all Widgets rows from the
// Products data table.

dsDB.Tables["Categories"].

