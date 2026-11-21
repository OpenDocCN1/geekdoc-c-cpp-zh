# How to add a reference to a class library

Figure 16-8 shows how to add a reference to a class library so you can use its classes in an application. To add a reference to a class library in a project, you use the Reference Manager dialog box. From this dialog box, you can use the Browse page to locate the DLL file for the class library you want to refer to. Then, when you select that file and click the OK button, a reference to this file is added to the References folder in the Solution Explorer. Then, you can use the classes in the referenced class library.

If you have created a class library as a project in the same solution with a Windows Forms application, you can add a reference to the class library by selecting the project from the Solutions page of the Reference Manager dialog box instead of locating the DLL for the project. Then, when you have the application working the way you want it, you can remove the class library project from the solution and add a reference to the DLL file for this project.

# How to use the classes in a class library

Once you have added a reference to a class library to your project, you can use the classes in the class library the same way you use the .NET Framework classes. First, you can add a using statement at the beginning of a C# class that specifies the namespace used by the class library to make it easier to refer to the classes it contains. The code example in figure 16-8, for example, shows a using statement for the Murach.Validation namespace.

After you add the using statement, you can use the classes in the library as if they were part of the same project. A complication arises, however, if the class you want to refer to in the class library has the same name as a class in another namespace in the project or has the same name as the namespace that contains the project (which is usually the same as the project name). In that case, you have to qualify the name of the class so C# knows where to look for it.