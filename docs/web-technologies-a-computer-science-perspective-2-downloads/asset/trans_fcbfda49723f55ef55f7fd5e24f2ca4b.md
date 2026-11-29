

![](img/c6d57da9075e1512a2e36abf96b9b0f2_324_0.png)

图 6.1 Web 服务器与 Servlet 的高级交互。

更详细地说，处理 Servlet 请求的 Web 服务器通常按以下方式运行：

- 1. 当支持 Servlet 的服务器接收到 HTTP 请求消息时，它首先根据请求的 URL 确定该请求应由 Servlet 处理。例如，服务器可能被配置为将任何路径组件以 servlet 开头的 URL 的任何请求视为应由 Servlet 处理的请求。

- 2. 服务器接着从 URL 中确定哪个 Servlet 应处理该请求，并调用该 Servlet 上的方法。两个参数被传递给该方法：一个实现 HttpServletRequest 接口的对象，和一个实现 HttpServletResponse 接口的对象。这两个接口都定义为 Java Servlet API 的一部分，由服务器实现。第一个对象提供可供 Servlet 用来访问服务器接收到的 HTTP 请求消息中所含信息的方法。第二个对象可用于记录 Servlet 希望包含在服务器将作为对请求的回复发送给客户端的 HTTP 响应消息中的信息。

- 3. Servlet 方法执行，通常会调用传递给它的 HttpServletRequest 和 HttpServletResponse 对象上的方法。Servlet 方法存储在后者对象中的信息通常包括一个完整的 HTML 文档以及一些 HTTP 头信息，例如文档 Content-Type。当 Servlet 方法完成处理后，它将控制权返回给服务器。

- 4. 服务器将 Servlet 存储在 HttpServletResponse 对象中的信息格式化为 HTTP 响应消息，然后将其发送到发起 HTTP 请求的客户端。

现在我们已经基本了解服务器和 Servlet 如何交互，让我们来看一个简单但完整的 Servlet 示例。在本章中，我们将学习符合 Java Servlet API 规范 Version 2.4 [SUN-SERVLETS-2.4] 的示例，这是如果你按照附录 A 中的服务器安装说明操作所拥有的服务器软件所支持的版本。本章中的示例也应该适用于 API 的后续版本。

## 6.2 "Hello World!" Servlet

图 6.2 显示了一个名为 ServletHello 的简单 Java Servlet，它响应 HTTP GET 请求，返回图 2.1 中的 HTML "Hello World!" 文档。如前所述，Servlet 只是一个 Java 类。特别是，我们将学习的 Servlet 都是 `HttpServlet` 的子类，`HttpServlet` 是由 `javax.servlet.http` 包提供的类，而该包又依赖于 `javax.servlet` 和 `java.io` 包。因此，你编写的每个 Servlet 都需要导入这三个包。

为了响应 GET 请求，Servlet 类必须重写 `HttpServlet` 的 `doGet()` 方法，如本示例所示。该方法有前面讨论过的两个参数，并且还可能抛出所示的两个异常。生产 Servlet（即已部署到运行系统中使用的 Servlet）通常应该在内部捕获并处理所有异常，而不是将任何异常抛给服务器。不过，为简单起见，本章中的示例 Servlet 将异常抛给服务器，而不是捕获它们。如果你按照附录 A 中概述的步骤安装了 JWSDK 1.3，那么你将使用 Tomcat Web 服务器，它会在 `jwsdp_log.*.txt` 日志文件中为异常写入跟踪；Tomcat 日志文件的位置请参见 1.7.5 节。此外，当 Tomcat 服务器捕获异常时，它可能会向客户端返回一个显示部分异常跟踪的 HTML 页面（一个练习探讨了显示跟踪的确切条件）。还要注意，如果你的 Servlet 通过调用 `printStackTrace()` 自身打印堆栈跟踪，或者将调试输出写入 `System.out` 或 `System.err`，则此输出将被追加到 Tomcat 日志目录中的 `launcher_server.log` 文件。

`doGet()` 方法的主体通常按所示顺序执行以下操作：

- 1. 设置响应的 HTTP Content-Type 头。此头的 MIME 类型部分通常为 text/html，同时最好还包含所使用的字符编码类型，如所示（默认字符编码为 ISO-8859-1）。

- 2. 通过调用 HttpServletResponse 参数对象的 getWriter() 方法获取一个 PrintWriter 对象。在通过调用 setContentType() 设置 Content-Type 之前，不得调用 getWriter() 方法。

- 3. 向 PrintWriter 对象输出一个有效的 HTML 文档。

- 4. 关闭 PrintWriter 对象。

通常会随 Servlet 而变化的是第三项，即生成 HTML 文档，而其他项通常几乎不变或根本不变。

你可能会发现，将基本 Servlet 的结构与 "Hello World!" Java 程序进行比较很有帮助。首先，Servlet 没有 main 方法，因为 Tomcat 服务器

```
import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;
/**
 * Hello World! servlet
 */
public class ServletHello extends HttpServlet
{
  /**
   * Respond to any HTTP GET request with an
   * HTML Hello World! page.
   */
  public void doGet (HttpServletRequest request,
                     HttpServletResponse response)
    throws ServletException, IOException
  {
    // Set the HTTP content type in response header
    response.setContentType("text/html; charset=\"UTF-8\"");

    // Obtain a PrintWriter for creating the body
    // of the response
    PrintWriter servletOut = response.getWriter();

    // Create the body of the response
    servletOut.println(
      "<!DOCTYPE html \n" +
      "   PUBLIC \"-//W3C//DTD XHTML 1.0 Strict//EN\" \n" +
      "   \"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd\"> \n" +
      "<html xmlns=\"http://www.w3.org/1999/xhtml\"> \n" +
      "  <head> \n" +
      "    <title> \n" +
      "      ServletHello.java \n" +
      "    </title> \n" +
      "  </head> \n" +
      "  <body> \n" +
      "    <p> \n" +
      "      Hello World! \n" +
      "    </p> \n" +
      "  </body> \n" +
      "</html> ");
    servletOut.close();
  }
}
```

图 6.2 "Hello World!" Java Servlet。

提供 main。相反，doGet()（或相关方法，如在 6.5.3 节中讨论的 doPost()）充当 Servlet 的一种 main。概念上更大的区别在于，Java 应用程序可以通过 GUI 或 System.in/System.out 方法调用与用户交互，而 Servlet 不能直接与用户交互。相反，正如我们将在 6.5 节中更详细地学习的那样，所有输入到 Servlet 的内容在调用 doGet() 之前都存储在 HttpServletRequest 对象中，所有输出都通过 HttpServletResponse 对象（直接或间接）写入。目前需要注意的最后一个区别是，Servlet 的主要输出通常是 HTML，而大多数 Java 应用程序则不然。

运行 Servlet 的一般步骤如下：

- 1. 使用适当的编译器版本编译 Servlet（参见附录 A）。

- 2. 将生成的 .class 文件复制到支持 Java Servlet 的 Web 服务器的适当目录中。如果你按照附录 A 中概述的步骤安装了 JWSDK 1.3，则可以将类文件复制到 JWSDK 1.3 安装目录的 shared/classes 子目录中。（这不是安装 Servlet 的最佳方式，但简单，足以满足本章的需求。）部署 Servlet 和相关软件的更好机制将在第 8 章中介绍。

- 3. 启动（或重新启动）你的服务器。（当我们转向更复杂的 Servlet 部署方法时，这将不再必要。）

- 4. 导航到与你的 Servlet 对应的 URL。使用默认的 JWSDK 1.3 版本的 Tomcat，假设你的浏览器与 JWSDK 安装在同一台机器上，ServletHello 示例的适当 URL 为
  - http://localhost:8080/servlet/ServletHello

请注意，URL 中出现的是类名，而不是文件名（ServletHello.class）。

## 6.3 生成动态内容的 Servlet

上一节中的 "Hello World!" Servlet 并不十分有趣，因为它所做的事情静态 HTML 文件也能做到。图 6.3 显示了如何修改 ServletHello，使其除了打印 "Hello World!" 之外，还输出自托管 Servlet 的服务器上次启动以来该 Servlet 被访问的次数。图 6.4 显示了该 Servlet 生成的示例页面。显然，此页面不再是静态的，每次访问时都会生成略有不同的输出。

概念上，每次 Web 服务器执行 HelloCounter Servlet 的 doGet() 方法时，计数器变量 visits 都会递增，并将其值作为 Servlet 生成的 HTML 文档的一部分输出。请注意，我们在这里假设 Web 服务器启动时会创建 HelloCounter 类的单个实例，并在该实例上执行 doGet() 方法来处理每个针对 HelloCounter Servlet 的请求。这是任何符合 Java Servlet 2.4 规范的服务器的默认行为。许多商业应用程序会在多个服务器上复制，因此不符合单实例假设。单个服务器也有可能创建单个 Servlet 的多个并发实例；这在多处理器系统中可能特别有用。不过，我们将满足于研究单实例情况，如果你以后需要了解多实例 Servlet，这应该能提供坚实的基础。

