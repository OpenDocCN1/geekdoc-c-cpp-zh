# The Default.aspx file

```
<DeleteParameters>
<asp:Parameter Name="original_ProductID" Type="String" />
<asp:Parameter Name="original_Name" Type="String" />
<asp:Parameter Name="original_ShortDescription" Type="String" />
<asp:Parameter Name="original_LongDescription" Type="String" />
<asp:Parameter Name="original_CategoryID" Type="String" />
<asp:Parameter Name="original_ImageFile" Type="String" />
<asp:Parameter Name="original_UnitPrice" Type="Decimal" />
<asp:Parameter Name="original_OnHand" Type="Int32" />
</DeleteParameters>
<UpdateParameters>
<asp:Parameter Name="Name" Type="String" />
<asp:Parameter Name="ShortDescription" Type="String" />
<asp:Parameter Name="LongDescription" Type="String" />
<asp:Parameter Name="CategoryID" Type="String" />
<asp:Parameter Name="ImageFile" Type="String" />
<asp:Parameter Name="UnitPrice" Type="Decimal" />
<asp:Parameter Name="OnHand" Type="Int32" />
<asp:Parameter Name="original_ProductID" Type="String" />
<asp:Parameter Name="original_Name" Type="String" />
<asp:Parameter Name="original_ShortDescription" Type="String" />
<asp:Parameter Name="original_LongDescription" Type="String" />
<asp:Parameter Name="original_CategoryID" Type="String" />
<asp:Parameter Name="original_ImageFile" Type="String" />
<asp:Parameter Name="original_UnitPrice" Type="Decimal" />
<asp:Parameter Name="original_OnHand" Type="Int32" />
</UpdateParameters>
<InsertParameters>
<asp:Parameter Name="ProductID" Type="String" />
<asp:Parameter Name="Name" Type="String" />
<asp:Parameter Name="ShortDescription" Type="String" />
<asp:Parameter Name="LongDescription" Type="String" />
<asp:Parameter Name="CategoryID" Type="String" />
<asp:Parameter Name="ImageFile" Type="String" />
<asp:Parameter Name="UnitPrice" Type="Decimal" />
<asp:Parameter Name="OnHand" Type="Int32" />
</InsertParameters>
</asp:SqlDataSource>
<asp:SqlDataSource ID="SqlDataSource3" runat="server"
    ConnectionString='<%$ ConnectionStrings:HalloweenConnection %>'
    SelectCommand="SELECT [CategoryID], [LongName]
    FROM [Categories] ORDER BY [LongName]">
</asp:SqlDataSource>
<p>
<asp:ValidationSummary ID="ValidationSummary1" runat="server"
    HeaderText="Please correct the following errors:"
    CssClass="text-danger" />
</p>
<p>
<asp:Label ID="lblError" runat="server"
    EnableViewState="false" CssClass="text-danger"></asp:Label></p>
</div>
</form>
</main>
</div>
</body>
</html>
```