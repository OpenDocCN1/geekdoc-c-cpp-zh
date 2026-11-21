
| Project | Description |
| --- | --- |
| **Chapter 26**<br>Suppliers | This project demonstrates how to use data binding with a WPF application to display and format data retrieved from a database in controls on a WPF form. The application also enables the user to modify information in the Products table in the Northwind database. |
| **Chapter 27**<br>GraphDemo | This project generates and displays a complex graph on a WPF form. It uses a single thread to perform the calculations. |
| GraphDemo Using Tasks | This version of the GraphDemo project creates multiple tasks to perform the calculations for the graph in parallel. |
| GraphDemo Using Tasks that Return Results | This is an extended version of the GraphDemo Using Tasks project that shows how to return data from a task. |
| GraphDemo Using the Parallel Class | This version of the GraphDemo project uses the Parallel class to abstract out the process of creating and managing tasks. |
| GraphDemo Canceling Tasks | This project shows how to implement cancelation to halt tasks in a controlled manner before they have completed. |
| ParallelLoop | This application provides an example showing when you should not use the Parallel class to create and run tasks. |
| **Chapter 28**<br>CalculatePi | This project uses a statistical sampling algorithm to calculate an approximation for PI. It uses parallel tasks. |
| PLINQ | This project shows some examples of using PLINQ to query data by using parallel tasks. |
| Chapter 29 | |
| ProductInformationService | This project implements a SOAP Web service built by using WCF. The Web service exposes a method that returns pricing information for products from the Northwind database. |
| ProductDetailsService | This project implements a REST Web service built by using WCF. The Web service provides a method that returns the details of a specified product from the Northwind database. |
| ProductDetailsContracts | This project contains the service and data contracts implemented by the ProductDetailsService Web service. |
| ProductClient | This project shows how to create a WPF application that consumes a Web service. It shows how to invoke the Web methods in the ProductInformationService and ProductDetailsService Web services. |

## Uninstalling the Code Samples

- 1. In Control Panel, under Programs, click Uninstall a program.
- 2. From the list of currently installed programs, select Microsoft Visual C# 2010 Step By Step.
- 3. Click Uninstall.
- 4. Follow the instructions that appear to remove the code samples.

## Find Additional Content Online

As new or updated material becomes available that complements your book, it will be posted online on the Microsoft Press Online Developer Tools Web site. The type of material you might find includes updates to book content, articles, links to companion content, errata, sample chapters, and more. This Web site is available at www.microsoft.com/learning/books/online/developer, and is updated periodically.

> Digital Content for Digital Book Readers: If you bought a digital-only edition of this book, you can enjoy select content from the print edition's companion CD. Visit http://go.microsoft.com/fwlink/?LinkId=184386 to get your downloadable content. This content is always up-to-date and available to all readers.

## Support for This Book

Every effort has been made to ensure the accuracy of this book and the contents of the companion CD. As corrections or changes are collected, they will be added to a Microsoft Knowledge Base article.

Microsoft Press provides support for books and companion CDs at the following Web site: http://www.microsoft.com/learning/support/books/.

## Questions and Comments

If you have comments, questions, or ideas regarding the book or the companion CD, or questions that are not answered by visiting the sites above, please send them to Microsoft Press via e-mail to mspinput@microsoft.com.

Please note that Microsoft software product support is not offered through the above address.

## Part I

## Introducing Microsoft Visual C# and Microsoft Visual Studio 2010

- In this part:
  - Welcome to C# .................................... 3
  - Working with Variables, Operators, and Expressions ............ 27
  - Writing Methods and Applying Scope ............................ 47
  - Using Decision Statements ..................................... 73
  - Using Compound Assignment and Iteration Statements............. 91
  - Managing Errors and Exceptions ................................ 109

## Welcome to C#

After completing this chapter, you will be able to:

- Use the Microsoft Visual Studio 2010 programming environment.
- Create a C# console application.
- Explain the purpose of namespaces.
- Create a simple graphical C# application.

Microsoft Visual C# is Microsoft's powerful component-oriented language. C# plays an important role in the architecture of the Microsoft .NET Framework, and some people have compared it to the role that C played in the development of UNIX. If you already know a language such as C, C++, or Java, you'll find the syntax of C# reassuringly familiar. If you are used to programming in other languages, you should soon be able to pick up the syntax and feel of C#; you just need to learn to put the braces and semicolons in the right place. I hope this is just the book to help you!

In Part I, you'll learn the fundamentals of C#. You'll discover how to declare variables and how to use arithmetic operators such as the plus sign (+) and minus sign (-) to manipulate the values in variables. You'll see how to write methods and pass arguments to methods. You'll also learn how to use selection statements such as if and iteration statements such as while. Finally, you'll understand how C# uses exceptions to handle errors in a graceful, easy-to-use manner. These topics form the core of C#, and from this solid foundation, you'll progress to more advanced features in Part II through Part VI.

## Beginning Programming with the Visual Studio 2010 Environment

Visual Studio 2010 is a tool-rich programming environment containing the functionality that you need to create large or small C# projects. You can even construct projects that seamlessly combine modules written by using different programming languages such as C++, Visual Basic, and F#. In the first exercise, you will open the Visual Studio 2010 programming environment and learn how to create a console application.

Note A console application is an application that runs in a command prompt window rather than providing a graphical user interface.

## Create a console application in Visual Studio 2010

- If you are using Visual Studio 2010 Standard or Visual Studio 2010 Professional, perform the following operations to start Visual Studio 2010:
  - 1. On the Microsoft Windows task bar, click the Start button, point to All Programs, and then point to the Microsoft Visual Studio 2010 program group.
  - 2. In the Microsoft Visual Studio 2010 program group, click Microsoft Visual Studio 2010.

Visual Studio 2010 starts, like this:

![](img/463ad6792591f4a313df4fe3bda5f9d3_34_0.png)

> > **Note** If this is the first time you have run Visual Studio 2010, you might see a dialog box prompting you to choose your default development environment settings. Visual Studio 2010 can tailor itself according to your preferred development language. The various dialog boxes and tools in the integrated development environment (IDE) will have their default selections set for the language you choose. Select **Visual C# Development Settings** from the list, and then click the **Start Visual Studio** button. After a short delay, the Visual Studio 2010 IDE appears.

- If you are using Visual C# 2010 Express, on the Microsoft Windows task bar, click the Start button, point to All Programs, and then click Microsoft Visual C# 2010 Express.

Visual C# 2010 Express starts, like this:
