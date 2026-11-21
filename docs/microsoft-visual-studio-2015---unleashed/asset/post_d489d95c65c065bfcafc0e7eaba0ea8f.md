
Microsoft is now delivering the .NET Core as an open source stack to be run on multiple operating systems including Linux, Windows, and Mac. It joins other .NET open source products from Microsoft including ASP.NET itself, the .NET Framework reference source, Entity Framework, and more. Together, these initiatives enable developers to write, run, and host web and client applications on all three platforms.

## Programming Language Choices

What should be important to developers is selecting a language that enables you to be productive and has a high degree of support inside the IDE. Productivity is about developing with syntax that is familiar and logical to you. IDE support means the tools can generate code, help you write code, and provide features and artifacts that accelerate your coding. This is where many third-party (non-Microsoft-supported) languages often fall short. It takes a lot to provide IDE support to build the many application types Visual Studio enables.

The following list is an overview of the Microsoft-supported languages for .NET development with Visual Studio:

- C#—C# is a programming language designed for those who are familiar and comfortable programming in C-style languages (such as C, C++, and Java). C# is type safe, object oriented, and targeted for rapid application development. C# developers tend to spend more of their time inside the Visual Studio code editor and less time with the designers.

- Visual Basic .NET—VB.NET is about productivity. Developers can rapidly build type-safe, object-oriented applications. Although VB developers have full access to all code constructs in .NET, they tend to use VB.NET because of the productivity features inside the IDE, and they are already familiar with it from past experience with VB (or a similar language built on Basic).

- C++—With C++, developers can build .NET managed applications. However, they can also create Windows-based applications that do not rely on .NET. Most C++ developers have a C background and are therefore more comfortable inside the C++ world than they are with other languages. A C++ developer also has access to build against Active Template Library (ATL), the Microsoft Foundation Class (MFC) libraries, and the C Runtime (CRT) library.

- Visual F#—The F# language is said to be multiparadigm because it allows for functional, object-oriented, and imperative programming. It brings .NET developers a solution to many difficult programming problems. There are several features of F#, including lightweight function types, functions as values, function composition and pipelining, recursive functions, and lambda expressions, to name a few. F# makes for simpler programming of math, scientific, engineering, and symbolic analysis (such as machine learning) problems. Visual Studio 2015 introduces F# 4.0 developed by both Microsoft and the open source community.

- TypeScript—Visual Studio 2015 includes support for TypeScript. TypeScript is an answer to the many developers writing more and more JavaScript on a daily basis but longing for more of the language and IDE features they are accustomed to from other languages. TypeScript is a strongly typed superset of JavaScript. It allows JavaScript developers to write JavaScript in a faster, cleaner, and more productive way. The language syntax is JavaScript. The compiler outputs TypeScript to plain JavaScript that can be run in any browser on any platform.

> **Note**
> The basics of programming the languages of .NET are covered in [Chapter 3].

> **Note**
> If you are familiar with one language but need to program in another (or translate), search for “Keywords Compared in Various Languages” on MSDN (last updated for the 2010 version but still useful).

## The .NET Framework

The .NET Framework represents, in addition to the managed runtime, the base classes, libraries, and useful functions that make programming in .NET so productive. The classes and functions found in the .NET Framework offer the majority of common features you need as a developer. Thanks to the Common Type System (CTS), each language can take advantage of this single Framework of functionality. Framework features include file I/O, web, workflow, collections, Windows, communication, and much, much more.

Of course, as the .NET languages evolve, so does the Framework. However, to maintain backward compatibility, each version of the Framework remains as a separate entity. There are now many versions of the .NET Framework: 4.6, 4.5.2, 4.5.1, 4.5, 4.0, 3.5, 3.0, 2.0, 1.1, and 1.0.

> **Note**
> See [Chapter 2] for details on how you can target a specific version of the .NET Framework inside Visual Studio 2015.

## The .NET Core

The new .NET Core is an open source version of the framework designed to help you build cross-platform web and client solutions. It is also meant to be easy to deploy and can be deployed with your application. Because it is open source, you can edit the .NET Core to meet specific needs if required.

The .NET Core shares the same family (and much of the source code) as the full .NET Framework but is without a few features such as code access security and application domains. Thus, it also has a smaller footprint. It does have the base class libraries, JIT, and GC.

Microsoft is shipping the .NET Core for Windows, Linux, and Mac. It intends to update the .NET Core in cycle with the .NET Framework. The first major product to adopt the .NET Core runtime is ASP.NET 5.

## The Many Faces of a .NET Application

.NET has become the standard when building applications targeting the Microsoft Windows client, server products, Windows Phone, Windows Store apps, websites, and more. Windows programming and .NET programming are now synonymous.

Many of the user applications we interact with have some if not all of their code base in .NET. This includes rich clients built on Windows, solutions built on Office (including parts of Office itself), mobile apps that also work with web services, web applications that run in a browser and execute on a Windows server, product extension solutions such as those written for SharePoint and BizTalk, and Windows Store applications targeting Windows 8/10.

The good news is that the .NET developer is in high demand, and you can leverage your skills to target a wide audience across an array of user experiences.

Figure 1.1 shows the New Project dialog in Visual Studio; it serves as an example of the myriad user solutions that are possible with .NET. This graphic cannot fit all the possibilities available to you, but it does illustrate that Windows, web, Office, and many other project types are within the reach of .NET developers working with Visual Studio.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_42_0.png)

FIGURE 1.1 The many application faces made possible by Visual Studio 2015.

As discussed, you have many project templates available for your next solution. What is needed, however, is some sort of road map with respect to user experience. Choosing the right project template is an important part of making the delivery of your solution successful. The following is a high-level overview of the core presentation technologies available to the .NET developer. (There are more, but these are the common ones.)

## Note

Visual Studio provides many UI platform options. Many are highlighted here; for in-depth coverage, see their specific chapters in this book: Chapter 17, “Building Modern Websites with ASP.NET 5,” Chapter 18, “Using JavaScript and Client-Side Frameworks,” Chapter 20, “Building Windows Forms Applications,” Chapter 21, “Building WPF Applications,” Chapter 22, “Developing Office Business Applications,” Chapter 23, “Developing Windows Store Applications,” Chapter 24, “Creating Windows Phone Applications,” and Chapter 25, “Writing Cross-Platform Mobile Applications with Apache Cordova.”

## Windows

- Windows Forms application (WinForms)—Windows form applications are used to deliver business applications and tools built on the Windows platform. You typically select a WinForms application template when you need to build a solution that leverages the resources on the user’s machine. This means the application is installed and users expect it to run more responsively than the typical web application. WinForms applications can be standalone or data driven (often client-server). WinForms applications might connect to web services and work in both connected and unconnected scenarios.

> **Note**
> Microsoft has deemphasized building applications with WinForms. If you’re building a new business application, you should consider Windows Presentation Foundation (WPF) because you can create a more modern user experience with it. A WPF application can also be built as a Universal application that runs on various Windows devices such as desktop, phone, and tablet.

- WPF application—WPF leverages XAML to allow you to create the richest, most full-featured client solution that runs on Windows. You choose WPF when you need to deliver a modern visual experience for your Windows application by taking advantage of vector-based scaling, 3D, and the benefits of using XAML markup.

- Office and SharePoint—Visual Studio enables you to build solutions based on the Office productivity tools, including Excel, Word, Project, Visio, Outlook, and PowerPoint. Choose an Office project when you want to write a business-productivity application centered on, and running within, one of the Office applications or documents (such as an Excel template or spreadsheet). You can also develop SharePoint
