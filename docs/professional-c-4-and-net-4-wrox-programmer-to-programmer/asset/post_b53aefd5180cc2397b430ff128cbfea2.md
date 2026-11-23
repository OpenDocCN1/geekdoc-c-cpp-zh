
using System;
public enum Suit
{
    Club, Diamond, Heart, Spade
}

code snippet PCSUserCWebApp1/App_Code/Suit.cs

The PCSUserC1 class needs a member variable to hold the suit type, currentSuit:

```
public partial class PCSUserC1 : System.Web.UI.UserControl
{
    protected Suit currentSuit;
}
```

code snippet PCSUserCWebApp1/PCSUserC1.ascx.cs

And a property to access this member variable, Suit:

```
public Suit Suit
{
    get
    {
        return currentSuit;
    }
    set
    {
        currentSuit = value;
        suitPic.ImageUrl = "~/Images/" + currentSuit.ToString() + ".bmp";
        suitLabel.Text = currentSuit.ToString();
    }
}
```

The set accessor here sets the URL of the image to one of the files you copied earlier, and the text displayed to the suit name.

## Accessing the New Property

Next, you must add code to Default.aspx so that you can access this new property. You could simply specify the suit using the property you have just added (if you compile the project the options will even appear in IntelliSense for you):

```
<PCS:UserC1 Runat="server" Id="myUserControl" Suit="diamond"/>
```

code snippet PCSUserCWebApp1/Default.aspx

The ASP.NET processor is intelligent enough to get the correct enumeration item from the string provided. To make things a bit more interesting and interactive, though, you will use a radio button list to select a suit:

```
<form id="form1" runat="server">
    <div>
        <asp:UserC1 Id="myUserControl" runat="server" />
        <asp:RadioButtonList Runat="server" Id="suitList" AutoPostBack="True">
            <asp:ListItem Value="Club" Selected="True">Club</asp:ListItem>
            <asp:ListItem Value="Diamond">Diamond</asp:ListItem>
            <asp:ListItem Value="Heart">Heart</asp:ListItem>
            <asp:ListItem Value="Spade">Spade</asp:ListItem>
        </asp:RadioButtonList>
    </div>
</form>
```

You also need to add an event handler for the SelectedIndexChanged event of the list, which you can do simply by double-clicking the radio button list control in Design view.

Note that you have set the AutoPostBack property of this list to True, because the suitlist_SelectedIndexChanged() event handler won't be executed on the server unless a postback is in operation, and this control won't trigger a postback by default.

The suitlist_SelectedIndexChanged() method requires the following code in Default.aspx.cs:

```csharp
public partial class Default
{
    protected void suitlist_SelectedIndexChanged(object sender, EventArgs e)
    {
        myUserControl.Suit = (Suit)Enum.Parse(typeof(Suit),
        suitlist.SelectedItem.Value);
    }
}
```

code snippet PCSUserCWebApp1/Default.aspx.cs

You know that the Value attributes on the <ListItem> elements represent valid values for the suit enumeration you defined earlier, so you simply parse these as enumeration types and use them as values of the Suit property of your user control. You cast the returned object enum type to Suit using simple casing syntax, because this cannot be achieved implicitly.

Now you can change the suit when you run your web site (see Figure 41-2).

![](img/70ec1e507fa16a933b9a183760a019c9_1251_0.png)

FIGURE 41-2

Now that you have created your user control, you can use it in any other web page simply by using the <asp:Register /> directive and the two source code files (PCSUserC1.ascx and PCSUserC1.ascx.cs) you have created for the control.

## User Controls in PCSDemoSite

In PCSDemoSite, the meeting room booker web site from the previous chapter has been converted into a user control for ease of reuse. To see the control, you have to log in to the site as User1, with password User1!!, and navigate to the Meeting Room Booker page, as shown in Figure 41-3. (You learn how the logging-in system works later in this chapter, in the “Security” section.)

![](img/70ec1e507fa16a933b9a183760a019c9_1252_0.png)

FIGURE 41-3

Apart from the obvious change in style, which is achieved by themes, as you see later in this chapter, the major modifications are as follows:

- The username is automatically taken from user details.
- There is no extra data display at the bottom of the page, and corresponding DataBind() calls are removed from the code behind.
- There is no result label beneath the control — the user gets enough feedback by seeing events added to the calendar and event list, without being told that event addition was successful.
- The page containing the user control uses navigation controls and a master page.

The code modifications to achieve all this are remarkably simple. You won’t look at them here, but you will come back to this control later in this chapter.

## Custom Controls

Custom controls go a step beyond user controls in that they are entirely self-contained in C# assemblies, requiring no separate ASP.NET code. This means that you don't need to go through the process of assembling a user interface (UI) in an .aspx file. Instead, you have complete control over what is written to the output stream, that is, the exact HTML generated by your control.

In general, it will take longer to develop custom controls than user controls because the syntax is more complex, and you often have to write significantly more code to get results. A user control may be as simple as a few other controls grouped together, as you have seen, whereas a custom control can do just about anything and short of making you a cup of coffee.

## Creating and Referencing Custom Controls

To get the most customizable behavior for your custom controls, you can derive a class from System.Web.UI.WebControls.WebControl. If you do this, you are creating a full custom control. Or, you can extend the functionality of an existing control, creating a derived custom control. Finally, you can group existing controls together, much as you did in the last section but with a more logical structure, to create a composite custom control.

Wherever you create can be used in ASP.NET pages in pretty much the same way. All you need to do is place the generated assembly in a location where it can be found by the web site or application that uses it, and register the element names to use with the <%@ Register %> directive. For this location, you have two options: you can either put the assembly in the bin directory of the web site or application, or place it in the GAC if you want all web sites and applications on the server to have access to it. Or, if you are just using a user control on a single web site, you can just put the .cs file for the control in the App_Code directory for the site.

The <%@ Register %> directive takes a slightly different syntax for custom controls:

```
<%@ Register TagPrefix="PCS" Namespace="PCS.CustomWebControls" Assembly="PCSCustomWebControls" %>
```

You use the TagPrefix option in the same way as before, but you don't use the TagName or Src attributes. This is because the custom control assembly you use may contain several custom controls, and each of these will be named by its class, so TagName is redundant. Plus, because you can use the dynamic discovery capabilities of the .NET Framework to find your assembly, you simply have to name it and the namespace in it that contains your controls.

In the previous line of code, you are instructing the program to use an assembly called PCSCustomWebControls.dll with controls in the PCSCustomWebControls namespace, and use the tag prefix PCS. If you have a control called Control1 in this namespace, you could use it with the ASP.NET code:

```
<%@ Control Runat="server" ID="MyControl" />
```

The Assembly attribute of the <%@ Register %> directive is optional — if you have custom controls in the App_Code directory of your site, you can omit this, and the web site will look at code here for controls. One thing though — the Namespace attribute is not optional. You must include a namespace in code files for custom controls, or the ASP.NET runtime will not be able to find them.

With custom controls, it is also possible to reproduce some of the control nesting behavior that exists in list controls, for example, the way that you can nest <asp:ListItem> controls inside a list control to populate the list:

```
<asp:DropDownList ID="roomList" Runat="server" Width="160px">
    <asp:ListItem Value="1">The Happy Room</asp:ListItem>
    <asp:ListItem Value="2">The Angry Room</asp:ListItem>
    <asp:ListItem Value="3">The Depressing Room</asp:ListItem>
    <asp:ListItem Value="4">The Puked Out Room</asp:ListItem>
</asp:DropDownList>
