
## Some of the methods of the WebFormsFriendlyUrlResolver class

| Method | Description |
| :--- | :--- |
| TrySetMobileMasterPage | Tries to set the MasterPageFile property for the page to a mobile specific master page. Returns a Boolean value. |
| ConvertToFriendlyUrl | Converts a URL with a file extension to a friendly URL. |
| PreprocessRequest | Called after the handler that should process the friendly URL has been determined, but before that handler is called. |

## A using directive for working with the WebFormsFriendlyUrlResolver class

```csharp
using Microsoft.AspNet.FriendlyUrls.Resolvers;
```

## Code that keeps the application from changing to the mobile master page

```csharp
public class MyUrlResolver : WebFormsFriendlyUrlResolver
{
    protected override bool TrySetMobileMasterPage(HttpContextBase ctx,
    System.Web.UI.Page page, string mobileSuffix)
    {
        return false;
    }
}
```

## A RegisterRoutes method that uses the custom resolver

```csharp
public static void RegisterRoutes(RouteCollection routes)
{
    var settings = new FriendlyUrlSettings();
    settings.AutoRedirectMode = RedirectMode.Permanent;
    routes.EnableFriendlyUrls(settings, new MyUrlResolver());
}
```

## Description

- The FriendlyUrls feature uses a resolver object called WebFormsFriendlyUrlResolver to determine how it will handle URLs.
- You can change the default behavior of the resolver object by creating a new class that inherits the WebFormsFriendlyUrlResolver class and overrides one or more of its methods. Then, you can pass an instance of the custom class as the second parameter of the EnableFriendlyUrls method in the RegisterRoutes method.
- One reason to use a custom resolver is to override the resolver's default behavior of switching to a mobile master page for mobile devices. This mobile master page downloads with the NuGet package for FriendlyUrls, but you may not want to use it if you're using Bootstrap.

## The aspx code for FriendlyUrls in the Shopping Cart application

When you use the FriendlyUrls feature, you should use friendly URLs anytime the aspx code for a page refers to another page. In figure 11-5, for example, you can see the aspx code in the Shopping Cart application that contains friendly URLs. Here, the NavigateUrl property for each link in the navbar on the master page contains a friendly URL. In addition, the PostBackUrl property for the Go to Cart button on the Order page and the Continue Shopping button on the Cart page contain friendly URLs.

The Repeater control on the Products page also uses a friendly URL. Here, the img element for each product is coded within an <a> element that links to the Order page. As you can see, the href attribute for this link is coded as a friendly URL that includes a product ID so that product is displayed when the link is clicked.

The last example in this figure is for the Products drop-down list on the Order page. As you can see, an event property has been added for the SelectedIndexChanged event. This event fires when the user selects a product from the drop-down list. You'll see the code for the event handler that handles this event in the next figure.

## Some of the aspx code for the navbar on the master page

```html
<div class="collapse navbar-collapse" id="mainMenu">
    <ul class="nav navbar-nav">
        <li><asp:HyperLink NavigateUrl="~/Order" runat="server">
            Home</asp:HyperLink></li>
        <li><asp:HyperLink NavigateUrl="~/Cart" runat="server">
            Cart</asp:HyperLink></li>
        <li><asp:HyperLink NavigateUrl="~/Products" runat="server">
            Products</asp:HyperLink></li>
        <li><asp:HyperLink NavigateUrl="~/ContactUs" runat="server">
            Contact Us</asp:HyperLink></li>
    </ul>
</div>
```

## The aspx code for the Go to Cart button on the Order page

```html
<asp:Button ID="btnCart" runat="server" Text="Go to Cart"
    PostBackUrl="~/Cart" CausesValidation="False" CssClass="btn" />
```

## The aspx code for the Continue Shopping button on the Cart page

```html
<asp:Button ID="btnContinue" runat="server"
    PostBackUrl="~/Order" Text="Continue Shopping" CssClass="btn" />
```

## The aspx code for the Repeater control on the Products page

```html
<asp:Repeater ID="Repeater1" runat="server" DataSourceID="SqlDataSource1">
    <ItemTemplate>
        <div class="col-sm-6 col-md-3">
            <div class="thumbnail">
                <a href='/Order/<%# Eval("ProductID") %>'><img src='/Images/Products/<%# Eval("ImageFile") %>' alt='<%# Eval("Name") %>' /></a>
                <div class="caption">
                    <h3><%# Eval("Name") %></h3>
                    <p><b>Price: <%# Eval("UnitPrice", "{0:c}") %></b><br><br><%# Eval("LongDescription") %></p>
                </div>
            </div>
        </div>
    </ItemTemplate>
</asp:Repeater>
```

## The aspx code for the drop-down list on the Order page

```html
<asp:DropDownList ID="ddlProducts" runat="server" AutoPostBack="True"
    DataSourceID="SqlDataSource1" DataTextField="Name"
    DataValueField="ProductID" CssClass="form-control"
    OnSelectedIndexChanged="ddlProducts_SelectedIndexChanged">
</asp:DropDownList>
```

## Description

- A friendly URL should be used anytime a URL for a page is referred to in aspx code.
- In addition to the code shown above, all of the link and script tags in the header of all the pages are coded so their file paths are relative to the root directory.

## The C# code for FriendlyUrls in the Shopping Cart application

Figure 11-6 presents the C# code for this version of the Shopping Cart application that uses FriendlyUrls. To start, when the page is loaded and it’s not being posted back, the product ID is retrieved from the URL using code like you saw earlier in this chapter. Then, if a parameter is found, its value is passed to a method named ShowSelectedProduct, which displays the product on the page. If a parameter isn’t found, a method named Reload is called.

The Reload method creates a friendly URL for the Order page that includes the ID of the product that is currently selected in the drop-down list on the page. In this case, because the page isn’t being posted back, that’s the product ID for the first product in the list. Then, the Redirect method of the Response object is used to redirect to the Order page so the first product is displayed.

The Reload method is also called when the user selects another product from the Products drop-down list. To accomplish that, an event handler is coded for the SelectedIndexChanged event of the drop-down list. Note that because the page is posted back when this event fires, the code in the Page_Load event handler isn’t executed. Instead, just the Reload method is executed. Then, this method gets the ID of the product the user selected, creates a friendly URL for the Order page that includes that ID, and redirects to this URL.

The last method shown in this figure is for the event handler that’s executed when the user clicks the Add to Cart button on the Order page. The last statement in this event handler calls the Redirect method of the Response object to redirect to the Cart page using a friendly URL.

You should know that the code presented here implements the Post-Redirect-Get (PRG) pattern, which you’ll learn about in chapter 21. This pattern makes sure that the URL parameter in the browser’s address bar matches the product being displayed on the page.

## The C# code for the Order page that redirects to a friendly URL

```csharp
protected void Page_Load(object sender, EventArgs e)
{
    if (!IsPostBack)
    {
        ddlProducts.DataBind();

        string id = "";
        var segments = Request.GetFriendlyUrlSegments();
        if (segments.Count > 0) id = segments[0];

        if (id == "") Reload();
        else ShowSelectedProduct(id);
    }
}

protected void ddlProducts_SelectedIndexChanged(object sender, EventArgs e)
{
    Reload();
}

private void Reload()
{
    var id = ddlProducts.SelectedValue;
    var url = FriendlyUrl.Href("~/Order", id);
    Response.Redirect(url);
}

protected void btnAdd_Click(object sender, EventArgs e)
{
    if (Page.IsValid)
    {
        .
        .
        Response.Redirect("~/Cart");
    }
}
```

## Description

- If the Order page isn't being posted back, the parameter for the product ID is retrieved from the URL if it exists and the ShowSelectedProduct method is called to display the product on the page. If the parameter doesn't exist, the Reload method is called.
- The Reload method uses the Href method of the FriendlyUrl object to create a friendly URL that includes the ID of the product that's currently selected in the drop-down list. Then, it redirects to that URL.
- The Reload method is also called if the user selects a different product from the drop-down list. To accomplish that, the SelectedIndexChanged event handler is wired to that control.
- When the user clicks the Add to Cart button on the Order page, a friendly URL is used in the Redirect method of the Response object to redirect to the Cart page.
- This application also uses a custom resolver that overrides the TrySetMobileMasterPage method so the mobile master page isn't used on mobile devices.
