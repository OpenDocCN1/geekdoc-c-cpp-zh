

选择“User DSN”选项卡并单击“Add ...”按钮。在“Create New Data Source”窗口中，选择“Microsoft Access Driver (*.mdb)”并单击“Finish”按钮。在“ODBC Microsoft Access Setup”窗口中，在“Data Source Name”文本框中输入 PeopleDB，单击“Database”区域中的“Select ...”按钮，并浏览到你的 People.mdb 文件。在“Select Database”窗口中选择文件并单击“OK”后，在“ODBC Microsoft Access Setup”窗口中单击“OK”。你现在应该在“ODBC Data Source Administrator”窗口的“User Data Sources”列表中看到 PeopleDB。最后，单击此窗口中的“OK”。

如果你还没有 Access 数据库，可以通过 ODBC 工具按以下方式创建一个。按照前一段中的说明操作，但在“ODBC Microsoft Access Setup”窗口中，输入数据源名称后，单击“Create ...”按钮，而不是“Select ...”按钮。然后为数据库指定文件名，例如 People.mdb，并单击“OK”。你应该会看到一个弹出消息，告知数据库已成功创建（无论是否安装了 Access）。与前一段一样，多次单击“OK”以完成 ODBC 设置。

建立 ODBC 关联后，可以按以下方式从 Java servlet（实际上任何 Java 程序）连接到 People 数据库：

```java
String dataSourceName = "PeopleDB";
String dbURI = "jdbc:odbc:" + dataSourceName;
try {
    Class.forName("sun.jdbc.odbc.JdbcOdbcDriver");
    java.sql.Connection con =
        java.sql.DriverManager.getConnection(dbURI, "", "");
    // JDBC calls to con methods go here ...
    con.close(); // close connection when done
}
catch (Exception e) {
    e.printStackTrace();
}
```

Class 的静态 forName() 方法会导致 Java 虚拟机加载指定的类，即 SDK 提供的 Type 1 JDBC 驱动程序的名称。随后在 JDBC DriverManager 类上调用 getConnection() 时，它会使用此驱动程序与其第一个参数（一个 URI）所指示的数据库建立连接。通过 JDBC-ODBC 桥连接数据库时，URI 是一个 URN，由前缀 jdbc:odbc: 和后跟的 ODBC 数据源名称组成。在本示例中，我们使用通过“数据源”管理工具与 People 数据库关联的数据源名称 PeopleDB。传递给 getConnection() 的其他两个参数是与 ODBC PeopleDB 数据源关联的登录名和密码，默认情况下两者均为空字符串。（这些默认值可以通过“ODBC Data Source Administrator”窗口进行更改：双击 PeopleDB，在“ODBC Microsoft Access Setup”窗口中单击“Advanced ...”按钮，然后在“Login Name”和“Password”字段中输入值。）getConnection() 返回的 Connection 对象也将使用 forName() 加载的驱动程序，以支持对此对象调用的 JDBC 方法所需的所有数据库通信。

### C.1.2 连接到 MySQL

在此场景中，我们希望从运行在客户端机器上的 Java servlet 连接到运行在服务器机器上的 MySQL DBMS（相对于 MySQL DBMS 而言是客户端，但相对于 Web 浏览器而言是服务器）。我们将使用 MySQL 提供的 Type 4（Java）驱动程序来实现此目的。

我们假设你已经在主机名为 db.example.net 的机器上创建了一个名为 People 的 MySQL 数据库。我们还假设 MySQL DBMS 在其默认端口 3306 上接受 TCP/IP 连接（本地或远程），并且客户端机器上的用户 someone 使用密码 mypassword 已被授予从客户端机器访问 People 数据库的完全权限。你需要将 MySQL Connector/J 驱动程序 JAR 文件下载到客户端机器。以下说明适用于 Connector/J 3.0 版本，我是通过 http://dev.mysql.com/downloads/connector/j/3.0.html 上的链接下载的；但类似的说明也应适用于更高版本。

解压下载文件后，你应该会看到两个目录，其中一个以 mysql-connector- 开头。在此目录中，你会找到驱动程序 JAR 文件，其名称也以 mysql-connector- 开头。将此文件复制到 JWSDP 安装目录下的 shared/lib 子目录中。下次启动或重新启动 Tomcat 时，此 JAR 文件将自动添加到服务器运行的任何 servlet 的 CLASSPATH 中。

安装 Connector/J JAR 文件后，可以使用以下代码从 servlet 或任何在其 CLASSPATH 上具有 Connector/J JAR 文件的 Java 代码访问 People 数据库：

```java
// change the following four String's as appropriate
String host = "db.example.net:3306";
String dbname = "People";
String username = "someuser";
String password = "mypassword";
String dbURI = "jdbc:mysql:" +
"//" + host +
"/" + dbname +
"?user=" + username +
"&password=" + password;
try {
// The newInstance() call is a work around for some
// broken Java implementations
Class.forName("com.mysql.jdbc.Driver").newInstance();
Connection con =
DriverManager.getConnection(dbURI);
// JDBC calls to con methods go here ...
con.close();
}
catch (Exception e) {
servletOut.print(e);
}
```

此处的代码与之前使用 Type 1 驱动程序访问 MS Access 数据库时使用的代码类似。一个关键区别是，Connector/J 类的名称被传递给 Class 的静态 forName() 方法，导致此 Type 4 驱动程序被后续对 getConnection() 的调用以及对 getConnection() 返回的 Connection 对象的调用所加载和使用。另一个区别是传递给 getConnection() 的 URI 的形式：它以前缀 jdbc:mysql: 开头，后跟一个在语法上类似于 URL（带有查询字符串）的字符串。还要注意，用户名和密码是嵌入在连接 URI 中的，而不是作为参数传递给 getConnection()。显然，如果数据库客户端和服务器机器之间的通信不受信任（例如，通过 Internet 进行），则应配置 MySQL 数据库以使用安全通信，以避免泄露密码和其他敏感信息。

## C.2 JDBC 数据库访问

Connection 对象可用于获取有关数据库的信息（例如它包含的表），以及设置与数据库交互的参数（例如对数据库的更改是否会自动提交，autocommit 是默认值）。然而，对于简单的数据库访问，Connection 上调用的方法通常只有 createStatement()。此方法返回一个 Statement 类型的对象，可用于向数据库发送 SQL 语句并检索语句产生的结果。特别是，如果将表示 SQL 语句的 String 传递给 Statement 对象的 execute() 方法，则数据库将执行该语句。执行 SQL 语句的结果可能为空（例如创建表时）、行计数（如果执行 INSERT、UPDATE 或 DELETE）或结果集（如果执行 SELECT）。执行 SQL 语句后，可以使用 getUpdateCount() 和 getResultSet() 方法分别检索行计数和结果集。

例如，假设已按说明创建了名为 con 的 Connection 对象，则以下语句将创建一个表，向表中插入一行，并输出一条消息（如果作为 servlet 运行，则输出到 Tomcat 文件），指示已插入一行：

```java
Statement stmt = con.createStatement();
stmt.execute("CREATE TABLE PersonalInterests " +
"(Name VARCHAR(50), Interests VARCHAR(50))");
stmt.execute("INSERT INTO PersonalInterests VALUES " +
"('Ben', 'drawing, Legos, writing')");
System.out.println("Row count is " + stmt.getUpdateCount());
```

getResultSet() 方法返回一个 ResultSet 类型的对象，如果最近一次调用 execute() 未产生结果集，则返回 null。ResultSet 对象提供用于在结果集中定位到某一行以及从行中的字段获取数据的方法。继续上述示例，以下代码可用于遍历前面代码创建的 PersonalInterests 表中的所有行，并输出每行的两个字段：

```java
stmt.executeQuery("SELECT * FROM PersonalInterests");
ResultSet rs = stmt.getResultSet();
if (rs != null)
while (rs.next()) {
```

