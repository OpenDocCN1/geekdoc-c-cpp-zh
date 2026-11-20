

以下段落描述了其方法的功能：

- The doGet method calls the getMovieList method to get a string that contains a list of all the movies, separated by break (<br>) tags. Then it uses a series of out.println statements to write HTML that displays this list.

- The doPost method simply calls the doGet method. That way, the servlet works whether it is invoked by a GET or a POST request.

- The getMovieList method calls the MovieIO.getMovies method to get an ArrayList that contains all the movies read from the file. Then it uses an enhanced for loop to retrieve each Movie object. Each movie’s year and title is added to the msg string, separated by <br> tags.

## 第 3 章：使用 JavaServer Pages

## 本章内容

- 了解 servlet 的工作原理
- 处理页面指令
- 尝试表达式
- 使用脚本片段
- 创建声明
- 理解类

在第 VII 册第 2 章中，你将了解如何创建 servlet，通过使用通过 `response_out` 访问的 `PrintWriter` 对象将 HTML 数据直接写入页面。虽然这种方法可行，但有一个主要缺点：你必须手动将 HTML 编写为一堆字符串常量。如果 HTML 有错误，你要等到运行 servlet 查看效果时才会知道。此外，在 `out.println` 语句中手工编写 HTML 当然也不是创建吸引人的网页的最高效方式。

JavaServer Pages（通常简称为 JSP）技术正是为此而生。_JavaServer Page_ 是一个 HTML 文件，其中通过特殊标签嵌入了 Java servlet 代码。当你运行 JSP 时，所有 HTML 都会自动作为响应的一部分发送，同时还会发送你在 JSP 文件中嵌入的 Java 代码生成的任何 HTML。因此，JSP 免去了你编写所有那些 `out.println` 语句的麻烦。

在本章中，你将了解如何创建基本的 JavaServer Pages。在 www.dummies.com/extras/javaaio，我将向你展示如何将称为 _JavaBeans_ 的特殊 Java 类融入到你的 JSP 页面中。

![](img/a7a3ea72276c112c1453bb006c12f3e8_726_0.png)

**注意：** 使用 JavaServer Pages 之前，必须先设置好可用的 Tomcat 环境。有关如何执行此操作的信息，请参阅第 VII 册第 2 章。

## 理解 JavaServer Pages

JSP 是一个 HTML 文档，保存的文件扩展名为 `.jsp`，而不是 `.htm` 或 `.html`。与 servlet 类文件不同，JSP 文件可以存储在 Web 服务器可用的任何目录中。

当用户第一次请求 JSP 文件时，该文件会经过一个转换程序，将其转换为 Java servlet 程序并进行编译。原始 JSP 文件中的所有 HTML 都会转换为 `out.print` 语句，用于将 HTML 发送到响应中，而 JSP 文件中的 Java 语句会被合并到 servlet 程序中。然后执行 servlet 程序，并将结果发送回浏览器。

请注意，此转换只发生一次：即第一次有人请求 JSP 时。之后，每当用户请求 JSP 时，servlet 本身都会直接运行。

概念就介绍这些 — 现在进入代码部分。创建 JSP 时，你会将特殊的 JSP 元素混入到普通 HTML 中。你可以包含四种类型的 JSP 元素：

- **指令：** *指令* 是一种选项设置，用于影响从 JSP 页面构建 servlet 的方式。指令允许你执行诸如指定 servlet 所需的 `import` 语句、指定 servlet 是否线程安全，以及在 servlet 中包含其他源文件等操作。例如：`<%@ page import="java.util.*" %>`

- **表达式：** *表达式* 可以是任何 Java 表达式。表达式会被求值并（如有必要）转换为字符串，结果会插入到文档中。表达式采用以下形式：`<%= expression %>`

- **脚本片段：** *脚本片段* 是直接插入到为 JSP 生成的 servlet 代码中的一系列 Java 语句。你可以在脚本片段中做几乎任何你想做的事情，包括使用 `if` 语句、循环和调用其他方法。你甚至可以使用 `out.println` 向页面添加输出：输出会插入到脚本片段出现的位置。脚本片段采用以下形式：`<% statements %>`

- **声明：** *声明* 是放置在 servlet 类中（在任何方法之外）的 Java 代码。你使用声明来创建类变量或定义可由脚本片段或表达式调用的方法。声明采用以下形式：`<%! statements %>`

本章的其余部分将向你展示如何创建包含这些元素的 JSP 页面。

## 使用页面指令

页面指令是一种 JSP 元素，用于设置确定 JSP 如何转换为 servlet 的选项。页面指令的基本格式如下：

```
<%@ page attribute=value %>
```

属性可以是表 3-1 中列出的任何属性。（除了这些之外还有少数几个属性可用，但很少使用。）

| 名称 | 描述 |
| :--- | :--- |
| import="package.class" | 向 servlet 添加 import 语句，以便你可以在其他 JSP 元素中使用类，而无需完全限定它们。 |
| contentType="MIME-type" | 允许你指定 servlet 创建的文档类型。默认值为 text/html。你很少需要更改此设置。 |
| isThreadSafe="boolean" | 如果为 true，则假定 servlet 是线程安全的。如果为 false，则会在 servlet 类声明中添加 implements SingleThreadModel，以便线程以单线程模型运行。默认值为 true。 |
| session="boolean" | 如果为 true，则 servlet 使用会话管理。默认值为 true。 |
| buffer="size" | 指定 out 变量使用的缓冲区大小。默认值取决于服务器，但绝不会小于 8KB。 |
| errorPage="URL" | 指定如果此 servlet 抛出未捕获的异常时要显示的错误页面的名称。 |
| isErrorPage="boolean" | 如果为 true，则此页面是某个其他 JSP 页面的错误页面。默认值为 false。 |

你最常用的页面指令是 import，因为它允许你导入 API 类的包，以便在表达式、脚本片段和声明元素中使用它们。以下是导入 java.util 包的页面指令示例：

```
<%@ page import="java.util.*" %>
```

你可以将页面指令放置在 JSP 文档中的任何位置，但我建议将它们放在顶部或靠近顶部的位置，以便于查找。

## 使用表达式

JSP 表达式是任何求值为字符串的 Java 表达式。实际上，表达式不必直接求值。以下是如何使用 java.util.Date 类来显示当前日期和时间的示例：

```
<%= new java.util.Date() %>
```

此表达式创建 java.util.Date() 类的一个新实例，该实例表示当前日期和时间。会隐式调用 toString() 方法将此对象转换为字符串。

如果你包含页面 import 指令，可以省略此表达式中的限定符，如以下示例所示：

```
<%@ page import="java.util" %>
<%= new Date() %>
```

要使用表达式做更有趣的事情，可以使用预定义变量，也称为隐式对象——即在整个 JSP 页面中可供表达式、脚本片段或声明使用的 Java 变量。表 3-2 列出了你最常用的 JSP 隐式对象。

| 名称 | 描述 |
| :--- | :--- |
| out | 用于向响应写入数据；相当于 servlet 中的 response.getWriter()。 |
| request | 用作请求对象；相当于 servlet 的 doGet 或 doPost 方法中的 request 参数。 |
| response | 用作响应对象；相当于 servlet 的 doGet 或 doPost 方法中的 response 参数。 |
| session | 用于管理会话；相当于 servlet 中的 request.getSession()。 |

隐式对象的工作方式与它们在 servlet 中对应的对象相同。例如，response 对象就是传递给 doGet 或 doPost 方法的 response 参数。

