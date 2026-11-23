remainder of the page unchanged. An added benefit is that this process will be done asynchronously, so the page remains responsive while the update is in progress. To achieve this goal, you need to use the properties of the UpdatePanel to indicate which events of which controls will trigger an asynchronous postback instead of a regular full-page postback.

In our example, we want to wrap the GridView control in an UpdatePanel and indicate that a SelectedIndexChanged event on the DropDownList control should cause an asynchronous postback. To do this, add a ScriptManager control to the top of the page, and then update the part of the page (or create a modified copy) that includes the markup for the GridView to look like this from the Demo02-UpdatePanel.aspx page:

```
<asp:ScriptManager ID="ScriptManager1" runat="server">
</asp:ScriptManager>
<asp:ObjectDataSource ID="ObjectDataSource1" runat="server"
    SelectMethod="CountryNames" TypeName="Client.NorthwindService">
</asp:ObjectDataSource>
<asp:DropDownList ID="DropDownList1" runat="server"
    DataSourceID="ObjectDataSource1" AutoPostBack="True">
</asp:DropDownList>
<br /><br />
<asp:ObjectDataSource ID="ObjectDataSource2" runat="server"
    SelectMethod="GetCustomersByCountry"
    TypeName="Client.NorthwindService">
    <SelectParameters>
        <asp:ControlParameter ControlID="DropDownList1"
            Name="country"
            PropertyName="SelectedValue" Type="String" />
    </SelectParameters>
</asp:ObjectDataSource>
<asp:UpdatePanel ID="UpdatePanel1" runat="server">
    <ContentTemplate>
        <asp:GridView ID="GridView1" runat="server"
            AutoGenerateColumns="False"
            DataSourceID="ObjectDataSource2">
            <Columns>
                <asp:BoundField DataField="CustomerID" HeaderText="Customer ID"
                    SortExpression="CustomerID" />
                <asp:BoundField DataField="CompanyName" HeaderText="Company Name"
                    SortExpression="CompanyName" />
                <asp:BoundField DataField="ContactName" HeaderText="Contact Name"
                    SortExpression="ContactName" />
                <asp:BoundField DataField="ContactTitle" HeaderText="Contact Title"
                    SortExpression="ContactTitle" />
                <asp:BoundField DataField="OrderCount" HeaderText="Order Count"
                    SortExpression="OrderCount" />
            </Columns>
        </asp:GridView>
    </ContentTemplate>
    <Triggers>
        <asp:AsyncPostBackTrigger ControlID="DropDownList1"
            EventName="SelectedIndexChanged" />
    </Triggers>
</asp:UpdatePanel>
```

Code snippet from Client\Demo02-UpdatePanel.aspx

Figure 22-32 shows the page running. In this case, when a new country is selected the page is asynchronously posted back to the server and the page-lifecycle runs, but only the markup for the grid is sent to the client. Looking at the trace in Figure 22-33, you can see that the request is virtually the same as before (1,668 bytes) but the response is significantly smaller (2,625 bytes).