```
"will be world-famous for fifteen minutes.",
new Quote{Author="Louis Hector Berlioz",
Contents="Time is a great teacher, " +
"but unfortunately it kills all its pupils."
};
public string Contents { get; set; }
public string Author { get; set; }
public static Quote ChooseRandomQuote()
{
int randomIndex = randomizer.Next(FamousQuotes.Count);
return FamousQuotes[randomIndex];
}
}
```

This is a basic model that has the properties Contents and Author. Because we're interested in having numerous quotes for the site to produce randomly, we create a static list of FamousQuotes on line 5. Also, we add a simple randomizing function on line 19, which will return a random Quote every time we ask for one. This will get our controller code working.

Finally, we have to code the view. We store views as ASPX files in a directory named after the controller. In this case, the view we are working on for the Index() action is in the file Index.aspx. This file is mostly plain HTML and has a few helper methods from MVC to make it easier to produce text fields and buttons. We'll get to more of these in Chapter 6, Enhancing Views with HTML Helpers and Master Pages, on page 127. Our first cut at Index.aspx is shown here:

```
Download gettingstarted/index.aspx
<%@ Page Language="C#" MasterPageFile="~/Views/Shared/Site.Master"
Inherits="System.Web.Mvc.ViewPage<Quote>" %>
<%@ Import Namespace="Quoteomatic.Models"%>
<asp:Content ID="indexTitle"
ContentPlaceHolderID="TitleContent" runat="server">
Quote-o-matic
</asp:Content>
<asp:Content ID="indexContent"
ContentPlaceHolderID="MainContent" runat="server">
<h2>Random Quote</h2>
<%= Html.DisplayFor(m => m) %>
</asp:Content>
```