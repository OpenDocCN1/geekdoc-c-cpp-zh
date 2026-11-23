
## ABOUT THE TECHNICAL EDITOR

![](img/f39ef1cbdb002552be11a83e02969baf_11_0.png)

ISTVÁN NOVÁK is an associate and the chief technology consultant with SoftwArt, a small Hungarian IT consulting company. He works as a software architect and community evangelist. In the last 25 years, he has participated in more than 50 enterprise software development projects. In 2002, he co-authored the first Hungarian book about .NET development. In 2007, he was awarded the Microsoft Most Valuable Professional (MVP) title, and in 2011 he became a Microsoft Regional Director. István co-authored Visual Studio 2010 and .NET 4 Six-in-One (Wiley, 2010) and Beginning Windows 8 Application Development (Wiley, 2012), and he authored Beginning Visual Studio LightSwitch Development (Wiley, 2011). István holds a master’s degree from the Technical University of Budapest, Hungary and also has a doctoral degree in software technology. He lives in Dunakeszi, Hungary, with his wife and two daughters. He is a passionate scuba diver. You may have a good chance of meeting him underwater at the Red Sea in any season of the year.

## CREDITS

| Role | Name |
|------|------|
| SENIOR ACQUISITIONS EDITOR | Kenyon Brown |
| PROJECT EDITOR | Charlotte Kughen |
| TECHNICAL EDITOR | István Novák |
| PRODUCTION EDITOR | Athiyappan Lalith Kumar |
| COPY EDITOR | Charlotte Kughen |
| MANAGER OF CONTENT DEVELOPMENT AND ASSEMBLY | Pete Gaughan |
| PRODUCTION MANAGER | Kathleen Wisor |
| MARKETING MANAGER | Christie Hilbrich |
| BUSINESS MANAGER | Amy Knies |
| EXECUTIVE EDITOR | Jim Minatel |
| PROJECT COORDINATOR, COVER | Brent Savage |
| PROOFREADER | Nancy Bell |
| INDEXER | Nancy Guenther |
| COVER DESIGNER | Wiley |
| COVER IMAGE | © Henrik5000/Getty Images |

## ACKNOWLEDGMENTS

I WANT TO THANK Charlotte Kughen, who made my text so much more readable. Often I was working late at night writing while .NET Core was continuously evolving. Charlotte was of enormous help to change my ideas into great readable text. She also invested many weekends to help bring this book out fast. Special thanks also go to István Novák, who has authored several great books. Despite all the issues we had with the fast evolving .NET Core and the interim builds I was using while working on the book, István challenged me to enhance the code samples that allow you—the reader—to better follow the flow. Thank you, Charlotte and István—you've been of great help for the quality of this book.

I also would like to thank Richard Lander from the .NET Core team. We had a great discussion in Redmond on the content and directions for the 11th edition of the book. Rich also found the time to give me good advice on a few chapters of the book.

I also would like to thank Kenyon Brown and everyone else at Wiley who helped to get edition 11 of this great book published. I also want to thank my wife and children for supporting my writing. You've been enormously helpful and understanding while I was working on the book for many nights, weekends, and winter holidays. Angela, Stephanie, Matthias, and Katharina—you are my loved ones. This would not have been possible without you.

## CONTENTS

### INTRODUCTION liii

## PART I: THE C# LANGUAGE

### CHAPTER 1: .NET APPLICATIONS AND TOOLS 3

- Choosing Your Technologies 3
- Reviewing .NET History 4
- C# 1.0—A New Language 5
- C# 2 and .NET 2 with Generics 6
- .NET 3—Windows Presentation Foundation 7
- C# 3 and .NET 3.5—LINQ 7
- C# 4 and .NET 4—Dynamic and TPL 8
- C# 5 and Asynchronous Programming 8
- C# 6 and .NET Core 1.0 9
- C# 7 and .NET Core 2.0 10
- Choosing Technologies and Going Forward 11
- .NET Terms 12
- .NET Framework 13
- .NET Core 13
- .NET Standard 14
- NuGet Packages 14
- Namespaces 15
- Common Language Runtime 16
- Windows Runtime 17
- Using the .NET Core CLI 18
- Setting Up the Environment 18
- Creating the Application 19
- Building the Application 20
- Running the Application 20
- Creating a Web Application 21
- Publishing the Application 22
- Self-Contained Deployments 23
- Using Visual Studio 2017 24
  - Installing Visual Studio 2017 24
  - Creating a Project 24
  - Working with Solution Explorer 25
  - Configuring Project Properties 26
    - Getting to Know the Editor ... 28
    - Building a Project ... 28
    - Running an Application ... 29
    - Debugging ... 29

### Application Types and Technologies ... 29

- Data Access ... 30
- Windows Apps ... 30
- Xamarin ... 30
- Web Applications ... 31
- Web API ... 31
- WebHooks and SignalR ... 32
- Microsoft Azure ... 32
  - Software as a Service ... 32
  - Infrastructure as a Service ... 32
  - Platform as a Service ... 33
  - Functions as a Service ... 33

### Developer Tools ... 33

- Visual Studio Community ... 33
- Visual Studio Professional ... 34
- Visual Studio Enterprise ... 34
- Visual Studio for Mac ... 34
- Visual Studio Code ... 34
- Summary ... 35

### CHAPTER 2: CORE C# ... 37

- Fundamentals of C# ... 38
- Hello, World! ... 38

### Working with Variables ... 39

- Initializing Variables ... 40
- Using Type Inference ... 41
- Understanding Variable Scope ... 42
- Scope Clashes for Local Variables ... 42
- Scope Clashes for Fields and Local Variables ... 43
- Working with Constants ... 44

### Using Predefined Data Types ... 44

- Value Types and Reference Types ... 44
- .NET Types ... 46
- Predefined Value Types ... 46
- Integer Types ... 46
- Digit Separators ... 47
- Working with Binary Values ... 47
- Floating-Point Types ... 48
- The Decimal Type 48
- The Boolean Type 49
- The Character Type 49
- Literals for Numbers 50
- Predefined Reference Types 50
- The object Type 50
- The string Type 51

### Controlling Program Flow 52

- Conditional Statements 52
- The if Statement 52
- The switch Statement 54
- Loops 56
- The for Loop 56
- The while Loop 57
- The do... while Loop 58
- The foreach Loop 58
- Jump Statements 58
- The goto Statement 59
- The break Statement 59
- The continue Statement 59
- The return Statement 59

### Getting Organized with Namespaces 59

- The using Directive 60
- Namespace Aliases 61

### Understanding the Main Method 62

### Using Comments 63

- Internal Comments Within the Source Files 63
- XML Documentation 64

### Understanding C# Preprocessor Directives 65

- #define and #undef 65
- #if, #elif, #else, and #endif 66
- #warning and #error 67
- #region and #endregion 67
- #line 67
- #pragma 68

### C# Programming Guidelines 68

- Rules for Identifiers 68
- Usage Conventions 69
- Naming Conventions 70
- Casing of Names 71
- Name Styles 71
- Namespace Names 71
- Names and Keywords 72
- Use of Properties and Methods 72
- Use of Fields 73
- Summary 73

### CHAPTER 3: OBJECTS AND TYPES 75

- Creating and Using Classes 76
- Classes and Structs 76
- Classes 77
- Fields 78
- Readonly Fields 78
- Properties 79
- Expression-Bodied Property Accessors 80
- Auto-Implemented Properties 80
- Access Modifiers for Properties 81
- Read-Only Properties 82
- Auto-Implemented Read-Only Properties 82
- Expression-Bodied Properties 82
- Immutable Types 83
- Anonymous Types 83
- Methods 84
- Declaring Methods 84
- Expression-Bodied Methods 84
- Invoking Methods 84
- Method Overloading 85
- Named Arguments 86
- Optional Arguments 86
- Variable Number of Arguments 87
- Constructors 88
- Expression Bodies with Constructors 90
- Calling Constructors from Other Constructors 90
- Static Constructors 91
- Structs 92
- Structs Are Value Types 94
- Readonly structs 95
- Structs and Inheritance 95
- Constructors for Structs 96
- ref structs 96
- Passing Parameters by Value and by Reference 96
- ref Parameters 97
- out Parameters 98
- in Parameters 99
