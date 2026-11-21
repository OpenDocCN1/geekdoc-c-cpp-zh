
The jQuery AJAX methods are key components of building applications that are perceived as responsive to the user’s eyes. A lot of your code has to execute on the server to get data, save results, and more. Typically, this means page refresh. With AJAX, you do not need to refresh an entire page on post. Instead, it can simply update a portion of the page much like a native application.

Writing and calling services are covered in Chapter 19, “Building and Consuming Services with Web API and WCF.” jQuery is used throughout that chapter. The subsection “Use jQuery to Create a New Customer” covers the jQuery AJAX methods of $.get(), $.post, $.getJson(), and $.ajax(). You may want to scan that section of the chapter before continuing. Some of the techniques discussed in Chapter 19 are used throughout the rest of this chapter.

## Building Single-Page Applications (SPAs) with Client-Side JavaScript Frameworks

JavaScript client frameworks have flourished primarily based on the initial success and popularity of jQuery. There are now dozens of quality frameworks you can use to solve all kinds of issues building websites, single-page applications (SPAs), and even mobile applications (see Chapter 25, “Writing Cross-Platform Mobile Applications with Apache Cordova”). Most of these frameworks simplify what are otherwise difficult tasks to accomplish with JavaScript.

Alongside the rise in JavaScript frameworks came the adoption of the SPA. An SPA by its strict definition is a web application that loads a single page and then responds to user activity to chunk or push page updates to the browser. This is akin to a native application that loads a primary screen and then shows subscreens or modal dialogs contained within the primary window.

In reality, however, most modern web applications use the techniques of an SPA and not its strict definition. You might, for instance, create a website based on various features for orders, customers, and shipments. Instead of one SPA to manage these items, you might write a more standard site and then use the techniques of SPA within a given subarea of the application (manage orders, for example).

This section introduces the rich set of client libraries available for building modern sites. We then show how to use a few of these frameworks inside of Visual Studio and ASP.NET to solve certain scenarios.

## Selecting a Client Framework

Picking the right framework can be a challenge. Nearly all modern sites include jQuery and Bootstrap. ASP.NET sites also include .validate (among a few others). From there, you are left to review and pick which framework you might need for your given scenario. When picking a framework, we suggest you verify that the framework really solves your specific needs; pick one that has a large support base (and good documentation/samples).

The following is an overview of just some of the many client frameworks that have recently grown in popularity. We are certain that by the time you read this there will be more, and existing frameworks will be doing more.

## Adding Client Library Support with Bower

Visual Studio 2015 and ASP.NET 5 include Bower by default for managing the many client-side JavaScript frameworks. This is similar to NuGet, but for JavaScript. We cover using Bower in Chapter 17 (subsection “Using Bower for Managing Client Framework Dependencies”).

### AngularJS (angularjs.org)

This JavaScript framework allows you to write MVC inside the browser. It is similar to the MVC you might write on the server in an ASP.NET MVC application. However, it is all client-based and written as JavaScript. Of course, the client code can call back to the server to get and post data. Google controls and supports Angular. However, Microsoft and Google have recently joined forces to bring the next version of AngularJS to market with TypeScript. (We introduce TypeScript later in this chapter.) The AngularJS templates are included inside Visual Studio by default. These templates can be used for SPAs, WinJS store applications, and Cordova mobile solutions. We walk through an example of using this framework later in this chapter.

### Bootstrap (getbootstrap.com)

Bootstrap combines CSS and JavaScript to allow you to create sites that are responsive to device size by default. Using Bootstrap correctly will ensure that your site works well on large screens down to small mobile devices such as phones. Like jQuery, Bootstrap includes add-ins or derivatives. There are dozens of reusable components available to help with icons, controls, playing media, and more. Bootstrap is included by default in many of the ASP.NET templates. We walk through an example of using this framework later in the chapter.

### Knockout (knockoutjs.com)

This library uses the Model-View-ViewModel (MVVM) pattern inside the browser for creating models based on the given view (called a ViewModel) and then using declarative data binding to connect the ViewModel to the view. Knockout takes care of managing any dependencies. This way, if two or more items in your page are dependent on the same item in the ViewModel and an update occurs, all items automatically get the update. Even more powerful, you can bind the ViewModel to any markup elements, including input tags. You can also write functions inside your ViewModel for handling various computed scenarios. You can then use the data binding features to bind these functions in your model to an element in your markup. We walk through an example of using this framework later in this chapter.

### Sammy.js (sammyjs.org)

This is a small framework designed around making Representational State Transfer (REST)-based calls to the server (a route) using AJAX. Results (JSON or HTML) are then used to update the page.

### Modernizr (modernizr.com)

A library that allows you to determine if a browser executing your code supports certain features of HTML, CSS, and JavaScript. It can be used to verify whether the executing browser supports your intent; if it doesn’t, you can write fallback code to handle a certain scenario differently.

### jQuery UI (jqueryui.com)

This is another library from the jQuery foundation; it contains jQuery plug-ins for specific user interface features such as widgets (tabs, accordion, slider, date picker, autocomplete, and more), new effects such as color animation, and interactions such as drag, drop, resize, and sort.

### jQuery.validate (jqueryvalidation.org)

This is used for client-side form validation. ASP.NET uses this framework to handle form field validation on the client. This is included by default in most ASP.NET project templates.

### Respond.js (Download from GitHub.com)

This provides a responsive CSS framework for browsers that do not support CSS3.

### Hammer.js (hammerjs.github.io)

This is a JavaScript library for working with touch gestures in the browser. Hammer.js is included with the ASP.NET 5 Web Site template by default.

### Backbone.js (backbonejs.org)

This is a JavaScript library for building MVC applications in the browser. Like Knockout and AngularJS, you create JavaScript models, and Backbone.js provides assistance with binding the model and calling back to the server.

### Breeze (getbreezenow.com)

This is a JavaScript library for managing your database entities in JavaScript. It allows you to use JavaScript to write data queries against your objects persisted on the server. Breeze handles database updates on the server and data binding on the client. It works with Knockout, Backbone, and AngularJS (among others).

### Ember.js (emberjs.com)

This is a framework for building client-side MVC applications in JavaScript. Ember defines a specific, repeatable pattern for building highly interactive web applications. It is similar to AngularJS, Backbone.js, and others. Views in Ember are written as templates (using Handlebars.js). Models represent your data and are loaded using REST and JSON. A controller is used
