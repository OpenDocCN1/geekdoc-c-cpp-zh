![](bbox=[0.136, 0.066, 0.781, 0.412])

Figure 1.4: The final product: Quote-O-Matic

right on line 6 by applying a **style** attribute to it. Also, we add &quot; to surround the Content with quotation marks.

The HomeController, the Quote (model), and the /View/Home/Index.aspx (view) all make up this simple example of MVC. Take a look at the end result in Figure 1.4. Next, let's see what is happening under the hood in MVC with Quote-O-Matic.

# Flow of Control

MVC facilitates each web request in a similar way (Figure 1.5, on the next page). All requests that come into the web application will be caught by an Internet Server Application Interface (ISAPI) extension called aspnet_isapi.dll. One drawback of the framework as it stands right now is that the steps for configuring Internet Information Services (IIS), the staple Microsoft web server, vary depending on the version you are running. We'll cover these and other deployment woes in Chapter 12, Build and Deployment, on page 247.

After processing in the ISAPI filter, the request moves inside our MVC application. Requests are processed exactly like they are in traditional