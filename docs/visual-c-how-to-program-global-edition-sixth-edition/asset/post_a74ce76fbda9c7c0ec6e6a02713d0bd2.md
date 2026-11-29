
arrays, collections and, as you'll see in later chapters, databases and XML. Chapter 9 is intentionally simple and brief to encourage instructors to begin covering LINQ technology early. Section 9.4 introduces the List collection, which we use in Chapter 12. Later in the book, we take a deeper look at LINQ, using LINQ to Entities (for querying databases) and LINQ to XML. Chapter 9's LINQ coverage can be deferred—if you're in a course which either skips LINQ or defers coverage until later in the book—it's required for one example in Chapter 17 (Fig. 17.6) and many of the later chapters starting with Chapter 22, Databases and LINQ.

## Windows Forms Graphical User Interfaces (GUIs)

The chapters in this module of the book

- Chapter 14, Graphical User Interfaces with Windows Forms: Part 1
- Chapter 15, Graphical User Interfaces with Windows Forms: Part 2

present a detailed introduction to building GUIs using Windows Forms—instructors teaching Visual C# still largely prefer Windows Forms for their classes. Many of the examples in GUI Chapters 14–15 can be presented after Chapter 4. We also use Windows Forms GUIs in several other print and online chapters.

There are two other GUI technologies in Windows—Windows Presentation Foundation (WPF) and Universal Windows Platform (UWP). We provide optional online treatments of both.3

## Strings and Files

The chapters in this module of the book

- Chapter 16, Strings and Characters: A Deeper Look
- Chapter 17, Files and Streams

present string processing and file processing, respectively. We introduce strings beginning in Chapter 4 and use them throughout the book. Chapter 16 investigates strings in more detail. Most of Chapter 16's examples can be presented at any point after Chapter 4. Chapter 17 introduces text-file processing and object-serialization for inputting and outputting entire objects. Chapter 17 requires Windows Forms concepts presented in Chapter 14.

## Searching, Sorting and Generic Data Structures

The chapters in this module of the book:

- Chapter 18, Searching and Sorting
- Chapter 19, Custom Linked Data Structures
- Chapter 20, Generics
- Chapter 21, Generic Collections; Functional Programming with LINQ/PLINQ

introduce searching, sorting and data structures. Most C# programmers should use .NET's built-in searching, sorting and generic collections (prepackaged data structures) capabilities, which are discussed in Chapter 21. For instructors who wish to present how to implement customized searching, sorting and data structures capabilities, we provide Chapters 18–20, which require the concepts presented in Chapters 3–8 and 10–13. Chapter 18 presents several searching and sorting algorithms and uses Big O notation to help you compare how hard each algorithm works to do its job—the code examples use especially visual outputs to show how the algorithms work. In Chapter 19, we show how to implement your own custom data structures, including lists, stacks, queues and binary trees. The data structures in Chapter 19 store references to objects. Chapter 20 introduces C# generics and demonstrates how to create type-safe generic methods and a type-safe generic stack data structure.

## Functional Programming with LINQ, PLINQ, Lambdas, Delegates and Immutability

In addition to generic collections, Chapter 21 now introduces functional programming, showing how to use it with LINQ to Objects to write code more concisely and with fewer bugs than programs written using previous techniques. In Section 21.12, with one additional method call, we’ll demonstrate how PLINQ (Parallel LINQ) can improve LINQ to Objects performance substantially on multicore systems. The chapter’s exercises also ask you to reimplement earlier examples using functional-programming techniques.

## Database with LINQ to Entities and SQL Server

The chapter in this module

- Chapter 22, Databases and LINQ

presents a novice-friendly introduction to database programming with the ADO.NET Entity Framework, LINQ to Entities and Microsoft’s free version of SQL Server that’s installed with the Visual Studio 2015 Community edition. The chapter’s examples require C#, object-oriented programming and Windows Forms concepts presented in Chapters 3–14. Several other chapters require the techniques presented in this chapter.

## Asynchronous Programming

The chapter in this module

- Chapter 23, Asynchronous Programming with async and await

shows how to take advantage of multicore architectures by writing applications that can process tasks asynchronously, which can improve app performance and GUI responsiveness in apps with long-running or compute-intensive tasks. The async modifier and await operator greatly simplify asynchronous programming, reduce errors and enable your apps to take advantage of the processing power in today’s multicore computers, smartphones and tablets. In this edition, we added a case study that uses the Task Parallel Library (TPL), async and await in a GUI app—we keep a progress bar moving along in the GUI thread in parallel with a lengthy, compute-intensive calculation in another thread.

## A Tour of the Online Content

The printed book contains the core content (Chapters 1–23) for introductory and intermediate course sequences. Several optional online topics for advanced courses and professionals are available on the book’s password-protected Companion Website

http://www.pearsonglobaleditions.com/deitel

New copies of this book come with a Companion Website access code that’s located on the book’s inside front cover. If the access code is already visible or there isn’t an access code, you purchased a used book or an edition that does not come with an access code. Figure 3 lists the online topics, and Figure 4 lists a sample of the associated exercises.

### Online topics

- Web App Development with ASP.NET
- XML and LINQ to XML
- Universal Windows Platform (UWP) GUI, Graphics, Multimedia and XAML
- REST Web Services
- Cloud Computing with Microsoft Azure™
- Using the Visual Studio Debugger
- (Optional) Windows Presentation Foundation (WPF) GUI, Graphics, Multimedia and XAML
- (Optional) ATM Case Study, Part 1: Object-Oriented Design with the UML
- (Optional) ATM Case Study, Part 2: Implementing an OO Design in C#

Fig. 3 | Online topics on the Visual C# How to Program, 6/e Companion Website.

### A sampling of the online chapters' exercises

| Guestbook App | College Loan Payoff | Favorite Flickr Searches App |
| --- | --- | --- |
| Web-Based Address Book | Calculator App | Flag Quiz App |
| Enhanced Painter App | Car Payment Calculator App | Phone Book App with Data |
| PhotoViewer App | Mileage Calculator App | Binding |
| Data Bindings to LINQ queries | Body Mass Index Calculator App | Enhanced Using Gradients App |
| Snake PolyLine App | App | Enhanced DrawStars app |
| Drawing App | Target-Heart-Rate Calculator | Image Reflector App |
| Enhanced Tip Calculator App | App | Accessibility: Speech-Controlled Drawing App |
| Mortgage Calculator App | Phone Book Web Service | |

Fig. 4 | A sampling of the online chapters' exercises.

## Web App Development with ASP.NET

Microsoft’s .NET server-side technology, ASP.NET, enables you to create robust, scalable web-based apps. You’ll build several apps, including a web-based guestbook that uses ASP.NET and the ADO.NET Entity Framework to store data in a database and display data in a web page.

## Extensible Markup Language (XML)

The Extensible Markup Language (XML) is pervasive in the software-development industry, e-business and throughout the .NET platform. It’s used in most of this book’s online topics. XML is required to understand XAML—Microsoft’s XML vocabulary that’s used to describe graphical user interfaces, graphics and multimedia for Universal Windows Platform (UWP) GUI, graphics and multimedia apps, Windows 10 Mobile apps and Windows Presentation Foundation (WPF) apps. We present XML fundamentals, then discuss LINQ to XML, which allows you to query XML content using LINQ syntax.

## Universal Windows Platform (UWP) for Desktop and Mobile Apps

The Universal Windows Platform (UWP) is designed to provide a common platform and user experience across all Windows devices, including personal computers, smartphones,
