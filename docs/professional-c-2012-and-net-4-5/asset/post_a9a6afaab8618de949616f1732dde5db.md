
A resources expression starts with `<%$ Resources:`. Resources are covered in detail in Chapter 28, “Localization.”

ASP.NET comes with several expression types. AppSettings expressions read application configuration values from the configuration file, ConnectionString expressions read connection strings from the configuration file, and RouteUrl and RouteValue expressions use the URL link to get values from the route.

To edit expressions of the various types, select the Properties window from the design editor, and then open the Expressions editor, shown in Figure 40-4.

![](img/9fdff676649c44eb6299d9627f96c2c3_1309_0.png)

FIGURE 40-4

## Server-Side Controls

So far, you have seen two web server controls: DropDownList and Button. There are many more, of course, and they are grouped in the toolbar within categories. Most of these categories are covered in this chapter.

The Standard category in the toolbar contains not only simple controls such as Button, Label, DropDownList, CheckBox, and ListBox, which are easily represented in HTML, but also controls with more complex HTML, such as Table, Calendar, MultiView, and Wizard. MultiView also enables defining different views that can be selected based on different options (e.g., different views depending on whether the user is logged in), and the Wizard enables the user to complete a process step by step.

The Data category contains controls to both display data (Repeater, FormView, GridView) and access data (EntityDataSource, ObjectDataSource, SiteMapDataSource).

The Validation category contains validator controls that enable checking user input for both client-side and server-side code. The RequiredFieldValidator requires user input, the RangeValidator checks user information from a specified range of values, and the CompareValidator not only checks whether a newly entered password matches the one in another field, but also verifies whether the input conforms to a date or a currency value. With the RegularExpressionValidator, regular expressions can be specified to validate user input.

The Navigation category contains Menu, SiteMapPath, and Tree controls that enable creating a navigation structure for the user.

The Login category contains controls for security-related tasks. The Login control enables entering the username and password, and makes use of the Membership API. A user can register with the CreateUserWizard control, change and recover the password with ChangePassword and PasswordRecovery, and display the state of authentication with LoginName, LoginStatus, and LoginView controls.

The WebParts category contains controls for building dynamic web applications. With controls from this category, users can select what Web parts should be displayed, and move Web parts between different zones.

The AJAX Extensions category contains controls that make it easy, with the server-side control model of ASP.NET Web Forms, to use AJAX features without the need to write JavaScript code. ScriptManager, UpdatePanel, and Timer controls belong to this category.

Finally, the HTML category contains controls that by default do not have any server-side functionality. Simple HTML controls are in this category such as Input (Button), Input (Text), and textarea. There’s also a way to use these controls from server-side code by applying the attribute runat="server". With server-side functionality, the types for these controls are defined in the namespace System.Web.UI.HtmlControls. Unlike the web server controls (namespace System.Web.UI.WebControls), these controls have server-side properties and names that conform to the functions of client-side scripting code accessing the HTML DOM.

## MASTER PAGES

Many web applications contain some parts that are shared across all of the pages. With ASP.NET Web Forms, master pages can be used to handle this behavior. Using master pages, the content pages do not return the complete HTML code. Content pages only define the parts of the page that should be placed within the master page. A master page defines the places where a content page should dock into using content placeholders. With these content placeholders, the master page can also define defaults if the content page doesn’t supply content.

## Creating a Master Page

This section adds a master page named Company.Master to the sample web application. The Visual Studio 2012 template creates a master page with one ContentPlaceHolder control in the head section, and one ContentPlaceHolder control in the body section. The content placeholder in the head section enables the content page to add scripting code or stylesheets to the page. With the code snippet shown next, multiple ContentPlaceHolder controls are added to the body section, along with some HTML code.

Looking at the code of the master page in the example, note that a master page starts with the Master directive. This is very similar to the Page directive used with web pages. However, master pages with the Master file extension are never requested by the client. Indeed, a forbidden handler is defined with the handler mappings if a master file is requested. Instead, the client requests an ASPX page, and the ASPX page handler uses a master page to generate the HTML code for the client. The <html> root element, including head, body, and form, are defined within the master page, not with content pages that use a master page. You can add HTML and web server controls to master pages in the same way that you do with web pages.

What’s special about the content of master pages are the ContentPlaceHolder controls. The example code defines ContentPlaceHolder controls with the IDs topContent, leftContent, and mainContent. These are the parts that can be replaced by content pages. The master page can also supply default content. This is shown with the ContentPlaceHolder control named leftContent. Here, a nav element is defined with a list of navigation items. This list is shown in content pages if the content page doesn’t add its own content for this content placeholder.

```
<%@ Master Language="C#" AutoEventWireup="true" CodeBehind="Company.master.cs"
    Inherits="MeetingRoom.Company" %>

<!DOCTYPE html>

<html>
<head runat="server">
    <link rel="stylesheet" type="text/css" href="Company.css" />
    <title>@Title</title>
    <asp:ContentPlaceHolder ID="head" runat="server">
    </asp:ContentPlaceHolder>
</head>
<body>
    <form id="form1" runat="server">
    <div class="top">
    <h1 class="Professional C# 2012 Demo Web Applications"></h1>
    </div>
    <div class="top2">
    <asp:ContentPlaceHolder ID="topContent" runat="server">
    </asp:ContentPlaceHolder>
    </div>
    <div class="left">
    <!-- Navigation Controls -->
    <nav>
    <asp:ContentPlaceHolder ID="leftContent" runat="server">
    <ul>
    <li>
    <ul>
    <li>Reserve Room</li>
    <li>Show Rooms</li>
    </ul>
    </li>
    <li>About</li>
    </ul>
    </nav>
    </asp:ContentPlaceHolder>
    </div>
    <div class="main">
    <asp:ContentPlaceHolder ID="mainContent" runat="server">
    </asp:ContentPlaceHolder>
    </div>
    <div class="bottom">
    <div class="innovation">
    <div>http://www.wrox.com/</div>
    </div>
    </div>
    </form>
    </body>
    </html>
```

As shown in Figure 40-5, the design view of Visual Studio shows the look of the page, along with the CSS file that is applied to the master page.

![](img/9fdff676649c44eb6299d9627f96c2c3_1311_0.png)

## Using Master Pages

To use a master page, Visual Studio 2012 includes the template Web Form Using Master Page. With this item template, a master page can be selected upon creating the page. The Page directive of the generated page just defines the additional attribute MasterPageFile to reference the selected master page. Other than the Page directive, the page only contains Content controls. The Content controls define what is replaced from the master page. With the ContentPlaceHolderID property, the Content control references the ContentPlaceholder control to define the content to replace.

```
<%@ Page Title="" Language="C#" MasterPageFile="Company.Master"
AutoEventWireup="true" CodeBehind="ReserveRoom.aspx.cs"
Inherits="MeetingRoom.ReserveRoom" %>
<%@ MasterType VirtualPath="~/Company.Master" %>
<asp:Content ID="Content1" runat="server" ContentPlaceHolderID="head">
</asp:Content>
<asp:Content ID="Content2" runat="server" ContentPlaceHolderID="topContent">
</asp:Content>
<asp:Content ID="Content3" runat="server" ContentPlaceHolderID="mainContent">
</asp:Content>
```

> NOTE The sample page uses the master page by applying the MasterPageFile attribute with the Page directive. Other options to reference a master page include defining it globally in the configuration file, or programmatically within a page event. In the web.config configuration file, the page element uses the MasterPageFile attribute to indicate where a master page can be set globally. This setting can be overridden with the Page directive in the page, or using code-behind. Using code-behind, a master page can be set in the Page_PreLoad event handler (this is the latest point at which the MasterPageFile property can be set). Applying this setting programmatically, it is possible to use different master page files depending on some requirements, such as different partners and different contracts, or offering a different master page for mobile devices.

By default, Content controls are created for all these placeholders where the master page doesn't create default content. To replace the default content, you can access the design view of the web page to use the smart tags from the controls to replace content.

With the sample web page, the content of the mainContent is replaced with a DropDownList as it has been used in a previous example:

```
<asp:Content ID="Content3" runat="server" ContentPlaceHolderID="mainContent">
<div>
<asp:DropDownList ID="DropDownListMeetingRoom" runat="server"
OnSelectedIndexChanged="OnRoomSelection" Width="165px" AutoPostBack="True">
<asp:ListItem>Select...</asp:ListItem>
<asp:ListItem>Havelka</asp:ListItem>
<asp:ListItem>Pricke1</asp:ListItem>
<asp:ListItem>Prickel</asp:ListItem>
<asp:ListItem>Landkammer</asp:ListItem>
<asp:ListItem>Sperl</asp:ListItem>
<asp:ListItem>Wex</asp:ListItem>
<asp:ListItem>Wes</asp:ListItem>
</asp:DropDownList>
<br />
<br />
<asp:Label ID="LabelSelectedRoom" runat="server" Text=""></asp:Label>
<br />
<br />
<asp:Button ID="Button1" runat="server" Text="Submit" />
</div>
</asp:Content>
```
