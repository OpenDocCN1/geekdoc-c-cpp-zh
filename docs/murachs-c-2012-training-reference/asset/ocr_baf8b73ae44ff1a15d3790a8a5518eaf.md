# An introduction to deploying Windows applications

Figure 25-1 lists three ways to deploy a Windows application. Each of these ways of deploying an application has its advantages and disadvantages.

# How XCopy works

The oldest and easiest way to deploy a Windows application is to copy the files that are required by the application to the user’s computer. This method of deployment is known as XCopy deployment because you can use the DOS XCopy command to copy the files. However, you can also use Windows Explorer to copy the files.

Although XCopy deployment is adequate for simple applications with just a few users, it doesn’t create a shortcut in the Start menu, it doesn’t provide a way to automatically install prerequisite files (such as the .NET Framework 4.5), it doesn’t provide an automatic way to update the application, and it doesn’t provide a standard way to uninstall the application. As a result, you’ll only want to use this type of deployment when you are prepared to copy the files onto the users system and are also prepared to update or delete these files as necessary.

# How ClickOnce works

The second way to deploy an application is commonly called ClickOnce deployment. This type of deployment lets users install a Windows application by clicking a link from a web page.

Although it requires a little more work to set up ClickOnce deployment, the advantages of this deployment technique are usually worth the effort. That’s because ClickOnce deployment creates a shortcut for the application in the Start menu, lets the user use the Control Panel to uninstall the application, and lets the user automatically update the application whenever new versions become available.

# How a Setup program works

The third way to deploy an application is to create a Setup program for the application using a product called InstallShield Limited Edition. Then, you can run this program from each of the user’s computers to install the application. Creating a Setup program with InstallShield typically requires more work than XCopy or ClickOnce deployment, and it doesn’t have the automatic updating feature that’s available from ClickOnce. As a result, you’ll only want to create a Setup program when ClickOnce isn’t adequate for your application. For example, you can use a Setup program if you need to modify the registry.