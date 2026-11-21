# Adding Client Library Support with Bower

Visual Studio 2015 and ASP.NET 5 include Bower by default for managing the many client-side JavaScript frameworks. This is similar to NuGet, but for JavaScript. We cover using Bower in Chapter 17 (subsection “Using Bower for Managing Client Framework Dependencies”).

# AngularJS (angularjs.org)

This JavaScript framework allows you to write MVC inside the browser. It is similar to the MVC you might write on the server in an ASP.NET MVC application. However, it is all client-based and written as JavaScript. Of course, the client code can call back to the server to get and post data. Google controls and supports Angular. However, Microsoft and Google have recently joined forces to bring the next version of AngularJS to market with TypeScript. (We introduce TypeScript later in this chapter.) The AngularJS templates are included inside Visual Studio by default. These templates can be used for SPAs, WinJS store applications, and Cordova mobile solutions. We walk through an example of using this framework later in this chapter.

# Bootstrap (getbootstrap.com)

Bootstrap combines CSS and JavaScript to allow you to create sites that are responsive to device size by default. Using Bootstrap correctly will ensure that your site works well on large screens down to small mobile devices such as phones. Like jQuery, Bootstrap includes add-ins or derivatives. There are dozens of reusable components available to help with icons, controls, playing media, and more. Bootstrap is included by default in many of the ASP.NET templates. We walk through an example of using this framework later in the chapter.

# Knockout (knockoutjs.com)

This library uses the Model-View-ViewModel (MVVM) pattern inside the browser for creating models based on the given view (called a ViewModel) and then using declarative data binding to connect the ViewModel to the view. Knockout takes care of managing any dependencies. This way, if two or more items in your page are dependent on the same item in the ViewModel and an update occurs, all items automatically get the update. Even more powerful, you can bind the ViewModel to any markup elements, including input tags. You can also write functions inside your ViewModel for handling various computed scenarios. You can then use the data binding features to bind these functions in your model to an element in your markup. We walk through an example of using this framework later in this chapter.