
## Using UpdateProgress

The UpdateProgress control, as shown in the earlier example, enables you to display a progress message to the user while a partial-page postback is in operation. You use the ProgressTemplate property to supply an ITemplate for the progress display. You will typically use the <ProgressTemplate> child element of the control to do this.

You can place multiple UpdateProgress controls on a page by using the AssociatedUpdatePanelID property to associate the control with a specific UpdatePanel. If this is not set (the default), the UpdateProgress template will be displayed for any partial-page postback, regardless of which UpdatePanel causes it.

When a partial-page postback occurs, there is a delay before the UpdateProgress template is displayed. This delay is configurable through the DisplayAfter property, which is an int that specifies the delay in milliseconds. The default is 500 milliseconds.

Finally, you can use the Boolean DynamicLayout property to specify whether space is allocated for the template before it is displayed. With the default value of true for this property, space on the page is dynamically allocated, which may result in other controls being moved out of the way for an inline progress template display. If you set this property to false, space will be allocated for the template before it is displayed, so the layout of other controls on the page will not change. You set this property according to the effect you want to achieve when displaying progress. For a progress template that is positioned by using absolute coordinates, as in the earlier example, you should leave this property set to the default value.

## Using Extender Controls

The core ASP.NET AJAX download includes a class called ExtenderControl. The purpose of this control is to enable you to extend (that is, add functionality to) other ASP.NET server controls. This is used extensively in the Ajax Control Toolkit to great effect, and you use the ASP.NET AJAX Server Control Extender project template to create your own extended controls. ExtenderControl controls all work similarly in that they add properties to existing controls, target controls, and add further configuration. The extender then emits client-side code to add functionality.

To see this in action in a simple example, create a new Web Form named ExtenderDemo.aspx, and then add the following code:

```
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="ExtenderDemo.aspx.cs"
    Inherits="ProCSharpAjaxSample.ExtenderDemo" %>
<!DOCTYPE html>
<html>
<head>
    <title>Color Selector</title>
</head>
<body>
    <form id="form1" runat="server">
    <asp:ScriptManager ID="ScriptManager1" runat="server" />
    <div>
    <asp:UpdatePanel runat="server" ID="updatePanel1">
    <ContentTemplate>
    <span style="display: inline-block; padding: 2px;">My favorite color is:
    <asp:Label runat="server" ID="favoriteColorLabel" Text="green"
    Style="color: #00d400; display: inline-block; padding: 2px;
    width: 70px; font-weight: bold;" />
    <ajaxToolkit:DropDownExtender runat="server" ID="dropDownExtender1"
    TargetControlID="favoriteColorLabel"
    DropDownControlID="colorDropDownList"
    />
    <asp:Panel ID="colorDropDownList" runat="server"
    Style="display: none; visibility: hidden; width: 60px;
    padding: 8px; border: double 4px black; background-color: #ffffdd;
    font-weight: bold;">
<asp:LinkButton runat="server" ID="OptionRed" Text="red"
OnClick="OnSelect" Style="color: #FF0000;" /><br />
<asp:LinkButton runat="server" ID="OptionOrange" Text="orange"
OnClick="OnSelect" Style="color: #Dd7700;" /><br />
<asp:LinkButton runat="server" ID="OptionYellow" Text="yellow"
OnClick="OnSelect" Style="color: #DdDd00;" /><br />
<asp:LinkButton runat="server" ID="OptionGreen" Text="green"
OnClick="OnSelect" Style="color: #00Dd00;" /><br />
<asp:LinkButton runat="server" ID="OptionBlue" Text="blue"
OnClick="OnSelect" Style="color: #0000Dd;" /><br />
<asp:LinkButton runat="server" ID="OptionPurple" Text="purple"
OnClick="OnSelect" Style="color: #Dd00ff;" />
</asp:Panel>
</ContentTemplate>
</asp:UpdatePanel>
</div>
</form>
</body>
</html>
```

You also need to add the following event handler to the code-behind (code file ProCSharpAjaxSample/ExtenderDemo.aspx.cs):

```
protected void OnSelect(object sender, EventArgs e)
{
    favoriteColorLabel.Text = ((LinkButton)sender).Text;
    favoriteColorLabel.Style["color"] = ((LinkButton)sender).Style["color"];
}
```

As shown in Figure 40-30, not much is visible in the browser at first, and the extender seems to have no effect.

However, when you hover over the text that reads “green,” a drop-down dynamically appears, as shown in Figure 40-31.

When you click one of the links in the drop-down list, the text changes accordingly (after a partial-page postback operation).

Note two important points about this simple example:

- It was extremely easy to associate the extender with target controls.
- The drop-down list was styled using custom code—meaning you can place whatever content you like in the list. This simple extender is a great, and easy, way to add functionality to your web applications.

The extenders contained in the AJAX Control Toolkit are continuously being added to and updated. If you installed it using NuGet, you’ll be automatically informed when a new version is available.

In addition to the extender controls that are supplied by the AJAX Control Toolkit, you can create your own. To create an effective extender, you must use the AJAX Library. However, a discussion of this scripting library is not part of this book.

![](img/9fdff676649c44eb6299d9627f96c2c3_1341_0.png)

FIGURE 40-30

![](img/9fdff676649c44eb6299d9627f96c2c3_1341_1.png)

FIGURE 40-31

## ASP.NET Application Services

ASP.NET AJAX includes three specialized web services that you can use to access ASP.NET application services. These services are accessed through the following client-side classes:

- Sys.Services.AuthenticationService—This service includes methods to log in or log out a user or determine whether a user is logged in.

- Sys.Services.ProfileService—This service enables you to get and set profile properties for the currently logged-on user. The profile properties are configured in the web.config file for the application.

- Sys.Services.RoleService—This service enables you to determine role membership for the currently logged-on user.

Used properly, these classes enable you to implement extremely responsive user interfaces that include authentication, profile, and membership functionality. A discussion of these services is beyond the scope of this chapter, but you should be aware of them—and they are well worth investigating.

## SUMMARY

In this chapter you looked at several advanced techniques for creating ASP.NET pages and web applications. You've seen how you can use ASP.NET AJAX to enhance ASP.NET web applications. ASP.NET AJAX contains a wealth of functionality that makes websites far more responsive and dynamic and can provide a much better user experience.

First, you learned about the ASP.NET Web Forms page model, the event model, and how to find out about these events by using tracing. The page events are most important understanding ASP.NET Web Forms. You then looked at master pages, and how to provide a template for the pages of your website, which is another way to reuse code and simplify development.

You've seen validation using ASP.NET validation controls, and you took a brief look at security and how you can implement forms-based authentication on your websites with minimal effort based on the APIs shown in the previous chapter.

Next, you investigated data controls and how easy it is to access the Entity Framework. Then, the ObjectDataSource illustrated some more flexible use. In the last part of this chapter, you learned about ASP.NET AJAX, Microsoft's implementation of Ajax.

The next chapter is about another ASP.NET framework: ASP.NET MVC. Unlike Web Forms, with ASP.NET MVC it's necessary to deal with HTML and JavaScript, and to use .NET for server-side functionality. Because of a clear separation between the UI, functionality, and data access, unit testing is easier with ASP.NET MVC.
