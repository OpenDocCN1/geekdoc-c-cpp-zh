Here's a servlet that declares a static class field named count that's incremented each time the page is displayed:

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

In this servlet, the count variable is declared by the declaration element at the end of the JSP document, as follows:

```
<%!
private static int count = 1;
%>
```

Then the expression in the body of the document displays and increments the count variable, like this:

```
<%= count++ %>
```

When run, the JSP displays the number of times the page has been displayed since the server started.

Here's another example, this time declaring a method that's called in an expression:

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