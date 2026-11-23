There is also an AppIcon.png file. This is an image file that is associated with your application in the SharePoint site once it has been deployed.

The final file, AppManifest.xml, contains most of the information that connects your web application to SharePoint. It also has a designer to help you organize the information. If you double-click on the file, you'll see a designer similar to the one that appears in Figure 25-7.

![](bbox=[0.112, 0.253, 0.885, 0.613])

# FIGURE 25-7

This first tab contains general information about the SharePoint Add-in. This includes the title, name, and version number. The difference between the name and title relates to where the information appears. The title appears at the top of the browser window for the application. The name appears within SharePoint to indicate the application to the user.

The icon property defines the image that is displayed, along with the name, in SharePoint. The Start page is the URL to the first page displayed to the user when the application is launched. There is a query string property allowing you to specify additional parameters to the page. At a minimum, you should include the {StandardTokens}