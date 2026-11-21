
| If you are | Follow these steps |
| :--- | :--- |
| New to object-oriented programming | 1. Install the practice files as described in the upcoming section, “Code samples.”<br>2. Work through Chapters 1 to 22 sequentially.<br>3. Complete Chapters 23 to 27 at your level of experience and interest dictates. |
| Familiar with procedural programming languages, such as C, but new to C# | 1. Install the practice files as described in the upcoming section, “Code samples.”<br>2. Skim the first seven chapters to get an overview of C# and Visual Studio 2022, and then concentrate on Chapters 6 through 22.<br>3. Complete Chapters 23 to 27 at your level of experience and interest dictates. |
| Migrating from an object-oriented language such as C++ or Java | 1. Install the practice files as described in the upcoming section, “Code samples.”<br>2. Skim the first seven chapters to get an overview of C# and Visual Studio 2022, and then concentrate on Chapters 8 through 22.<br>3. See the section about building Universal Windows Platform applications, read Chapters 23 to 27. |
| Switching from Visual Basic to C# | 1. Install the practice files as described in the upcoming section, “Code samples.”<br>2. Work through Chapters 1 to 22 sequentially.<br>3. For information about building Universal Windows Platform applications, read Chapters 23 to 27.<br>4. Read the “Quick reference” sections at the end of each chapter to find out about specific C# and Visual Studio 2022 constructs. |
| Referencing the book after working through the exercises | 1. Use the index or the table of contents to find information about particular subjects.<br>2. Read the “Quick reference” sections at the end of each chapter to find a brief review of the syntax and techniques presented in the chapter. |

Most of the book’s chapters include hands-on samples that let you try out the concepts you just learned. No matter which sections you choose to focus on, be sure to download and install the sample applications on your system.

## Conventions and features in this book

This book presents information by using conventions designed to make the information readable and easy to follow.

- Each exercise consists of a series of tasks, presented as numbered steps (1, 2, and so on) listing each action you must take to complete the exercise.
- Boxed elements with labels such as “Note,” “Tip,” “Important,” and “More Info” provide additional information or alternative methods for completing a step successfully.
- Text that you type (apart from code blocks) and screen elements you select appear in bold.
- A plus sign (+) between two key names means that you must press those keys at the same time. For example, “Press Alt+Tab” means that you hold down the Alt key while you press the Tab key.

## System requirements

You will need the following hardware and software to complete the practice exercises in this book:

- Windows 10 (Home, Professional, Education, or Enterprise) or Windows 11 (Home, Professional, Education, or Enterprise).
- The most recent build of Visual Studio Community 2022, Visual Studio Professional 2022, or Visual Studio Enterprise 2022. (Make sure that you have installed any updates.) As a minimum, you should select the following workloads when installing Visual Studio 2022:
  - Universal Windows Platform development
  - .NET desktop development
  - ASP.NET and web development
  - Azure development
  - Data storage and processing
  - .NET Core cross-platform development

> Note All the exercises and code samples in this book have been developed and tested using Visual Studio Community 2022. They should all work, unchanged, in Visual Studio Professional 2022 and Visual Studio Enterprise 2022.

- 1.8 GHz or faster 64-bit processor; quad-core or better recommended. ARM processors are not supported.
- 4 GB of RAM.
- Hard disk space: minimum of 850 MB up to 210 GB of available space, depending on features installed; typical installations require 20 to 50 GB of free space.
- Video card that supports a minimum display resolution of 720p (1280 by 720); Visual Studio will work best at a resolution of WXGA (1366 by 768) or higher.
- Internet connection to download software or chapter examples.

Depending on your Windows configuration, you might require local administrator rights to install or configure Visual Studio.

You also need to enable developer mode on your computer to be able to create and run UWP apps. For details on how to do this, see “Enable Your Device for Development,” at https://msdn.microsoft.com/library/windows/apps/dn706236.aspx.

## Code samples

Most of the chapters in this book include exercises with which you can interactively try out new material learned in the main text. You can download all the sample projects, in both their pre-exercise and post-exercise formats, from the following page:

MicrosoftPressStore.com/VisualCsharp10e/downloads

## Installing the code samples

Follow these steps to install the code samples on your computer so that you can use them with the exercises in this book:

1. Unzip the CSharpSBS.zip file that you downloaded from the book’s website, extracting the files into your Documents folder.
2. If prompted, review the end-user license agreement. If you accept the terms, select the Accept option and then click Next.

> **Note** If the license agreement doesn’t appear, you can access it from the same webpage where you downloaded the CSharpSBS.zip file.

## Using the code samples

Each chapter in this book explains when and how to use the code samples for that chapter. When it’s time to use a code sample, the book will list the instructions for how to open the files.

> Important Many of the code samples depend on NuGet packages that are not included with the code. These packages are downloaded automatically the first time you build a project. As a result, if you open a project and examine the code before doing a build, Visual Studio might report a large number of errors for unresolved references. Building the project will resolve these references, and the errors should disappear.

If you'd like to know all the details, here's a list of the sample Visual Studio projects and solutions, grouped by the folders in which you can find them. In many cases, the exercises provide starter files and completed versions of the same projects that you can use as a reference. The completed projects for each chapter are stored in folders with the suffix “- Complete.”

| Project/Solution | Description |
| :--- | :--- |
| **Chapter 1** | |
| HelloWorld | This project gets you started. It steps through the creation of a simple program using a text editor. The program displays a text-based greeting. |
| HelloWorld2 | This project demonstrates how to use the .NET Command Level Interface (CLI) to build and run a simple C# application. |
| TestHello | This is a Visual Studio project that displays a greeting. |
| HelloUWP | This project opens a window that prompts the user for his or her name and then displays a greeting. |
| **Chapter 2** | |
| PrimitiveDataTypes | This project demonstrates how to declare variables by using each of the primitive types, how to assign values to these variables, and how to display their values in a window. |
| MathOperators | This program introduces the arithmetic operators (+ - * / %). |
| **Chapter 3** | |
| Methods | In this project, you'll reexamine the code in the MathOperators project and investigate how it uses methods to structure the code. |
| DailyRate | This project walks you through writing your own methods, running the methods, and stepping through the method calls by using the Visual Studio 2015 debugger. |
| DailyRate Using Optional Parameters | This project shows you how to define a method that takes optional parameters and call the method by using named arguments. |
| Factorial | This project demonstrates a recursive method that calculates the factorial of a number. |
