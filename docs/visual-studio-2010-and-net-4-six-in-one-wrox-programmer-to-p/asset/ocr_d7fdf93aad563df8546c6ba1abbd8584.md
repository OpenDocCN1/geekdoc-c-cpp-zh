```
<div id="title">
    <h1>
        My MVC Application
    </h1>
</div>
<div id="-- Title -->
<div id="logindisplay">
    <% Html.RenderPartial("LogOnUserControl"); %>
</div>
<div id="menucontainer">
    <ul id="menu">
        <li><%= Html.ActionLink("Home", "Index", "Home") %></li>
        <li><%= Html.ActionLink("About", "About", "Home") %></li>
    </ul>
</div>
<div id="-- Header -->
<div id="main">
    <asp:ContentPlaceHolder ID="MainContent" runat="server" />
    <div id="footer">
</div>
</div>
<div id="-- Page -->
</body>
</html>
```

Code file [Site.Master] available for download at Wrox.com

While an ASP.NET web project master page inherits from the code-behind class that derives directly from the System.Web.UI.MasterPage page type, this page (as you see here in the <%@ Master %> tag) inherits from the System.Web.Mvc.ViewMasterPage class that derives from System.Web.UI.MasterPage. The structure of the page is very similar to master pages in ASP.NET web projects.

The Site.Master page contains a <div> tag with the menucolumn identifier, which seems weird:

```
<div id="menucolumn">
    <ul id="menu">
        <li><%= Html.ActionLink("Home", "Index", "Home") %></li>
        <li><%= Html.ActionLink("About", "About", "Home") %></li>
    </ul>
</div>
```

These few lines represent the rectangular Home and About menu items shown in Figure 18-6. An ASP.NET master page uses web controls to represent the menu, like this:

```
<asp:Menu ID="NavigationMenu" runat="server" CssClass="menu"
    EnableViewState="false"
    IncludeStyleBlock="false" Orientation="Horizontal">
    <Items>
        <asp:MenuItem NavigateUrl="~/Default.aspx" Text="Home" />
        <asp:MenuItem NavigateUrl="~/About.aspx" Text="About" />
    </Items>
</asp:Menu>
```