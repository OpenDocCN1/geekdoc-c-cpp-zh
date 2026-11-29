When the action method retrieves the ActionResult instance, the controller interprets the result and decides what activity to take. In the case of the Index and About actions, the result is a ViewResult instance, so the controller navigates to the view implicitly or explicitly named by this result.

# The View

The Index and About views defined in the Index.aspx and About.aspx pages in the Views/Home folder are really simple, as shown in Listing 18-8 and Listing 18-9.

# LISTING 18-8: Index.aspx

```
<%@ Page Language="C#" MasterPageFile="~/Views/Shared/Site.Master"
Inherits="System.Web.Mvc.ViewPage" %>

<asp:Content ID="Content1" ContentPlaceHolderID="TitleContent" runat="server">
Home Page
</asp:Content>

<asp:Content ID="Content2" ContentPlaceHolderID="MainContent" runat="server">
<h2><%: ViewData["Message"] %></h2>
<p>
To learn more about ASP.NET MVC visit
<a href="http://asp.net/mvc" title="ASP.NET MVC Website">http://asp.net/mvc</a>.
</p>
</asp:Content>
```

Code file [Index.aspx] available for download at Wrox.com

# LISTING 18-9: About.aspx

```
<%@ Page Language="C#" MasterPageFile="~/Views/Shared/Site.Master"
Inherits="System.Web.Mvc.ViewPage" %>

<asp:Content ID="aboutTitle" ContentPlaceHolderID="TitleContent" runat="server">
About Us
</asp:Content>

<asp:Content ID="aboutContent" ContentPlaceHolderID="MainContent" runat="server">
<h2>About</h2>
<p>
Put content here.
</p>
</asp:Content>
```

Code file [About.aspx] available for download at Wrox.com

As you can see, both pages provide the <asp:Content> tags that match with the appropriate <asp:ContentPlaceHolder> tags in the master page (Site.Master). Index.aspx in Listing 18-8 uses the ViewData member to extract the “Message” property encapsulated into the view.