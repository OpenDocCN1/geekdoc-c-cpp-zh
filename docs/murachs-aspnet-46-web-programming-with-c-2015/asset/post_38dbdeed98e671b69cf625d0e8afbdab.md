
## The starting code for a master page named Site.Master

```
<%@ Master Language="C#" AutoEventWireup="true" CodeBehind="Site.master.cs" Inherits="Ch09Cart.Site" %>
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <asp:ContentPlaceHolder id="head" runat="server">
    </asp:ContentPlaceHolder>
</head>
<body>
    <form id="form1" runat="server">
        <div>
            <asp:ContentPlaceHolder id="ContentPlaceHolder1" runat="server">
            </asp:ContentPlaceHolder>
        </div>
    </form>
</body>
</html>
```

## The form element of the Site.Master page after content is added

```
<form id="form1" runat="server">
    <header><img src="Images/banner.jpg" /></header>
    <aside>
        <nav>
            <asp:HyperLink runat="server" NavigateUrl="~/Home.aspx">
                Home</asp:HyperLink>
            <asp:HyperLink runat="server" NavigateUrl="~/Cart.aspx">
                Cart</asp:HyperLink>
        </nav>
    </aside>
    <main>
        <h1>Welcome to my website!</h1>
        <asp:ContentPlaceHolder ID="mainPlaceholder" runat="server">
        </asp:ContentPlaceHolder>
    </main>
    <footer>
        <asp:ContentPlaceHolder ID="footerPlaceholder" runat="server">
        </asp:ContentPlaceHolder>
    </footer>
</form>
```

## How to add a master page to a project

- Right-click on the project in the Solution Explorer, then select Add→Web Forms Master Page, enter a name for the page in the resulting dialog box, and click OK.

## Description

- A new master page starts with two content placeholder controls, but you can add more.
- Elements you add to the master page outside of a content placeholder will automatically appear on every content page that uses the master page.

## How to work with the ClientIDMode attribute

Figure 9-3 shows two versions of the Cart page after it has been updated to use a master page. Because the Cart page uses Bootstrap classes for most of its formatting, the two versions are nearly identical. If you look closely, however, you’ll see that the height of the list box is different in the two versions. In addition, the font color and weight of the label at the bottom of the page are different. That’s because the CSS rule sets that specify the minimum height for the list box and the font for the label are being applied to the second version but not the first.

To understand why this is happening, you need to know how ASP.NET creates a client id. That’s the id attribute that ASP.NET assigns to an HTML element when it renders HTML to the browser. As you have seen, ASP.NET typically uses the ID attribute of a server control as the client id. For example, a list box with an ID of “lstCart” will be rendered as a select element with an id of “lstCart”.

However, if a server control is placed inside a parent control, such as a ContentPlaceHolder control, ASP.NET uses a combination of the parent control’s ID and the server control’s ID to create the client id. You can see how this can be a problem if your CSS expects the id to be “lstCart” but ASP.NET generates an id of “mainPlaceHolder_lstCart”. And that’s what’s going on in this figure.

The good news is that you can control how a client id is created by using the ClientIDMode attribute of a page or a control. The table in this figure shows the available values for this attribute, and the code examples show the client ids that are created for a control with an id of “lstCart” when using each of the modes.

The default value of the ClientIDMode for a page is Predictable. Then, since the default value for all controls is Inherit, their mode will also be Predictable. This mode is called Predictable because you can predict the client id that ASP.NET is going to produce based on the IDs of the parent control and the server control. For instance, a control with an ID of lstCart in a placeholder with an ID of mainPlaceHolder will end up with a client id of mainPlaceHolder_lstCart.

If you are starting a web application from scratch, you’ll probably want to leave these settings alone and use the generated client ids when you write CSS and JavaScript code for your pages. But if you’re converting existing pages so they use a master page and you’ve already written the CSS for them, you may want to change the page’s ClientIDMode attribute to Static. Or, if you’re converting an older application with CSS that’s expecting the ASP.NET-generated client ids, you may want to change the ClientIDMode to AutoID. If you don’t want to change the ClientIDMode for the entire page, you can change it for individual content placeholders on the master page or for individual controls that you add to the content pages.

## A page with the ClientIDMode attribute set to Predictable and Static

![](img/5cb033197cf93d63092d2de16fc45438_336_0.png)

## Values of the ClientIDMode attribute

| Value | Description |
|---|---|
| Predictable | The client id is the name of the parent container added to the name of the server control. This is a page's default value. (For a data-bound parent control that generates multiple rows, the value of the control's ClientIDRowSuffix property is added to the end of the child control's id. If this property is blank, a sequential number is added.) |
| Static | The client id is the same as the server control ID. This can cause id conflicts, such as when there are several instances of the same user control on a page. |
| AutoID | The client id is based on the conventions of ASP.NET versions prior to 4.0. |
| Inherit | The control inherits the parent's ClientIDMode. This is the default value for a control. |

## The HTML generated for a list box with an ID of lstCart inside a content placeholder with an ID of mainPlaceHolder

### When ClientIDMode is Predictable

```
<select name="ctl100$mainPlaceHolder$lstCart"
id="mainPlaceHolder_lstCart">...</select>
```

### When ClientIDMode is Static

```
<select name="ctl100$mainPlaceHolder$lstCart"
id="lstCart">...</select>
```

### When ClientIDMode is AutoID

```
<select name="ctl100$mainPlaceHolder$lstCart"
id="ctl100_mainPlaceHolder_lstCart">...</select>
```

### Description

- A client id is the value of the HTML id attribute that will be generated for a control.
- The ClientIDMode attribute of a page or a control determines how client ids will be generated. This affects the ID selectors you use in the CSS or JavaScript for a page.

## How to create and develop content pages

Once you create a master page, you can create and develop the content pages for the master page. The topics that follow show how.

## How to create a content page

Figure 9-4 shows two ways to create a content page. Note that when you use the first technique, a page with a generic name like WebForm1 is created. Because of that, you may want to use the second technique instead. If you use this technique, though, you should know that the Add→Web Form with Master Page command won’t be available from the shortcut menu for a project if you haven’t previously added a content page from the Add New Item dialog box.

The code example in this figure shows the code that’s generated when you create a new content page named Order. Although the Page directive includes the same information as a regular ASP.NET page, it also includes a MasterPageFile attribute that specifies the master page that you selected.

Unlike normal ASP.NET pages, though, content pages don’t include a DOCTYPE directive or any structural HTML elements such as html, head, body, or form elements. That’s because those elements are provided by the master page. Instead, the content page includes one ASP.NET Content control for each content placeholder in the master page. In this case, because the master page contains three placeholders, the content page contains three Content controls.

As you can see, the ContentPlaceHolderID properties of these elements identify which placeholders they’re associated with. Then, you place the content for the page between the start and end tags of the Content elements. Note that the default ID values for the Content controls are Content1, Content2, and Content3. Most of the time, though, you’ll want to change these defaults to more meaningful names.

This figure also includes a procedure for converting a regular page to a content page. You’ll need to follow this procedure if you start a web application without using master pages, and later decide to use them. Unfortunately, though, Visual Studio doesn’t provide a way to automatically do this. As a result, you’ll have to manually edit each of the pages to add the MasterPageFile attribute to the Page directive, remove the DOCTYPE directive and structural HTML elements (html, head, body, and form), and add one or more Content controls.

Because this conversion procedure is error prone, it pays to use master pages for all but the simplest of applications, even if each master page contains only the content placeholders. Then, when you’re ready to provide a consistent look to the pages within the application, you can enhance the master pages.

For the record, you can also use two other methods for specifying which master page is used for a content page. First, you can add a masterPageFile attribute to the pages element in the Web.config file that specifies the master page that will apply to all content pages that don’t specify a master file. Second, you can specify the master page at runtime by setting the MasterPageFile
