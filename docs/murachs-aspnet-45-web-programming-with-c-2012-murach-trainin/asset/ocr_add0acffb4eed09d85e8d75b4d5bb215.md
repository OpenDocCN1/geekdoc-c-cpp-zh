# How to create a WCF service

WCF (Windows Communication Foundation) was first released as part of .NET Framework 3.0. Today, WCF unifies all older .NET Framework communication technologies, including web services, advanced web service specifications, and .NET Remoting.

With earlier versions of WCF, you had to create a WCF service library and then create and configure an application to host your service library. Although that approach offered a lot of flexibility, developers often found that they didn’t need the extra flexibility and were put off by the extra work. Now, with ASP.NET 4.5, you still have the option of creating a separate library, but you can also create a WCF service and host in one step by creating a WCF service application.

# How to start a WCF service application

To start a WCF service application, you use the New Project dialog box as shown in figure 23-2. This creates a file named IService1.cs. However, the easiest way to start a WCF service is to delete this file and its accompanying Service1.svc file. Then, you can add a new WCF Service file. Nevertheless, some developers prefer to rename the IService1.cs and Service1.svc files and edit the starting code for those files.

If you choose to rename these default files, you should use the Rename command to change other occurrences of the interface or class name in the project. To use this command, place the mouse pointer over the bar that’s beneath the last character of the name in the Code Editor, click the drop-down arrow that appears, and select the Rename command from the smart tag menu that’s displayed. If you don’t use the Rename command, you’ll have to rename each occurrence manually or use search-and-replace to locate and change them.

The procedure in this figure shows how to adjust the starting files and folders for a WCF service named CategoryService that lets clients edit and update the data in the Categories table of the Halloween database. In brief, you delete the IService1.cs and Service1.svc files, and you add the folders and files that you need for the Category service. The Solution Explorer in this figure shows the folders and files of the service application after these adjustments are made.

In the DataAccess folder, you can see a file named CategoryDB.cs. This file is the same as the one used for the Category Maintenance application in the object data sources chapter (figure 17-16). Similarly, the Halloween.mdf file is the same database file that you’ve been using throughout this book.