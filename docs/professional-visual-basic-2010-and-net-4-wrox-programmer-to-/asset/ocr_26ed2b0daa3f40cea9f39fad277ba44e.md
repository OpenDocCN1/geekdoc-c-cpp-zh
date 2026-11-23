# # MODEL-VIEW-CONTROLLER AND ASP.NET

The Model-View-Controller pattern was conceived in the late 1970s by Trygve Reenskaug, a Norwegian computer scientist. It provides a powerful and elegant means of separating concerns within an application, and it applies extremely well to Web development.

The pattern separates an application into three components:

+   - Model — The business objects in the application
+   - View — The user interface
+   - Controller — Classes that handle user requests and manage application logic and flow

In the ASP.NET implementation of the pattern, requests are routed to controller classes that generally apply application logic (authorization, for example), interact with the model to retrieve or update data, determine the data that needs to be rendered in the response, and then pass control to a view to format the data and render the final markup to the user.

Another important aspect of the implementation of ASP.NET MVC is the use of convention over configuration. As we build an application in the next section, you will see that conventions are used to determine the names and locations of files in a project or to determine which class or file to load at runtime. You are not forced to follow these conventions, but doing so allows for a consistent experience across ASP.NET MVC applications.

# # BUILDING AN ASP.NET MVC APPLICATION

ASP.NET MVC is a new addition to the ASP.NET family and is likely new to most of you reading this book. Following the premise that the most effective way to learn a new framework is to use it, we will spend the remainder of this chapter building an ASP.NET MVC 2 application.

# # Creating the Project

Open Visual Studio and create a new ASP.NET MVC 2 Web Application named MvcDemo. You will immediately be asked if you want to create an associated unit test project (see Figure 23-1). Because testability is one of the core tenets of ASP.NET MVC it makes sense that the project template would encourage you to do so. Keep the default test project name and click OK to create the projects.

If you look at the MVC project in the Solution Explorer (see Figure 23-2), you’ll see that several files and folders have been created by default. Three of the folders should jump out at you immediately: Models, Views, and Controllers. These folders map to the three components of the pattern on which this style of application is based.

![](bbox=[0.07, 0.73, 0.5, 0.93])

![](bbox=[0.65, 0.6, 0.9, 0.93])