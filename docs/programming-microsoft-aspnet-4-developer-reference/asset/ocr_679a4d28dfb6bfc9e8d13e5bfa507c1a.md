```
{
    var url = "{0}?page={1}";
    url = String.Format(url, RedirectPage, value);
    base.NavigateUrl = url;
}
}
```

As you can see, the new control has a brand new property—RedirectPage—and overrides an existing property—NavigateUrl. RedirectPage indicates the URL of the intermediate page, where the user is temporarily redirected so that any custom tasks such as click-through tracking can be accomplished. Here's an example of the code file of such a page:

```
public partial class Redirect : System.Web.UI.Page
{
    protected void Page_Load(object sender, EventArgs e)
    {
        // Capture the originally requested page
        var url = String.Empty;
        var o = Request["Page"];
        if (o != null)
        {
            url = Server.UrlEncode((String) o);
            if (String.IsNullOrEmpty(url))
                return;
        }

        // Do something here, such as updating a counter
        ...

        // Redirect the user to the originally requested page
        Response.Redirect(url);
    }
}
```

You are assuming that the custom HyperLink control calls the redirector page, passing a Page parameter on the query string set to the original URL. Of course, this trick is arbitrary and you can find any better workarounds if you want.

The navigation URL for a hyperlink is set through the NavigateUrl property. You need to ensure that whenever a new value is assigned to the NavigateUrl property (say, http://www.asp.net), it gets overridden by something like the following:

```
redir.aspx?page=http://www.asp.net
```

In this way, the user first reaches redir.aspx, where his action is tracked, and then he is directed to his final destination.

To override the setter (or the getter) of a control property, you need the property to be marked as virtual at some point in the control's inheritance chain. The HyperLink control has