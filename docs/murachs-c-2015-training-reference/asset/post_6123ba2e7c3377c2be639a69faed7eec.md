
## The .NET Framework

![](img/71238040e6ebdb807ff663de9d2d2b61_34_0.png)

### Description

- Windows Forms applications do not access the operating system or computer hardware directly. Instead, they use services of the .NET Framework, which in turn access the operating system and hardware.
- The .NET Framework consists of two main components: the .NET Framework Class Library and the Common Language Runtime.
- The .NET Framework Class Library provides files that contain pre-written code known as classes that are available to all of the .NET programming languages. This class library consists of thousands of classes, but you can create simple .NET applications once you learn how to use just a few of them.
- The Common Language Runtime, or CLR, manages the execution of .NET programs by coordinating essential functions such as memory management, code execution, security, and other services. Because .NET applications are managed by the CLR, they are called managed applications.
- The Common Type System is a component of the CLR that ensures that all .NET applications use the same basic data types no matter what programming languages are used to develop the applications.

## The Visual Studio IDE

Figure 1-4 shows the Visual Studio IDE. In practice, this IDE is often referred to simply as Visual Studio, and that’s how we’ll refer to it throughout this book. By now, you already know that this IDE supports all four languages presented in figure 1-2. In addition, you should realize that this IDE works with the .NET Framework presented in figure 1-3.

Visual Studio includes a designer that can be used to design the user interface for Windows Forms applications. These visual tools make this tough task much easier. You’ll be introduced to this designer in figure 1-8.

Visual Studio also includes an editor that can be used to work with any of the four languages presented in figure 1-2. This editor contains many features that make it easy to enter and edit the code for an application. You’ll be introduced to this editor in figure 1-9.

Before you take your tour of Visual Studio, though, it’s important that you understand what happens when you use Visual Studio to compile and run an application.

## The Visual Studio IDE

![](img/71238040e6ebdb807ff663de9d2d2b61_36_0.png)

### Description

- The Visual Studio IDE is often referred to as Visual Studio, even though that name is also used to refer to the entire suite of products, including the .NET Framework.
- Visual Studio supports all four languages presented in figure 1-2.
- Visual Studio includes designers that can be used to develop Windows Forms applications and Web Forms applications.
- Visual Studio includes a code editor that can be used to work with any of the four languages presented in figure 1-2 as well as other languages such as HTML and XML.

## How a C# application is compiled and run

Figure 1-5 shows how a C# application is compiled and run. To start, you use Visual Studio to create a *project*, which is made up of *source files* that contain C# statements. A project may also contain other types of files, such as sound, image, or text files.

After you enter the C# code for a project, you use the *C# compiler*, which is built into Visual Studio, to *build* (or compile) your C# source code into *Microsoft Intermediate Language (MSIL)*. For short, this can be referred to as *Intermediate Language (IL)*.

At this point, the Intermediate Language is stored on disk in a file that’s called an *assembly*. In addition to the IL, the assembly includes references to the classes that the application requires. The assembly can then be run on any PC that has the Common Language Runtime installed on it. When the assembly is run, the CLR converts the Intermediate Language to native code that can be run by the Windows operating system.

If you have developed applications with other languages, this process should be familiar to you. If this is your first language, though, you won’t really understand this process until you develop your first applications. Until then, just try to focus on the terms and concepts.

Incidentally, a *solution* is a container that can hold one or more projects. Although a solution can contain more than one project, the solution for a simple application usually contains just one project. In that case, the solution and the project are essentially the same thing.

## How C# differs from the other .NET languages

C# uses the same .NET Framework classes as the other .NET programming languages. These classes affect almost every aspect of programming, including creating and working with forms and controls, using databases, and working with basic language features such as arrays and strings. In addition, C# works with the same Visual Studio IDE as the other .NET languages. As a result, C# has many similarities to the other .NET languages. The main difference is the syntax of the language.

## How C# differs from Java

The C# language uses a syntax that’s similar to the syntax for the Java language. However, Java relies on a different framework of supporting classes, and the development environments for working with Java are different than Visual Studio. As a result, if you have experience with Java, it should be easy for you to learn the C# language. However, if Visual Studio and the .NET Framework classes are new to you, it may take some time for you to learn how they work.

## How a C# application is compiled and run

![](img/71238040e6ebdb807ff663de9d2d2b61_38_0.png)

### Operation

1. The programmer uses Visual Studio to create a *project*, which includes C# *source files*. In some cases, a project will also contain other types of files, such as graphic image, sound, or text files.

2. The C# *compiler* builds (translates) the C# source code for a project into *Microsoft Intermediate Language (MSIL)*, or just *Intermediate Language (IL)*. This language is stored on disk in an *assembly* that also contains references to the required classes. An assembly is an executable file that has an .exe or .dll extension.

3. The assembly is run by the .NET Framework's Common Language Runtime. The CLR manages all aspects of how the assembly is run, including converting the Intermediate Language to native code that can be run by the operating system, managing memory for the assembly, and enforcing security.

### About projects and solutions

- A *solution* is a container that can hold one or more projects.

## A tour of the Visual Studio IDE

With that as background, you’re ready to take a tour of the Visual Studio IDE. Along the way, you’ll learn some of the basic techniques for working in this environment. You’ll also see how some of the terms that you just learned are applied within the IDE.

## How to start Visual Studio

Figure 1-6 shows how to start Visual Studio and what the opening view of the IDE looks like. In the main window within the IDE, a Start Page is displayed. This page lets you open recent projects, create new ones, and get news and information about Visual Studio. Often, though, this page just slows you down, so you may want to close it, which you’ll learn how to do in figure 1-11.

Note that the first time you start Visual Studio, you’ll be asked to sign in to Visual Studio. You may want to do that if you’ll be working with Visual Studio from more than one device. Then, your settings will be synchronized across those devices. If you don’t already have an account, you can create one for free. And if you’re not interested in signing in, you can skip to the next step. Keep in mind, though, that if you’re using a trial version of Visual Studio or one of the free editions, you will only have access to them for 30 days. After that, you will need to create an account to continue using them.

In the next step, you’ll be asked to select the default environment settings. Then, you can choose Visual C# for the Development Settings option so your menus will look like the ones in this book. You can also select the blue, dark, or light color theme. Blue is the default, and it’s the one shown in this book.

If you’re using Visual Studio Community Edition, you should know that there are some minor differences between this edition and the Professional Edition that the screen illustrations in this book are based on. For example, the Start Page for the Community Edition is slightly different from the Start Page for the Professional Edition. This difference is trivial, though, as are any other differences you may come across. The exceptions are the features of the Professional Edition that aren’t available with the Community Edition. Since we don’t cover those features in this book, though, you don’t need to worry about them.
