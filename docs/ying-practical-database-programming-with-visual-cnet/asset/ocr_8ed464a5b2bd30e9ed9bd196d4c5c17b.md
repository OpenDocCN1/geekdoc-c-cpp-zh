# Chapter 8

# Accessing Data in ASP.NET

We have provided a very detailed discussion on database programming with Visual C#.NET using the Windows-based applications in the previous chapters. Starting with this chapter, we will concentrate on database programming with Visual C#.NET using Web-based applications. To develop the Web-based application and allow users to access the database through the Internet, you need to understand an important component: Active Server Page.NET or ASP.NET.

Essentially, ASP.NET allows users to write software to access databases through a Web browser rather than a separate program installed on their computers. With the help of ASP.NET, the users can easily create and develop an ASP.NET Web application and run it on the server as a server-side project. The user then can send requests to the server to download any Web page and to access the database to retrieve, display, and manipulate data via the Web browser. The actual language used in the communications between the client and the server is Hypertext Markup Language (HTML).

+   When finished this chapter, you will:
+   • Understand the structure and components of ASP.NET Web applications.
+   • Understand the structure and components of .NET Framework.
+   • Select data from the database and display data in a Web page.
+   • Understand the Application state structure and implement it to store global variables.
+   • Understand the AutoPostBack property and implement it to communicate with the server effectively.
+   • Insert, update, and delete data from the database through a Web page.
+   • Use the stored procedure to perform the data actions against the database via a Web application.
+   • Use LINQ to SQL query to perform the data actions against the database via a Web application.
+   • Perform client-side data validation in Web pages.

In order to help readers to successfully complete this chapter, first we need to provide a detailed discussion about the ASP.NET. But the prerequisite to understanding the ASP.NET is the .NET Framework since the ASP.NET is a part of .NET Framework, or in other words, the .NET Framework is the foundation of the ASP.NET. So we need first to give a detailed discussion about the .NET Framework.