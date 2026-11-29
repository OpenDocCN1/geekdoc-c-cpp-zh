2. Open the class file for the page (Boolean.ascx.cs) and replace the following two lines that add the Yes and No elements to the DropDownList control, DropDownList1, in the Page_Init method, with the boldfaced ones shown in Listing 17-7:

```
DropDownList1.Items.Add(new ListItem("Yes", Boolean.TrueString));
DropDownList1.Items.Add(new ListItem("No", Boolean.FalseString));
```

# LISTING 17-6: A Customized Filter Template, Boolean.ascx

```
<%@ Control Language="C#" CodeFile="Boolean.ascx.cs" Inherits="BooleanFilter" %>
<asp:Label ID="Label1" runat="server" Text=" (yes/no/all filter) " >< /asp:Label>
<asp:DropDownList runat="server" ID="DropDownList1" AutoPostBack ="True" CssClass="DDFilter"
OnSelectedIndexChanged="DropDownList1_SelectedIndexChanged">
</asp:DropDownList>
```

Code file [RetroGamesWeb2/DynamicData/Filters/Boolean.ascx] available for download at Wrox.com

# LISTING 17-7: The New Code for the Page_Init Method in the Customized Filter Template, Boolean.ascx.cs

```
protected void Page_Init(object sender, EventArgs e) {
 if (!Column.ColumnType.Equals(typeof(bool))) {
 throw new InvalidOperationException(String.Format("A boolean filter was loaded for column '{0}'. But the column has an incompatible type '{1}'.", Column.Name,
 Column.ColumnType));
 }

 if (!Page.IsPostBack) {
 DropDownList1.Items.Add(new ListItem("All", String.Empty));
 if (!Column.Required) {
 DropDownList1.Items.Add(new ListItem("Not Set)", NullValueString));
 }
 DropDownList1.Items.Add(new ListItem("Yes", Boolean.TrueString));
 DropDownList1.Items.Add(new ListItem("No", Boolean.FalseString));
 // Set the initial value if there is one
 string initialValue = DefaultValue;
 if (!String.IsNullOrEmpty(initialValue)) {
 DropDownList1.SelectedValue = initialValue;
 }
 }
}
```

Code file [RetroGamesWeb2/DynamicData/Filters/Boolean.ascx] available for download at Wrox.com