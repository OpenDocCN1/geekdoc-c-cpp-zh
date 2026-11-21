# The body of the Default.aspx file

```
<div class="col-xs-12">
<p>To create a new category, enter the category information
and click Add New Category</p>
<p><asp:Label ID="lblError" runat="server" EnableViewState="false"
CssClass="text-danger"></asp:Label></p>
<div class="form-group">
<label for="txtID" class="col-sm-2">ID</label>
<div class="col-sm-3">
<asp:TextBox ID="txtID" runat="server" MaxLength="10"
CssClass="form-control"></asp:TextBox>
</div>
<div class="col-sm-offset-3 col-sm-4">
<asp:RequiredFieldValidator ID="rfvID" runat="server"
ControlToValidate="txtID" CssClass="text-danger"
ErrorMessage="ID is a required field">
</asp:RequiredFieldValidator>
</div>
</div>
<div class="form-group">
<label for="txtShortName" class="col-sm-2">Short Name</label>
<div class="col-sm-4">
<asp:TextBox ID="txtShortName" runat="server"
MaxLength="15" CssClass="form-control"></asp:TextBox>
</div>
<div class="col-sm-offset-2 col-sm-4">
<asp:RequiredFieldValidator ID="rfvShortName"
runat="server" ControlToValidate="txtShortName"
CssClass="text-danger"
ErrorMessage="Short Name is a required field">
</asp:RequiredFieldValidator>
</div>
</div>
<div class="form-group">
<label for="txtLongName" class="col-sm-2">Long Name</label>
<div class="col-sm-6">
<asp:TextBox ID="txtLongName" runat="server"
MaxLength="50" CssClass="form-control"></asp:TextBox>
</div>
<div class="col-sm-4">
// required field validator for long name
</div>
</div>
<asp:Button ID="btnAdd" runat="server" Text="Add New Category"
CssClass="btn" OnClick="btnAdd_Click" />
</div>
</form>
</main>
</div>
</body>
```

# Notes

+   • The text boxes are used to enter data for a new row.
+   • The required field validators ensure that the user enters data for each column of a new
+   row.