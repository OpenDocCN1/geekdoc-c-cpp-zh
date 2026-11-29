+   - The Inetpub folder contains another folder named wwwroot, and it is used to hold the root address of the Web project whose name is defined as ProjectName. The project file ProjectName.csproj is an XML file that contains references to all project items, such as forms and classes.
+   - The bin folder contains the assembly file or the terminal file of the project with the name of ProjectName.dll. All ASP.NET Web applications will be finally converted to a dll file and stored in the server's memory.

# 8.2.2 ASP.NET Execution Model

When you finished an ASP.NET Web application, the Web project is compiled and two terminal files are created:

+   1. Project Assembly files (.dll). All code-behind pages (.aspx.cs) in the project are compiled into a single assembly file that is stored as ProjectName.dll. This project assembly file is placed in the bin directory of the Web site and will be executed by the Web server as a request is received from the client at running time.
+   2. AssemblyInfo.cs file. This file is used to write the general information, specially assembly version and assembly attributes, about the assembly.

As a Web project runs and the client requests a Web page for the first time, the following events occur:

+   1. The client browser issues a GET HTTP request to the server.
+   2. The ASP.NET parser interprets the course code.
+   3. Based on the interpreting result, ASP.NET will direct the request to the associated assembly file (.dll) if the code has been compiled into the dll files. Otherwise, the ASP.NET invokes the compiler to convert the code into the dll format.
+   4. Runtime loads and executes the Microsoft Intermediate Language (MSIL) codes and sends back the required Web page to the client in the HTML file format.

For the second time when the user requests the same Web page, no compiling process is needed, and the ASP.NET can directly call the dll file and execute the MSIL code to speed up this request.

From this execution sequence, it looks like the execution or running of a Web application is easy and straightforward. However, in practice, a lot of data round trips occurred between the client and the server. To make it clear, let's continue the discussion and analysis of this issue and see what really happens between the client and the server as a Web application is executed.

# 8.2.3 What Really Happens When a Web Application Is Executed?

The key point is that a Web Form is built and run on the Web server. When the user sends a request from the user's client browser to request that Web page, the server needs to build that form and send it back to the user's browser in the HTML format. Once the