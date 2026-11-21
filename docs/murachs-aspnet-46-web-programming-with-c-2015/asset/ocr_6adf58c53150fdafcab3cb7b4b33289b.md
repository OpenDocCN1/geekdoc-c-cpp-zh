# Three URLs that map to Order.aspx but are handled differently

| URL | Handled by | URL in the browser |
|---|---|---|
| /Shop/Order/cat01 | ASP.NET routing | /Shop/Order/cat01 |
| /Order/cat01 | FriendlyUrls | /Order/cat01 |
| /Order.aspx | FriendlyUrls | /Order |

# A custom resolver that causes ASP.NET routing to handle the third URL

```
```csharp
public class MyUrlResolver : WebFormsFriendlyUrlResolver
{
    // called when url is traditional (e.g. /Order.aspx)
    public override string ConvertToFriendlyUrl(string path)
    {
        if (path.Contains("Order"))
            return "~/Shop" + path.Replace(".aspx", "");
        return base.ConvertToFriendlyUrl(path);
    }
}
```
```

# A custom resolver that causes ASP.NET routing to handle all URLs

```
```csharp
public class MyUrlResolver : WebFormsFriendlyUrlResolver
{
    // called when url is traditional (e.g. /Order.aspx)
    public override string ConvertToFriendlyUrl(string path)
    {
        // same as above
    }

    // called when url is friendly (e.g. /Order or /Order/cat01
    public override void PreprocessRequest(HttpContextBase ctx,
        IHttpHandler hdlr)
    {
        string path = ctx.Request.CurrentExecutionFilePath;
        if (path.Contains("Order"))
            ctx.Response.Redirect("~/Shop" + path);
        base.PreprocessRequest(ctx, hdlr);
    }
}
```
```

# Description

+   * You can make ASP.NET routing handle most of the URLs for a page by overriding the ConvertToFriendlyUrl method of the WebFormsFriendlyUrlResolver class or all of the URLs by overriding the ConvertToFriendlyUrl and PreprocessRequest methods.
+   * The code within the ConvertToFriendlyUrl method can convert a traditional URL that meets specific criteria to a friendly URL by removing the file extension, adjusting the URL as needed, and returning it. If a URL doesn’t meet the criteria, the method should just call the base ConvertToFriendlyUrl method and return its value.
+   * The code within the PreprocessRequest method can change the path for a friendly URL that meets specific criteria by getting the URL from the Response object, changing it as needed, and then redirecting to the new URL. If a URL doesn’t meet the criteria, the method should just call the base PreprocessRequest method.