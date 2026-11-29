
it does not provide enough control over rendering. The UIHintAttribute allows specifying the template or user control to display a data field (model property).

Later in this chapter, you will see an example of using this attribute.

## DisplayAttribute

This is a general-purpose attribute that lets you specify localizable strings for types and members of entities used in models. DisplayAttribute has a single default constructor, and several properties. These properties are summarized in Table 18-2.

### TABLE 18-2: DisplayAttribute Properties

| PROPERTY | DESCRIPTION |
| :--- | :--- |
| AutoGenerateField | Sets a value that indicates whether the UI should be generated automatically in order to display this field. |
| AutoGenerateFilter | Sets a value that indicates whether a filtering UI is automatically displayed for this field. |
| Description | Sets a value that is used to display a description in the UI. This property is typically used as a tooltip or description UI element that is bound to the member using this attribute. |
| GroupName | Sets a value that is used to group fields in the UI. |
| Name | Sets a value that is used for display in the UI. The name is typically used as the field label for a UI element that is bound to the property that is annotated with this attribute. |
| Order | Sets the order weight of the column. Columns are sorted in increasing order based on the order value. Columns without this attribute have an order value of 0. Negative values are valid and can be used to position a column before all non-negative columns. If an order is not specified, presentation layers should not consider using the value 10,000. This value lets explicitly ordered fields be displayed before and after the fields that do not have a specified order. |
| Prompt | Sets a value that will be used to set the watermark for prompts in the UI. |
| ResourceType | Gets or sets the type that contains the resources for the ShortName, Name, Prompt, and Description properties. If this value is null, the ShortName, Name, Prompt, and Description properties are assumed to be literal, non-localized strings. If this value is not null, the string properties are assumed to be the names of public static properties that return the actual string value. |
| ShortName | Gets or sets a value that is used for the grid column label. |

Although all properties in Table 18-2 have getter and setter accessors, do not use the properties to access values behind them. Instead, use the appropriate Get method suffixed with the property name. For example, you can access the value of the Description property with the GetDescription method. The only exceptions are ResourceType and ShortName, where you can use both accessors.

## HiddenInputAttribute

By adding this attribute to a property, you can tell the default template rendering helper to render the property in edit mode as an <input> HTML tag with hidden type. Or, if you set its DisplayValue property to false, it will not render anything in display mode.

## DisplayNameAttribute

This attribute is not a data annotation. It is a member of the System.ComponentModel namespace and it is used by .NET UI frameworks since .NET 2.0. MVC also utilizes this attribute during rendering the views. You can define labels of properties with it. For example, you can change the default “Author” label with the following code snippet:

```
public class BookMetadata
{
    // ...
    [DisplayName("Author(s) name:")]
    public string Author { get; set; }
    // ...
}
```

## Custom Templates

The Add View command you used to generate view classes uses default templates that are very useful for creating a simple application. However, you, your company, or your customer probably have different conventions for creating a website, including design, layout, behavior, and many other things. You can write your own templates to customize the exact rendering of all your data types. Handling them is very easy, because these templates are partial views stored within your project.

Table 18-3 summarizes the locations where your templates can be stored.

### TABLE 18-3

| LOCATION | DESCRIPTION |
|---|---|
| /Views/Shared/DisplayTemplates | This folder holds all the shared templates used by the display helpers. Shared templates can be used by any controller defined in your MVC 2 project. |
| /Views/Shared/EditorTemplates | This folder contains the shared templates used by the editor helpers. |
| /Views/Controller/DisplayTemplates | This folder holds controller-specific templates used by the display helpers. The Controller tag in the path is the name of the controller the templates belong to. |
| /Views/Controller/EditorTemplates | This folder contains the controller-specific templates used by the editor helpers. |

To demonstrate how easy UI customization is with templates, let's change AcmeLibrary. You have probably noticed that sometimes the title information and author names do not fit into the textbox displayed in the Edit view. You can change the rendering of these textboxes, and this could be useful for other controllers as well.

Create a new folder under Views/Shared and name it EditorTemplates. This is the location to place the editor templates shared among views. Add a new MVC 2 View User Control item into this folder (with the Add > New Item command in the context menu), and name it LongerText.ascx. Type the very short source code shown in Listing 18-20 into this file.

### LISTING 18-20: LongerText.ascx

```
<%@ Control Language="C#" Inherits="System.Web.Mvc.ViewUserControl<string>" %>
<%= Html.TextBox(String.Empty, Model, new { style="width: 240pt" }) %>
```

Code file [LongerText.cs] available for download at Wrox.com

The user control is derived from the ViewUserControl<> class of the System.Web.Mvc namespace, and it is a strongly typed view using string as the type parameter of the class indicates. Here the TextBox helper method is used to render the HTML output. The second parameter, model, is the object representing the property used as the model for this user control. Now, the first parameter is an empty string, signaling that the Model directly holds the information to show. But you could use a non-empty string here to name a specific property to be used by the control. The third parameter is an anonymous object instance that instructs the Html.TextBox method to render the input control with the specified style attribute that is used to set the width of the textbox.

Create an EditorTemplates folder under Views/Book to create a template for displaying the Publisher field as a drop-down list. Any templates in this folder can be used only by the BookController class. Add a new MVC 2 View User Control into this folder with the name Publisher.ascx, and copy the code shown in Listing 18-21 into this file.

![](img/82380937858cf194794c233587bd3c1e_854_0.png)

### LISTING 18-21: Publisher.ascx

```asp
<%@ Control Language="C#" Inherits="System.Web.Mvc.ViewUserControl<string>" %>
<%= Html.DropDownList("", new SelectList(new []
{
    new {name="Self-Published"},
    new {name="Wrox"},
    new {name="Wiley"},
    new {name="unknown"}
}, "name", "name",
    Model),
    "Select a publisher") %>
```

Code file [Publisher.ascx] available for download at Wrox.com

This user control uses the DropDownList helper method. It passes an instance of SelectList initialized with a collection of objects to be shown in the lists. The two "name" literals passed to the SelectList constructor signal that both the identifier of a list item and its displayed content is the value of the name property.

You must tell the template generator that these custom templates should be used when generating the Edit view for the BookController class. It is very easy; you simply add UIHint attributes to the BookMetadata class. You can also add several DisplayName properties to change the label of the properties.

![](img/82380937858cf194794c233587bd3c1e_854_1.png)

### LISTING 18-22: BookMetadata.cs (extract)

```csharp
public class BookMetadata
{
    [HiddenInput(DisplayValue = false)]
    public int Id { get; set; }

    [Required(ErrorMessage = "Please provide the author(s) name")]
    [DisplayName("Author(s) name")]
    [UIHint("LongerText")]
    public string Author { get; set; }

    [Required(ErrorMessage = "Please provide a title")]
    [DisplayName("Title of the book")]
    [UIHint("LongerText")]
    public string Title { get; set; }

    [RegularExpression(@"^[0-9]{13}$",
    ErrorMessage = "ISBN must be exactly 13 digits")]
    [DisplayName("ISBN-13:")]
    public string ISBN { get; set; }
}
```
