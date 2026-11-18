# @onclick

Next, we have a button with the @onclick event handler. As before, we can tell that this is a Razor event handler because it starts with the @ symbol. This event handler refers to the IncrementCount method inside the @code directive. When this button is clicked, the method is triggered.

# @code

Finally, we have the @code directive, which represents the C# code that we can trigger from our markup. If we had any members with public access modifier and [Parameter] attribute, then we could access those members from other Razor components. However, we can also access this code from our normal C# code. Each Razor component is represented as a class that inherits from ComponentBase from Microsoft.AspNetCore.Components namespace. The class will have the same name as the file. Inside this file, since the file is called Counter.razor, the class will be accessible as Counter. Inside other Razor components, you can reference it as <Counter />.

A Razor Component does not represent the entire page. Just like Razor Pages and MVC views, it is wrapped in a shared layout. It is the layout that has all the remaining page elements, such as HTML headers and navigation menu. However, the format of the layout is different depending on whether you are using Blazor WebAssembly or Blazor Server project template. We will go over both variants later in the chapter. For now, let us go through all keywords that are used in Razor components.

# Razor keywords in Razor components

We already covered @page, @onclick, and @code directives. We also had a look at how a single @character can reference something inside plain C# code. So let us have a look at some other keywords you can use inside Razor components.

# @using

In the context of Razor components, this keyword is used for inserting namespaces into the @code block in the same manner as using keyword is used for inserting namespace references into C# classes. The statements with this directive go just under the @page directive. Here is an example of such a statement:

```
@using HostedBlazorWasnDemo.Client.Models;
```

# @implements

This directive is used if you want your Razor component to implement an interface. For example, you will use this directive as follows if you want to implement an