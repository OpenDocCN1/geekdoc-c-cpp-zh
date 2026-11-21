
## The .NET Framework

To give you a more detailed view of the .NET Framework, figure 1-3 presents its main components. As you can see, the .NET Framework provides a common set of services that application programs written in a .NET language such as C++ can use to run on various operating systems and hardware platforms. The .NET Framework is divided into two main components: the .NET Framework Class Library and the Common Language Runtime.

The .NET Framework Class Library consists of segments of pre-written code called classes that provide many of the functions that you need for developing .NET applications. For instance, the Windows Forms classes are used for developing Windows Forms applications. The ASP.NET classes are used for developing Web Forms applications. And other classes let you work with databases, manage security, access files, and perform many other functions.

Although it's not apparent in this figure, the classes in the .NET Framework Class Library are organized in a hierarchical structure. Within this structure, related classes are organized into groups called namespaces. Each namespace contains the classes used to support a particular function. For example, the System::Windows::Forms namespace contains the classes used to create forms and the System::Data namespace contains the classes you use to access data.

The Common Language Runtime (CLR) provides the services that are needed for executing any application that's developed with one of the .NET languages. This is possible because all of the .NET languages comply to a common intermediate language, which you'll learn more about in figure 1-5. The CLR also provides the Common Type System (CTS) that defines the data types that are used by all .NET languages. Because all of the .NET applications are managed by the CLR, they are sometimes referred to as managed applications.

If you're new to programming, you might not understand this diagram completely, but that's all right. For now, all you need to understand is the general structure of the .NET Framework and the terms that have been presented so far. As you progress through this book, this diagram will make more sense, and you will become more familiar with each of the terms.

## The .NET Framework

![](img/d01353d46586237b3644ce924377c2d1_26_0.png)

### Description

- Windows Forms applications do not access the operating system or computer hardware directly. Instead, they use services of the .NET Framework, which in turn access the operating system and hardware.
- The .NET Framework consists of two main components: the .NET Framework Class Library and the Common Language Runtime.
- The .NET Framework Class Library provides files that contain pre-written code known as classes that are available to all of the .NET programming languages. This class library consists of thousands of classes, but you can create simple .NET applications once you learn how to use just a few of them.
- The Common Language Runtime, or CLR, manages the execution of .NET programs by coordinating essential functions such as memory management, code execution, security, and other services. Because .NET applications are managed by the CLR, they are called managed applications.
- The Common Type System, or CTS, is a component of the CLR that ensures that all .NET applications use the same basic data types no matter what programming languages are used to develop the applications.

## The Visual Studio IDE

Figure 1-4 shows the Visual Studio IDE. In practice, this IDE is often referred to simply as Visual Studio, and that's how we'll refer to it throughout this book. By now, you already know that this IDE supports all three languages presented in figure 1-2. In addition, you should realize that this IDE works with the .NET Framework presented in figure 1-3.

Before I go on, you should realize that the first time you start Visual Studio, some additional windows are displayed by default. I've closed these windows so you can focus on the ones you'll use most often. You'll learn more about some of these windows later in this book.

Visual Studio includes designers that can be used to design the user interface for Windows Forms and Web Forms applications. These visual tools make this tough task much easier. You'll be introduced to the designer for Windows Forms in figure 1-8.

Visual Studio also includes an editor that can be used to work with any of the three languages presented in figure 1-2 as well as HTML and XML. This editor contains many features that make it easy to enter and edit the code for an application. You'll be introduced to this editor in figure 1-9.

Before you take your tour of Visual Studio, though, it's important that you understand what happens when you use Visual Studio to compile and run an application.

## The Visual Studio IDE

![](img/d01353d46586237b3644ce924377c2d1_28_0.png)

### Description

- The Visual Studio IDE is often referred to as Visual Studio, even though that name is also used to refer to the entire suite of products, including the .NET Framework.
- Visual Studio supports all three languages presented in figure 1-2.
- Visual Studio includes designers that can be used to develop Windows Forms applications and Web Forms applications.
- Visual Studio includes a code editor that can be used to work with any of the three languages presented in figure 1-2 as well as HTML and XML.

## How a C++ application is compiled and run

Figure 1-5 shows how a C++ application is compiled and run. To start, you use Visual Studio to create a project made up of files that contain C++ source code. A project may also contain resource, graphic image, sound, or text files.

After you enter the C++ code for a project, you use the C++ compiler, which is built into Visual Studio, to build (or compile) your C++ source code into Microsoft Intermediate Language (MSIL). In short, this can be referred to as Intermediate Language (IL).

At this point, the Intermediate Language is stored on disk in a file that's called an assembly. In addition to the IL, the assembly includes references to the classes that the application requires, along with an embedded manifest of project information. The assembly can then be run on any PC that has the Common Language Runtime installed on it. When the assembly is run, the CLR converts the Intermediate Language to native code that can be run by the Windows operating system.

If you have developed applications with other languages, this process should be familiar to you. If this is your first language, though, you won't really understand this process until you develop your first applications. Until then, just try to focus on the terms and concepts.

Incidentally, a solution is a container that can hold one or more projects. Although a solution can contain more than one project, the solution for a simple application usually contains just one project. In that case, the solution and the project are essentially the same thing.

## How C++ differs from the other .NET languages

C++ uses the same .NET Framework classes as the other .NET programming languages. These classes affect many aspects of programming, including creating and working with forms and controls, using databases, and working with basic language features such as arrays and strings. C++ also works with the same Visual Studio IDE as the other .NET languages. As a result, C++ has many similarities to the other .NET languages. The main difference is the syntax of the language.

## How C++ differs from Java

The C++ language uses a syntax that's similar to the syntax for the Java language. However, Java relies on a different framework of supporting classes, and the development environments for working with Java are different than Visual Studio. As a result, if you have experience with Java, it should be easy for you to learn the C++ language. However, if Visual Studio and the .NET Framework classes are new to you, it may take some time for you to learn how they work.
