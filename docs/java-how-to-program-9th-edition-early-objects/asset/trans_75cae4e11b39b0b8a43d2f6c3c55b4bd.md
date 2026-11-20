

## 28.9 RowSet 接口

在前面的示例中，您学习了如何通过显式建立到数据库的 Connection、准备用于查询数据库的 Statement 并执行查询来查询数据库。在本节中，我们演示 RowSet 接口，它会自动配置数据库连接并准备查询语句。RowSet 接口提供了多个 set 方法，允许您指定建立连接所需的属性（例如数据库 URL、用户名和数据库密码）并创建 Statement（例如查询）。RowSet 还提供了多个 get 方法来返回这些属性。

### 连接和断开连接的 RowSet

RowSet 对象有两种类型——连接型和断开连接型。连接型 RowSet 对象只连接一次数据库，并在对象使用期间保持连接。断开连接型 RowSet 对象连接到数据库，执行查询以从数据库检索数据，然后关闭连接。程序可以在断开连接时更改断开连接型 RowSet 中的数据。断开连接型 RowSet 与数据库重新建立连接后，可以将修改后的数据更新到数据库中。

包 javax.sql.rowset 包含 RowSet 的两个子接口——JdbcRowSet 和 CachedRowSet。JdbcRowSet 是一种连接型 RowSet，它充当 ResultSet 对象的包装器，允许您滚动并更新 ResultSet 中的行。请回顾，默认情况下，ResultSet 对象不可滚动且只读——您必须显式将结果集类型常量设置为 TYPE_SCROLL_INSENSITIVE，并将结果集并发常量设置为 CONCUR_UPDATABLE，才能使 ResultSet 对象可滚动且可更新。JdbcRowSet 默认是可滚动且可更新的。CachedRowSet 是一种断开连接型 RowSet，它将 ResultSet 的数据缓存在内存中并从数据库断开连接。与 JdbcRowSet 类似，CachedRowSet 对象默认也是可滚动且可更新的。CachedRowSet 对象还可序列化，因此可以通过网络（例如 Internet）在 Java 应用程序之间传递。但是，CachedRowSet 有一个限制——可以存储在内存中的数据量是有限的。包 javax.sql.rowset 还包含 RowSet 的另外三个子接口。

> **可移植性提示 28.5**
> RowSet 可以为不支持可滚动 ResultSet 的驱动程序提供滚动功能。

### 使用 RowSet

图 28.29 使用 RowSet 重新实现了图 28.23 的示例。与显式建立连接和创建 Statement 不同，图 28.29 使用 JdbcRowSet 对象自动创建 Connection 和 Statement。

```java
1 // Fig. 28.29: JdbcRowSetTest.java
2 // Displaying the contents of the Authors table using JdbcRowSet.
3 import java.sql.ResultSetMetaData;
4 import java.sql.SQLException;
import javax.sql.rowset.JdbcRowSet;
import com.sun.rowset.JdbcRowSetImpl; // Sun's JdbcRowSet implementation

public class JdbcRowSetTest
{
   // JDBC driver name and database URL
   static final String DATABASE_URL = "jdbc:mysql://localhost/books";
   static final String USERNAME = "deitel";
   static final String PASSWORD = "deitel";

   // constructor connects to database, queries database, processes
   // results and displays results in window
   public JdbcRowSetTest()
   {
      // connect to database books and query database
      try
      {
         // specify properties of JdbcRowSet
         JdbcRowSet rowset = new JdbcRowSetImpl();
         rowset.setUrl( DATABASE_URL ); // set database URL
         rowset.setUsername( USERNAME ); // set username
         rowset.setPassword( PASSWORD ); // set password
         rowset.setCommand( "SELECT * FROM Authors" ); // set query
         rowset.execute(); // execute query

         // process query results
         ResultSetMetaData metaData = rowset.getMetaData();
         int numberOfColumns = metaData.getColumnCount();
         System.out.printf( "Authors Table of Books:%n%n" );

         // display rowset header
         for ( int i = 1; i <= numberOfColumns; i++ )
            System.out.printf( "%-8s\t", metaData.getColumnName( i ) );
         System.out.println();

         // display each row
         while ( rowset.next() )
         {
            for ( int i = 1; i <= numberOfColumns; i++ )
               System.out.printf( "%-8s\t", rowset.getObject( i ) );
            System.out.println();
         } // end while

         // close the underlying ResultSet, Statement and Connection
         rowset.close();
      } // end try
      catch ( SQLException sqlException )
      {
         sqlException.printStackTrace();
         System.exit( 1 );
      } // end catch
   } // end DisplayAuthors constructor

   // launch the application
   public static void main( String args[] )
   {
      JdbcRowSetTest application = new JdbcRowSetTest();
   } // end main
} // end class JdbcRowSetTest
```

图书数据库的作者表：

| 作者ID | 名 | 姓 |
|---|---|---|
| 1 | Paul | Deitel |
| 2 | Harvey | Deitel |
| 3 | Abbey | Deitel |
| 4 | Michael | Morganno |
| 5 | Eric | Kern |

图 28.29 | 使用 JdbcRowSet 显示作者表。（第 3 部分，共 3 部分。）

包 com.sun.rowset 提供了包 java.sql.rowset 中接口的 Oracle 参考实现。第 23 行使用 JdbcRowSet 接口的 Sun 参考实现——JdbcRowSetImpl——来创建 JdbcRowSet 对象。我们在此处使用类 JdbcRowSetImpl 来演示 JdbcRowSet 接口的功能。其他数据库可能提供其自己的 RowSet 实现。

第 24–26 行设置 DriverManager 用于建立数据库连接的 RowSet 属性。第 24 行调用 JdbcRowSet 方法 setUrl 以指定数据库 URL。第 25 行调用 JdbcRowSet 方法 setUsername 以指定用户名。第 26 行调用 JdbcRowSet 方法 setPassword 以指定密码。第 27 行调用 JdbcRowSet 方法 setCommand 以指定用于填充 RowSet 的 SQL 查询。第 28 行调用 JdbcRowSet 方法 execute 以执行 SQL 查询。execute 方法执行四个操作——它建立到数据库的 Connection，准备查询 Statement，执行查询并存储查询返回的 ResultSet。Connection、Statement 和 ResultSet 都封装在 JdbcRowSet 对象中。

其余代码与图 28.23 几乎相同，只是第 31 行从 JdbcRowSet 获取 ResultSetMetaData 对象，第 41 行使用 JdbcRowSet 的 next 方法获取结果的下一行，第 44 行使用 JdbcRowSet 的 getObject 方法获取列的值。第 49 行调用 JdbcRowSet 方法 close，它关闭 RowSet 封装的 ResultSet、Statement 和 Connection。在 CachedRowSet 中，调用 close 还会释放该 RowSet 持有的资源。此应用程序的输出与图 28.23 的输出相同。

## 28.10 Java DB/Apache Derby

在本节和第 28.11 节中，我们使用 Oracle 的纯 Java 数据库 Java DB。有关安装 Java DB 的信息，请参阅前言之后的“开始之前”部分。第 28.11 节使用 Java DB 的嵌入式版本。还有一个网络版本，其执行方式与本章前面介绍的 MySQL DBMS 类似。

在执行第 28.11 节中的应用程序之前，您必须在 Java DB 中设置 AddressBook 数据库。为以下步骤方便起见，我们假设您运行的是 Microsoft Windows，且 Java 安装在默认位置。Mac OS X 和 Linux 需要执行类似的步骤。

- 1. Java DB 包含多个用于配置和运行它的批处理文件。在从命令提示符执行这些批处理文件之前，您必须设置环境变量 JAVA_HOME 以指向 JDK 的安装目录——例如，C:\Program Files\Java\jdk1.6.0_23。请务必使用计算机上 JDK 的精确安装目录。

- 2. 在诸如 Notepad 之类的文本编辑器中打开批处理文件 setEmbeddedCP.bat（通常位于 C:\Program Files\Sun\JavaDB\bin）。找到行

```
@rem set DERBY_INSTALL= and change it to
```

```
@set DERBY_INSTALL=C:\Program Files\Sun\JavaDB
```

保存更改并关闭此文件。（注意：您可能需要以管理员身份运行 Notepad 才能编辑此文件。为此，打开“开始”菜单，在“搜索程序和文件”字段中键入 Notepad。然后，右键单击菜单顶部的 Notepad，并选择“以管理员身份运行”。）

- 3. 以管理员身份打开命令提示符（如上一步针对 Notepad 所做的那样），并切换目录到

```
C:\Program Files\Sun\JavaDB\bin
```

然后，键入 setEmbeddedCP.bat 并按 Enter 以设置 Java DB 所需的环境变量。

- 4. 嵌入式 Java DB 数据库必须位于操作数据库的应用程序相同的位置。因此，切换到包含图 28.30–28.32 代码的目录。该目录包含一个 SQL 脚本 address.sql，用于构建 AddressBook 数据库。

- 5. 执行命令

```
"C:\Program Files\Sun\JavaDB\bin\ij"
```

以启动用于与 Java DB 交互的命令行工具。双引号是必需的，因为路径中包含空格。这将显示 ij> 提示符。

- 6. 在 ij> 提示符处键入

```
connect 'jdbc:derby:AddressBook;create=true;user=deitel; password=deitel';
```

并按 Enter 以在当前目录中创建 AddressBook 数据库，并创建用户 deitel 及其密码 deitel 以用于访问数据库。

- 7. 要创建数据库表并向其中插入示例数据，我们在此示例的目录中提供了文件 address.sql。要执行此 SQL 脚本，请键入

```
run 'address.sql';
```

- 8. 要终止 Java DB 命令行工具，请键入

```
exit;
```

