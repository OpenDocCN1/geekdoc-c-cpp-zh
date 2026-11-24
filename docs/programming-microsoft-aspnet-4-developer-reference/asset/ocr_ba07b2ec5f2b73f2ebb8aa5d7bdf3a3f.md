This code works just fine but has a major drawback: you can't use the ASP.NET programming model to retrieve posted data in the action page of the client form. When searching aspx, in fact, you can't rely on view state to retrieve posted values. To know what's been posted, you must resort to the old-fashioned, but still effective, ASP model, as shown in the following code sample:

```
public partial class Search : System.Web.UI.Page
{
    protected void Page_Load(object sender, EventArgs e)
    {
        // Use the Request object to retrieve posted data
        var textToSearch = Request.Form["Keyword"];
        ...
    }
    // Use standard ASP.NET programming model to populate the page UI
    KeywordBeingUsed.Text = textToSearch;
}
```

You use the protocol-specific collections of the Request object to retrieve posted data—Form if POST is used, and QueryString in case of GET. In addition, you have to use the name attribute to identify input elements. Overall, this is perhaps not a recommended approach, but it definitely works. Figure 9-1 shows the page in action.

![](bbox=[0.18, 0.49, 0.9, 0.86])

FIGURE 9-1 A server form control and a client HTML form working together.