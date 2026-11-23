# Menu Control

The web site map is used by a Menu control. All you need to do to fill the content for the Menu control is add a SiteMapDataSource. By default, the SiteMapDataSource uses the site map file named web.sitemap. The Menu control references the data source with the DataSourceID property (code file Company.Master):

```
<div class="left">
<asp:ContentPlaceHolder ID="leftContent" runat="server">
<asp:Menu ID="Menu1" runat="server" DataSourceID="SiteMapDataSource1" >
</asp:Menu>
<asp:SiteMapDataSource ID="SiteMapDataSource1" runat="server" />
</asp:ContentPlaceHolder>
</div>
```

> NOTE The site map is provider-based, similar to Membership, Roles, and Profiles. You can also create a custom provider that derives from the base class SiteMapProvider. XmlSiteMapProvider is the only concrete site map provider that is part of the .NET Framework. XmlSiteMapProvider derives from the base class StaticSiteMapProvider, which in turn derives from SiteMapProvider. You can read more about the provider-based model with ASP.NET in Chapter 39, “Core ASP.NET.”

The Menu control is shown in Figure 40-7. By default, the control creates HTML list content with ul, li, and a elements. The outcome is completely customizable. The RenderingMode property can be set to List or Table to create list or table elements, respectively; items can be displayed statically or dynamically; horizontal or vertical displays can be configured with the Orientation property; and colors, styles, and CSS classes can be set.

![](bbox=[0.781, 0.436, 0.891, 0.504])

# Menu Path

The SiteMapPath control is a breadcrumb control that indicates its current position, along with information about how to go back in the tree:

```
<div class="top">
<asp:ContentPlaceHolder ID="topContent" runat="server">
<asp:SiteMapPath ID="SiteMapPath1" runat="server"></asp:SiteMapPath>
</asp:ContentPlaceHolder>
</div>
```

Figure 40-8 shows the SiteMapPath control on the web page Reserve a Room.

![](bbox=[0.582, 0.706, 0.891, 0.734])

# VALIDATING USER INPUT

ASP.NET Web Forms contains several validation controls that offer validation on both the client and the server. Validating input on the client is just done for convenience of the user, as he sees the validation result faster without the need to send data to the server. However, you can never trust input from the client, and you need to verify the data on the server again.

# Using Validation Controls

To show validation in action, this section creates the ValidationDemo.aspx page. At first, this page contains two Label controls, two TextBox controls (named textName and textEmail), and a Button control. Users are required to enter their name and e-mail address, and the latter should be validated. Validation controls that can be used for this scenario are the RequiredFieldValidator and the RegularExpressionValidator.