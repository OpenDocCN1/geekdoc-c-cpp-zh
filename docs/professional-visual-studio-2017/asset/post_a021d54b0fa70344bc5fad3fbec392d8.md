
![](img/4b094f2fedf2a850ca45ab75a3c83389_266_0.png)

## FIGURE 7-13

## Parameter Information

As you create the call to a function, IntelliSense displays the parameter information as you type. The problem is that parameter information is shown only if you are actually modifying the function call. Therefore, you can see this helpful tooltip as you create or change the function call but not if you are just viewing the code. The result is that programmers sometimes inadvertently introduce changes into their code because they intentionally modify function calls so that they can view the parameter information associated with the calls. And these changes, while functionally meaningless, can cause conflicts to be detected by your source control.
Visual Studio 2017 eliminates that potential problem by providing an easily accessible command to display the information without modifying the code. The keyboard shortcut Ctrl+Shift+Space displays the information about the function call, as displayed in Figure 7-14. You can also access this information through the Edit > IntelliSense > Parameter Info menu command.

```
c.PrintGreeting("Mike");
void Customer.PrintGreeting(string customerName, [string format = "Hello {0}"])
```

## FIGURE 7-14

In Figure 7-14 the PrintGreeting method takes two parameters. The second parameter is optional and displays in square brackets with an assignment showing its default value if you don’t provide one. VB programmers will be familiar with this syntax, and it has been included in C# ever since version 4.0.

## Quick Info

In a similar vein, sometimes you want to see the information about an object or interface without modifying the code. The Ctrl+K, Ctrl+I keyboard shortcut or hovering over the object name with the mouse displays a brief tooltip explaining what the object is and how it was declared (see Figure 7-15).

![](img/4b094f2fedf2a850ca45ab75a3c83389_267_0.png)

## FIGURE 7-15

You can also display this tooltip through the Edit > IntelliSense > Quick Info menu command.

## JavaScript IntelliSense

If you build web applications, you can work in JavaScript to provide a richer client-side experience for your users. Unlike C# and Visual Basic, which are compiled languages, JavaScript is an interpreted language, which means that traditionally the syntax of a JavaScript program has not been verified until it is loaded into the browser. Although this can give you a lot of flexibility at run time, it requires discipline, skill, and a heavy emphasis on testing to avoid a large number of common mistakes.

In addition to this, while developing JavaScript components for use in a browser, you must keep track of a number of disparate elements. This can include the JavaScript language features, HTML DOM elements, and handwritten and third-party libraries. Luckily Visual Studio 2017 provides a full IntelliSense experience for JavaScript, which can help you to keep track of all these elements and warn you of syntax errors.

As you type JavaScript into the code editor window, Visual Studio lists keywords, functions, parameters, variables, objects, and properties just as if you were using C# or Visual Basic. This works for built-in JavaScript functions and objects as well as those you define in your own custom scripts and those found in third-party libraries. Visual Studio can also detect and highlight syntax errors in your JavaScript code.

> NOTE
> The keyboard shortcuts for each Visual Studio 2017 install depend on the settings selected (that is, Visual Basic Developer, Visual C# Developer, and so on). All the shortcut keys in this chapter are based on using the General Developer Profile setting.

> NOTE
> Since Internet Explorer 3.0, Microsoft has maintained its own dialect of JavaScript called JScript. Technically, the JavaScript tools in Visual Studio 2017 are designed to work with JScript, so you sometimes see menu options and window titles containing this name. In practice, the differences between the two languages are so minor that the tools work equally well with either one.

### The JavaScript IntelliSense Context

To prevent you from accidentally referring to JavaScript elements that are not available, Visual Studio 2017 builds up an IntelliSense context based on the location of the JavaScript block that you edit. The context is made up of the following items:

- The current script block: This includes inline script blocks for .aspx, .ascx, .master, .html, and .htm files.
- Any script file imported into the current page via a <script /> element or a ScriptManager control. In this case the imported script file must have the .js extension.
- Any script files that are referenced with a references directive (see the section “Referencing Another JavaScript File”).
- Any references made to XML Web Services.
- The items in the Microsoft AJAX Library (if you work in an AJAX-enabled ASP.NET web application).

### Referencing Another JavaScript File

Sometimes one JavaScript file builds upon the base functionality of another. When this happens they are usually referenced together by any page using them but have no direct reference explicitly defined. Because there is no explicit reference, Visual Studio 2017 cannot add the file with the base functionality to the JavaScript IntelliSense context, and you won’t get full IntelliSense support. The exception to this is when you create JavaScript-based Windows Store applications where all the references are traversed to provide full IntelliSense context.

> NOTE
> Visual Studio keeps track of files in the context and updates JavaScript IntelliSense whenever one of them changes. Sometimes this update may be pending and the JavaScript IntelliSense data will be out of date. You can force Visual Studio to update the JavaScript IntelliSense data by selecting Edit > IntelliSense > Update JScript IntelliSense.

To allow Visual Studio to discover the base file and add it to the context, you can provide a reference to it by using a references directive. A references directive is a special kind of comment that provides information about the location of another file. You can use references directives to make a reference to any of the following:

- Other JavaScript files: This includes .js files and JavaScript embedded in assemblies. It does not include absolute paths, so the file you reference must be a part of the current project.
- Web Service (.asmx) files: These also must be a part of the current project, and Web Service files in Web Application projects are not supported.
- Pages containing JavaScript: One page may be referred to in this way. If any page is referenced, no other references can be made.

Following are some examples of references directives. These must appear before any other code in your JavaScript file.

## JavaScript

```
// JavaScript file in current folder
/// <reference path="Toolbox.js"/>

// JavaScript file in parent folder
/// <reference path="../Toolbox.js"/>

// JavaScript file in a path relative to the root folder of the site
/// <reference path="~/Scripts/Toolbox.js"/>

// JavaScript file embedded in Assembly
/// <reference name="Ajax.js" path="System.Web.Extensions,..." />

// Web Service file
/// <reference path="MyService.asmx"/>

// Standard Page
/// <reference path="Default.aspx" />
```

> NOTE
> A few restrictions exist on how far references directives will work.

First, references directives that refer to a path outside of the current project are ignored. Second, references directives are not recursively evaluated, so only those in the file currently being edited are used to help build the context. References directives inside other files in the context are not used.

## XAML IntelliSense

Since the introduction of XAML, there has been support for IntelliSense in the editor window. Structurally, XAML is well-formed XML and, as such, the same capabilities exist for a XAML file as for any XML file in which Visual Studio is aware of the schema. As a result, it was fairly easy for developers to enter XAML by hand. The different elements were readily available, as were the attributes associated with each element.

Where XAML IntelliSense had issues was in the area of data binding. The data binding syntax that XAML provides is quite rich, but IntelliSense was never able to provide the hints that developers had come to expect. The reason is not hard to fathom — the data context on which data binding depends is a runtime value. And because editing is not a runtime value, it is hard to determine the properties that are exposed on the data context.

In Visual Studio 2017, IntelliSense for data binding is available, with some caveats. The requirement is that the data context for the XAML document must be defined from within the document. If you set the data context from outside the XAML document, which is a common practice if you are using a Model-View-ViewModel (MVVM) pattern, then you need to set the design-time data context within the document. This has no effect on the runtime functionality of your XAML page, yet still allows IntelliSense to get the necessary information.

Another issue is how IntelliSense handles data binding in resources, such as data templates. These data templates can be defined in an external resource dictionary, which makes it impossible for IntelliSense to determine what the active data context is. To address this, you can set the design-time data context for the template in the external resource dictionary directly. Alternatively, after the design-
