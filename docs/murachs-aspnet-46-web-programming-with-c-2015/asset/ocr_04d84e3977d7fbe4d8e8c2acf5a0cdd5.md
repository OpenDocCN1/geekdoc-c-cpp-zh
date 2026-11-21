# The Default.aspx file

```
```
<asp:CommandField ButtonType="Link"
 ShowDeleteButton="true"
 ShowEditButton="true"
 ShowInsertButton="true" />
</Fields>
<RowStyle BackColor="#e7e7e7" />
<CommandRowStyle BackColor="#8c8c8c" ForeColor="white" />
</asp:DetailsView>
<asp:SqlDataSource ID="SqlDataSource2" runat="server"
 ConnectionString="<%$ ConnectionStrings:HalloweenConnection %>"
 ConflictDetection="CompareAllValues"
 OldValuesParameterFormatString="original_{0}"
 SelectCommand="SELECT [ProductID], [Name], [ShortDescription],
 [LongDescription], [CategoryID], [ImageFile],
 [UnitPrice], [OnHand]
 FROM [Products]
 WHERE ([ProductID] = @ProductID)"
 DeleteCommand="DELETE FROM [Products]
 WHERE [ProductID] = @Original_ProductID
 AND [Name] = @Original_Name
 AND [ShortDescription] = @Original_ShortDescription
 AND [LongDescription] = @Original_LongDescription
 AND [CategoryID] = @Original_CategoryID
 AND (([ImageFile] = @Original_ImageFile)
 OR ([ImageFile] IS NULL AND @Original_ImageFile IS NULL))
 AND [UnitPrice] = @Original_UnitPrice
 AND [OnHand] = @Original_OnHand"
 InsertCommand="INSERT INTO [Products] ([ProductID], [Name],
 [ShortDescription], [LongDescription], [CategoryID],
 [ImageFile], [UnitPrice], [OnHand])
 VALUES (@ProductID, @Name, @ShortDescription,
 @LongDescription, @CategoryID, @ImageFile,
 @UnitPrice, @OnHand)"
 UpdateCommand="UPDATE [Products] SET [Name] = @Name,
 [ShortDescription] = @ShortDescription,
 [LongDescription] = @LongDescription,
 [CategoryID] = @CategoryID,
 [ImageFile] = @ImageFile,
 [UnitPrice] = @UnitPrice,
 [OnHand] = @OnHand
 WHERE [ProductID] = @Original_ProductID
 AND [Name] = @Original_Name
 AND [ShortDescription] = @Original_ShortDescription
 AND [LongDescription] = @Original_LongDescription
 AND [CategoryID] = @Original_CategoryID
 AND (([ImageFile] = @Original_ImageFile)
 OR ([ImageFile] IS NULL AND @Original_ImageFile IS NULL))
 AND [UnitPrice] = @Original_UnitPrice
 AND [OnHand] = @Original_OnHand">
<SelectParameters>
 <asp:ControlParameter ControlID="GridView1" Name="ProductID"
 PropertyName="SelectedValue" Type="String" />
</SelectParameters>
```
```