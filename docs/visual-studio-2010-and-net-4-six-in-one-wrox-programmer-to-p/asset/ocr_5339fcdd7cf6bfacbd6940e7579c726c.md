# TABLE 18-3 (continued)

| LOCATION | DESCRIPTION |
|---|---|
| /Views/Controller/DisplayTemplates | This folder holds controller-specific templates used by the display helpers. The Controller tag in the path is the name of the controller the templates belong to. |
| /Views/Controller/EditorTemplates | This folder contains the controller-specific templates used by the editor helpers. |

To demonstrate how easy UI customization is with templates, let's change AcmeLibrary. You have probably noticed that sometimes the title information and author names do not fit into the textbox displayed in the Edit view. You can change the rendering of these textboxes, and this could be useful for other controllers as well.

Create a new folder under Views/Shared and name it EditorTemplates. This is the location to place the editor templates shared among views. Add a new MVC 2 View User Control item into this folder (with the Add ➤ New Item command in the context menu), and name it LongerText.ascx. Type the very short source code shown in Listing 18-20 into this file.

# LISTING 18-20: LongerText.ascx

```
<%@ Control Language="C#" Inherits="System.Web.Mvc.ViewUserControl<string>" %>
<%= Html.TextBox(String.Empty, Model, new { style="width: 240pt" }) %>
```

Code file [LongerText.cs] available for download at Wrox.com

The user control is derived from the ViewUserControl<> class of the System.Web.Mvc namespace, and it is a strongly typed view using string as the type parameter of the class indicates. Here the TextBox helper method is used to render the HTML output. The second parameter, model, is the object representing the property used as the model for this user control. Now, the first parameter is an empty string, signaling that the Model directly holds the information to show. But you could use a non-empty string here to name a specific property to be used by the control. The third parameter is an anonymous object instance that instructs the Html.TextBox method to render the input control with the specified style attribute that is used to set the width of the textbox.

Create an EditorTemplates folder under Views/Book to create a template for displaying the Publisher field as a drop-down list. Any templates in this folder can be used only by the BookController class. Add a new MVC 2 View User Control into this folder with the name Publisher.ascx, and copy the code shown in Listing 18-21 into this file.