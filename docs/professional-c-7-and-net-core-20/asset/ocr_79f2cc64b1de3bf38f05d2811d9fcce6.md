```
<h2>@ViewBag.Title</h2>
@Html.DisplayForModel()
```

If a single style should have different presentations in the same view, you can use other names for the template file. Then you can use the attribute UIHint to specify the template name, or you can specify the template with the template parameter of the helper method.

# GETTING TO KNOW TAG HELPERS

ASP.NET Core MVC offers a new technology that can be used instead of HTML Helpers: Tag Helpers. With Tag Helpers you don’t write C# code mixed with HTML; instead you use HTML attributes and elements that are resolved on the server. Nowadays many JavaScript libraries extend HTML with their own attributes (such as Angular), so it’s very convenient to be able to do use custom HTML attributes with server-side technology. Many of the ASP.NET Core MVC Tag Helpers have the prefix asp-, so you can easily see what’s resolved on the server. These attributes are not sent to the client but instead are resolved on the server to generate HTML code.

# Activating Tag Helpers

To use the ASP.NET Core MVC Tag Helpers, you need to activate the tags by calling addTagHelper. The first parameter defines the types to use (* opens all Tag Helpers of the assembly); the second parameter defines the assembly of the Tag Helpers. With removeTagHelper, the Tag Helpers are deactivated again. Deactivating Tag Helpers might be important—for example, to not get into naming conflicts with scripting libraries. You’re most likely not getting into a conflict using the built-in Tag Helpers with the asp- prefix, but conflicts can easily happen with other Tag Helpers that can have the same names as other Tag Helpers or HTML attributes used with scripting libraries.

To have the Tag Helpers available with all views, add the addTagHelper statement to the shared file _ViewImports.cshtml (code file MVCsSampleApp/Views/_ViewImports.cshtml):

```
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

# Using Anchor Tag Helpers

Let’s start with Tag Helpers that extend the anchor a element. The sample controller for the Tag Helpers is TagHelpersController. The Index action method returns a view for showing the anchor Tag Helpers (code file MVCsSampleApp/Controllers/TagHelpersController.cs):

```
public class TagHelpersController : Controller
{
    public IActionResult Index() => View();
    //...
}
```

The anchor Tag Helper defines the asp-controller and asp-action attributes. With these, the controller and action methods are used to build up the URL for the anchor element. With the second and third examples, the controller is not needed because it’s the same controller the view is coming from (code file MVCsSampleApp/Views/TagHelpers/Index.cshtml):

```
<a asp-controller="Home" asp-action="Index">Home</a>
<br />
<a asp-action="LabelHelper">Label Tag Helper</a>
<br />
<a asp-action="InputTypeHelper">Input Type Tag Helper</a>
```

The following snippet shows the resulting HTML code. The asp-controller and asp-action attributes generate a href attribute for the a element. With the first sample to access the Index action method in the