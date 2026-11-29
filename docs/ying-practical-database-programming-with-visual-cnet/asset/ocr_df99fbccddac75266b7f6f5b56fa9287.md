# 9.3.10.1 Create a Web Service Proxy Class

Basically, adding a Web reference to our Windows-based or Web-based applications is to execute a searching process. During this process, Visual Studio.NET 2008 will try to find all Web Services available to our applications. The following operations will be performed by Visual Studio.NET 2008 during this process:

+   1. When looking for Web Services from local computers, Visual Studio.NET 2008 will check all files that include a Web Service main page with a .asmx extension, a WSDL file with a .wsdl extension, or a Discovery file with a .disco extension.

+   2. When searching for Web Services from the Internet, Visual Studio.NET 2008 will try to find a UDDI file that contains all registered Web Services with their associated Discovery documents.

+   3. When all available Web Services are found, either from a local computer or from the Internet, you can select your desired Web Services from them by adding them into the Web client project as Web references. Also you can open each of them to take a look at the detail description for each Web Service and its Web methods. Once you selected the desired Web Services, you can modify the names of the selected Web Services as you want. The point is that even the name of the Web Service is changed in the Web client side, the ASP.NET runtime can remember and still use the original name of that Web Service as it is consumed.

+   4. As those Web Services have been referenced to the client project, a group of necessary files or documents are also created by Visual Studio.NET 2008. These files include:

+   a. A Discovery Map file that provides the necessary SOAP interfaces for communications between the client project and the Web Services.

+   b. A Discovery file that contains all available XML Web Services on a Web server, and these Web Services are obtained through a process called XML Web Services Discovery.

+   c. A WSDL file that provides a detailed description and definition about those Web Services in an abstract manner.

To add a Web reference to our client project, we need first to create a client project. Now let's create a Windows-based application to consume the Web Service we developed in the previous section. First let's add a Web reference to our new project.

Open Visual Studio.NET 2008 and create a new Windows-based Visual C# project, and name this project WinClientSQLSelect. Perform the following operations to open the Add Web Reference dialog box:

+   1. Right-click on our new project WinClientSQLSelect from the Solution Explorer window, and select the item Add Service Reference from the pop-up menu to open the Add Service Reference dialog box.

+   2. Click on the Advanced button to open the Service Reference Settings dialog box.

+   3. Click on the Add Web Reference button to open the Add Web Reference dialog box, which is shown in Figure 9.26.

There are two ways we can select the desired Web Service and add it as a reference to our client project: One way is to use the Browser provided by the Visual Studio .NET 2008 to find the desired Web Service. Another way is to copy and paste the desired Web Service's URL to the URL box located in this Add Web Reference dialog box.