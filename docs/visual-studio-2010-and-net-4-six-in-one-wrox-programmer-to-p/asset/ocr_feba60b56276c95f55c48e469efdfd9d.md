![](bbox=[0.103, 0.106, 0.137, 0.153])

# LISTING 18-21: Publisher.ascx

```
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
```

Code file [Publisher.ascx] available for download at Wrox.com

This user control uses the DropDownList helper method. It passes an instance of SelectList initialized with a collection of objects to be shown in the lists. The two "name" literals passed to the SelectList constructor signal that both the identifier of a list item and its displayed content is the value of the name property.

You must tell the template generator that these custom templates should be used when generating the Edit view for the BookController class. It is very easy; you simply add UIHint attributes to the BookMetadata class. You can also add several DisplayName properties to change the label of the properties.

Listing 18-22 shows how to change the BookMetadata class.

![](bbox=[0.103, 0.583, 0.137, 0.633])

# LISTING 18-22: BookMetadata.cs (extract)

```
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
```