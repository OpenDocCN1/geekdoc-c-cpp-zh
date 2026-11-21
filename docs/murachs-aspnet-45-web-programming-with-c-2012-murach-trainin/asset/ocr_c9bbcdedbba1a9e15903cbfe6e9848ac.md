# The Default.aspx file

```
<p>To create a new category, enter the category information and click
Add New Category.</p>
<p>
<asp:Label ID="lblError" runat="server" EnableViewState="False">
</asp:Label>
</p>
<label>ID:<label>
<asp:TextBox ID="txtID" runat="server" MaxLength="10"
CssClass="textbox">
</asp:TextBox>&nbsp;
<asp:RequiredFieldValidator ID="RequiredFieldValidator1"
runat="server" ControlToValidate="txtID" CssClass="validator"
ErrorMessage="ID is a required field.">
</asp:RequiredFieldValidator><br />
<label>Short Name:</label>
<asp:TextBox ID="txtShortName" runat="server" MaxLength="15"
CssClass="textbox">
</asp:TextBox>&nbsp;
<asp:RequiredFieldValidator ID="RequiredFieldValidator2"
runat="server" ControlToValidate="txtShortName"
CssClass="validator"
ErrorMessage="Short Name is a required field.">
</asp:RequiredFieldValidator><br />
<label>Long Name:</label>
<asp:TextBox ID="txtLongName" runat="server" MaxLength="50"
CssClass="textbox">
</asp:TextBox>&nbsp;
<asp:RequiredFieldValidator ID="RequiredFieldValidator3"
runat="server" ControlToValidate="txtLongName"
CssClass="validator"
ErrorMessage="Long Name is a required field.">
</asp:RequiredFieldValidator><br />
<asp:Button ID="btnAdd" runat="server" Text="Add New Category"
OnClick="btnAdd_Click" />
</form>
</section>
</body>
</html>
```

# Notes

+   - The text boxes are used to enter data for a new row.
+   - The required field validators ensure that the user enters data for each column of a new row.