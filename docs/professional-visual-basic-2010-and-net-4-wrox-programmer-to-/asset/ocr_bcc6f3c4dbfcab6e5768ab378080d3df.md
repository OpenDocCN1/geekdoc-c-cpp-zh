# The Visual Basic Compiler

When the .NET Framework was first introduced, one nice addition for the Visual Basic developer was the inclusion of a standalone language compiler. This meant you were not required to have the Visual Studio .NET 2002 IDE in order to build Visual Basic applications. In fact, you could take the .NET Framework from the Microsoft website (free of charge) and build Web applications, classes, modules, and more very simply, using a text editor such as Notepad. You could then take the completed files and compile them using the Visual Basic compiler.

The Visual Basic compiler is included along with the default .NET Framework install. Each version of the framework has a new compiler. In fact, note that while the core of the .NET 3.5 release is still running on the .NET Framework 2.0, the .NET Framework 3.5 release includes new compilers for both the Visual Basic and C# languages. Similarly, version 4 of the .NET Framework also ships with a new compiler. The compiler for the .NET Framework 2.0 is vbc.exe, and it can be found at C:\WINDOWS\Microsoft.NET\Framework\v2.0.50727\vbc.exe

The compiler for the .NET Framework 4 is also called vbc.exe, and it can be found at C:\WINDOWS\Microsoft.NET\Framework\v4.0.xxxx\vbc.exe

Note that on a 64-bit system you will actually find a folder for the framework under C:\Windows\Microsoft.NET\Framework64\v4.0. This version of the compiler runs within the 64-bit memory space, but keep in mind that targeting .NET 4.0 is still a 32-bit application. This mismatch is part of the reason why you need to target the x86 version of the compiler if you want to enable Edit and Continue debugging in Visual Studio 2010.

As for the future, it was announced at the 2008 Professional Developers Conference (PDC) that Microsoft was rewriting the language compilers using .NET. The goal is that with the release of V.Next (a version beyond 2010), the language compilers will have a 64-bit version. In the case of Visual Basic, the next version of the compiler will be written primarily in Visual Basic.

# THE VBC.EXE.CONFIG FILE

In addition to the vbc.exe file, there is a vbc.exe.config file in the directory as well. This XML file is used to specify the versions of the .NET Framework for which the compiler should build applications. Now that there are three versions of the .NET Framework available for our applications to work with, it is important to understand how this configuration file actually works.