> Note The solution file for a Web site project is located under the Visual Studio 2010\ Projects folder in your Documents folder rather than in the folder that contains the files for the Web site. You can open an existing Web Site project either by finding and opening the appropriate solution file, or by using the Open Web Site command on the File menu and then specifying the folder that contains the files for the Web site. You can also copy the solution file for a Web site to the folder holding the files for the Web site, but this is not recommended in a production environment, for security purposes.

+   5. Click the C:\...\ProductInformationService\ project. In the Properties window, set the Use dynamic ports property to False and set the Port number property to 4500.

> Note You might need to wait a few seconds after setting the Use dynamic ports property to False before you can set the Port number property.

A port specifies the location that the Web server listens on for incoming requests from client applications. By default, the Development Web server picks a port at random to reduce the chances of clashing with any other ports used by other network services running on your computer. This feature is useful if you are building and testing Web sites (as opposed to Web services) in a development environment prior to copying them to a production server such as IIS. However, when building a Web service, it is more useful to use a fixed port number because client applications need to be able to connect to it.

> Note When you close a Web site and reopen it by using Visual Studio or by using Visual Web Developer, the Use dynamic ports property frequently reverts to True and the Port number property is set to a random port. In this case, reset these properties to the values described in this step.

+   6. In Solution Explorer, expand the App_Code folder if it is not already open, right-click the Service.cs file, and then click Rename. Change the name of the file to ProductInformation.cs.

+   7. Using the same technique, change the name of the IService.cs file to IProductInformation.cs.

+   8. Double-click the IProductInformation.cs file to display it in the Code and Text Editor window.

This file contains the definition of an interface called IService. At the top of the IProductInformation.cs file, you will find using statements referencing the System, System.Collections.Generic, and System.Text namespaces (which you have met before), and three additional statements referencing the System.ServiceModel, System.ServiceModel.Web, and System.Runtime.Serialization namespaces.