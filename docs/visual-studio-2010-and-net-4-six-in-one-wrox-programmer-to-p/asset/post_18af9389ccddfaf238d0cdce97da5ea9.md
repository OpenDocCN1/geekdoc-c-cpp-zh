
```
</CompositeScript>
<Services>
  <asp:ServiceReference Path="TimeService.asmx" />
</Services>
</asp:ScriptManager>
```

Microsoft recommends the use of split script files only for those developers who are concerned about the performance of their web applications. If you do, you can also see in this code an example of how to further optimize your website performance by using the CompositeScript element to merge the selected split script files into a single composite file to minimize the number of requests from the browser to the server.

## Using the Microsoft CDN

As previously discussed, if you use the client-side features of ASP.NET Ajax, you introduce a dependency on the JavaScript files of the Ajax Library. Although the Microsoft Ajax Library is published under the New BSD License that allows even the modification of the source code, most applications and developers do not take advantage of this opportunity, and use the script files because they are provided by Microsoft.

If you have more than one web application referencing the Ajax Library, or you access websites on the Internet that are built using ASP.NET Ajax, your browser will download the same JavaScript files from every domain, and maintain a client-side cache for them independently from each other. If you and many other sites are using the same script files, then why not share and reference them from a single common location? However, if you set up a single server and connect millions of clients to it, it will be overloaded, and the overall client experience will be significantly worse. This is where the Ajax Content Delivery Network (CDN) comes into the picture.

A CDN is a system of strategically placed “edge cache” servers containing copies of the same data to maximize bandwidth for access to the data from clients. The system is architected so that the clients access a copy of the data near the clients, thus minimizing the network latency without causing a bottleneck on a single central server. That means that a web page can reference a resource on a well-known external domain name, and the request is routed to the nearest replica of that content without the browser noticing the redirection. If you have a resource that you publish on a CDN, you no longer must worry about network latency and local bandwidth, even if you have clients all over the world.

Microsoft decided to publish the JavaScript files of the Microsoft Ajax Library, the jQuery Library, and the jQuery Validation Library to its own CDN. Applications that are built on top of these libraries no longer must host their script files on their own servers, but can reference them via the ajax.microsoft.com domain. Currently, Microsoft Ajax version 0911 (beta), jQuery version 1.3.2, and jQuery Validate version 1.5.5 are available this way. Because more and more web applications (not only that are built with ASP.NET, but also with PHP or other technologies) will reference these files on that CDN location, the browser will more likely already have a copy of those files in its cache when the user accesses a new website.

To use the Microsoft Ajax CDN, all you must do is change your script references to point to http://ajax.microsoft.com, as shown in the following example. (The 0911 here means the November 2009 beta, the latest version available as of the writing this chapter.)

```
<script type="text/javascript"
 src="http://ajax.microsoft.com/ajax/beta/0911/MicrosoftAjax.js"></script>
```

Note that you can also use the debug version of the scripts by adding a debug.js suffix to the end of the URL:

```
<script type="text/javascript"
 src="http://ajax.microsoft.com/ajax/beta/0911/
 MicrosoftAjax.debug.js"></script>
```

> The full list of the files, along with the corresponding URLs, is available at http://www.asp.net/ajax/cdn.

If your application references the script files via the ScriptManager control, you can add the EnableCdn="true" attribute, which forces the application to download all script files (including those that are used by the Web Forms infrastructure) from the Microsoft CDN.

## Following are the advantages of using the Microsoft CDN:

- The client request is processed much faster. Because it is targeting a server in another domain, the browser can parallelize the requests.
- The files might not even need to be downloaded, because they are cached on the client across multiple websites.
- You no longer have to pay for the bandwidth of these files because the CDN is operated by Microsoft.

## Following are the disadvantages of using the Microsoft CDN:

- By using the Microsoft CDN, you are introducing an external dependency into your application architecture. Although it is very unlikely that the Microsoft CDN will be temporarily down (or will be permanently shut down), if that happens, your application will be unusable.
- The external domain must be accessible by the clients, even if your application targets the intranet. The good news is that the script files can be easily cached on your local proxy server, so you can still minimize the external bandwidth usage.
- Because it is a microsoft.com domain, all cookies you received from other Microsoft sites are sent to the Microsoft CDN as well. Although you cannot know what these cookies actually do, they may allow tracking the users, and that might raise privacy issues. (Note that other players in this business face the same issue.)

> Before you decide to use the Microsoft CDN, be sure to read the five-page Terms of Use agreement at http://www.asp.net/ajaxlibrary/CDNTermsOfUse.ashx.

As you can see from this examination, the risks of using the Microsoft CDN are highly exceeded by its advantages. Because more and more applications will be built on top of it, you can expect a much better end-user experience.

## USING THE MICROSOFT AJAX LIBRARY

Now that you are familiar with the JavaScript files that constitute the Microsoft Ajax Library, let's get a quick overview of what features you already had in the 3.5 version, and then a glimpse at the details of the enhancements you receive in ASP.NET 4.0.

The heart of the Microsoft Ajax Library is a component officially called Core Services, which is a set of JavaScript functions that simulates object-oriented programming (OOP) on the client. The word “simulate” is used here because JavaScript is not an object-oriented language. However, thanks to this component, you can create namespaces, classes, interfaces, enums, and you have inheritance, event handling, reflection, and so on.

Core Services is implemented in the MicrosoftAjax.js file, so you must import it into your page, as shown here:

```
<script type="text/javascript" src="MicrosoftAjax.js"></script>
```

Code file [3-AjaxLibrary/01-Basics.htm] available for download at Wrox.com

After importing this script file, you can create your own namespace:

```
Type.registerNamespace('Book');
```

Code file [3-AjaxLibrary/01-Basics.htm] available for download at Wrox.com

The syntax may seem strange at first, but don't forget that you are still in JavaScript, and your hands are tied by the language. The syntax of a class declaration is more unusual to a server-side developer, although it is a well-known JavaScript approach.

First, you create a function that is essentially the constructor of your class:

```
Book.MessageBox = function (initialMessage)
{
    this._message = initialMessage;
}
```

Code file [3-AjaxLibrary/01-Basics.htm] available for download at Wrox.com

After that, you use the prototype syntax to create your class members. Unfortunately, there are no properties in JavaScript (at least not in the sense that you have in .NET with getter and setter methods). Therefore, all class members are implemented as methods. However, the recommended naming convention is to use the get_ and set_ prefix for property getters and setters. You can implement your MessageBox class with a message property and a show function like this:

```
Book.MessageBox.prototype = {
    get_message: function()
    {
        return this._message;
    },

    set_message: function(value)
    {
        this._message = value;
    },

    show: function()
    {
        alert(this._message);
    }
}
```

Code file [3-AjaxLibrary/01-Basics.htm] available for download at Wrox.com

The last step is to register this class to the Microsoft Ajax run-time. Without this step, you are able to instantiate your class and call its methods, but you cannot inherit from this class. If your class implements an interface such as Sys.IDisposable, or inherits from a base class, you can specify that also in the registerClass function call.

```
Book.MessageBox.registerClass('Book.MessageBox');
```

Code file [3-AjaxLibrary/01-Basics.htm] available for download at Wrox.com

Now, you have a MessageBox class in your Book namespace, and you are free to use it anywhere in your code to display a pop-up message to the user:

```
var msgBox = new Book.MessageBox('Hello World!');
msgBox.show();
```

Code file [3-AjaxLibrary/01-Basics.htm] available for download at Wrox.com

Built on top of this type system, the Core Services component also contains a set of classes that extend the built-in JavaScript Array, Boolean, Date, Error, Number, Object, and String types. The most notable is probably the String class extension that gives you methods with which you are already familiar on the server-side: endsWith, format, localeFormat, startsWith, trim,
