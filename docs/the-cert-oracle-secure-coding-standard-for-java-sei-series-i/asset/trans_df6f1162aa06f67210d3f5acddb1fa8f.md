

本页故意留空

## 输入验证与数据清理 (IDS)

### 规则

| 规则 | 页码 |
| :--- | :--- |
| IDS00-J. 清理跨越信任边界的非受信数据 | 24 |
| IDS01-J. 验证前对字符串进行规范化 | 34 |
| IDS02-J. 验证前对路径名进行规范化 | 36 |
| IDS03-J. 不要记录未清理的用户输入 | 41 |
| IDS04-J. 限制传递给 ZipInputStream 的文件大小 | 43 |
| IDS05-J. 文件和路径名使用 ASCII 子集 | 46 |
| IDS06-J. 将用户输入排除在格式字符串之外 | 48 |
| IDS07-J. 不要将非受信、未清理的数据传递给 Runtime.exec() 方法 | 50 |
| IDS08-J. 清理传递给正则表达式的非受信数据 | 54 |
| IDS09-J. 在未指定适当区域设置的情况下，不要在区域设置相关数据上使用区域设置相关方法 | 59 |
| IDS10-J. 不要在两个数据结构之间拆分字符 | 60 |
| IDS11-J. 验证前消除非字符码点 | 66 |
| IDS12-J. 在不同字符编码之间执行 String 数据的无损转换 | 68 |
| IDS13-J. 文件或网络 I/O 两侧使用兼容编码 | 71 |

### 风险评估摘要

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| IDS00-J | 高 | 可能的 | 中 | P12 | L1 |
| IDS01-J | 高 | 可能的 | 中 | P12 | L1 |
| IDS02-J | 中 | 不太可能的 | 中 | P4 | L3 |
| IDS03-J | 中 | 可能的 | 中 | P8 | L2 |
| IDS04-J | 低 | 可能的 | 高 | P2 | L3 |
| IDS05-J | 中 | 不太可能的 | 中 | P4 | L3 |
| IDS06-J | 中 | 不太可能的 | 中 | P4 | L3 |
| IDS07-J | 高 | 可能的 | 中 | P12 | L1 |
| IDS08-J | 中 | 不太可能的 | 中 | P4 | L3 |
| IDS09-J | 中 | 可能的 | 中 | P8 | L2 |
| IDS10-J | 低 | 不太可能的 | 中 | P2 | L3 |
| IDS11-J | 高 | 可能的 | 中 | P12 | L1 |
| IDS12-J | 低 | 可能的 | 中 | P4 | L3 |
| IDS13-J | 低 | 不太可能的 | 中 | P2 | L3 |

### IDS00-J. 清理跨越信任边界的非受信数据

许多程序接受来自未验证用户、网络连接和其他非受信来源的非受信数据，然后将（修改过或未修改的）数据传递跨越信任边界到不同的受信域。此类数据通常以带有内部语法结构的字符串形式存在，子系统必须对其进行解析。必须对这类数据进行清理，既因为子系统可能无法处理格式错误的输入，也因为未清理的输入可能包含注入攻击。

特别是，程序必须清理传递给命令解释器或解析器的所有字符串数据，以确保生成的字符串在解析或解释的上下文中是无害的。

许多命令解释器和解析器提供自己的清理和验证方法。当可用时，应优先使用这些方法，而不是自定义清理技术，因为自定义开发的清理往往会忽略解析器中的特殊情况或隐藏的复杂性。自定义清理代码的另一个问题是，当向命令解释器或解析器软件添加新功能时，可能无法得到充分维护。

### SQL 注入

当原始 SQL 查询被修改为形成完全不同的查询时，就会产生 SQL 注入漏洞。执行此修改后的查询可能导致信息泄露或数据修改。防止 SQL 注入的主要手段是清理和验证非受信输入以及参数化查询。

假设数据库包含用于对系统用户进行身份验证的用户名和密码。用户名的字符串大小限制为 8。密码的大小限制为 20。

用于对用户进行身份验证的 SQL 命令可能采用以下形式：

```
SELECT * FROM db_user WHERE username='<USERNAME>' AND password='<PASSWORD>'
```

如果它返回任何记录，则用户名和密码有效。

但是，如果攻击者可以为 <USERNAME> 和 <PASSWORD> 替换任意字符串，则可以通过为 <USERNAME> 使用以下字符串来执行 SQL 注入：

```
validuser' OR '1'='1
```

当注入到命令中时，命令变为：

```
SELECT * FROM db_user WHERE username='validuser' OR '1'='1' AND password=<PASSWORD>
```

如果 validuser 是有效用户名，此 SELECT 语句将选择表中的 validuser 记录。密码永远不会被检查，因为 username='validuser' 为真；因此 OR 后面的项目不会被测试。只要 OR 后面的组件生成语法正确的 SQL 表达式，攻击者就获得 validuser 的访问权限。

同样，攻击者可以为 <PASSWORD> 提供如下字符串：

```
' OR '1'='1
```

这将生成以下命令：

```
SELECT * FROM db_user WHERE username='' AND password='' OR '1'='1'
```

这一次，'1'='1' 重言式禁用了用户名和密码验证，攻击者在没有正确登录 ID 或密码的情况下被错误地登录。

### 不符合规范的代码示例

此不符合规范的代码示例显示了用于对系统用户进行身份验证的 JDBC 代码。密码作为 char 数组传递，创建数据库连接，然后对密码进行哈希处理。

不幸的是，此代码示例允许 SQL 注入攻击，因为 SQL 语句 sqlString 接受未清理的输入参数。先前概述的攻击场景将按描述的方式工作。

```
class Login {
public Connection getConnection() throws SQLException {
DriverManager.registerDriver(new
com.microsoft.sqlserver.jdbc.SQLServerDriver());
String dbConnection =
PropertyManager.getProperty("db.connection");
// can hold some value like
// "jdbc:microsoft:sqlserver://<host>:1433;<UID>,<PWD>"
return DriverManager.getConnection(dbConnection);
}

String hashPassword(char[] password) {
// create hash of password
}

public void doPrivilegedAction(String username, char[] password)
throws SQLException {
Connection connection = getConnection();
if (connection == null) {
// handle error
}
try {
String pwd = hashPassword(password);
String sqlString = "SELECT * FROM db_user WHERE username = '"
+ username +
"' AND password = '" + pwd + "'";
Statement stmt = connection.createStatement();
ResultSet rs = stmt.executeQuery(sqlString);
if (!rs.next()) {
throw new SecurityException(
"User name or password incorrect"
);
} // Authenticated; proceed
finally {
try {
connection.close();
} catch (SQLException x) {
// forward to handler
}
}
}
}
```

### 符合规范的解决方案 (PreparedStatement)

幸运的是，JDBC 库提供了用于构建清理非受信数据的 SQL 命令的 API。java.sql.PreparedStatement 类正确转义输入字符串，在正确使用时防止 SQL 注入。这是组件化清理的一个示例。

此符合规范的解决方案修改了 doPrivilegedAction() 方法，以使用 PreparedStatement 而不是 java.sql.Statement。此代码还验证了 username 参数的长度，防止攻击者提交任意长度的用户名。

```
public void doPrivilegedAction(
   String username, char[] password
) throws SQLException {
   Connection connection = getConnection();
   if (connection == null) {
      // Handle error
   }
   try {
      String pwd = hashPassword(password);
      // Ensure that the length of user name is legitimate
      if ((username.length() > 8) {
         // Handle error
      }

      String sqlString =
         "select * from dbuser where username=? and password=?";
      PreparedStatement stmt = connection.prepareStatement(sqlString);
      stmt.setString(1, username);
      stmt.setString(2, pwd);
      ResultSet rs = stmt.executeQuery();
      if (!rs.next()) {
         throw new SecurityException("User name or password incorrect");
      }
      // Authenticated, proceed
   } finally {
      try {
         connection.close();
      } catch (SQLException x) {
         // forward to handler
      }
   }
}
```

使用 PreparedStatement 类的 set*() 方法来强制执行强类型检查。这缓解了 SQL 注入漏洞，因为输入通过自动在双引号内包装而被正确转义。请注意，即使是向数据库插入数据的查询也必须使用预处理语句。

