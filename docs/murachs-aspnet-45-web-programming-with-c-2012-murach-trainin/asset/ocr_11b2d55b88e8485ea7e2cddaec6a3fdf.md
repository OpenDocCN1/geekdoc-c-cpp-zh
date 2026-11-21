# # How to use a secure connection

In the topics that follow, you'll first learn how to request secure connections for the pages of your applications. Then, you'll learn how to force a page to use a secure connection when a user bypasses your navigation features.

# ## How to request a secure connection

Figure 18-4 shows how to request a secure connection in an ASP.NET application. To do that, you execute a Response.Redirect method with the URL for the HTTPS protocol rather than the URL for the HTTP protocol. Then, depending on how the user's browser is configured, the user may see a dialog box similar to the one shown in this figure before the application enters the secure connection. In addition, if a test certificate is being used, the browser will display a page warning that it may not be safe to continue to the web site. In that case, you can follow the directions on that page to display the requested page with a secure connection.

To request a secure connection using HTTPS, you must use an absolute URL. If you're using IIS Express, that means that the URL must include the domain name and the port number for the HTTPS binding. For example, the first URL in this figure specifies /localhost as the web server's domain name and 44300 for port number. This is followed by the name of the page to be displayed.

Rather than coding the domain name and port number into each URL, you may want to store this information in the web.config file as shown in the second example in this figure. This information is stored as an element within the appSettings section of this file. Then, you can use the AppSettings property of the ConfigurationManager class to retrieve the value of this element. This is illustrated in the third example.

Once your application has established a secure connection, it can navigate to other pages using relative URLs while maintaining the secure connection. To close the secure connection, the application must navigate to another page by specifying an absolute URL that uses the HTTP protocol rather than the HTTPS protocol. This is illustrated in the last example in this figure. This example uses the second element in the appSettings section of the web.config file, which specifies localhost for the domain name and 49565 for the port number. If you look back to figure 18-2, you'll see that this is the port number that was assigned to this application for the HTTP protocol.

Note that the technique for requesting a secure connection can be simplified if you're using a server other than IIS Express. If you're using IIS, for example, no port number is required. Instead, you include the localhost domain name, followed by the application path like this:

```
https://localhost/aspnet45/Ch11HalloweenStore/
```

Because of that, you can code a single element in the web.config file with this value. Then, you can simply append HTTP or HTTPS to this value. If you use this technique, you'll only need to change the application path in the web.config file if you deploy the application to a different location.