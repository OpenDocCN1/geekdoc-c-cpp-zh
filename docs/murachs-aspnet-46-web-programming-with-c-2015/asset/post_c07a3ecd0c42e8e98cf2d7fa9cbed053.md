
## The starting code for a new content page that uses Site.Master

```asp
<%@ Page Title="" Language="C#" MasterPageFile="~/Site.Master"
AutoEventWireup="true" CodeBehind="Order.aspx.cs"
Inherits="Ch09Cart.Order" %>

<asp:Content ID="Content1" ContentPlaceHolderID="headPlaceholder"
runat="server"></asp:Content>

<asp:Content ID="Content2" ContentPlaceHolderID="mainPlaceholder"
runat="server"></asp:Content>

<asp:Content ID="Content3" ContentPlaceHolderID="footerPlaceholder"
runat="server"></asp:Content>
```

## Two ways to add a content page to a project

- Right-click on the master page in the Solution Explorer, then choose Add Content Page. The new content page will be named WebFormnumber.aspx by default.
- Right-click on the project in the Solution Explorer and select Add → Web Form with Master Page. Then, enter a name for the content page in the resulting dialog box and click OK. In the Select a Master Page dialog box that appears, select the master page you want to use and click OK.

## How to convert a regular ASP.NET page to a content page

- Add a MasterPageFile attribute to the Page directive and set its value to the URL of the master page. You can also add an optional Title attribute to the Page directive.
- Add one or more Content controls outside the html element. For each Content control, set its ContentPlaceHolderID attribute to the correct content placeholder of the master page. Then, move the original contents of the page inside the Content controls.
- If the head element contains other elements the page needs, like link or script elements, add a Content control and set its ContentPlaceHolderID to the content placeholder that’s in the master page’s head element. Then, move the needed elements inside this control.
- Delete everything that’s outside the Content controls except the Page directive.

## Description

- The aspx for a content page contains a Page directive and one or more Content controls.
- The Page directive includes a MasterPageFile attribute that specifies the name of the master page, and a Title attribute that works like the title element of the head element.
- The Content controls correspond to the placeholders of the master page. Then, you enter the content for the page within these Content controls.

attribute of the page in the Page_PreInit method. Note, however, that the Web Forms Designer doesn't support either of these techniques, so you won't be able to view or edit the content pages in Design view.

## How to add content to a page

Figure 9-5 shows how a content page appears in Design view when you use Bootstrap to format the page. As you can see, the master page elements are displayed along with the contents of the Content controls for the content placeholder in the body of the master page. However, the display isn't formatted the way it will look in a browser. Because of that, you'll need to display the page in a browser to be sure it looks the way you want it to.

Note that if you're not using Bootstrap or a similar framework to format a page, Design view will give you a more accurate representation of what the page will look like with the master page content. Regardless of that, you should know that you can't edit any of the master page elements from this view.

To add content to a content page, you use the same techniques that you use for adding content to any other page. You can enter text, HTML elements, and server controls directly into Source view, or you can drag elements or controls from the Toolbox to the content area in either Source or Design view. Just be sure that the elements are going into the Content control. In this figure, for example, you can see the aspx code for the Content control in the main element of the Cart page after three controls have been added to it.

If you work with a master page that has more than one content placeholder in the body element, there will be a separate Content control in the content page for each placeholder. For instance, a master page might have one placeholder in its header element, one in its main element, and another in its footer element. Then, when you add content to a content page, you need to make sure you're adding the right content to the right Content control.

## The beginning of the Cart page in Design view

![](img/5cb033197cf93d63092d2de16fc45438_340_0.png)

## The aspx code for the controls in the Content control

```asp
<asp:Content ID="mainContent" ContentPlaceHolderID="mainPlaceHolder"
runat="server">
<asp:ListBox ID="lstCart" runat="server"></asp:ListBox>
<asp:Button ID="btnRemove" runat="server"
Text="Remove Item" OnClick="btnRemove_Click" CssClass="btn" />
<asp:Button ID="btnEmpty" runat="server"
Text="Empty Cart" OnClick="btnEmpty_Click" CssClass="btn" />
...
</asp:Content>
```

## Description

- To add content to a content page, you add text, HTML elements, or server controls in Source view or Design view, just as you would for any other page. Just be sure that what you add is within the right Content control.
- When you display a content page in Design view, the elements from the master page are displayed, but you can’t edit them.
- If you’re using Bootstrap to format your web page as shown above, the display in Design view probably won’t look right. In that case, you can preview the page in a browser.
- If you’re not using Bootstrap or another framework to format your web page, you should be able to see a more accurate representation of how the content page appears within the master page in Design view.

## How to customize content pages

In many applications, you'll want a basic look and feel for the application as a whole, but you'll want to be able to customize individual pages or groups of pages. One way to do that is with _nested master pages_, which are master pages that are also content pages for other master pages. The problem with nested master pages is that they can quickly become confusing and hard to maintain. For this reason, this topic will present two other ways to customize individual pages.

## How to add default content to a master page

_Default content_ is a good way to handle scenarios where most of the pages of an application will be the same, but a few pages will need to make some changes to the master page content. For example, you may want to remove the navigation menu from the checkout pages. Or, you may want to put a login button in the header of some but not all of the pages in an application. Figure 9-6 shows how to add two types of default content to a master page. First, if you add a title element to the head element in the master page, that title will be displayed in the browser's title bar or tab for all pages, unless it's overridden.

Second, if you add content in a placeholder on a master page, that content will be displayed in all pages, unless it's overridden. In the example in this figure, the default content in the placeholder is a Label control that will be used to display the number of days until Halloween.

## How to display and override the default content on a content page

Figure 9-6 also shows how to display and override two types of default content on the master page. First, you can override the title by coding the Title attribute of the Page directive for a content page. If you don't override it, the value of the title element in the master page will be displayed.

Second, you can display the default content in a placeholder by deleting the Content control that's associated with it from the content page. In contrast, if you want to override the default content, you can add the content you want displayed to the associated Content control. Or, you can leave the Content control empty if you don't want any content displayed.

An easy way to work with the Content control for a placeholder is to use the placeholder's smart tag menu from the content page. In this figure, for example, you can see the menu that's displayed when a Content control is associated with a placeholder. In this case, you can select the Default to Master's Content command to delete the Content control so the default content on the master page will be displayed. Once the Content control is deleted, the command on this menu changes to Create Custom Content. You can use this command to add another Content control for the placeholder if necessary.
