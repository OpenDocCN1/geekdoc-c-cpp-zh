
在表达式中使用最多的隐式对象是 request。特别是，你使用它的 getParameter 方法来获取用户在表单中输入的值。下面是一个显示名为 Name 的输入字段中输入值的表达式：

```
<%= request.getParameter("Name") %>
```

Name 字段的值会插入到 JSP 文件中该表达式出现的任何位置。下面是一个名为 InputJSP.jsp 的简单 JSP 文件，它显示一个输入文本框和一个按钮。当用户单击按钮时，用户在输入字段中输入的任何文本都会显示在按钮下方，如下所示：

```
<html>
<head>
<title>Input JSP</title>
</head>
<body>
<form action="InputJSP.jsp" method="post">
Enter some text:<br>
<input type="text" name="Text">
<br><br>
<input type="submit" value="Submit">
</form><br>
<h3>You entered: &nbsp;
<%= request.getParameter("Text") %></h3>
</body>
</html>
```

此 JSP 的 HTML 定义了一个包含名为 Text 的输入文本字段和一个提交按钮的表单。当用户单击提交按钮时，会向服务器发送一个 HTTP POST 请求以请求 InputJSP.jsp。用户输入的任何文本都会随请求一起发送。当 servlet 运行时，文本由表达式 request.getParameter("Text") 检索并显示在按钮下方。图 3-1 展示了该 servlet 的运行情况。

![](img/a7a3ea72276c112c1453bb006c12f3e8_730_0.png)

图 3-1：InputJSP.jsp 运行情况。

注意：表达式还可以调用使用声明元素添加到 JSP 中的方法。你将在本章后面的“使用声明”部分看到如何执行此操作的示例。

## 使用脚本段

如前所述，脚本段是一条语句或一组语句，直接插入到 servlet 中，位置正是生成周围 HTML 的 out.print 语句所在的位置。简而言之，脚本段允许你将自己的代码添加到呈现页面的代码中。

脚本段遵循以下基本形式：

```
<% statements... %>
```

下面是一个名为 DateJSP.jsp 的 JSP，它使用 DateFormat 类来格式化日期并在页面上显示它：

```
<html>
<%@ page import="java.text.*" %>
<%@ page import="java.util.*" %>
<head>
<title>Date JSP</title>
</head>
<body>
<h1>
Today is
<%
DateFormat df = DateFormat.getDateInstance(
DateFormat.FULL);
Date today = new Date();
String msg = df.format(today);
out.println(msg);
%>
</h1>
<h1>Have a nice day!</h1>
</body>
</html>
```

此 JSP 以一对页面导入指令开头，用于导入 java.text 和 java.util 包。然后，以下 Java 语句被插入到生成文本“Today is”和“Have a nice day!”的行之间，如下所示：

```
DateFormat df
= DateFormat.getDateInstance(DateFormat.FULL);
Date today = new Date();
String msg = df.format(today);
out.println(msg);
```

### 脚本段

脚本段不必向 HTML 输出添加任何内容。在许多情况下，它们执行诸如将信息写入文件之类的功能。假设你有一个 JSP，它从包含名为 FirstName 和 LastName 的输入文本字段的表单中获取数据。假设你还有一个名为 CustomerFile 的类，其中有一个名为 writeCustomer 的静态方法，它接受名和姓作为参数并将它们写入文件。下面是一个脚本段，用于获取名和姓并调用

writeCustomer 方法将姓名写入客户文件：

```
<% String firstName = request.getParameter("FirstName"); String lastName = request.getParameter("LastName"); CustomerFile.writeCustomer(firstName, lastName); %>
```

这些行创建一个名为 msg 的字符串变量，然后使用 out.println 将字符串写入响应输出。结果，格式化的日期插入到 <h1>Today is </h1> 和 <h1>Have a nice day!</h1> 之间。图 3-2 显示了此 JSP 生成的页面。

![](img/a7a3ea72276c112c1453bb006c12f3e8_732_0.png)

图 3-2：DateJSP.jsp 运行情况。

如果愿意，你可以用脚本段做出相当巧妙的操作。没有规定要求你在单个脚本段中完成 if 或 while 等块语句。如果在脚本段末尾留下一个未关闭的块，随后的任何 HTML 都将由包含在该块中的 out.print 语句生成。唯一的限制是，你最终必须用另一个脚本段结束该块。

下面是一个名为 LoopyJSP.jsp 的脚本段，它通过将一行包含在 for 循环的块中，在页面上重复该行 12 次：

```
<html>
<head>
<title>Can't you see I'm trying to work here?</title>
</head>
<body>
<% for (int i = 0; i < 12; i++)
   {
   %>
   All work and no play makes Jack a dull boy.<br>
   <% }
   %>
</body>
</html>
```

如果运行此脚本段，页面将如图 3-3 所示。

![](img/a7a3ea72276c112c1453bb006c12f3e8_733_0.png)

图 3-3：LoopyJSP.jsp 脚本段在运行。

显然，这种编程结构容易出错。我建议你尽可能避免使用它。

## 使用声明

声明是包含在 servlet 中但位于任何方法之外的代码。声明用于创建类变量或方法，这些变量或方法可用于表达式、脚本段或其他声明。声明遵循以下格式：

```
<%! statements... %>
```

你可以在 JSP 中的任何位置放置声明。

下面是一个 servlet，它声明一个名为 count 的静态类字段，每次显示页面时该字段都会递增：

```
<html>
<%@ page import="java.text.*" %>
<%@ page import="java.util.*" %>

<head>
<title>Counter JSP</title>
</head>
<body>
<h1>
This JSP has been displayed <%= count++ %>
time.</h1>
</body>
</html>
<%!
private static int count = 1;
%>
```

在此 servlet 中，count 变量由 JSP 文档末尾的声明元素声明，如下所示：

```
<%!
private static int count = 1;
%>
```

然后，文档正文中的表达式显示并递增 count 变量，如下所示：

```
<%= count++ %>
```

运行时，JSP 显示服务器启动以来页面显示的次数。

下面是另一个示例，这次声明一个在表达式中调用的方法：

```
<html>
<%@ page import="java.text.*" %>
<%@ page import="java.util.*" %>
<head>
<title>Date JSP</title>
</head>
<body>
<h1>
Today is <%= getDate() %></h1>
<h1>Have a nice day!</h1>
</body>
</html>
```

```
<%!
private String getDate()
{
   DateFormat df =
      DateFormat.getDateInstance(DateFormat.FULL);
   Date today = new Date();
   return df.format(today);
}
%>
```

此文档末尾的声明声明了一个返回当前日期字符串的方法。然后，使用表达式 <%= getDate() %> 将日期插入文档中。

### 使用类

大多数 JSP 应用程序都足够复杂，需要额外的类来保持代码的可管理性。也许你想创建处理应用程序文件或数据库 I/O 的类，并希望创建表示 Products 和 Customers 等业务对象的类。

设置 Tomcat 以使用类可能有点棘手，但如果遵循以下简单准则，就很容易：

- 将所有类包含在包中。为你的应用程序选择一个合适的包名，然后在每个类文件的开头添加 package 语句。
- 将类文件（不一定是源文件）存储在存储 JSP 页面的目录下的 WEB-INF\\classes\\package 目录中。如果包名是 com.lowewriter.movie，并且你将 JSP 页面存储在 c:\\tomcat\\webapps\\ROOT，请将类文件保存在以下目录：c:\\tomcat\\webapps\\ROOT\\WEB-INF\\classes\\com\\lowewriter\\movie
- 在使用你的类的任何 JSP 中，包含一个导入包的页面指令。示例如下：<%@ page import="com.lowewriter.movie.*" %>
- 将保存包的目录添加到 ClassPath 环境变量。你要添加包含包的目录，而不是包含类本身的目录，因为 Java 编译器使用包名来查找包目录。因此，如果你将类放在 webapps\\ROOT\\WEB-INF\\classes 目录中，则需要将 c:\\tomcat\\webapps\\ROOT\\WEB-INF\\classes 添加到 ClassPath。

为了说明 JSP 如何使用类，图 3-4 显示了一个列出 movies.txt 文件中电影的 JSP。显示此页面的 JSP 文件在清单 3-1 中所示。JSP 文件本身存储在 c:\\tomcat\\webapps\\ROOT。
