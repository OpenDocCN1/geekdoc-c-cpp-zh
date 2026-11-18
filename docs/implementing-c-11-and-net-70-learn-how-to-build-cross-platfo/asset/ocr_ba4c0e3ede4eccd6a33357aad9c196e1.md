If you do not have any of the preceding listed dependencies installed already, refer to the setup instruction provided in Chapter 1: Getting Familiar with .NET 7 Application Structure, which also provides a recap of C# fundamentals.

# ## Introducing Blazor

Blazor comes in two flavors—Blazor WebAssembly and Blazor Server. Each has its own distinct project template and compiles differently. While Blazor Server is nothing more than a server-hosted ASP.NET Core Web application with some additional libraries, Blazor WebAssembly compiles into an executable that is hosted entirely in a browser.

But, despite the differences in the application structure, both flavors of Blazor share exactly the same syntax in its modules, which are referred as Razor Components. These are not to be confused with Razor Pages. Both are used to generate HTML that gets then rendered in the browser. But while Razor Pages have `.cshtml` file extension, the extension of Razor Components is `.razor`. Also, even though both types of modules work with Razor syntax, there are some keywords that only work in Razor Components and do not work in Razor Pages. The reverse is also true for some other keywords. For example, the `@code` keyword is only applicable to Razor Components, whereas the `@model` keyword is only applicable to Razor Pages.

Razor Components refer to other Razor Components in a similar manner as how HTML elements are referenced. There are opening and closing tags, and you can put some further content inside the elements like you can do with HTML and XML. You can also use properties of elements in a similar manner to HTML attributes. But the naming conventions are different. If you would normally use lowercase letters to write HTML elements, Razor Components use PascalCase, that is, every word starting with a capital letter while all other letters remain the same. For example, if there was a Razor Component called `Counter` and it had a property called `IncrementBy`, then it would be referenced inside other Razor Components as follows:
`<Counter IncrementBy="5" />`

Let us now have a look at some examples of Razor components to see how they are structured.

# ## Razor component example

When you create a new application project from either Blazor WebAssembly or Blazor Server template, it will have some Razor components already present as examples. Both projects will have `Counter.razor` file inside the `Pages` folder, which will have the following content: