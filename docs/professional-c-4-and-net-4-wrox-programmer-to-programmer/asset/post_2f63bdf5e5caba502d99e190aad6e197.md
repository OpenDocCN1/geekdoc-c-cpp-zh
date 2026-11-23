
## AJAX Extensions

ASP.NET AJAX functionality is contained in two assemblies that are installed in the GAC:

- System.Web.Extensions.dll — This assembly contains the ASP.NET AJAX functionality, including the AJAX Extensions and the AJAX Library JavaScript files, which are available through the ScriptManager component (which is described shortly).

- System.Web.Extensions.Design.dll — This assembly contains ASP.NET Designer components for the AJAX Extensions server controls. This is used by the ASP.NET Designer in Visual Studio or Visual Web Developer.

Much of the AJAX Extensions component of ASP.NET AJAX is concerned with enabling partial-page postbacks and JSON serialization for Web services. This includes various HTTP handler components and extensions to the existing ASP.NET Framework. All this functionality can be configured through the web.config file for a web site. There are also classes and attributes that you can use for additional configuration. However, most of this configuration is transparent, and you will rarely need to change the defaults.

Your main interaction with AJAX Extensions will be using server controls to add AJAX functionality to your web applications. There are several of these, which you can use to enhance your applications in various ways. The following table shows a selection of the server-side components. You see these components in action later in this chapter.

| CONTROL | DESCRIPTION |
| :--- | :--- |
| ScriptManager | This control is central to ASP.NET AJAX functionality and is required on every page that uses partial-page postbacks. Its main purpose is to manage client-side references to the AJAX Library JavaScript files, which are served from the ASP.NET AJAX assembly. The AJAX Library is used extensively by the AJAX Extensions server controls, which all generate their own client-side code. This control is also responsible for the configuration of Web services that you intend to access from client-side code. By supplying Web service information to the ScriptManager control, you can generate client-side and server-side classes to manage asynchronous communication with Web services transparently. You can also use the ScriptManager control to maintain references to your own JavaScript files. |
| UpdatePanel | The UpdatePanel control is an extremely useful one and is perhaps the ASP.NET AJAX control that you will use most often. This control acts like a standard ASP.NET placeholder and can contain any other controls. More important, it also marks a section of a page as a region that can be updated independently of the rest of the page, in a partial-page postback. Any controls contained by an UpdatePanel control that cause a postback (a Button control, for example) will not cause full-page postbacks. Instead, they initiate partial-page postbacks that will update only the contents of the UpdatePanel. In many situations, this control is all you need to implement Ajax functionality. For example, you can place a GridView control in an UpdatePanel control, and any pagination, sorting, and other postback functionality of the control will take place in a partial-page postback. |
| UpdateProgress | This control enables you to provide feedback to users when a partial page postback is in progress. You can supply a template for this control that will be displayed when an UpdatePanel is updating. For example, you could use a floating <div> control to display a message such as "Updating..." so that the user is aware that the application is busy. Note that partial-page postbacks do not interfere with the rest of a web page, which will remain responsive. |
| Timer | The ASP.NET AJAX Timer control is a useful way to cause an UpdatePanel control to update periodically. You can configure this control to trigger postbacks at regular intervals. If this control is contained in an UpdatePanel control, then the UpdatePanel will be updated every time the Timer control is triggered. This control also has an associated event so that you can carry out periodic server-side processing. |
| AsyncPostBackTrigger | You can use this control to trigger UpdatePanel updates from controls that aren't contained in the UpdatePanel. For example, you can enable a drop-down list elsewhere on a web page to cause an UpdatePanel containing a GridView control to update. |

The AJAX Extensions also include the ExtenderControl abstract base class for extending existing ASP.NET server controls. This is used, for example, by various classes in the ASP.NET AJAX Control Toolkit, as you will see shortly.

## AJAX Library

The AJAX Library consists of JavaScript files that are used by client-side code in ASP.NET AJAX-enabled web applications. There is a lot of functionality included in these JavaScript files, some of which is general code that enhances the JavaScript language and some which is specific to AJAX functionality. The AJAX Library contains layers of functionality that are built on top of each other, as shown in the following table.

| LAYER | DESCRIPTION |
|---|---|
| Browser compatibility | The lowest-level code in the AJAX Library consists of code that maps various JavaScript functionality according to the client web browser. This is necessary because there are differences in the implementation of JavaScript in different browsers. By providing this layer, JavaScript code in other layers does not have to worry about browser compatibility, and you can write browser-neutral code that will work in all client environments. |
| Core services | This layer contains the enhancements to the JavaScript language, in particular OOP functionality. By using the code in this layer you can define namespaces, classes, interfaces, and enumerations using JavaScript script files. This is of particular interest to C# developers, because it makes writing JavaScript code much more like writing .NET code (by using C# and encouraging reusability). |
| Base class library | The client base class library (BCL) includes many JavaScript classes that provide low-level functionality to classes further down the AJAX Library hierarchy. Most of these classes are not intended to be used directly. |
| Networking | Classes in the networking layer enable client-side code to call server-side code asynchronously. This layer includes the basic framework for making a call to a URL and responding to the result in a callback function. For the most part, this is also functionality that you will not use directly; instead, you will use classes that wrap this functionality. This layer also contains classes for JSON serialization and deserialization. You will find most of the networking classes on the client-side Sys.net namespace. |
| User interface | This layer contains classes that abstract user interface elements such as HTML elements and DOM events. You can use the properties and methods of this layer to write browser-neutral JavaScript code to manipulate web pages from the client. User interface classes are contained in the Sys.UI namespace. |
| Controls | The final layer of the AJAX Library contains the highest-level code, which provides Ajax behaviors and server control functionality. This includes dynamically generated code that you can use, for example, to call Web services from client-side JavaScript code. |

You can use the AJAX Library to extend and customize the behavior of ASP.NET AJAX-enabled web applications, but it is important to note that you don't have to. You can go a long way without using any additional JavaScript in your applications — it becomes a requirement only when you require more advanced functionality. If you do write additional client-side code, however, you will find that it is much easier with the functionality that the AJAX Library offers.

## ASP.NET AJAX Control Toolkit

The AJAX Control Toolkit is a collection of additional server controls, including extender controls, that have been written by the ASP.NET AJAX community. Extender controls are controls that enable you to add functionality to an existing ASP.NET server control, typically by associating a client-side behavior with it. For example, one of the extenders in the AJAX Control Toolkit extends the TextBox control by placing “watermark” text in the TextBox, which appears when the user hasn’t yet added any content to the text box. This extender control is implemented in a server control called TextBoxWatermark.

You can use the AJAX Control Toolkit to add quite a lot more functionality to your sites, beyond what is in the core download. These controls are also interesting simply to browse and will probably give you plenty of ideas about enhancing your web applications. However, because the AJAX Control Toolkit is separate from the core download, you should not expect the same level of support for these controls.

## ASP.NET AJAX Web Site Example

Now that you have seen the component parts of ASP.NET AJAX, it is time to start looking at how to use them to enhance your web sites. In this section, you see how web applications that use ASP.NET AJAX work, and how to use the various aspects of functionality that ASP.NET AJAX includes. You start by examining a simple application, and then add functionality in subsequent sections.

The ASP.NET Web Site template includes all the ASP.NET AJAX core functionality. You can also use the AJAX Control Toolkit Web Site template (after it is installed) to include controls from the AJAX Control Toolkit. For the purposes of this example, you can create a new web site that uses the empty web site template in the C:\ProSharp\Chapter41 directory, called C5AjaxWebSite1.

Add a web form called Default.aspx and modify its code as follows:

```
<%@ Page Language="C#" AutoEventWireup="true" CodeFile="Default.aspx.cs" Inherits="_Default" %>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title>Untitled ASP.NET AJAX Sample</title>
</head>
<body>
    <form id="form1" runat="server">
        <asp:ScriptManager ID="ScriptManager1" runat="server" />
        <div>
            <h1>Pro C# ASP.NET AJAX Sample</h1>
            <p>This sample provides a list of primes up to a maximum value.</p>
            <asp:TextBox ID="MaxValueTextBox" runat="server" />
            <asp:TextBox runat="server" ID="MaxValue" Text="2500" />
            <br />
            <asp:UpdatePanel runat="server" ID="ResultPanel">
                <ContentTemplate>
                    <asp:Button runat="server" ID="GoButton" Text="Calculate " />
                    <br />
```
