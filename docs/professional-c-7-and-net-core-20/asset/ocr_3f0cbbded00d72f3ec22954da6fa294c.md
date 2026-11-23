JavaScript enables accessing the document object model (DOM) from the HTML page, which makes it possible to change elements dynamically on the client.

ECMAScript is the standard that defines the current and upcoming features of the JavaScript language. Because other companies are not allowed to use the term Java with their language implementations, the standard has the name ECMAScript. Microsoft's implementation of JavaScript had the name JScript. Check http://tc39.github.io/ecma262/ for the current state and future changes of the JavaScript language.

Even though most browsers don't support the newest ECMAScript version, you can still write ECMAScript 2018 code. Instead of writing JavaScript code, you can use TypeScript code. The TypeScript syntax is based on ECMAScript, but it has some enhancements, such as strongly typed code and annotations. You'll find many similarities between C# and TypeScript. Because the TypeScript compiler compiles to JavaScript, TypeScript can be used in every place where JavaScript is needed. For more information on TypeScript, check http://www.typescriptlang.org.

# Scripting Libraries

Besides the JavaScript programming language, you also need scripting libraries to make life easier. Scripting libraries can be used with the server-side functionality of ASP.NET Core.

+   ▶ jQuery (http://www.jquery.org) is a library that abstracts browser differences when accessing DOM elements and reacting to events. A few years ago, this library was used with nearly every website. Nowadays, more options are available, and you can't expect to have jQuery available everywhere.
+   ▶ Angular (https://angular.io) is a library from Google based on the MVC pattern for simplifying development and testing with single-page web applications. (Unlike ASP.NET MVC, Angular offers the MVC pattern with client-side code.)
+   ▶ React (https://reactjs.org) is a library from Facebook that offers functionality to easily update user interfaces as data changes in the background.

ASP.NET Core 2.0 templates for Visual Studio include templates for Angular and React. Visual Studio 2017 supports IntelliSense and debugging JavaScript code.

> NOTE Styling web applications and writing JavaScript code is not covered in this book. You can read more about HTML and styles in HTML and CSS: Design and Build Websites by John Duckett (John Wiley & Sons, 2011); and get up to speed with Beginning JavaScript, Fifth Edition by Jeremy McPeak (Wrox, 2015).

# ASP.NET WEB PROJECT

Start by creating an empty ASP.NET Core 2.0 web application. The first application is a simple host that does nothing more than answer requests. You start with a new ASP.NET Core web application and select the Empty template (see Figure 30-1). However, for the first sample, empty is not empty enough. Delete the file Startup.cs and the directory wwwroot from the template.

The Main method is simplified to invoke the Start method of the WebHost class. This method has a parameter of RequestDelegate. RequestDelegate is a delegate that receives an HttpContext as parameter and returns a Task. The HttpContext can be used to read the request from the client and send a return. With the sample code, a response containing an HTML string is returned (code file SimpleHost/Program.cs):

```
using Microsoft.AspNetCore;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;

namespace SimpleHost
{
```