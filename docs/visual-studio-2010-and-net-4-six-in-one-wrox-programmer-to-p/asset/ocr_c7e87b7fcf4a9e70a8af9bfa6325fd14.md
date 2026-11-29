drop it onto the page. Then, select the GridView and the SqlDataSource control, and move it into the grey content placeholder of the UpdatePanel. If you prefer to do it in markup, here is the code that the designer generates:

```
```xml
<asp:ScriptManager runat="server" />
<asp:UpdatePanel runat="server" id="up">
    <ContentTemplate>
        <asp:GridView runat="server"*
            DataSourceID="NorthwindDS"
            AllowPaging="True" PageSize="30"
            AllowSorting="True" />
        <asp:SqlDataSource ID="NorthwindDS" runat="server"*
            ConnectionString="<%$ ConnectionStrings:Northwind %>"*
            SelectCommand="SELECT [CompanyName], [ContactName] FROM [Customers]" />
    </ContentTemplate>
</asp:UpdatePanel>
```
```

As you can see, there is nothing special in it. The UpdatePanel is a standard server-side control with a ContentTemplate child element that can contain any additional controls, and those controls are automatically Ajax-enabled by the UpdatePanel. You can build and try it in a browser, and you will see the much more user-friendly behavior of the page.

To further enhance the user experience, you can drag an UpdateProgress control onto the page and enter any text as its content. Then, do not forget to go to the Properties window and set the AssociatedUpdatePanelID property to point to the previously used UpdatePanel, or do the same in markup like this:

```
```xml
<asp:UpdateProgress runat="server" AssociatedUpdatePanelID="up">
    <ProgressTemplate>
        Refreshing...
    </ProgressTemplate>
</asp:UpdateProgress>
```
```

However, if you try it now, the UpdateProgress is not displayed, because the response from the server returns quickly. You can simulate network latency or slow response rendering by adding the following sleep to the Page_Load event handler on the server:

```
```csharp
protected void Page_Load(object sender, EventArgs e)
{
    System.Threading.Thread.Sleep( 3000 );
}
```
```