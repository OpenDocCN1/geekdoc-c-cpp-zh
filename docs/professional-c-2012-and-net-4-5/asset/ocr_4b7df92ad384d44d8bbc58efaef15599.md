# ASP.NET MVC

ASP.NET MVC is based on the MVC pattern; Model-View-Controller. Shown in Figure 39-1, this standard pattern (a pattern documented in the Design Patterns book by the GOF) defines a model that represents business entities and data, a view that represents the information shown to a user, and a controller that makes use of the model and sends data to the view. The controller receives a request from the browser and returns a response. To build the response, the controller can make use of a model to provide some data, and a view to define the HTML that is returned.

![](bbox=[0.53, 0.08, 0.94, 0.28])

FIGURE 39-1

With ASP.NET MVC, the controller and model are typically created with C# and .NET code that is all run server-side. The view is HTML code with JavaScript and just a little C# code to access server-side information.

The big advantage of this separation with the MVC pattern is that unit tests can easily test the functionality. The controller just contains methods with parameters and return values that can be covered easily with unit tests.

> > NOTE You can read more about unit tests in Chapter 17, “Visual Studio.” ASP.NET MVC is covered in Chapters 41, “ASP.NET MVC.”

# WEB TECHNOLOGIES

Before getting into the foundations of ASP.NET, this section describes core web technologies that are important to know when creating web applications: HTML, CSS, JavaScript, and jQuery.

# HTML

HTML is the markup language that is interpreted by web browsers. It defines elements to display various headings, tables, lists, and input elements such as text and combo boxes.

The W3C recommendations for HTML 4.01 were released in December 1999. HTML5, still in draft at the time of this writing (2012), is already in use. By using a restricted subset of HTML5, it can be used in older browsers. It is also increasingly adopted because several new features make it unnecessary to use Flash and Silverlight, so browser add-ins are not required. Some browsers, such as Internet Explorer in Windows 8 or Safari on the iPad, don't support add-ins.

HTML5 adds new semantic elements that can better be used by search engines to analyze the site. A canvas element enables the dynamic use of 2-D shapes and images, and video and audio elements make the object element obsolete.

HTML5 also defines APIs for drag-and-drop, storage, web sockets, and much more.

With ASP.NET Web Forms, server-side controls generate HTML. With ASP.NET MVC, the programmer has more responsibility to write HTML code.

# CSS

Whereas HTML defines the content of web pages, CSS defines the look. In the earlier days of HTML, for example, the list item tag <li> defined whether list elements should be displayed with a circle, a disc, or a square. Nowadays such information is completely removed from HTML and is instead put into a cascading stylesheet (CSS).