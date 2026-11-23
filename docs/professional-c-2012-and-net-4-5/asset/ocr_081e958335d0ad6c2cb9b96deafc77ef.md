The WebParts category contains controls for building dynamic web applications. With controls from this category, users can select what Web parts should be displayed, and move Web parts between different zones.

The AJAX Extensions category contains controls that make it easy, with the server-side control model of ASP.NET Web Forms, to use AJAX features without the need to write JavaScript code. ScriptManager, UpdatePanel, and Timer controls belong to this category.

Finally, the HTML category contains controls that by default do not have any server-side functionality. Simple HTML controls are in this category such as Input (Button, Input (Text), and textarea. There’s also a way to use these controls from server-side code by applying the attribute runat="server". With server-side functionality, the types for these controls are defined in the namespace System.Web.UI.HtmlControls. Unlike the web server controls (namespace System.Web.UI.WebControls), these controls have server-side properties and names that conform to the functions of client-side scripting code accessing the HTML DOM.

# MASTER PAGES

Many web applications contain some parts that are shared across all of the pages. With ASP.NET Web Forms, master pages can be used to handle this behavior. Using master pages, the content pages do not return the complete HTML code. Content pages only define the parts of the page that should be placed within the master page. A master page defines the places where a content page should dock into using content placeholders. With these content placeholders, the master page can also define defaults if the content page doesn’t supply content.

# Creating a Master Page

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
</Head>
```