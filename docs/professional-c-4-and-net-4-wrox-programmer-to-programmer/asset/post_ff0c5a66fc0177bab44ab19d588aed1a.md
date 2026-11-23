
You can create controls that should be interpreted as being children of other controls in a very similar way to this. This is one of the more advanced techniques that you won't be looking at in this book.

## Custom Control Sample

Now it's time to put some of this theory into practice. You will use a single web site called PCSCustomWebSite1 in the C:\ProgSharp\Chapter41 directory (made using the empty web site template), with a custom control in its App_Code directory to illustrate a simple custom control. The control here will be a multicolored version of the existing Label control, with the ability to cycle through a set of colors for each letter in its text.

The code for the control, RainbowLabel, in the file App_Code\RainbowLabel.cs, starts with the following using statements:

```
using System.Drawing;
using System.Web.UI;
using System.Web.UI.WebControls;
```

The System.Drawing namespace is required for the Color enumeration, and the Web namespaces for the ASP.NET control references. The class maintains an array of colors to use for letters in its text in a private Color array called colors:

```
namespace PCSCustomWebControls
{
    public class RainbowLabel : Label
    {
        private Color[] colors = new Color[] {Color.Red,
            Color.Orange,
            Color.Yellow,
            Color.GreenYellow,
            Color.Blue,
            Color.Indigo,
            Color.Violet};
    }
}
```

Also notice that the namespace PCSCustomWebControls is used to contain the control. As discussed earlier, this is necessary so that web pages can reference the control correctly.

To enable color cycling, you also store an integer offset value in a private offset property:

```
private int offset
{
    get
    {
        object rawOffset = ViewState["_offset"];
        if (rawOffset != null)
        {
            return (int)rawOffset;
        }
        else
        {
            ViewState["_offset"] = 0;
            return 0;
        }
    }
    set
    {
        ViewState["_offset"] = value;
    }
}
```

Note that this property isn't as simple as just storing a value in a member field. This is due to the way ASP.NET maintains state, as discussed in the previous chapter. Controls are instantiated on each postback operation, so to store values you must make use of view state. This is easy to access — you simply use the ViewState collection, which can store any object that is serializable. Otherwise, offset would revert to its initial value between each postback.

To modify offset, you use a method called Cycle():

```
public void Cycle()
{
    offset = offset + 1;
}
```

This simply increments the value stored in the view state for offset.

Finally, you come to perhaps the most important method override for any custom control — Render(). This is where you output HTML, and as such it can be a very complicated method to implement. If you were to take into account all the browsers that may view your controls, and all the variables that could affect rendering, this method could get very big. Fortunately, for this example, it's quite simple:

```
protected override void Render(HtmlTextWriter output)
{
    string text = Text;
    for (int pos = 0; pos < text.Length; pos++)
    {
        int rgb = colors[(pos + offset) % colors.Length] & 0xFFFFFF;
        output.Write(string.Format(
            "<font color=\"#{0:X6}\">{1}</font>", rgb, text[pos]));
    }
}
```

This method gives you access to the output stream to display your control content. There are only two cases where you don't need to implement this method:

- When you are designing a control that has no visual representation (usually known as a component)
- When you are deriving from an existing control and don't need to change its display characteristics

Custom controls can also expose custom methods, raise custom events, and respond to child controls (if any). In the case of RainbowLabel, you don't have to worry about any of this.

Next, you need to add a web page, Default.aspx, and add code to view the control and provide access to Cycle(), as follows:

```
<%@ Register TagPrefix="pcs" Namespace="PCSCustomWebControls" %>
...
```

```
<form id="form1" runat="server">
    <div>
        <asp:Label runat="server" ID="rainbowLabel1"
            Text="Multicolored label" />
        <asp:Button Runat="server" ID="cycleButton" Text="Cycle colors"
            OnClick="cycleButton_Click" />
    </div>
</form>
```

The required code in Default.aspx.cs is simply this:

```
protected void cycleButton_Click(object sender, EventArgs e)
{
    rainbowLabel1.Cycle();
}
```

code snippet PCSCustomWebSite1/Default.aspx.cs

Now you can view the sample and cycle the colors in the sample text, as shown in Figure 41-4.

![](img/70ec1e507fa16a933b9a183760a019c9_1256_0.png)

FIGURE 41-4

You can do a lot more with custom controls; indeed, the possibilities are practically limitless, but you will have to experiment with these possibilities on your own.

## MASTER PAGES

Master pages provide an excellent way to make your web sites easier to design. Putting all (or at least most) of your page layout in a single file allows you to concentrate on the more important things for the individual web pages of your site.

Master pages are created in files with the extension .master, and can be added via the Website → Add New Item ... menu item, like any other site content. At first glance, the code generated for a master page is much like that for a standard .aspx page:

```
<%@ Master Language="C#" AutoEventWireup="true"
    CodeFile="MyMasterPage.master.cs" Inherits="MyMasterPage" %>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
    "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title>Title</title>
    <asp:ContentPlaceHolder id="head" runat="server">
    </asp:ContentPlaceHolder>
</head>
<body>
    <form id="form1" runat="server">
    <div>
        <asp:ContentPlaceHolder ID="ContentPlaceHolder1" runat="server">
        </asp:ContentPlaceHolder>
    </div>
    </form>
</body>
</html>
```

The differences are:

- A <%@ Master %> directive is used instead of a <%@ Page %> directive, although the attributes are the same.
- A ContentPlaceHolder control with an ID of head is placed in the page header.
- A ContentPlaceHolder control with an ID of ContentPlaceHolder1 is placed in the page body.

The ContentPlaceHolder controls are what make master pages so useful. You can have any number of these on a page, and they are used by .aspx pages using the master page to “plug in” content. You can put default content inside a ContentPlaceHolder control, but .aspx pages can override this content.

For an .aspx page to use a master page, you need to modify the <%@ Page %> directive as follows:

```
<%@ Page Language="C#" AutoEventWireup="true" CodeFile="Default.aspx.cs"
    Inherits="_Default" MasterPageFile="~/MyMasterPage.Master"
    Title="Page Title" %>
```

Here you have added two new attributes: a MasterPageFile attribute saying which master page to use and a Title attribute that sets the content of the <title> element in the master page.

Or, when you add an .aspx page to a web site that contains master pages, you can choose to select a master page. The Add New Item Wizard contains a “Select master page” check box, and if you select this option, the next page of the wizard gives you a list of master pages to choose from in the web application. The generated code for the page will then include the MasterPageFile attribute as previously described.

The .aspx page doesn't have to contain any other code, if you want to use the default master page content. Also, you must not include a Form control, because a page may only have one of these and there is one in the master page.

.aspx pages that use a master page can contain no root-level content other than directives, script elements, and Content controls. You can have as many Content controls as you like, where each one inserts content into one of the ContentPlaceHolder controls in the master page. The only thing to look out for is to make sure that the ContentPlaceHolderID attribute of the Content control matches the ID of the ContentPlaceHolder control where you want to insert content. So, to add content into the master page shown earlier, you would simply need the following in the .aspx file:

```
<%@ Page Language="C#" MasterPageFile="~/MyMasterPage.master"
    AutoEventWireup="true" CodeFile="Default.aspx.cs" Inherits="_Default"
    Title="Untitled Page" %>
```

```
<asp:Content ID="Content1" ContentPlaceHolderID="head" Runat="Server">
</asp:Content>
<asp:Content ID="Content2" ContentPlaceHolderID="ContentPlaceHolder1"
    runat="Server">
Custom content!
</asp:Content>
```

The true power of master pages comes when you surround the ContentPlaceHolder controls in your master page with other content, such as navigation controls, site logos, and HTML. You can supply multiple ContentPlaceHolder controls for main content, sidebar content, footer text, and so on.

You can omit Content controls on a page if you do not wish to supply content for a specific ContentPlaceHolder. For example, you can remove the Content1 control from the preceding code without affecting the resultant display.

### Accessing Master Page Content from Web Pages

When you add a master page to a web page, you will sometimes need to access the master page from code in your web page. To do this, you can use the Page.Master property, which will return a reference to the master page in the form of a MasterPage object. You can cast this to the type of the master page as defined by the master page file (for the example in the previous section, this class would be called MyMasterPage). After you have this reference, you can access any public members of the master page class.

Also, you can use the MasterPage.FindControl() method to locate controls on the master page by their identifier. This enables you to manipulate content on the master page that is outside of content placeholders.

One typical use of this might be if you define a master page that is used for a standard form, with a submit button. You can locate the submit button in the child page and add an event handler for the submit button in the master page. In this way, you can provide, for example, custom validation logic in response to a form submission.
