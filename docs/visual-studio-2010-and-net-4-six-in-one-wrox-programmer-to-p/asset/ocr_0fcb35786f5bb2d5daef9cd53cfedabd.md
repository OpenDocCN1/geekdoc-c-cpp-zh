You can also define a JavaScript function with the OnClientCancel property to run when the user cancels the confirmation. Setting the ConfirmOnFormSubmit property to true can be useful if the page contains ASP.NET validator controls, and the confirm dialog box should be displayed only after all validation checks pass. You can also set up the DisplayModalPopupID so that the ConfirmButtonExtender works together with a ModalPopupExtender control. (You will learn about this later in this chapter.)

The code defining the checkboxes at the bottom part of the page forming the Color and Size groups is shown in Listing 20-20.

![](bbox=[0.04, 0.26, 0.08, 0.3])

# LISTING 20-20: ButtonExtendersSample.aspx (Code Extract, Part 2)

```
<table>
<tr>
<td valign="top">Select Color:</td>
<td>
<asp:Panel ID="ColorPanel" runat="server">
<asp:CheckBox ID="Red" runat="server" Text="Red" />
<asp:MutuallyExclusiveCheckBoxExtender
ID="MutExt1" runat="server" TargetControlID="Red"
Key="Color" />
<asp:CheckBox ID="Green" runat="server" Text="Green" />
<asp:MutuallyExclusiveCheckBoxExtender
ID="MutExt2" runat="server" TargetControlID="Green"
Key="Color" />
<asp:CheckBox ID="Blue" runat="server" Text="Blue" />
<asp:MutuallyExclusiveCheckBoxExtender
ID="MutExt3" runat="server" TargetControlID="Blue"
Key="Color" />
</asp:Panel>
</td>
</tr>
<tr>
<td valign="top">Select Size:</td>
<td>
<asp:Panel ID="SizePanel" runat="server">
<asp:CheckBox ID="Small" runat="server" Text="Small" />
<asp:MutuallyExclusiveCheckBoxExtender
ID="MutExt4" runat="server" TargetControlID="Small"
Key="Size" />
<asp:CheckBox ID="Medium" runat="server" Text="Medium" />
<asp:MutuallyExclusiveCheckBoxExtender
ID="MutExt5" runat="server" TargetControlID="Medium"
Key="Size" />
<asp:CheckBox ID="Large" runat="server" Text="Large" />
<asp:MutuallyExclusiveCheckBoxExtender
ID="MutExt6" runat="server" TargetControlID="Large"
Key="Size" />
</asp:Panel>
</td>
</tr>
</table>
```