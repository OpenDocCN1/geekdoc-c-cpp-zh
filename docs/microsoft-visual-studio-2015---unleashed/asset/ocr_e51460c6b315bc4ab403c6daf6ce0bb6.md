7. The HTTP handler (typically a web browser) on the compute device receives the results, processes them, and renders the visual representation of the markup to the user. Processing includes interpreting styles, loading images, executing JavaScript code, and more. Of course, the client application then stands ready to process any additional client-side JavaScript based on user action (and to generate the corresponding next request).

This fundamental understanding of web requests, processing, and response is meant to provide a high-level overview to orient web developers as they start working with ASP.NET 5. There are, of course, many additional complexities that make this work, such as caching, routers, load balancers, and the like. We hope to provide a general overview for developers. The sections (and other web chapters) that follow illustrate how ASP.NET 5 leverages these concepts to enable developers to build great things.

# Introducing ASP.NET 5

In late 2014, Microsoft released all of .NET to open source under the MIT license. Visual Studio 2015 and ASP.NET 5 (previously referred to as vNext) represent the first released versions of the products since Microsoft open sourced ASP.NET and the .NET Core framework. This includes the core .NET base class libraries, the Common Language Runtime (CLR), the Just-In-Time compiler (JIT), and the Garbage Collector (GC). This new approach has resulted in many exciting changes to the product, including these:

+   Cross-platform support for both developing and hosting ASP.NET website on non-Windows machines

+   ASP.NET allowing self-hosting (also called host-anywhere) of a web application on any device (in addition to web server hosting such as IIS)

+   Cloud-ready, modular versions of the framework that can ship with your application as packages; can run side-by-side other versions; require only portions of the framework you intend to use (or no framework at all); and do not require machine upgrades to work

+   A new, unified, open-source ASP.NET compiler (Roslyn) that supports C# and Visual Basic languages and works in the background (dynamic compilation) to save you time during debug and eliminate slow startups for users following site updates

+   Adoption of many popular third-party client frameworks like jQuery, AngularJS, Ember, Knockout, and others

+   Client-side packaged management using popular web tools like Bower and Gulp

+   Support for responsive design with Twitter Bootstrap

+   Support for developing using additional code editors (like Sublime Text, Vi, and others) on different operating systems such as Mac and Linux

+   Cloud-ready configuration for environment variables, session, and cache