# The Default.aspx file

```
```xml
<body>
    <header>
        <img arc="Images/banner.jpg" alt="Halloween Store" />
    </header>
    <section>
        <form runat="server">
            <label>Choose a category:&nbsp;</label>
            <asp:DropDownList ID="ddlCategory" runat="server">
                <asp:DataSource ID="SqlDataSource1" DataTextField="LongName"
                    DataValueField="CategoryID" AutoPostBack="True" />
            </asp:DropDownList>
            <asp:SqlDataSource ID="SqlDataSource1" runat="server"
                ConnectionString="<%$ ConnectionStrings:HalloweenConnectionString %>"
                SelectCommand="SELECT [CategoryID], [LongName] FROM [Categories]"
                ORDER BY [LongName]">
            </asp:SqlDataSource>
            <asp:ListView ID="dlProducts" runat="server" DataKeyField="ProductID"
                DataSourceID="SqlDataSource2" CellPadding="4">
                <HeaderTemplate>
                    <table>
                        <tr class="col1"><td/>
                        <td class="col2">Product</td>
                        <td class="col3">Unit Price</td>
                        <td class="col4">On Hand</td></tr>
                    </table>
                </HeaderTemplate>
                <ItemTemplate>
                    <table>
                        <td class="col1">
                            <asp:Label ID="lblID" runat="server"
                                Text='<%# Eval("ProductID") %>' />
                        </td>
                        <td class="col2">
                            <asp:Label ID="lblName" runat="server"
                                Text='<%# Eval("Name") %>' />
                        </td>
                        <td class="col3">
                            <asp:Label ID="lblUnitPrice" runat="server"
                                Text='<%# Eval("UnitPrice", "{0:C}") %>' />
                        </td>
                        <td class="col4">
                            <asp:Label ID="lblOnHand" runat="server"
                                Text='<%# Eval("OnHand") %>' />
                        </td>
                    </table>
                </ItemTemplate>
                <AlternatingItemStyle BackColor="#E3EAEB" />
                <HeaderStyle BackColor="#1C5E55" Font-Bold="True" ForeColor="White" />
            </asp:ListView>
            <asp:SqlDataSource ID="SqlDataSource2" runat="server"
                ConnectionString="<%$ ConnectionStrings:HalloweenConnectionString %>"
                SelectCommand="SELECT [ProductID], [Name], [UnitPrice], [OnHand]
                    FROM [Products] WHERE ([CategoryID] = @CategoryID)
                    ORDER BY [ProductID]">
                <asp:ControlParameter ControlID="ddlCategory" Name="CategoryID"
                    PropertyName="SelectedValue" Type="String" />
            </asp:SqlDataSource>
        </form>
    </section>
</body>
```
```