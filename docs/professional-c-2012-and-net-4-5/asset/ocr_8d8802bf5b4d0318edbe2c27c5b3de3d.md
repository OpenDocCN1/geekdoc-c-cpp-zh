(continued)

| CONTROL | DESCRIPTION |
| :--- | :--- |
| UpdateProgress | This control enables you to provide feedback to users when a partial-page postback is in progress. You can supply a template for this control that will be displayed when an UpdatePanel is updating. For example, you could use a floating <div> control to display a message such as "Updating..." so that the user is aware that the application is busy. Note that partial-page postbacks do not make the entire page of a web page, which will remain responsive. |
| Timer | The ASP.NET AJAX Timer control provides a way to trigger an UpdatePanel to update periodically. You can consider this control to be a server-based regular intervals. (If the Timer control is contained in an UpdatePanel control, then the UpdatePanel is updated every time the Timer control is triggered. This control also has an associated event so that you can carry out periodic server-side processing. |
| AsyncPostBackTrigger | You can use this control to trigger UpdatePanel updates from controls that aren't contained in the UpdatePanel. For example, you can enable a drop-down list elsewhere on a web page to cause an UpdatePanel containing a GridView control to update. |

The AJAX Extensions also include the ExtenderControl abstract base class for extending existing ASP.NET server controls. This is used, for example, by various classes in the ASP.NET AJAX Control Toolkit, as you will see shortly.

# AJAX Library

The AJAX Library consists of JavaScript files that are used by client-side code in ASP.NET AJAX-enabled web applications. A lot of functionality is included in these JavaScript files, some of which is general code that enhances the JavaScript language and some of which is specific to Ajax functionality. The AJAX Library contains layers of functionality that are built on top of each other, as described in the following table.

| LAYER | DESCRIPTION |
| :--- | :--- |
| Browser compatibility | The lowest-level code in the AJAX Library consists of code that maps various JavaScript functionality according to the client web browser. This is necessary because browsers differ in terms of how they implement JavaScript. By providing this layer, JavaScript code in other layers does not have any browser compatibility issues, and you can write browser-neutral code that will work in all client environments. |
| Core services | This layer contains the enhancements to the JavaScript language, in particular OOP functionality, using the extensions in JavaScript 1.5. Namespaces, classes, interfaces, inheritance, and other features are provided. This is of particular interest to C# developers, because it makes writing JavaScript code much more like writing .NET code (by using C# and encouraging reusability). |
| Base class library | The client base class library (BCL) includes many JavaScript classes that provide low-level functionality to classes further down the AJAX Library hierarchy. Most of these classes are not intended to be used directly. |
| Networking | Classes in the networking layer enable client-side code to call server-side code asynchronously. This layer includes the basic framework for making a call to a URL and responding to the result in a callback function. For the most part, this is functionality that you will not use directly; instead, you will use classes that wrap this functionality. This layer also contains classes for JSON serialization and deserialization. You will find most of the networking classes on the client-side Sys.Net namespace. |