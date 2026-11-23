```
[DisplayName("Order Date")]
[DataType(DataType.Date)]
public DateTime OrderDate { get; set; }

[DisplayName("Order Items")]
public EntityCollection<OrderItem> OrderItems { get; set; }
}
```

DataType is an enumeration that defines Duration, EmailAddress, PhoneNumber, PostalCode, Url, and many other definitions to allow for different template selections.

Running the application again, the title and order date changes, as shown in Figure 42-7.

![](bbox=[0.15, 0.29, 0.8, 0.55])

FIGURE 42-7

If a format of the date should be represented differently, for example, with a long date format, it's easy to create a custom field template. Although a template for the Date type (as defined by the DataType attribute) doesn't exist with the project as it was created, it's easy to do this just by naming the file Date.ascx within the FieldTemplates folder.

The following code snippet (code file Date.ascx) just contains a Literal control:

```
<%@ Control Language="C#" AutoEventWireup="true" CodeBehind="Date.ascx.cs"
    Inherits="DynamicDataSample.DynamicData.FieldTemplates.DateField" %>
<asp:Literal runat="server" ID="Literal1" Text="<%# FieldValueString %>" />
```

With the code-behind (code file Date.ascx.cs) the FieldValueString property is overridden to return a long date format string:

```
using System;
using System.Web.DynamicData;
using System.Web.UI;

namespace DynamicDataSample.DynamicData.FieldTemplates
{
    public partial class DateField : FieldTemplateUserControl
    {
        public override string FieldValueString
        {
            get
```