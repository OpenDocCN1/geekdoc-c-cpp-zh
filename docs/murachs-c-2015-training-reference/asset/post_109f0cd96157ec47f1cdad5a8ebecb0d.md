
## A Windows Forms application running on the desktop

![](img/71238040e6ebdb807ff663de9d2d2b61_30_0.png)

## Common types of .NET applications

| Type | Description |
| :--- | :--- |
| Windows Forms | Runs in its own window on the user's PC and consists of one or more Windows forms that provide the user interface for the application. |
| ASP.NET Web Forms | Runs on a web server and consists of one or more web forms that define the pages of the application. The pages are displayed in a browser on the client machine and provide the user interface for the application. |
| ASP.NET MVC | Runs on a web server and consists of pages that are displayed in a browser on the client machine. Unlike ASP.NET Web Forms, ASP.NET MVC uses a Model-View-Controller design pattern to create its pages. |
| WPF | Runs in windows on the user's PC and provides an enhanced user experience. Can also be made viewable in Internet Explorer. |

## Description

- A Windows Forms application (or WinForms app) is a traditional Windows application that runs on the user's PC. The Windows forms that provide the user interface for this type of application contain Windows Forms controls, like labels, text boxes, buttons, and radio buttons, that let the user interact with the application.
- ASP.NET Web Forms applications are traditional web applications that run on a web server, but whose user interfaces are displayed in a browser on a client machine.
- ASP.NET MVC (Model-View-Controller) applications are a newer addition to the .NET family. MVC addresses perceived weaknesses in Web Forms, such as inadequate separation of concerns and the difficulty of unit testing.
- The enhanced user experience that's provided by WPF (Windows Presentation Foundation) applications developed using C# is implemented using XAML (Extensible Application Markup Language).

## Visual Studio and the .NET programming languages

In this book, you’re going to learn how to use Visual Studio 2015 to develop Windows Forms applications. In the first table in figure 1-2, you can see that Visual Studio 2015 is available in three different editions, ranging from the free Community Edition to the expensive Enterprise Edition.

All three of the editions in this table include all four of the programming languages shown in the second table. In this book, of course, you’ll learn how to use Visual C# 2015 (pronounced “Visual C sharp”) to develop your applications. To do that, you need to get Visual Studio 2015 Community Edition. As you will see, you can use this edition to do everything that’s presented in this book.

The three other languages that come with Visual Studio 2015 are Visual Basic, C++, and F#. Like C#, Visual Basic is a language that can be used for rapid application development. In contrast, Visual C++ is Microsoft’s version of the C++ language. Visual F# is a relatively new language that provides functional programming in addition to object-oriented and procedural programming.

Regardless of the language that’s used, Visual Studio 2015 provides an Integrated Development Environment (IDE) that can be used for application development. Visual Studio also includes the .NET Framework (pronounced “dot net framework”) that defines the environment that executes Visual C# applications. You’ll learn more about both as you progress through this chapter.

Visual Studio also includes SQL Server 2014 Express LocalDB. LocalDB is a relatively new addition to the SQL Server family that’s specifically designed for developers and doesn’t require any management. Because of that, it’s ideal for testing database applications on your own PC.

In this figure, you can see that Visual Studio can be used on any PC that runs Windows 7 or later. Then, the applications that are developed with Visual Studio can be run on any PC that runs Windows XP or later, depending on which .NET components are used by the application.

## Visual Studio 2015 Editions

| Edition | Description |
|---|---|
| Community Edition | A free, downloadable edition that can be used to develop Windows desktop, web, Universal Windows, and cross-platform applications. It supports the programming languages shown below and is appropriate for hobbyists, students, and developers building non-enterprise applications. |
| Professional Edition | Designed for individual developers and small teams building all types of applications. Includes tools for analyzing code and collaborating with teams. |
| Enterprise Edition | Designed for teams of any size who want to build complex, scalable enterprise applications. |

## Programming languages supported by Visual Studio 2015

| Language | Description |
|---|---|
| Visual Basic | Designed for rapid application development |
| Visual C# | Combines the features of Java and C++ and is suitable for rapid application development |
| Visual C++ | Microsoft's version of C++ |
| Visual F# | Combines functional, procedural, and object-oriented programming |

## Platforms that can run Visual Studio 2015

- Windows 7, Windows 8, Windows 10, or later releases of Windows

## Platforms that can run applications created with Visual Studio 2015

- Windows XP and later releases of Windows, depending on which .NET components the application uses

## Description

- Visual Studio 2015 is a suite of products that includes the .NET Framework and an Integrated Development Environment (IDE).
- The .NET Framework provides a library of code that supports all four programming languages shown above.
- The Visual Studio IDE can be used to develop applications with any of the four programming languages.
- Visual Studio 2015 includes SQL Server 2014 Express LocalDB, which is a version of the Microsoft SQL Server 2014 database management system that is designed specifically for developers.

## The .NET Framework

To give you a more detailed view of the .NET Framework, figure 1-3 presents its main components. As you can see, the .NET Framework provides a common set of services that application programs written in a .NET language such as C# can use to run on various operating systems and hardware platforms. The .NET Framework is divided into two main components: the .NET Framework Class Library and the Common Language Runtime.

The .NET Framework Class Library consists of segments of pre-written code called classes that provide many of the functions that you need for developing .NET applications. For instance, the Windows Forms classes are used for developing Windows Forms applications. The ASP.NET classes are used for developing Web Forms applications. And other classes let you work with databases, manage security, access files, and perform many other functions.

Although it’s not apparent in this figure, the classes in the .NET Framework Class Library are organized in a hierarchical structure. Within this structure, related classes are organized into groups called namespaces. Each namespace contains the classes used to support a particular function. For example, the System.Windows.Forms namespace contains the classes used to create forms and the System.Data namespace contains the classes you use to access data.

The Common Language Runtime (CLR) provides the services that are needed for executing any application that’s developed with one of the .NET languages. This is possible because all of the .NET languages compile to a common intermediate language, which you’ll learn more about in figure 1-5. The CLR also provides the Common Type System that defines the data types that are used by all .NET languages. Because all of the .NET applications are managed by the CLR, they are sometimes referred to as managed applications.

If you’re new to programming, you might not understand this diagram completely, but that’s all right. For now, all you need to understand is the general structure of the .NET Framework and the terms that have been presented so far. As you progress through this book, this diagram will make more sense, and you will become more familiar with each of the terms.
