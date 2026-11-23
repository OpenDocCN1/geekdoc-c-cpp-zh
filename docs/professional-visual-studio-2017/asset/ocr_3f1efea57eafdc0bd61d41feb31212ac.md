publish your Node application to Azure. They exist in the project as a result of the fact that the template for Express 4 is set up specifically to be able to publish to Azure. If you have no plans to publish to Azure, then these two files can be removed with no ill effects. The difference between the two config files is that the debug version allows for remote debugging of the Node application while it is deployed on Azure. Just think about that magic for just a moment. You are able to publish your application to Azure, connect to it from within a debugging session in Visual Studio, set breakpoints, and step through the server-side code as if it were running locally. Technology can indeed be a wonderful thing, on occasion.

When you run your application from within Visual Studio 2017, the Node web server is launched. You can see the console for Node as a separate console window, as shown in Figure 19-5.

![](bbox=[0.12, 0.43, 0.88, 0.68])

# FIGURE 19-5

The initialization for the Node server is to start listening on port 1337 (not mentioned in the console, but this is the port used for the “typical” web requests in the example application) and on port 5858 for the debugging requests. It then processes a GET request on the default page (indicated by the backslash) and a GET request on the main.css stylesheet. As you continue working with your application, additional messages will appear in the window. The ports used by the Node server are completely configurable. This is