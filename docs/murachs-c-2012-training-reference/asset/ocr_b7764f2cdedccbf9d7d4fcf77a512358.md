# # How to deploy an application

At some point during the process of developing a Windows application, you need to deploy the application so you can test it on the target system, and ultimately so your users can run it. Since testing an application on the target system may help you discover issues that affect the design of the application, it often pays to deploy and test an application on the target system or systems early in the development process.

In the past, most Windows applications were installed by using a Setup program that was stored on a network share, CD, or DVD. In recent years, however, it has become possible for a Windows application to be installed from a web server, which makes it easier to update the application. For example, virus protection software is often installed from a web server. Fortunately, Visual Studio 2012 makes it easy to deploy applications using either method.

+   - **An introduction to deploying Windows applications ...... 760**
+   - How XCopy works ...... 760
+   - How ClickOnce works ...... 760
+   - How a Setup program works ...... 760
+   - **How to use XCopy ...... 762**
+   - How to create a release build ...... 762
+   - How to copy the release build to the client machine ...... 762
+   - **How to use ClickOnce ...... 764**
+   - How to publish an application ...... 764
+   - How to select the files that are published ...... 766
+   - How to select the prerequisites ...... 766
+   - How to set the update options ...... 768
+   - How to set the publish options ...... 770
+   - How to install an application ...... 772
+   - How to update an application ...... 772
+   - **How to create and use a Setup program ...... 774**
+   - How to create an InstallShield project ...... 774
+   - How to use the InstallShield Project Assistant ...... 776
+   - How to add output files to an InstallShield project ...... 778
+   - How to create and view the installation files for a Setup program ...... 780
+   - How to use a Setup program to install an application ...... 782
+   - **How to deploy database applications ...... 784**
+   - Using ClickOnce deployment ...... 784
+   - Using a Setup program ...... 786
+   - **Perspective ...... 788**