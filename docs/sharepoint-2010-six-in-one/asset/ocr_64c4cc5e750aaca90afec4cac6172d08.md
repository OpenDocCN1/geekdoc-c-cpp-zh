A <div> tag is an element that defines a division or section in an HTML document. It is also most often used with CSS to lay out a web page. So what does this mean for SharePoint master pages? It means that you now have more flexibility to move items around and make more changes to the structure of your sites.

One of the items that a lot of people will be looking to modify in SharePoint is the appearance of all the controls inside the Ribbon. You can also use this method on any of the controls on the SharePoint master pages. An example of this would be moving around the search control. The code for this control is:

```
```html
<div class="s4-notdlg" style="float: right;">
<asp:ContentPlaceHolder
id="PlaceHolderSearchArea" runat="server">
<SharePoint:DelegateControl runat="server"
ControlId="SmallSearchInputBox"
Version="4"/>
</asp:ContentPlaceHolder>
</div>
```
```

Once you have identified this <div>, you can now begin to dissect it and move it around on the page with the assurance that this control will stay intact. In examining the code for this particular control you will notice that it has the s4-notdlg class assigned to it. This class is covered in the CSS chapter that follows in this section. You will also notice that there is a ContentPlaceHolder and a Delegate control that makes this Search control work.

By keeping these items together you can add in additional classes to style the control as well as move it around on the master page to position it exactly where you want it. Don't be afraid to create your own <div> tags in the master page document to contain custom components that you would like to include in your sites.

One of the most common items that's changed when branding SharePoint using a master page is the addition of a reference to a custom CSS file. In the past, when rendering a SharePoint site, you could not control the order in which your custom CSS file was called by the object model. Now when you add in a call to this custom style sheet in the head tag of your master page you can specify the order in which to call this CSS file. You will notice the addition of an <After> tag in our reference. The following code is set up to call after the last out-of-the-box CSS file.

To reference your custom CSS style sheet you should use the following:

```
```html
<SharePoint:CssRegistration name="*/SiteAssets/yourfilename.css"
After="corev4.css" runat="server"/>
```
```

For additional information on master pages and how they are structured, you can check out the following links that will give you more insight into how the out-of-the-box pages are structured. They will also give you a great start to customizing your own master-page files.

http://startermasterpages.codeplex.com/
http://code.msdn.microsoft.com/odcSP14StarterMaster/Release/ProjectReleases.aspx?ReleaseId=3861