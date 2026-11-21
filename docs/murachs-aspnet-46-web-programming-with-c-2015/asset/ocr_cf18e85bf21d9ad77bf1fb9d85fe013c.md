As you can see in figure 24-10, the PostCategories method retrieves all the Category properties from the request body, while the PutCategories method retrieves the id property from the URL and the rest from the request body. That's because most update operations don't allow the user to change the primary key property. Because of that, the value of that property will usually be in the URL and not in the body of the request.

The controller in this figure also includes a commented-out call to the Sleep method of the current Thread. This can be a useful way to simulate service delays when you're testing the client web application that consumes this service.

# How to view and test a Web API service

Although Visual Studio doesn't provide a test mechanism for Web API services like it does for WCF services, remember that REST services are accessed by using regular HTTP requests. This means that you can test the GET methods by using a browser.

The table in figure 24-11 shows the HTTP verbs, action methods, and URLs for the Web API Categories service, as well as a procedure for testing the GET methods in a browser. Because the web service response is sent as JSON rather than HTML, the test won't automatically display the data in your browser if you're using Internet Explorer. Rather, you'll get a message asking if you want to open or save the JSON file. For instance, this figure shows the response for this GET request

```
http://localhost:<portnumber>/api/categories
```

after clicking the Open button. In this case, the response is displayed in Visual Studio and consists of a JSON array of all the categories in the database. In contrast, if you enter the URL above in Chrome or Firefox, the categories data is displayed as XML in the browser window.

You can also display information about a Web API service in a web browser, as described in this figure. Then, a Help page is displayed that displays the methods of the service. This Help page is actually a NuGet package called AspNet.WebApi.HelpPage, and its code files are located in the Areas/HelpPage folder.

By default, the Help page for a Web API service displays minimal information, but you can enhance that if you want to. To learn more about that, you can search for “ASP.NET Web API Help Page.” Note, however, that the Help page uses ASP.NET MVC, so you’ll probably want to read the MVC chapter in this book before trying to enhance the Help page.

You can also test the HTTP verbs for a Web API service by using a third-party proxy tool. For instance, Fiddler is a popular freeware tool, and Charles is a popular paid tool.