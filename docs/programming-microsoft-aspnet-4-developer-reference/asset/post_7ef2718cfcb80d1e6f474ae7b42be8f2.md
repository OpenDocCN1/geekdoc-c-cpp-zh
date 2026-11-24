
{
    var url = "{0}?page={1}";
    url = String.Format(url, RedirectPage, value);
    base.NavigateUrl = url;
}
}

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

To override the setter (or the getter) of a control property, you need the property to be marked as virtual at some point in the control's inheritance chain. The HyperLink control has a virtual property—`Target` and a couple of public, but not virtual, properties such as `Target` and `NavigateUrl`. If the property is not marked as virtual (namely, it is overridable), you can't override it; however, you can replace its implementation altogether. You do this through the `new` modifier in C# and the `Shadows` modifier in Microsoft Visual Basic .NET:

```
public new string NavigateUrl
{
    get { return base.NavigateUrl; }
    set
    {
        var url = "{0}?page={1}";
        String.Format(url,
            RedirectPage, value);
        base.NavigateUrl = url;
    }
}
```

The `new` modifier applied to a property instructs the compiler that the current implementation for the member replaces any other implementation available on base classes. If you redefine the `NavigateUrl` property without using the `new` keyword, you simply receive a warning from the compiler. The warning informs you that you are hiding an existing member, and it just recommends the use of the `new` modifier if hiding the member was intentional.

## Building Controls from Scratch

There are two main situations in which ASP.NET developers feel the need to create custom controls. At times, developers need a control that simply doesn't exist in the ASP.NET built-in toolbox. And occasionally, developers need a control that is similar to one of the native controls but not close enough to justify using one. In this case, developers typically derive a new control from an existing one and add or override members as appropriate. Let's discuss techniques and tricks to design and code completely new ASP.NET controls that address functionalities that ASP.NET doesn't provide out of the box.

## Base Class and Interfaces

Several programming aspects support the development of a custom control in ASP.NET. First, there are base classes such as `Control` and `WebControl`. Each class provides a common set of base properties that address and fit into a particular use case. In addition to base classes, interfaces help you to better characterize the behavior and programming model of the control. A few interfaces are worth mentioning. They are `INamingContainer`, `IPostBackDataHandler`, and `IPostBackEventHandler`.

In Table 12-1, you see listed all base classes for controls and data-bound controls. For now, let's focus on `Control` and `WebControl`.

## Control vs. WebControl

The Control class defines the properties, methods, and events common to all ASP.NET server controls. These include the methods and events that determine and govern the life cycle of the control, plus a few properties such as ID, UniqueID, Parent, and ViewState and the collection of child controls named Controls.

The WebControl class derives from Control and adds extra properties and methods, mostly regarding control styles that affect rendering. These properties include ForeColor, BackColor, Font, Height, and Width. WebControl, in particular, is the base class for the family of Web server controls in ASP.NET.

When developing a new ASP.NET control, there's just one guideline to follow. If your control renders a user interface, you should derive it from WebControl. If you're authoring a component that doesn't provide specific user-interface features, you're better off using Control as your base class. Although these rules are effective in most cases, there might be exceptional situations in which you would reasonably do otherwise. For example, you can derive from Control if you want to provide a subset of the user-interface features.

When building composite controls—that is, controls designed by aggregating multiple controls together—you might want to use CompositeControl as the base class. You should never use UserControl, on the other hand, as a base class for a custom control.

## Related Interfaces

Depending on the functionality of your control, you might have to implement additional interfaces. Typically, a server control implements some of the following interfaces:

- **INamingContainer** This interface, also referred to as a *marker interface*, doesn't contain methods—it simply notifies the ASP.NET runtime that the control that exposes it should be treated as a naming container. Child controls contained within a naming container control have their `UniqueID` property prefixed with the ID of the container. The naming container, therefore, acts as a namespace and guarantees the uniqueness of the control's client IDs within the specified naming scope. (Note that if the `ClientIDMode` property is set to `Static`, this warranty just ceases.) The use of the `INamingContainer` interface is essential if you're writing composite controls or controls that include templates.

- **IPostBackDataHandler** The interface is needed whenever your control has to examine postback data. If the user can execute actions that affect the state of the control, you need to look into the postback data. For example, a `TextBox` control stores its configuration in the view state but also needs to read how the user typed in through the browser. This scenario is just where the `IPostBackDataHandler` interface fits in. The method `LoadPostData` lets controls examine posted values. The interface is also helpful if you need to raise events on the server based on changes to the data (method RaisePostDataChanged). Again, the TextBox is the perfect sample control; if the data changed between postbacks, the TextChanged event is also raised.

- **IPostBackEventHandler** The interface serves to capture a client-side postback event (for example, a click). Upon postback, after raising data change events, the ASP.NET runtime looks for a server control whose UniqueID property matches the name of a posted value (for example, the name of the clicked button). If a match is found and the control implements IPostBackEventHandler, ASP.NET invokes the RaisePostBackEvent method on the control. RaisePostBackEvent is the only method defined on the IPostBackEventHandler interface. What a particular control does within the RaisePostBackEvent method can vary quite a bit. The Button control—a simple control that implements this interface—fires its Click event when ASP.NET invokes the RaisePostBackEvent method.

## Choosing a Rendering Style

For an ASP.NET server control, the sole purpose in life is outputting markup text. The control's object model and the system infrastructure it leverages serve to determine the contents to output, but the whole life cycle of controls (and host pages) inevitably ends with the rendering step. There are various ways for a server control to render out.

## The Render Method

Typically, an ASP.NET control renders out through the Render method. To take total control of the control's rendering, you therefore override the Render method and write markup code to the specified HTML text writer object:

```
protected override void Render(HtmlTextWriter writer)
```

The HTML text writer object is a sort of buffer where you can accumulate all the text to be output—nearly the same as a string builder. You can compose markup using the methods of the HtmlTextWriter object or by building plain strings. Writing to the text writer is indeed the fastest way for controls to generate their markup, but unfortunately it doesn't result in easily readable code. If you take this route for a reasonably complex control, your final code will look like an intricate mess of nested if-then-else statements. Your code will be hard to read and maintain.

There's another aspect to consider about direct markup output. Consider the following code snippet:

```
protected override void Render(HtmlTextWriter writer)
{
    writer.Write("<input type="text" id="TextBox1" />");
}
```
