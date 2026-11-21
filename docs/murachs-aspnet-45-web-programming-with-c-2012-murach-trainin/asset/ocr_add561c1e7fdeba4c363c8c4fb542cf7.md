# How to start the Web Site Administration Tool

To start the ASP.NET Web Site Administration Tool, you use the WEBSITE->ASP.NET Configuration command. This starts a web browser that displays the home page for this tool. Then, you can click on the Security tab to access a web page like the one in figure 19-4. This page lets you set up users, create groups of users known as roles, and create access rules that control access to parts of your application.

To set up authentication for the first time, you can click on the link that starts the Security Setup Wizard. This wizard walks you through several steps that allow you to set up the security for your application. Alternatively, you can use the links at the bottom of the page to select the authentication type and manage the users, roles, and access rules for your application.

# How to enable forms-based authentication

By default, a web site is set up to use Windows authentication. If all users will be accessing your web site through a private local Windows network (an intranet), this option may be the easiest to implement because it uses built-in Windows dialog boxes to allow users to log in.

However, if any of your users will access your web site from the Internet, you’ll need to switch to forms-based authentication. To do that, you can click on the Select Authentication Type link from the Security tab of the Web Site Administration Tool to display the page in figure 19-4. Then, you can select the From the Internet option. When you use this option, you’ll need to create a web form that allows users to log in as shown later in this chapter.