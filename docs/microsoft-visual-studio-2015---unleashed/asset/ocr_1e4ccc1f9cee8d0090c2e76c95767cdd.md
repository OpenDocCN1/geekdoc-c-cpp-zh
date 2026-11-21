This page contains common elements for your page, such as navigation, style sheet links, jQuery inclusion script tags, and a footer. You then need only add your specific page content to the new pages you create.

We cover the details of the Razor syntax later in this chapter. These details apply to Web Pages and MVC sites.

# MVC

The ASP.NET MVC template leverages the MVC design pattern to separate the view (your HTML), the model (your data), and the logic that combines data with the right view (the controller). This separation increases opportunities for code reuse, makes your code more understandable, and supports unit testing of controller code.

The MVC template is based on a prior versions of ASP.NET and thus includes a web.config file and is set to target the full .NET Framework. However, outside of configuration and package management, the majority of development concepts and programming techniques are the same between the MVC template of old and the new ASP.NET 5 template. We cover the latter in depth later in this chapter. However, much of what we cover is also applicable to the MVC template.

# Web API

There are two Web API templates: one targeting ASP.NET 4.6 and the other for ASP.NET 5. Both templates allows you to easily create HTTP REST-based services. The 4.6 template requires the full .NET Framework and is backward compatible with prior versions of the framework.

Microsoft has unified the technologies of Web API and MVC within ASP.NET 5. Therefore, you can use the Web API 5 template or simply build HTTP services with one of the other ASP.NET 5 templates. We cover creating services with Web API in Chapter 19.

# Single-Page Application (SPA)

The SPA template focuses on building a rich web client that uses HTML 5 and JavaScript to provide an interactive user experience. This template is based on the MVC template. However, it focuses on client-side libraries of Knockout, jQuery, Twitter Bootstrap, and others. It was created to help you build a site using these client frameworks, HTML 5, CSS 3, and JavaScript.

You can create a SPA using any of the templates; you need only include the right client-side libraries and be ready to write JavaScript. We cover more on building SPAs in Chapter 18.

# ASP.NET 5 Web Site

The ASP.NET 5 Web Site is the new template for building ASP.NET 5 applications. This template is also focused squarely on the MVC pattern. However, it uses the new versions of the .NET Framework and includes tools for working with client-frameworks. That makes it a great candidate for a new website, Web API projects, and SPAs.

This template (along with the DNX and ASP.NET 5) is the focus of this chapter; thus, the primary details are covered within.