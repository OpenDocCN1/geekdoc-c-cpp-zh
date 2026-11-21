6. Open the File menu, select **Save As**, and save the file with the name **Program.cs** in the **Microsoft Press\\VCSBS\\Chapter 1\\HelloWorld** folder in your **Documents** folder.

Note All C# code files should have the suffix .cs.

7. Open the File menu and select **New** to create a new, blank file.

8. Add the following text to this file:

```
<Project Sdk="Microsoft.NET.Sdk">
<PropertyGroup>
<OutputType>Exe</OutputType>
<TargetFramework>net6.0</TargetFramework>
</PropertyGroup>
</Project>
```

This is an example of a C# project file. The .NET CLI tools will use this file to compile your code into an executable application. The contents of this file specify the type of executable file to create (an .exe file), and the version of the .NET runtime to use to build and run the application (.NET 6.0). You’ll see later in this book that you can create other types of executable files, such as dynamic-link libraries (DLLs), which can be shared by many applications.

9. Open the File menu, select **Save As**, and save the file with the name **Hello.csproj** in the **Microsoft Press\\VCSBS\\Chapter 1\\HelloWorld** folder in your **Documents** folder.

Note C# project files should have the suffix .csproj.

10. Close Notepad, return to the command prompt window, and run the following command to move to the HelloWorld folder:

```
cd HelloWorld
```

11. Run the dir command and verify that the folder contains the two files HelloWorld.csproj and Program.cs.

![](bbox=[0.215, 0.676, 0.865, 0.906])