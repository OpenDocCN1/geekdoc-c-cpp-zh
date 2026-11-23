abstraction is a great example of what Joel Spolsky calls a "leaky abstraction" (http://www.joelonsoftware.com/Articles/LeakyAbstractions.html). That is, despite how hard we try to hide that development is being done over the Web, the latency between, say, a user's click on the client side, and the response handled on the server side, means that most developers end up worrying about concerns related to the detail that the framework tries to abstract away.

Put another way, we don't have to do much coding in ASP.NET WebForms before Requests, Responses, and plumbing that makes web programming actually work rear their heads. There is little you can do in ASP.NET WebForms without having to realize that the application is on the Web. The abstraction of a window with click events breaks down very quickly!

ASP.NET MVC grew from a premise that developers are better off admitting that web apps are best thought of as the HTML-based services they actually are, rather than as an abstraction of a programming model designed for a very different set of assumptions. It does not hurt that the framework is designed with testability in mind. However, this moving from a stateful model to a service-based model has other important ramifications to the F# programmer.

As is covered in Chapter 23, F# is a great language for service development. ASP.NET MVC is merely a more complex type of service that, rather than serving up JSON or XML, serves up HTML based on a HTTP request. In this chapter, we demonstrate writing a completely stateless application using F# and the ASP.NET MVC Framework.

# FORECAST'R — THE WORLD'S SIMPLEST WEATHER FORECAST SITE

To demonstrate this, this chapter builds on the weather example started with Chapter 20 to build out a website that implements the following user story:

> As a human, to quickly determine whether I should wear a light jacket, a parka, a raincoat, a bikini, or in the case of a forecasted Zombie takeover, body armor. I want to know what weather to expect.

To build this out, the following steps apply:

+   - Build out a domain that models a weather forecast.
+   - Create a repository that can populate the domain.
+   - Build a controller that provides a means for an outside service to access the domain.
+   - Add an ASP.NET MVC website that leverages the controller and makes the system usable by humans.

To get started, I encourage you to become familiar with the project setup steps described by Tomas Petricek on his blog: http://tomasp.net/blog/fsharp-mvc-web.aspx. This setup explains how to set up an F#/C# hybrid project that uses C# for views but F# for everything else.