

![](img/c6d57da9075e1512a2e36abf96b9b0f2_339_0.png)

在这种情况下，新创建的对象。另一方面，如果HTTP请求包含有效的会话ID，则对getSession()的调用将返回包含此会话ID的先前创建的HttpSession对象。Servlet可以通过在HttpSession对象上调用布尔方法isNew()来确定getSession()返回的HttpSession对象是否是新创建的。

稍后我们将对HttpSession对象做更多处理，但先停下来看看利用已学知识可以做的一件事。图6.12所示的VisitorCounter Servlet修改了先前的Hello10Counter Servlet（图6.3），使其显示访问页面的访客数量，而非访问次数。区别在于，在原始Servlet中，单个用户可以多次访问页面，每次页面访问都会增加访问计数。在新版本中，这种情况不会发生（至少当多次访问都在短时间内发生时不会；我们将在6.6.3节中详细说明）。这是因为访问计数器现在仅在用户首次访问页面时才会增加，这可以通过检查是否开始了新会话来检测。具体来说，如果会话不是新的，则用户之前访问过页面，计数器不会增加。

## 6.6.2 存储和检索属性

我们现在将看到Java Servlet会话设施如何用于将多个网页与单个用户关联。图6.13、图6.14和图6.15显示了此类简单Servlet生成的三个网页。当用户首次访问此Greeting Servlet时，系统会要求用户登录（图6.13）。输入登录名后，系统会按姓名感谢用户（图6.14）。最后，如果用户重新访问该Servlet，例如单击

```java
// Set the HTTP content type in response header
response.setContentType("text/html; charset=UTF-8");

// Obtain a PrintWriter object for creating the body
// of the response
PrintWriter servletOut = response.getWriter();

// Determine whether or not this is the first visit
// by this user, and update visit count if this is
// the first visit
HttpSession session = request.getSession();
if (session.isNew()) {
    visits++;
}

// Create the body of the response, including visit count
servletOut.println(
"<!DOCTYPE html \n" +
"<html>\n" +
"<head><title>VisitorCounter</title></head>\n" +
"<body>\n" +
"<h1>Welcome!</h1>\n" +
"<p>This page has been viewed by " + visits +
" visitors since the most recent server restart.\n" +
"</p>\n" +
"</body>\n" +
"</html>");
servletOut.close();
```

图6.12 统计独立访客数量的VisitorCounter Servlet的doGet()方法主体。

![](img/c6d57da9075e1512a2e36abf96b9b0f2_340_0.png)

图6.13 Greeting Servlet的登录页面。

![](img/c6d57da9075e1512a2e36abf96b9b0f2_341_0.png)

图6.14 Greeting Servlet的感谢页面。用户以<b>This & That</b>身份登录；请注意，XML特殊字符被显示出来，而不是被视为标记。

“再次访问”链接在感谢页面中，然后他或她将在欢迎返回页面（图6.15）上按姓名受到问候，而不是看到登录表单。图6.16说明了生成此页面序列的客户端-服务器交互。

此Servlet通过在用户的HttpSession对象中存储和检索属性值来实现。会话属性只是存储在HttpSession对象中的名称-值对。（请回顾，“attribute”一词也用于HTML中，用于描述元素开始标签内的名称-值对。此术语是作为HTML元素还是会话属性来使用，应从上下文中清楚明了。）HttpSession的两个方法用于存储和检索属性：setAttribute(String name, Object obj)用于使用给定对象值创建或覆盖具有给定名称的属性；以及getAttribute(String name)，它返回给定名称的属性的值（Object类型），如果HttpSession对象中没有此名称的属性，则返回null。

图6.17显示了Greeting Servlet的doGet()方法，图6.18显示了其doPost()方法。首先考虑doGet()方法。请注意，与VisitorCounter一样，Greeting的doGet()方法使用isNew()方法来确定这是否是用户首次访问该Servlet。如果这看起来是首次访问，无论是因为会话是新的，还是因为用于存储用户登录名的signIn属性在现有会话中未定义，则Servlet会调用printSignInForm()方法（如图6.19所示）以显示登录表单（图6.13）。我们将在doPost()方法中看到如何设置signIn属性。目前，请注意，对getAttribute()的调用返回的值是Object类型，因此必须显式转换为其实际

![](img/c6d57da9075e1512a2e36abf96b9b0f2_341_1.png)

图6.15 Greeting Servlet的欢迎返回页面。

![](img/c6d57da9075e1512a2e36abf96b9b0f2_342_0.png)

图6.16 客户端-服务器交互，导致按图6.13–6.15所示顺序显示三个Web文档。请注意，这两个GET请求通过请求中是否存在会话ID来区分。

数据类型（在此例中为String）。针对不是首次的GET请求——即包含有效会话ID且会话对象包含signIn属性的请求——Servlet通过调用printWelcomeBack()方法在欢迎返回页面（图6.15）中显示signIn属性的值，该方法简单明了，因此未显示。

图6.19显示了printSignInForm()方法的关键方面。应注意三点。首先，表单使用的HTTP方法是POST。其次，printSignInForm()的第二个参数用作表单action属性的值。由于在doGet()中对此方法的调用为此参数传递了值Greeting，因此表单的action被设置为此值。提交表单时，浏览器将此action视为相对URL，因此会将包含表单查询字符串的HTTP POST请求发送回我们的Greeting Servlet。最后，请注意，文本字段的名称是signIn，与我们用于会话属性的名称相同。虽然可以选择不同的名称，但将存储参数值的任何会话属性命名为所存储参数的名称是自然的。

由于printSignInForm()生成的登录表单使用POST方法，提交表单时将调用Greeting的doPost()方法。如图6.18所示，此方法尝试检索signIn参数值（表单文本字段的值）。如果此参数存在于HTTP请求的查询字符串中，则显示感谢页面（图6.14），并将参数值存储在signIn会话属性中，以便后续GET请求可以访问。调用printThanks()方法（同样简单，因此未显示）中的Greeting参数值

```java
/**
 * Respond to any HTTP GET request with either a sign-in or a
 * welcome-back page, depending on whether or not this is the first
 * visit.
 *
public void doGet (HttpServletRequest request,
 HttpServletResponse response)
 throws ServletException, IOException
{
 // Set the HTML content type in response header
 response.setContentType("text/html; charset=UTF-8");

 // Obtain a PrintWriter object for creating the body
 // of the response
 PrintWriter servletOut = response.getWriter();

 // If first visit by user, display sign-in form. Otherwise,
 // welcome the returning visitor back using name stored in the
 // session object on the first visit.
 HttpSession session = request.getSession();
 String signIn = (String)session.getAttribute("signIn");
 if (session.isNew() || (signIn == null)) {
 printSignInForm(servletOut, "Greeting");
 } else {
 printWelcomeBack(servletOut, signIn);
 }

 // Clean up and return
 servletOut.close();
}
```

图6.17 Greeting Servlet的doGet()方法。

生成感谢页面的内容再次是一个相对URL，这次用作此页面上显示的超链接的href属性的值。如果请求中不存在signIn参数（练习6.4要求你思考这可能如何发生），则发生了一种错误。我选择通过将用户发送回登录表单且不显示任何错误消息来处理此情况。

还有一个小点需要注意，如图所示，用户可能希望使用XML文档字符数据中不允许的字符进行登录。因此，与PrintThis Servlet的情况一样，我们必须在将signIn的值写入响应之前，将signIn值中的每个XML特殊字符替换为实体或字符引用。printThanks()和printGreeting()方法使用6.5.2节中描述的escapeXML()方法来执行字符替换。

## 6.6.3 会话终止

我已经说过，Greeting Servlet在用户提交登录页面后将显示其欢迎返回页面而非登录页面，其含义是

