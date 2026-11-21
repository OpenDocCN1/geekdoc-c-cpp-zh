
## How to create and use WCF and Web API services

In earlier versions of ASP.NET, Microsoft offered ASMX web services. Then, Microsoft introduced WCF (Windows Communication Foundation) services, which provide more power and flexibility but are also more complex. Because of this complexity, many developers chose to remain with the simpler ASMX model. Now, with ASP.NET 4.5, WCF services have become almost as easy to use as ASMX services.

In addition, though, ASP.NET 4.5 introduces Web API services, which have the goal of developing services that can be easily consumed by browsers and mobile devices. In this chapter, you'll learn the basic concepts and skills that you need to create and use both WCF and Web API services.

- An introduction to web services ............ 734
- SOAP services ............................ 734
- REST services ............................ 734
- How to create a WCF service .............. 736
- How to start a WCF service application ... 736
- How to code a service contract interface and a data contract class . 738
- How to code a service contract class that implements the interface . 740
- How to view and test a WCF service ....... 742
- How to create a web site that consumes a WCF service ......... 744
- The Edit Categories page of the WCF client web site .......... 744
- How to add a WCF service reference to a client web site ...... 746
- How to consume a WCF service ............ 748
- How to create a Web API service ......... 750
- How to start a Web API service .......... 750
- How to write a web service controller ... 752
- How to view and test a Web API service .. 754
- How to create a web site that consumes a Web API service .... 756
- The Edit Categories page of the Web API client web site ...... 756
- How to consume a Web API service using jQuery ............... 758
- How to consume a Web API service using C# code .............. 760
- Perspective ............................. 762

## An introduction to web services

A web service is a class that resides on a web server and can be accessed via the Internet or an intranet. Web services provide a way to make useful functions available to clients on other platforms. For example, the web site for the United States Postal Service offers web services that let you calculate shipping rates, correct addresses, and track packages.
Web services communicate with clients by using either SOAP or REST protocols. In general, WCF services use SOAP and Web API services use REST.

## SOAP services

SOAP (Simple Object Access Protocol) uses XML to send data between host and client. SOAP can be used over many types of transport media and has many security options, but it can also be cumbersome to work with. Usually, some sort of proxy class is needed to work with a SOAP service. But, as you'll see later, WCF generates the proxy classes for you.

Figure 23-1 illustrates how WCF services work with SOAP. In this case, the service is offered by a web site that's hosted by IIS, but WCF services can also be hosted by a Windows Forms application, a Console application, or a Windows service. This chapter, though, will focus on WCF services that are hosted by IIS.

As this figure shows, a WCF service exposes one or more endpoints. Then, the WCF client uses SOAP over HTTP to communicate with one of these endpoints. For this to work, both the client and the server must be running a version of the .NET Framework that supports WCF.

## REST services

REST (Representational State Transfer) uses HTTP and URLs, rather than XML, so it is less cumbersome than SOAP. For example, proxy classes aren't needed with REST services. In fact, because REST services often return JSON (JavaScript Object Notation), they can be consumed by JavaScript without any transformation at all. This makes REST services popular for Ajax applications.

Figure 23-1 illustrates how Web API services work with REST. In this case, the client sends an HTTP request to a specified URL and receives a JSON or XML response. Also, the clients that consume Web API services don't need to have the .NET Framework installed. Although you can also build REST services with WCF, it requires much more configuration than with Web API services.

## A WCF service that uses SOAP

![](img/5851b0288f4f8850a77a096ee3768af3_756_0.png)

## A Web API Service that uses REST

![](img/5851b0288f4f8850a77a096ee3768af3_756_1.png)

## Advantages of SOAP

- Can be used over many transport media, such as TCP, MSMQ, and HTTP.
- Can create strict contracts between two parties and add security layers.

## Advantages of REST

- Relies on the existing HTTP standard, so it's faster and easier to configure.
- Can return data in JSON (JavaScript Object Notation) or XML format.

## Description

- A web service on a host server provides a service that can be consumed by clients on different platforms.
- Clients communicate with web services by using either SOAP (Simple Object Access Protocol) or REST (Representational State Transfer).
- WCF services use SOAP to communicate with clients. Web API services always use REST.

## How to create a WCF service

WCF (Windows Communication Foundation) was first released as part of .NET Framework 3.0. Today, WCF unifies all older .NET Framework communication technologies, including web services, advanced web service specifications, and .NET Remoting.

With earlier versions of WCF, you had to create a WCF service library and then create and configure an application to host your service library. Although that approach offered a lot of flexibility, developers often found that they didn't need the extra flexibility and were put off by the extra work. Now, with ASP.NET 4.5, you still have the option of creating a separate library, but you can also create a WCF service and host in one step by creating a WCF service application.

## How to start a WCF service application

To start a WCF service application, you use the New Project dialog box as shown in figure 23-2. This creates a file named IService1.cs. However, the easiest way to start a WCF service is to delete this file and its accompanying Service1.svc file. Then, you can add a new WCF Service file. Nevertheless, some developers prefer to rename the IService1.cs and Service1.svc files and edit the starting code for those files.

If you choose to rename these default files, you should use the Rename command to change other occurrences of the interface or class name in the project. To use this command, place the mouse pointer over the bar that's beneath the last character of the name in the Code Editor, click the drop-down arrow that appears, and select the Rename command from the smart tag menu that's displayed. If you don't use the Rename command, you'll have to rename each occurrence manually or use search-and-replace to locate and change them.

The procedure in this figure shows how to adjust the starting files and folders for a WCF service named CategoryService that lets clients edit and update the data in the Categories table of the Halloween database. In brief, you delete the IService1.cs and Service1.svc files, and you add the folders and files that you need for the Category service. The Solution Explorer in this figure shows the folders and files of the service application after these adjustments are made.

In the DataAccess folder, you can see a file named CategoryDB.cs. This file is the same as the one used for the Category Maintenance application in the object data sources chapter (figure 17-16). Similarly, the Halloween.mdf file is the same database file that you've been using throughout this book.

## The New Project dialog box and the files and folders after adjusting

![](img/5851b0288f4f8850a77a096ee3768af3_758_0.png)

## How to create a new WCF service application

- To start a WCF service application, select the FILE->New->Project command, select the WCF template group, and then select the WCF Service Application template.
- Enter a name and location for the service application and click OK.

## How to set up the folders and files for a Category service

- Delete the files named IService1.cs and Service1.svc.
- Right click the project, select the Add->WCF Service command, name the new service CategoryService, and click OK. This will add files called CategoryService.svc and ICategoryService.cs to the root directory.
- Right-click the App_Data folder and add the Halloween.mdf file.
- Right-click the project and add a new folder named DataAccess. After adding the folder, right-click it and add a new class file named CategoryDB.cs. This is the data access class.
- Add a connection string for accessing the Halloween database to the <configuration> element of the web.config file.

## Description

- In this chapter, you'll learn how to create a Category service that lets a client get, edit, or update the records in the Categories table of the Halloween database.
- The procedure in this figure shows how to set up the folders and files for this service.

Figure 23-2 How to start a WCF service application
