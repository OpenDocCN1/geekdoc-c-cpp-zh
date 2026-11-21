building responsive, mobile-first web applications using HTML, CSS, and JavaScript. This enables your web application to render correctly on various device sizes like phones, tablets, and desktops without a ton of extra work.

+   - Knockout—Knockout (also called knockout.js) is used to bind data from your model to your DOM elements (views) and get an automatic refresh from client to server. It leverages the Model-View-View Model (MVVM) design pattern to make development a familiar experience.
+   - jQuery—The jQuery library is the basis for handling JavaScript and client HTML manipulation. It allows developers to create events, do server-side communication, and animate the user interface.

# Note

Visual Studio supports SPA templates that go far beyond the default template. This includes support for building with the even more popular SPA frameworks of Ember.js and AngularJS. In fact, there are community-created and supported SPA templates available for download. These templates simplify using these JavaScript frameworks and combination of frameworks. Of course, you can always skip the template and start with an empty project. In that case, you could use NuGet to add components as you need them.

# Coding Web Services with Web API

Most organizations have multiple systems, each designed for a specific purpose. They might have systems for finance, HR, order management, inventory, customer service, and more. Each application houses specific business processes. However, most organizations need to unlock these business processes from their applications and reuse them as part of a different solution. These include providing employees, customers, vendors, and partners access via mobile devices. This is where service-oriented solutions help. By exposing an application’s business process as a service, multiple clients can take advantage of that process.

The promise of code reuse has been with us a long time. However, service-oriented code reuse became popular with the advent of Web Services. The ubiquitous nature of HTTP (and port 80), JavaScript, and JSON/XML data structures allows for a new level of communication between application boundaries. We can now write services that wrap business functions and call them from multiple clients devices on multiple operating systems.

Web API services are designed to embrace the web standards of HTTP and JavaScript. Building on HTTP allows creating REST (Representational State Transfer) services that use the standard HTTP methods of GET, POST, PUT, and DELETE to communicate back to the server. JavaScript allows that communication to be asynchronous You can send data directly to the client formatted as JSON or XML and then process those results in a client-side, JavaScript function to update the user’s browser.

You create a Web API project in Visual Studio by adding a new item to your