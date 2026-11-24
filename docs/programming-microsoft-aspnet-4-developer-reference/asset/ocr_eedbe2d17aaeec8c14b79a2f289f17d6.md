The following user control displays a grid with all the customers in a given country/region. The country/region is specified by the user control's Country property.

```
<%@ Control Language="C#" CodeFile="CustomersGrid.ascx.cs"
Inherits="CustomersGridByCtl" %>
<%@ OutputCache Duration="30" VaryByControl="Country" %>
<h3><% = DateTime.Now.ToString() %></h3>
<asp:ObjectDataSource ID="ObjectDataSource1" runat="server"
TypeName="Core35.DAL.Customers"
SelectMethod="LoadByCountry">
<asp:ObjectDataSource>
<asp:GridView ID="GridView1" runat="server" AutoGenerateColumns="False">
<Columns>
<asp:BoundField DataField="ID" HeaderText="ID" />
<asp:BoundField DataField="CompanyName" HeaderText="Company" />
<asp:BoundField DataField="ContactName" HeaderText="Contact" />
<asp:BoundField DataField="Country" HeaderText="Country" />
</Columns>
</asp:GridView>
```

Here is the code file of the user control:

```
public partial class CustomersGridByCtl1 : System.Web.UI.UserControl
{
public String Country;
protected void Page_Load(Object sender, EventArgs e)
{
if (!String.IsNullOrEmpty(Country))
{
ObjectDataSource1.SelectParameters.Add("country", Country);
GridView1.DataSourceID = "ObjectDataSource1";
}
}
}
```

The @OutputCache directive caches a different copy of the user control output based on the different values of the Country property. Figure 18-9 shows it in action.