# The skin file for the Bats theme (Bats.skin)

```
<%-- Named skins --%>
<asp:ImageButton SkinId="questionMark" runat="server" ImageUrl="Images/
question.PNG" />

<%-- Default skins --%>
<asp:Button runat="server" CssClass="button" />
<asp:TextBox runat="server" CssClass="entry"/>
<asp:TextBox>
<asp:DropDownList runat="server" CssClass="entry">
<asp:DropDownList>

<asp:RequiredFieldValidator runat="server"
CssClass="validator"/><asp:RequiredFieldValidator>
<asp:RangeValidator runat="server">
CssClass="validator"/><asp:RangeValidator>
<asp:CustomValidator runat="server">
CssClass="validator"/><asp:CustomValidator>
<asp:RegularExpressionValidator runat="server"
CssClass="validator"/><asp:RegularExpressionValidator>
<asp:ValidationSummary
CssClass="validator"/><asp:ValidationSummary>
```

# The CSS file for the Bats theme (Bats.css)

```
/* The styles for the skins */
.button {
background-color: white;
font-weight: bold;
border: 2px solid #FF6600;
padding: .5em;
}
.entry {
border: 1px solid black;
}
.validator {
color: #FF6600;
font-weight: bold;
}
/* The style that puts the banner in the header */
banner {
width: 100%;
height: 102px;
background: white url('Images/banner.jpg') no-repeat;
}
/* The style that boldfaces the label in the footer */
#lblDaysUntilHalloween {
font-weight: bold;
}
```

# Description

+   • Styles are used to apply all of the formatting for the three skins.
+   • Styles are also used to change the image in the header for each theme and to format
+   the label in the footer.