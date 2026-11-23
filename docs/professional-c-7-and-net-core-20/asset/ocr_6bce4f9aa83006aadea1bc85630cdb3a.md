a property with this name and accesses the property accessor to return the value of the property (code file MVCsampleApp/Views/HTMLHelpers/HelperWithMenu.cshtml):
@model MVCsampleApp.Models.Menu
@{
    ViewBag.Title = "HelperWithMenu";
}
<h2>Helper with Menu</h2>
@Html.DisplayName("Text:")
@Html.DisplayName("Text")
<br />
@Html.DisplayName("Category:")
@Html.Display("Category")

With the resulting HTML code, you can see this as output from calling the DisplayName and Display methods:

+   Text:
+   Schweinsbraten mit Knödel und Sauerkraut
+   Category:
+   /
+   Main:

> **NOTE** Helper methods also offer strongly typed variants to access members of the model. See the “Using Strongly Typed Helpers” section for more information.

# Defining HTML Attributes

Most HTML Helper methods have overloads in which you can pass any HTML attributes. For example, the following TextBox method creates an input element of type text. The first parameter defines the name; the second parameter defines the value that is set with the text box. The third parameter of the TextBox method is of type object that enables passing an anonymous type where every property is changed to an attribute of the HTML element. Here, the result of the input element has the required attribute set to required, the maxlength attribute to 15, and the class attribute to CSSDemo. Because class is a C# keyword, it cannot be directly set as a property. Instead it is prefixed with @ to generate the class attribute for CSS styling:

```
@Html.TextBox("text1", "input text here", new { required="required", maxlength=15, sclass="CSSDemo" });
```

The resulting HTML output is shown here:

```
<input name="text1" class="CSSDemo" id="text1" maxlength="15" required="required" type="text" value="Input text here" />
```

# Creating Lists

For displaying lists, helper methods such as DropDownList and ListBox exist. These methods create the HTML select element.

Within the controller, first a dictionary is created that contains keys and values. The dictionary is then converted to a list of SelectListItem with the custom extension method ToSelectListItems. The DropDownList and ListBox methods make use of SelectListItem collections (code file MVCsampleApp/Controllers/HTMLHelpersController.cs):

```
public IActionResult HelperList()
{
    var care = new Dictionary<int, string>();
```