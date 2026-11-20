
An HttpServletResponse object representing the response that is sent back to the user. You use the response parameter to compose the output that is sent back to the user. You find out how to do that in the next section.

## Printing to a web page

One of the main jobs of most servlets is writing HTML output that's sent back to the user's browser. To do that, you first call the getWriter method of the HttpServletResponse class, which returns a PrintWriter object that's connected to the response object. Thus, you can use the familiar print and println methods to write HTML text.

Here's a doGet method for a simple HelloWorld servlet:

```
public void doGet(HttpServletRequest request,
       HttpServletResponse response)
       throws IOException, ServletException
{
   PrintWriter out = response.getWriter();
   out.println("Hello, World!");
}
```

Here the PrintWriter object returned by response.getWriter() is used to send a simple text string back to the browser. If you run this servlet, the browser displays the text Hello, World!

## Responding with HTML

In most cases, you don't want to send simple text back to the browser. Instead, you want to send formatted HTML. To do that, you must first tell the response object that the output is in HTML format. You can do that by calling the setContentType method, passing the string "text/html" as the parameter. Then you can use the PrintWriter object to send HTML.

## Listing 2-1: The HelloWorld Servlet

```
import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;
import java.util.*;
public class HelloWorld extends HttpServlet
{
   public void doGet(HttpServletRequest request,
       HttpServletResponse response)
       throws IOException, ServletException
{
   response.setContentType("text/html");
   PrintWriter out = response.getWriter();
   out.println("<html>");
   out.println("<head>");
   out.println("<title>HelloWorld</title>");
   out.println("</head>");
   out.println("<body>");
   out.println("<h1>Hello, World!</h1>");
   out.println("</body>");
   out.println("</html>");
}
```

Here the following HTML is sent to the browser (I added indentation to show the HTML's structure):

```
<html>
<head>
<title>HelloWorld</title>
</head>
<body>
<h1>Hello, World!</h1>
</body>
</html>
```

When run, the HelloWorld servlet produces the page shown in Figure 2-3.

![](img/a7a3ea72276c112c1453bb006c12f3e8_713_0.png)

Figure 2-3: The HelloWorld servlet displayed in a browser.

Obviously, you need a solid understanding of HTML to write servlets. If HTML is like a foreign language, you need to pick up a good HTML book, such as HTML, XHTML, & CSS For Dummies, 7th Edition, by Ed Tittel and Jeff Noble (Wiley), before you go much further.

For your reference, Table 2-2 summarizes all the HTML tags that I use in this book.

## Table 2-2 Just Enough HTML to Get By

| HTML tag | Description |
| :--- | :--- |
| `<html>, </html>` | Marks the start and end of an HTML document. |
| `<head>, </head>` | Marks the start and end of the head section of an HTML document. |
| `<title>, </title>` | Marks a title element. The text between the start and end tags is shown in the title bar of the browser window. |
| `<body>, </body>` | Marks the start and end of the body section of an HTML document. The content of the document is provided between these tags. |
| `<h1>, </h1>` | Formats the text between these tags as a level-1 heading. |
| `<h2>, </h2>` | Formats the text between these tags as a level-2 heading. |
| `<h3>, </h3>` | Formats the text between these tags as a level-3 heading. |
| `<form action="url" method="method">` | Marks the start of a form. The action attribute specifies the name of the page, servlet, or JavaServer Page (JSP) the form is posted to. The method attribute can be GET or POST; it indicates the type of HTTP request sent to the server. |
| `</form>` | Marks the end of a form. |
| `<input type="type" name="name">` | Creates an input field. Specify type="text" to create a text field or type="submit" to create a Submit button. The name attribute provides the name you use in the program to retrieve data entered by the user. |
| `&nbsp;` | Represents a nonbreaking space. |

## Running a Servlet

So exactly how do you run a servlet? First, you must compile the `.java` file to create a `.class` file; then you must move the `.class` file into a directory from which Tomcat can run the servlet. For testing purposes, you can move the servlet class file to `c:\tomcat\webapps\Examples\WEB-INF\classes` and then type an address like this one in your browser's address bar:

<http://localhost:8080/servlet/HelloWorld>

You may also want to override the doPost method, which is called if the user requests your servlet from a form. In many cases, you'll just call doGet from the doPost method, so that both get and post requests are processed in the same way.

As you know, the doGet method is called whenever the user enters the address of your servlet in the address bar or clicks a link that leads to your servlet. But many — if not most — servlets are associated with HTML forms, which provide fields in which the user can enter data. The normal way to send form data from the browser to the server is with an HTTP POST request, not a GET request.

If you want a servlet to respond to POST requests, you can override the doPost method instead of, or in addition to, the doGet method. Other than the method name, doPost has the same signature as doGet. In fact, it's not uncommon to see servlets in which the doPost method simply calls doGet, so that both POST and GET requests are processed identically. To do that, code the doPost method like this:

```
public void doPost(HttpServletRequest request,
 HttpServletResponse response)
 throws IOException, ServletException
 {
 doGet(request, response);
 }
```

## Improving the HelloWorld Servlet

The HelloWorld servlet, shown in Listing 2-1 earlier in this chapter, isn't very interesting because it always sends the same text. Essentially, it's a static servlet — which pretty much defeats the purpose of using servlets in the first place. You could just as easily have provided a static HTML page.

Listing 2-2 shows the code for a more dynamic HelloWorld servlet. This version randomly displays one of six greetings. It uses the random method of the Math class to pick a random number from 1 to 6 and then uses this number to decide which greeting to display. It also overrides the doPost method as well as the doGet method, so posts and gets are handled identically.

## Listing 2-2: The HelloServlet Servlet

```
import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;
import java.util.*;

public class HelloServlet extends HttpServlet
{
    public void doGet(HttpServletRequest request,
    HttpServletResponse response)
    throws IOException, ServletException
    {
        response.setContentType("text/html");
        PrintWriter out = response.getWriter();
        String msg = getGreeting();
        out.print("<html>");
        out.println("<head>");
        out.println("<title>HelloWorld Servlet</title>");
        out.println("</head>");
        out.println("<body>");
        out.println("<h1>" + msg + "</h1>");
        out.println("</body>");
        out.println("</html>");
    }

    public void doPost(HttpServletRequest request,
    HttpServletResponse response)
    throws IOException, ServletException
    {
        doGet(request, response);
    }

    private String getGreeting()
    {
        String msg = "";
        int rand = (int)(Math.random() * (6)) + 1;
        switch (rand)
        {
            case 1:
                return "Hello, World!";
            case 2:
                return "Greetings!";
            case 3:
                return "Felicitations!";
            case 4:
                return "Yo, Dude!";
```
