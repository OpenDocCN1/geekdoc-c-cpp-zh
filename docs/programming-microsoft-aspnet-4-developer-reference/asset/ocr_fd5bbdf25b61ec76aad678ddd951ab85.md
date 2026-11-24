The data source control invokes the LoadByCountry method on the specified business object and makes the response available to any bound control. Let's use a ListView control:

```
<asp:ListView ID="ListView1" runat="server"
    DataSourceID="ObjectDataSource1"
    ItemPlaceholderID="ListViewContent">
    <LayoutTemplate>
        <div id="header">
            <h1 id="logo">Customer List</h1>
        </div>
        <div runat="server" id="ListViewContent">
        <%-- ListView contents display here --%>
        </div>
    </LayoutTemplate>
    <ItemTemplate>
        <asp:Label runat="server" ID="lblCompany" Text='<%# Eval("CompanyName") %> ' />
        , &nbsp;
        <asp:Label runat="server" ID="lblCountry" Text='<%# Eval("Country") %> ' />
    </ItemTemplate>
    <ItemSeparatorTemplate>
        <hr />
    </ItemSeparatorTemplate>
</asp:ListView>
```

In this example, the ListView control comprises three templates: layout, item, and item separator. Of the three, only the item separator template is optional. The layout template defines the overall structure of the output. The <div> element in the layout marked with the runat=server attribute represents the insertion point for a pair of item and item separator templates. The item template is finally filled with the actual data from the nth record. The Eval method evaluates the specified property on the data item being currently bound. The Eval method works in reading; as we'll see later, the Bind method works also in writing.

The item markup is made of a company name and a country separated by a comma, and they are vertically separated from one another by a horizontal rule. Figure 11-1 shows the final results.