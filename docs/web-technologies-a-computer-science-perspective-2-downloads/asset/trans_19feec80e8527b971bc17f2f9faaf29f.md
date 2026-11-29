

```java
/**
 * Respond to any HTTP POST response with a thank you, and store
 * the sign-in name supplied in the session object.
 */
public void doPost (HttpServletRequest request,
                    HttpServletResponse response)
    throws ServletException, IOException
{
    // Set the HTTP content type in response header
    response.setContentType("text/html; charset=UTF-8");

    // Obtain a PrintWriter object for casting the body
    // of the response
    PrintWriter servletOut = response.getWriter();

    // If signIn parameter present in request, output "thank you"
    // message and store sign-in within session object.
    // Otherwise, an unexpected behavior has occurred; display
    // signIn form again.
    String signIn = request.getParameter("signIn");
    HttpSession session = request.getSession();
    if (signIn != null && !request.getSession().isNew()) {
        printThanks(servletOut, signIn, "Greeting");
        session.setAttribute("signIn", signIn);
    } else
        printSignInForm(servletOut, "Greeting");

    // Clean up and return
    servletOut.close();
}
```

### 图 6.18 Greeting servlet 的 doPost() 方法。

```java
private void printSignInForm(PrintWriter servletOut,
        String action)
{
    ...
    servletOut.println(
        "<form method=\"post\" action=\"\" + action + \">\n" +
        "<label> \n" +
        "    Please sign in: <input type=\"text\" name=\"signIn\" /> \n" +
    ...
```

### 图 6.19 用于生成登录页面（图 6.13）的 printSignInForm() 方法的部分内容。

登录后情况本应永久持续。但实际上，登录仅在会话 *过期* 或被 *使无效* 之前有效。`HttpSession` 接口定义了一个 `setMaxInactiveInterval(int interval)` 方法，该方法接受一个表示秒数的整数参数 `interval`。如果从此 `HttpSession` 对象所代表的用户向 servlet 发出的两个 HTTP 请求之间间隔超过 `interval` 秒，则用户的会话将在第二个请求被处理之前过期。更准确地说，Web 服务器在收到每个包含此会话 ID 的 HTTP 请求后，会为会话实际设置一个时长为 `interval` 的定时器。如果在收到下一个包含此会话 ID 的请求之前定时器完成，则服务器会在会话对象上调用 `invalidate()` 方法，从而终止该会话。Servlet 代码也可以随时直接调用 `invalidate()` 方法来终止正在运行的会话。这通常发生在用户单击属于某个会话的网页上的“注销”链接时，例如。

关于会话终止还有其他一些细节值得提及。首先，如果以负数参数调用 `setMaxInactiveInterval()`，则会话不会过期，尽管仍可通过调用 `invalidate()` 来终止。其次，如果未为会话对象显式调用 `setMaxInactiveInterval()`，则服务器将确定该对象的默认过期行为；常见的默认行为是服务器在大约 20 分钟后过期会话。最后，服务器重新启动通常会使服务器管理的所有会话失效，尽管某些服务器可能支持 *持久会话*，可在服务器重新启动后保留。此处不介绍此功能。

当然，会话是通过客户端和服务器之间的通信来维护的，因此会话也可能由客户端终止。事实上，下一节将讨论实现会话概念的主要机制——所谓的 *Cookie 处理*——我们将看到客户端对该机制有显著控制权。

## 6.7 Cookie

*Cookie* 是 Web 服务器作为 HTTP 响应的一部分发送到客户端机器的名称-值对，具体通过 Set-Cookie 头字段传输。浏览器通常会将响应中找到的 Cookie 对存储在客户端机器的文件中。然后，在向 Web 服务器发送请求之前，浏览器会检查是否存储了来自该服务器的任何 Cookie。如果是，浏览器会将这些 Cookie 包含在其 HTTP 请求的 Cookie 头字段中。

Cookie 机制是实现会话概念的一种自然方式，可作为 `getSession()` 方法执行的处理过程的一部分自动实现。具体来说，如果服务器使用 Cookie 来维护会话，则调用 `getSession()` 会导致服务器在请求的 Cookie 头字段中查找名为 JSESSIONID 的 Cookie。如果找到 JSESSIONID Cookie，则使用其值在服务器的有效会话对象列表中查找具有相同会话 ID 的对象。如果找到，则将对该对象的引用作为 `getSession()` 调用的值返回。否则，如果未找到 JSESSIONID Cookie，或 Cookie 值与任何有效会话对象的会话 ID 不匹配，则会创建一个新会话对象。随后会创建一个 JSESSIONID Cookie，其值为该新对象的会话 ID，并将此 Cookie 添加到 HTTP 响应的 Set-Cookie 头字段中（更准确地说，Cookie 存储在服务器上，并在 servlet 发送其 HTTP 响应时通过 Set-Cookie 头字段发送）。然后将新会话对象返回给 servlet。

Servlet 也可以显式创建和使用 Cookie。Java Servlet API 提供了一个名为 Cookie 的类用于此目的。该类的每个实例对应一个单个 Cookie。此类可用于创建新 Cookie 的内部表示，并访问现有 Cookie 对象中的名称-值数据（参见表 6.3 的前三行）。另外两个方法用于在此内部表示与 HTTP 头中 Cookie 的表示之间传输信息：HttpServletRequest 参数上的 getCookies() 方法返回一个 Cookie 对象数组，对应于浏览器在 HTTP 请求中发送的 Cookie；而 HttpServletResponse 参数上的 addCookie(Cookie cookie) 方法告诉服务器，在稍后向客户端发送其 HTTP 响应时，将给定 Cookie 中的信息添加到 Set-Cookie 头字段中。

与会话一样，Cookie 也可以过期，但过期由客户端而非服务器执行。浏览器不会在后续 HTTP 请求中发送过期的 Cookie。默认情况下，Cookie 在接受该 Cookie 的浏览器关闭时过期，但服务器可以使用表 6.3 末尾所示的 setMaxAge() 方法请求覆盖此行为。还有几种其他 Cookie 方法（此处未显示），用于确定服务器上的哪些 Servlet 以及域内的哪些 Servlet 接收 Cookie，以及 Cookie 是否应仅通过安全（加密）连接发送。所有 Cookie 方法的详细信息见 [SUN-SERVLETS-2.4]。

作为 Cookie 使用方式的示例，请考虑访问计数器主题的以下变体。我们现在希望为访问我们 Servlet 的每个不同访问者维护一个单独的计数器。每个计数器应记录其关联用户访问 Servlet 的次数。此外，除非用户距上次访问 Servlet 已满一年，否则计数器不应重置。用于完成此任务的 CookieCounter Servlet 的 doGet() 方法的基本部分如图 6.20 所示，该 Servlet 生成的输出示例见图 6.21。

关于此 Servlet 的代码，有几点需要注意。首先，我在 doGet() 方法中尽早调用了 addCookie()。这并非随意：所有对 addCookie() 的调用都应在向 HttpServletResponse 参数写入任何 HTML 输出之前进行。至少 Tomcat 服务器会忽略在开始向 PrintWriter 对象打印后进行的 addCookie() 调用。此外，虽然此处未显示，但您可以通过多次调用 addCookie() 向响应添加多个 Cookie。但是，浏览器可能会限制 Cookie 的数量

### 表 6.3 关键 Cookie 类方法

| 方法 | 用途 |
|---|---|
| Cookie(String name, String value) | 构造函数，用于创建具有给定名称和值的 Cookie。 |
| String getName() | 返回此 Cookie 的名称。 |
| String getValue() | 返回此 Cookie 的值。 |
| void setMaxAge(int seconds) | 设置 Cookie 过期前的延迟。正值表示延迟秒数，负值表示 Cookie 在浏览器关闭时过期，0 表示删除 Cookie。 |

