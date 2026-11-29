![](bbox=[0.106, 0.098, 0.765, 0.415])

Figure 9.41 Copying Web Service files to the virtual directory.

+   4. On the opened window, click on the Local IIS icon from the left pane and then expand the Default Web Site item to find our virtual directory WSSQLSelect. Click on this item to select it and then click on the Open button.

+   5. Select all files and folders from our Web Service project, and click on the right-arrow button to copy all files to our virtual directory, as shown in Figure 9.41.

+   6. Now go to the File/Open Web Site menu item to open the Open Web Site dialog window. Click on the Local IIS icon from the left pane and select our virtual directory WSSQLSelect, and then click on the Open button. Click on Yes to the message box to allow our site to be configured for use with ASP.NET 2.0 if this message box is displayed.

+   7. On the opened Web Service project, open the web.config file and replace the attribute <compilation debug="true"/> with <compilation debug="false">.

+   8. Rebuild our Web Service project and run it again. This will replace the built-in Web server. Check the Run without Debugging radio button if a warning message box is displayed.

Next we will discuss how to publish a Web Service to the production server using the precompiled Web Service method.

# ## 9.3.12.2 Publish Precompiled Web Service

Before publishing our Web Service to a production server, make sure that a virtual directory has been created. In our case, this virtual directory is a new folder named wssQLSelectCompile, and it is located under the root folder C:\inetpub\wwwroot. Follow steps 1 to 7 listed in Section 9.3.12 to create this virtual directory if you have not done so yet.

Now open our Web Service project if it is not opened. Go to the Build\Publish Web Site menu item to open the Publish Web Site dialog box. Enter the virtual directory we