However, SharePoint master pages do contain content placeholders that are used to control the placement of additional elements throughout your site. This functionality is similar to a standard .NET master page. When you customize SharePoint master pages you should be careful not to remove any of the standard content placeholders, because these may be needed for some of the SharePoint 2010 functionality.

# WHAT'S NEW WITH SHAREPOINT SERVER 2010 MASTER PAGES?

In the 2007 version of Microsoft Office SharePoint Server, the master pages were often used to change the branding of a site. This has not changed in the 2010 version; you still use master pages to change the design of sites. However, there have been many changes to the master pages between the two versions. This section describes in detail the highlights of the changes to master pages and how these will affect your design.

# Tables Are Out and Dynamic Positioning Is In

One of the biggest changes SharePoint Server 2010 has made to the functionality in its master pages is the move from table-based layouts to dynamic positioning.

Dynamic positioning is the ability to use CSS to position elements on the site instead of the absolute positioning used with HTML table-based layout designs.

What makes dynamic positioning so special? When working as a designer or developer with a website, whether it is an intranet or a public-facing one, you will need to be concerned with cross-browser compatibility. This is one place where working with dynamic positioning can be helpful. Having your elements positioned on a page based on a dynamic grid allows you the freedom of worry-free positioning in the Microsoft-supported browsers for SharePoint 2010.

# What the Changes Mean for Your Branding Plans

With the addition of the Ribbon control in SharePoint 2010, you now have to keep some additional considerations in mind when it comes to your branding designs for sites. One item you'll need to think about is what elements will be hidden by the Ribbon control. You also need to consider how you want the Ribbon to appear on the page, either in a fixed position or with a scroll bar.

Another change in SharePoint 2010 is the addition of modal windows to the functionality of sites. The modal window functionality was put in place to replace the post-back functions in the previous sites. You no longer have to navigate away from a page to make changes or additions to it. These modal windows are created and controlled using JavaScript. Figure 4-1 shows the dialog boxes/modal windows as they function out of the box with SharePoint 2010.