
## THE FUTURE OF VISUAL BASIC

Early in the adoption cycle of .NET, Microsoft’s new language, C#, got the lion’s share of attention. However, as .NET adoption has increased, Visual Basic’s continuing importance has also been apparent. Microsoft has publicly stated that it considers Visual Basic to be the language of choice for applications for which developer productivity is one of the highest priorities.

Future development of Visual Basic will emphasize capabilities that enable access to the whole expanse of the .NET Framework in the most productive way. In the past, it was common for Microsoft and others to “target” different development styles, with Visual Studio 2010, Microsoft announced that VB and C# will follow a process of coevolution. As new language features are developed, they will be introduced to both Visual Basic and C# at the same time. This release is the first step in that process, although it’s not complete at this time.

Coevolution does not mean that the languages will look the same, but rather that they will support the same capabilities. For example, Visual Basic has XML literals, but that doesn’t mean C# will get exactly the same functionality, as C# has the capability to work with XML through the existing framework classes. The old process of first introducing a feature in Visual Basic and then in the next release having C# catch up, and vice versa, is over. As new capabilities and features are introduced, they will be introduced to both Visual Basic and C# at the same time.

As mentioned earlier, although the changes aren’t complete, the next version of Visual Basic will be coordinated with a new release of Visual Studio, and the capabilities of C# and Visual Basic should fully mirror each other, as both will be first-class .NET development languages. That fits the traditional role of Visual Basic as the language developers use in the real world to create business applications as quickly as possible.

One of the most important advantages of the .NET Framework is that it enables applications to be written with dramatically less code. In the world of business applications, the goal is to concentrate on writing business logic and to eliminate routine coding tasks as much as possible. In other words, of greatest value in this new paradigm is writing robust, useful applications without churning out a lot of code.

Visual Basic is an excellent fit for this type of development, which makes up the bulk of software development in today’s economy. Moreover, it will grow to be an even better fit as it is refined and evolves for exactly that purpose.

## WHO THIS BOOK IS FOR

This book was written to help experienced developers learn Visual Basic 2010. For those who are just starting the transition from earlier versions to those who have used Visual Basic for a while and need to gain a deeper understanding, this book provides information on the most common programming tasks and concepts you need.

Professional Visual Basic 2010 offers a wide-ranging presentation of Visual Basic concepts, but the .NET Framework is so large and comprehensive that no single book can cover it all. The focus in this book is providing a working knowledge of key technologies that are important to Visual Basic developers. It provides adequate knowledge for a developer to work in any of these areas, although developers may choose to add to their knowledge by leveraging a book dedicated entirely to a single technology area.

## WHAT YOU NEED TO USE THIS BOOK

Although it is possible to create Visual Basic applications using the command-line tools contained in the .NET Framework, you’ll want Visual Studio 2010 (Standard Edition or higher), which includes the .NET Framework 4, to get the most out of this book. You may use Visual Basic Express Edition instead, but in some cases the exercises won't work because functionalities and capabilities are not available in this limited version. In addition, note the following:

- You'll need .NET Framework 4, which is installed with whatever version of Visual Studio 2010 you select.
- Some chapters make use of SQL Server 2008. You can run the example code using Microsoft's SQL Express, which ships with Visual Studio 2010.
- Chapter 7 makes reference to the Unit Test tools, which are included with Visual Studio Professional Edition or higher.
- Several chapters make use of Internet Information Services (IIS). IIS is part of every operating system released by Microsoft since Windows XP, but on newer operating systems you'll need to run as administrator to develop against it. Alternatively, you can leverage the development server that ships with Visual Studio 2010.
- Chapter 18 makes use of Expression Blend 3.0. Blend is available with upper-tier MSDN subscriptions, but you should be able to leverage a trial version to explore the capabilities described in that chapter.
- Chapter 24 looks at SharePoint development. SharePoint services ship with Windows Server versions. The full Microsoft Office SharePoint Server is a product that requires a license, although MSDN owners can get access to a development server.
- Chapter 25 looks at Visual Studio Tools for Office, so in order to leverage products built against the Office suite, you'll need a copy of the specified product(s).
- Appendix D makes use of MSMQ to work with queued transactions. MSMQ also ships with Windows, but it is not installed by default.
- Appendix E looks at the online services that are accessible to Microsoft developers. Azure has a trial period so that you can work with the examples in that chapter.

## WHAT THIS BOOK COVERS

Part 1, “Language Constructs and Environment” — The first seven chapters of the book focus on core language elements and development tools used by Visual Basic developers. This section introduces Visual Studio 2010, objects, syntax, and debugging.

Chapter 1, “Visual Studio 2010” — Start with the environment where you will work with Visual Basic 10. This chapter looks at the newly redesigned WPF-based Visual Studio development environment. Introducing a simple Windows forms project and reviewing key capabilities like the debugger, this chapter will help you to prepare for and become comfortable with this powerful environment.

Chapter 2, “Objects and Visual Basic” — This is the first of three chapters that explore object-oriented programming and the role of the .NET Framework in Visual Basic. This chapter introduces the basics of objects, types, type conversion, reference types, and the key syntax which make up the core of Visual Basic.

Chapter 3, “Custom Objects” — This chapter examines creating objects, and describes how they fit within Visual Basic. Starting with inheritance, you create simple and abstract classes and learn how to create base classes from which other classes can be derived. This chapter puts the theory of object-oriented development into practice. The four defining object-oriented concepts (abstraction, encapsulation, polymorphism, inheritance) are described, and you will learn how these concepts can be applied in design and development to create effective object-oriented applications.

Chapter 4, “The Common Language Runtime” — This chapter examines the core of the .NET platform: the common language runtime (CLR). The CLR is responsible for managing the execution of code compiled for the .NET platform. You learn about versioning and deployment, memory management, cross-language integration, metadata, and the IL Disassembler. The chapter also introduces namespaces and their hierarchical structure. An explanation of namespaces and some common examples are provided. In addition, you learn about custom namespaces, and how to import and alias existing namespaces within projects. This chapter also looks at the `My` namespace available in Visual Basic.

Chapter 5, “Declarative Programming with Visual Basic” — The introduction of Windows Presentation Foundation, Windows Workflow (WF), and Silverlight brought a new syntax to .NET: XML. XML for Application Markup Language, commonly pronounced “xamel,” is the core of a new declarative programming model. Using this model, developers describe what they want — e.g., a window. The code that implements the creation of this window is abstracted from the request. As noted, XAML is an enabling syntax for several new technology feature sets. This chapter introduces the core common elements of the XAML syntax so that the other chapters that leverage this syntax have a common baseline.

Chapter 6, “Exception Handling and Debugging” — This chapter covers how error handling and debugging work in Visual Basic 2010 by discussing the CLR exception handler and the Try...Catch...Finally structure. Also covered are error and trace logging, and how you can use these methods to obtain feedback about how your program is working.

Chapter 7, “Test-Driven Development” — This chapter introduces the concepts of test-driven development (TDD) with Visual Studio 2010 and the unit test tools.

Part II, “Business Objects and Data Access” — The next seven chapters, Chapter 8 through Chapter 14, look at common structures used to contain and access data. This includes framework elements such as arrays and collections, XML, database access, and Windows Communication Foundation (WCF) services. These chapters focus on gathering data for use within your applications.

Chapter 8, “Arrays, Collections, Generics” — This chapter focuses on introducing arrays and collections as a baseline for having a set of related items. It then expands on these basic structures by exploring generics. Introduced with version 2.0 of the .NET Framework, generics enable strongly typed collections. One of the important new features associated with .NET Framework 4 is the extension of generic support to include covariance.

Chapter 9, “Using XML with Visual Basic” — This chapter presents the features of the .NET Framework that facilitate the generation and manipulation of XML. We describe the .NET Framework’s XML-related namespaces, and a subset of the classes exposed by these namespaces is examined in detail. This chapter also touches on a set of technologies that utilize XML — specifically, ADO.NET and SQL Server — and then describes in detail how to work with LINQ for XML.

Chapter 10, “ADO.NET and LINQ” — This chapter focuses on what you need to know about the ADO.NET object model in order to build flexible, fast, and scalable data-access objects and applications. The evolution of ADO into ADO.NET is explored, and the main objects in ADO.NET that you need to understand in order to build data access into your .NET applications are explained. Additionally, this chapter delves into LINQ to SQL. LINQ offers the capability to easily access underlying data — basically a layer on top of ADO.NET. Microsoft has provided LINQ as a lightweight facade that provides a strongly typed interface to the underlying data stores.

Chapter 11, “Data Access with the Entity Framework” — One of the major enhancements being released with Visual Studio 2010 is the Entity Framework (EF). The EF represents Microsoft’s implementation of an Entity Relationship Modeling (ERM) tool. Using EF, developers can generate classes to represent the data structures that are defined within SQL Server, and leverage these objects within their applications.

Chapter 12, “Working with SQL Server” — This chapter describes how to work with SQL Server 2008 along with your .NET applications. SQL Server provides a strong connection to your applications, and this chapter explains how to effectively utilize this powerful database.

Chapter 13, “Services (XML/WCF)” — This chapter looks at the newest way to build service-oriented components that allow for standards-based communications over a number of protocols. WCF is Microsoft’s latest answer for component communications within and outside of the enterprise. Additionally, this chapter reviews the creation and consumption of XML Web services. The abstract classes provided by the CLR to set up and work with Web services are discussed, as well as some of the technologies that support Web services. Also examined are some of the disadvantages to using any distributed architecture.
