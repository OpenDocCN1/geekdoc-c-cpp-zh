
![](img/9e8943a8ec32fe260d556824a524bdf0_40_0.png)

7. The contents of the HelloWorld2.csproj file should look like this:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net6.0</TargetFramework>
  </PropertyGroup>

</Project>
```

This project file is the same as the one that you created manually in the previous exercise.

8. Open the Program.cs file. It should contain the following code:

```csharp
using System;

namespace HelloWorld2
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Hello World!");
        }
    }
}
```

This program file is a little more complicated than the one you created earlier, although it does exactly the same thing. The Program.cs file defines a class called Program that contains a method called Main. In C#, all executable code must be defined within a method, and all methods must belong to a class or a struct. You'll learn more about classes in Chapter 7, “Creating and managing classes and objects,” and about structs in Chapter 9, “Creating value types with enumerations and structures.”

The Main method designates the program’s entry point. This method should be defined in the manner specified in the Program class as a static method; otherwise, the .NET Framework might not recognize it as the starting point for your application when you run it. (You’ll look at methods in detail in Chapter 3, “Writing methods and applying scope.” Chapter 7 provides more information on static methods.)

At this point, you’re probably thinking, “I didn’t create a Program class or a Main method” in the previous exercise. In the latest version of C#, if you have a simple application such as that shown in the first exercise, the C# compiler will create its own entry point if you don’t provide one. (You can think of this as a compiler-synthesized Main method, although its name is actually Main.) This can save you writing unnecessary boilerplate code in many cases; just compare the preceding code to the program you wrote in the previous exercise to see what I mean. However, the console application template provided with the .NET CLI always creates a Program class and a Main method. Additionally, other types of applications use a different way of marking the entry point for a program that doesn’t utilize a Main method. The templates for these types of applications generate the appropriate startup code. You’ll see an example later in this chapter in the section “Creating a graphical application.”

As for the using statement and the namespace definition, you’ll learn more about these items later in this chapter.

- 9. Don't change anything; close Notepad, and return to the command prompt.

- 10. Compile and run the application. This is the same command you used in the previous exercise.

```
dotnet run
```

The result should be the message Hello World! displayed on the screen.

## Beginning programming with the Visual Studio 2022 environment

Now that you’ve seen the basic structure of a C# application, it’s time to turn your attention to Visual Studio 2022. Visual Studio is a tool-rich development environment containing the functionality that you need to create large or small C# projects running on Windows. You can even construct projects that seamlessly combine modules written in different programming languages, such as C++, Visual Basic, and F#. In the next exercise, you’ll open the Visual Studio 2022 development environment and create another version of the Hello World! console application.

- 1. On the Windows taskbar, select Start, type Visual Studio 2022, and press Enter. Alternatively, select the Visual Studio 2022 icon on the Start menu.

Visual Studio 2022 starts and displays the Start page, similar to the following image:

![](img/9e8943a8ec32fe260d556824a524bdf0_42_0.png)

- 2. In the Get started pane, select Create a new project.

The Create a new project dialog opens. This dialog lists the templates that you can use as a starting point for building an application. The dialog categorizes templates according to the programming language you're using and the type of application.

- 3. In the Create a new project dialog, enter the following values, and select Next:

  - a. In the All languages dropdown list box, select C#.
  - b. In the All platforms dropdown list box, select Windows.
  - c. In the All project types dropdown list box, select Console.
  - d. Select the Console App (.NET Framework) template.

![](img/9e8943a8ec32fe260d556824a524bdf0_43_0.png)

> Note The .NET Framework version of the template uses an implementation of .NET that is specific to Windows. The .NET Core version of the Console Application template uses a version of .NET that is available not just on Windows but also on Linux and macOS. However, the .NET Framework version of the template is sufficient for this exercise.

- 4. In the Configure your new project dialog, enter the following values, and select Create:

  - a. In the Project name field, type TestHello.
  - b. In the Location field, type C:\Users\YourName\Documents\Microsoft Press\VCSBS\Chapter 1\.
  - c. Leave the Solution name box set to TestHello.
  - d. Ensure that the Place solution and project in the same directory checkbox is left unchecked.
  - e. Leave the Framework option set to its default value.

![](img/9e8943a8ec32fe260d556824a524bdf0_44_0.png)

Visual Studio creates the project by using the Console Application template. Visual Studio then displays the starter code for the project, as in the following image.

Menu bar Toolbar Code and Text Editor window

![](img/9e8943a8ec32fe260d556824a524bdf0_44_1.png)

The menu bar at the top of the screen provides access to the features you'll use in the programming environment. You can use the keyboard or mouse to access the menus and commands, exactly as you can in all Windows-based programs. The toolbar is located beneath the menu bar. It provides button shortcuts to run the most frequently used commands.

The Code and Text Editor window, occupying the main part of the screen, displays the contents of source files. In a multifile project, when you edit more than one file, each source file has its own tab labeled with the name of the source file. You can select the tab to bring the named source file to the foreground in the Code and Text Editor window.

The Solution Explorer pane appears on the right side of the IDE, adjacent to the Code and Text Editor window.

![](img/9e8943a8ec32fe260d556824a524bdf0_45_0.png)

Solution Explorer displays the names of the files associated with the project, among other items. You can also double-click a file name in Solution Explorer to bring that source file to the foreground in the Code and Text Editor window.

- 5. Examine the files listed in Solution Explorer, which Visual Studio 2022 has created as part of your project:

  - **Solution 'TestHello'** This is the top-level solution file. Each application contains a single solution file. A solution can contain one or more projects, and Visual Studio 2022 creates the solution file to help organize these projects. If you use File Explorer to look at your Documents\Microsoft Press\VCSBS\Chapter 1\TestHello folder, you'll see that the actual name of this file is TestHello.sln.

  - **TestHello** This is the C# project file. Each project file references one or more files containing the source code and other artifacts for the project, such as graphics images. You must write all the source code in a single project in the same programming language. In File Explorer, this file is actually called TestHello.csproj, and it’s stored in the [Microsoft Press]\VCSBS\Chapter 1\TestHello/TestHello folder in your Documents folder.

  - **Properties** This is a folder in the TestHello project. If you expand it (select the arrow next to Properties), you’ll see that it contains a file called AssemblyInfo.cs. This is a special file that you can use to add attributes to a program, such as the name of the author, the date the program was written, and so on. You can specify additional attributes to modify how the program runs. Explaining how to use these attributes is beyond the scope of this book.

  - **References** This folder contains references to libraries of compiled code that your application can use. When your C# code is compiled, it is converted into a library and given a unique name. In the Microsoft .NET Framework, these libraries are called **assemblies**. Developers use assemblies to package useful functionality that they have written so that they can distribute it to other developers who might want to use these features in their own applications. If you expand the References folder, you’ll see the default set of references that Visual Studio 2022 adds to your project. These assemblies provide access to many of the commonly used features of the .NET Framework and are provided by Microsoft with Visual Studio 2022. You’ll learn about many of these assemblies as you progress through the exercises in this book.

  - **App.config** This is the application configuration file. It is optional, and it might not always be present. You can specify settings that your application uses at runtime to modify its behavior, such as the version of the .NET Framework to use to run the application. You’ll learn more about this file in later chapters of this book.

  - **Program.cs** This is the C# source file generated by the template, and it’s displayed in the Code and Text Editor window when the project is first created. You replace the contents of this file with your own application code.

### Writing your first program using Visual Studio 2022

You learned earlier that the Program.cs file defines a class called Program that contains a method called Main.

> Note C# is a case-sensitive language. You must spell Main with an uppercase M.

In the following exercises, you’ll modify the code to also display the message Hello YourName! to the console window. You’ll build and run the application using Visual Studio. You’ll also learn how namespaces are used to partition code elements.
