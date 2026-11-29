ugly visually, it is reasonably simple functionally. The DisplayBlog's dateFormat() method (not shown) takes a Calendar argument and uses the java.text.SimpleDateFormat class to produce a formatted string representation of the date and time contained in the argument object.

Now that we have an overview of the support classes, we can develop the servlet classes themselves. We'll begin with the Login servlet that handles data from the log-in form (the HTML for this form is contained in Fig. 2.29). The doPost() method of this class (its only method) is shown in Figure 6.37. This servlet begins by attempting to retrieve the user name and password from the query string passed to it as part of the HTTP request. For a variety of reasons (including purposely misformed requests), these parameters may not be present, so we test for them to avoid throwing an exception. We then verify that the user name and password entered are those identifying the blogger (obviously, in a fuller implementation these values would not be hardcoded and a better password would be used). If successful, we create a session object with a loggedIn attribute. We'll test for the presence of this attribute in the AddOrPreview servlet in order to verify that the user is indeed logged in. Finally, if all tests succeed, then we redirect the user's browser to the add-entry page (Figure 2.30). If for any reason we cannot log the user in, the browser is redirected to the log-in page. (In a fuller implementation we would generate this page dynamically so that an error message could appear indicating that log-in had failed).

You may have noticed that the relative URLs used in the sendRedirect() method begin with the string /MOBFiles. Recall from Section 1.7.4 that, by default, any files in the webapps/ROOT subdirectory of the JWSPD 1.3 installation directory are accessible via relative URLs beginning with /. We will create a MOBFiles subdirectory of ROOT and place all of the static files (HTML, image, CSS, and JavaScript) for our application within MOBFiles. Thus, the addentry.html and login.html documents will be accessible using the relative URLs shown. If our application had many static files, we might create

```
```java
public void doPost(HttpServletRequest request,
                   HttpServletResponse response)
                   throws ServletException, IOException
{
   String username = request.getParameter("username");
   String password = request.getParameter("pwd");
   if (username == null && password == null &&
       username.equals("nice") &&
       password.equals("try")) {
      HttpSession session = request.getSession();
      session.setAttribute("loggedIn", new Boolean(true));
      response.sendRedirect("/MOBFiles/addentry.html");
   }
   else
      response.sendRedirect("/MOBFiles/login.html");
}
```
```

FIGURE 6.37 doPost() method of the Login servlet.