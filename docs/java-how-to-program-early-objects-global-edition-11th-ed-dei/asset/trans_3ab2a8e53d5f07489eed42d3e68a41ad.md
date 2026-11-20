
此方法尝试连接由其 URL 参数指定的数据库——如果无法连接，则抛出 SQLException（package java.sql）。books 数据库的用户名和密码在创建数据库时在第 24.5 节中设置。如果你在那里使用了不同的用户名和密码，则需要替换传递给方法 getConnection 的用户名（第二个参数）和密码（第三个参数），位于第 18–19 行。

URL 用于定位数据库。在本章的示例中，数据库位于本地计算机上，但也可能位于网络上。URL jdbc:derby:books 指定：

- 通信协议（jdbc），
- 通信子协议（derby），以及
- 数据库名称（books）。

子协议 derby 表示程序使用 Java DB/Apache Derby 特定的子协议连接到数据库——请回顾，Java DB 只是 Apache Derby 的 Oracle 品牌版本。图 24.24 列出了几种流行 RDBMS 的 JDBC 驱动程序名称和数据库 URL 格式。

![](img/4280821619cd5e3c795c4b5e26f298e0_1123_0.png)

| RDBMS | 数据库 URL 格式 |
| :--- | :--- |
| MySQL | jdbc:mysql://hostname:portNumber/databaseName |
| ORACLE | jdbc:oracle:thin:@hostname:portNumber:databaseName |
| DB2 | jdbc:db2://hostname:portNumber/databaseName |
| PostgreSQL | jdbc:postgresql://hostname:portNumber/databaseName |
| Java DB/Apache Derby | jdbc:derby:databaseName（嵌入式；本章使用）jdbc:derby://hostname:portNumber/databaseName（网络） |
| Microsoft SQL Server | jdbc:sqlserver://hostname:portNumber;databaseName=databaseName |
| Sybase | jdbc:sybase:Tds:hostname:portNumber/databaseName |

图 24.24 流行的 JDBC 数据库 URL 格式。

### 24.6.3 创建用于执行查询的 Statement

图 24.23 的第 20 行调用 Connection 方法 createStatement 以获取实现接口 Statement（package java.sql）的对象。你使用 Statement 对象向数据库提交 SQL 语句。

### 24.6.4 执行查询

第 21 行使用 Statement 对象的 executeQuery 方法提交一个查询，该查询从 Authors 表中选择所有作者信息。此方法返回实现接口 ResultSet 且包含查询结果的对象。

### 24.6.5 处理查询的 ResultSet

第 24–41 行处理 ResultSet。第 24 行获取 ResultSet 的 ResultSetMetaData 对象（package java.sql）。元数据描述了 ResultSet 的内容。程序可以以编程方式使用元数据来获取有关 ResultSet 列名和类型的信息。第 25 行使用 ResultSetMetaData 方法 getColumnCount 来检索 ResultSet 中的列数。第 30–32 行显示列名。

**软件工程观察 24.4**
当事先不知道 ResultSet 的详细信息时，元数据使程序能够动态处理 ResultSet 内容。

第 36–41 行显示每个 ResultSet 行中的数据。首先，程序将 ResultSet 游标（指向正在处理的行）定位到第一行。如果方法 next（第 36 行）能够定位到下一行，则返回布尔值 true；否则，该方法返回 false 以指示已到达 ResultSet 的末尾。

**常见编程错误 24.5**
最初，ResultSet 游标位于第一行之前。如果在使用方法 next 将 ResultSet 游标定位到第一行之前尝试访问 ResultSet 的内容，则会发生 SQLException。

如果 ResultSet 包含行，则第 37–39 行提取并显示当前行中每个列的内容。每个列都可以作为特定 Java 类型提取——ResultSetMetaData 方法 getColumnType 返回类 Types（package java.sql）中的一个常量整数，以指示给定列的类型。程序可以在 switch 语句中使用这些值来调用 ResultSet 方法，这些方法将列值作为适当的 Java 类型返回。例如，如果列的类型是 Types.INTEGER，则 ResultSet 方法 getInt 将列值作为 int 获取。为简单起见，此示例将每个值视为对象。我们使用 ResultSet 方法 getObject（第 38 行）检索每个列值，然后显示 Object 的 String 表示形式。ResultSet get 方法通常接收列号（作为 int）或列名（作为 String），以指示要获取哪个列的值。与数组索引不同，ResultSet 列号从 1 开始。

**常见编程错误 24.6**
从 ResultSet 获取值时指定列索引 0 会导致 SQLException——ResultSet 中的第一个列索引始终为 1。

**性能提示 24.1**
如果查询指定了要从数据库中选择的确切列，则 ResultSet 包含按指定顺序排列的列。对于此场景，使用列号获取列值比使用列名更高效。列号提供对指定列的直接访问。使用列名需要搜索列名以定位适当的列。

**错误预防提示 24.1**
使用列名从 ResultSet 获取值所生成的代码比按列号获取值更不容易出错——你不需要记住列顺序。此外，如果列顺序更改，你的代码也不必更改。

当到达 try 块的末尾（第 42 行）时，将在 try-with-resources 语句开始时获取的 ResultSet、Statement 和 Connection 对象上调用 close 方法。

**常见编程错误 24.7**
如果在创建 ResultSet 的 Statement 关闭后尝试操作 ResultSet，则会发生 SQLException。关闭 Statement 时，ResultSet 会被丢弃。

**软件工程观察 24.5**
每个 Statement 对象一次只能打开一个 ResultSet 对象。当 Statement 返回新的 ResultSet 时，Statement 会关闭先前的 ResultSet。要并行使用多个 ResultSet，必须由不同的 Statement 对象返回 ResultSet。

## 24.7 查询 books 数据库

接下来，我们介绍一个 DisplayQueryResults 应用程序，它允许你输入 SQL 查询并查看其结果。GUI 使用 JavaFX 和 Swing 控件的组合。我们在 Swing JTable（package javax.swing）中显示查询结果，该表可以通过 TableModel（package javax.swing.table）从 ResultSet 动态填充。TableModel 提供 JTable 可以调用的方法来访问 ResultSet 的数据。尽管 JavaFX 的 TableView 控件提供数据绑定功能（类似于第 13 章中的功能），但 JTable 和 TableModel 的组合对于显示 ResultSet 数据更为强大。

### 24.7.1 ResultSetTableModel 类

类 ResultSetTableModel（图 24.25）是一个 TableModel，用于执行数据库连接并维护 ResultSet。该类扩展类 AbstractTableModel（package javax.swing.table），后者实现接口 TableModel。ResultSetTableModel 根据当前 ResultSet 重写 TableModel 方法 getColumnCount、getColumnName、getRowCount 和 getValueAt。TableModel 方法 isCellEditable 和 setValueAt（由 AbstractTableModel 提供）的默认实现未被重写，因为此示例不支持编辑 JTable 单元格。TableModel 方法 addTableModelListener 和 removeTableModelListener（由 AbstractTableModel 提供）的默认实现未被重写，因为 AbstractTableModel 对这些方法的实现会正确添加和删除在 TableModel 更改时发生的事件的监听器。

图 24.25 | 向 JTable 提供 ResultSet 数据的 TableModel。（第 1 部分，共 5 部分。）

```java
// Fig. 24.25: ResultSetTableModel.java
// A TableModel that supplies ResultSet data to a JTable.
import java.sql.Connection;
import java.sql.Statement;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.ResultSetMetaData;
import java.sql.SQLException;
import javax.swing.table.AbstractTableModel;

// ResultSet rows and columns are counted from 1 and JTable
// rows and columns are counted from 0. When processing
// ResultSet rows or columns for use in a JTable, it is
// necessary to add 1 to the row or column number to manipulate
// the appropriate ResultSet column (i.e., JTable column 0 is
// ResultSet column 1 and JTable row 0 is ResultSet row 1).
public class ResultSetTableModel extends AbstractTableModel {
   private final Connection connection;
   private Statement statement;
   private ResultSet resultSet;
   private ResultSetMetaData metaData;
   private int numberOfRows;

   // keep track of database connection status
   private boolean connectedToDatabase = false;

   // constructor initializes resultSet and obtains its metadata object;
   // determines number of rows
   public ResultSetTableModel(String url, String username,
      String password, String query) throws SQLException {
      // connect to database
      connection = DriverManager.getConnection(url, username,
         password);

      // create Statement to query database
      statement =
         connection.createStatement(
         ResultSet.TYPE_SCROLL_INSENSITIVE,
         ResultSet.CONCUR_READ_ONLY);

      // update database connection status
      connectedToDatabase = true;

      // set query and execute it
      setQuery(query);
   }

   // get Class that represents column type
   public Class getColumnClass(int column) throws IllegalStateException {
      // ensure database connection is available
      if (!connectedToDatabase) {
         throw new IllegalStateException("Not Connected to Database");
      }

      // determine Java class of column
      try {
         String className =
            metaData.getColumnClassName(column + 1);

         // return Class object that represents className
         return Class.forName(className);
      } catch (Exception exception) {
         exception.printStackTrace();
      }
   }
}
