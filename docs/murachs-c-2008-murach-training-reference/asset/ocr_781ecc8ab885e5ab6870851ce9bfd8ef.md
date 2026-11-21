# How to develop C++ 2008 projects that use legacy C and native C++ code

In the last few topics, you learned how to use the Visual Studio command prompt to create and work with legacy C, native C++, and C++ 2008 applications. But you can also use legacy C and native C++ code along with C++ 2008 code in Windows Forms projects like the ones you’ve seen throughout this book. You can also use legacy C and native C++ code in Visual Studio console projects and in projects that use both forms and the console.

# How to create a console application

When you use Visual Studio, you can create both managed and unmanaged console applications. Because unmanaged code is faster than managed code, it’s typically used for applications that require intense calculations. Managed code, on the other hand, is typically used when it’s more important for the application to be bulletproof.

Figure 19-10 shows how to create both managed and unmanaged console applications. To create an unmanaged application, you typically start from a project with no files. Then, you can add existing source files to the project, or you can add new source or header files and then copy and paste existing code or add new code.

If you create a managed console application, the new project will contain the standard source and header files. Then, you can copy and paste existing code into the main source file or new header files you add. You can also add new code to the new or existing files.

# How to create a Windows Forms application

To create a Windows Forms application, you use the techniques you’ve learned throughout this book. Then, just as you can for a managed console application, you can copy and paste existing code into the main source file or new header files you add, and you can add new code to the new or existing files. You can also add code to the header file for the default form, or to the header or source files for any forms you add.