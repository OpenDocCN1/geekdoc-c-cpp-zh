![](bbox=[0.14, 0.08, 0.85, 0.31])

Figure 6.19. Design view of the Default.aspx page.

The other method for entering the Source View of the Default.aspx page and type the source code to create the GUI. The source code of the GUI in Figure 6.19 is given as follows:

```
<%@ Page Title="Home Page" Language="C#" MasterPageFile="~/Site.master"
AutoEventWireup="true"
CodeFile="Default.aspx.cs" Inherits="_Default" %>
<asp:Content ID="HeaderContent" runat="server"
ContentPlaceHolderID="HeadContent">
</asp:Content>
<asp:Content ID="BodyContent" runat="server"
ContentPlaceHolderID="MainContent">
<h2>ASP.Net Test Client</h2>
<p>Please enter a string for encryption:
<asp:TextBox ID="txtInput" runat="server" Width="200px">a secrete
word?</asp:TextBox>
&nbsp;<asp:Button ID="btnSubmit" runat="server" onclick="btnSubmit_Click"
Text="Submit" /></p>
<p>The encrypted string looks like this:
<asp:Label ID="lblEncrypted" runat="server"></asp:Label></p>
<p>Check if the decrypted string is correct --&gt; &nbsp;
<asp:Label ID="lblDecrypted" runat="server"></asp:Label></p>
</asp:Content>
```

Typically, you can use the Design View to make the initial design, and use the source code to refine the design. If you already have a design, you can copy the source code to make another design.

# Step 4. Write Client Code to Consume WCF Service

The C# code behind the submit button in the Default.aspx page is given below:

```
using System;
public partial class _Default : System.Web.UI.Page {
protected void btnSubmit_Click(object sender, EventArgs e) {
EncryptService.ServiceClient myClient = new
EncryptService.ServiceClient();
}
```