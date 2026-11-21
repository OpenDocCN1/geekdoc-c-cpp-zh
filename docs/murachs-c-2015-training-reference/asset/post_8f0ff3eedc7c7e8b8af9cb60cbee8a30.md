
## How to create a class library project

To create a class library project, you use the Class Library template that's available from the New Project dialog box. After you complete this dialog box, Visual Studio creates a class library project that consists of a single class named Class1. Then, you can enter the code for this class and create additional classes using the techniques you've already learned. Or, if the classes you want to place in the library already exist in other projects, you can delete the Class1.cs file and use the Project➤Add Existing Item command to copy the classes into the class library project.

Figure 16-7 shows a class library project named ValidationLibrary that includes a class named Validator. This is the same Validator class that was presented in chapter 12. In this case, though, the class is stored in a class library project instead of in the Windows Forms project that uses it.

Notice the name of the namespace for this class. When you place classes in a class library, you should create a namespace that indicates the purpose of the classes in the namespace. In this case, I created a namespace named Murach.Validation.

Before I go on, you should realize that if the classes in your class library require access to classes in namespaces other than the System namespace, you'll need to add a reference to the assembly file that contains those classes. You'll learn the details of adding references in the next figure. For now, just realize that the Validator class uses the MessageBox class in the System.Windows.Forms namespace. Because of that, a reference to this namespace was added to the ValidationLibrary class library.

When you're done designing a class library, you build it to create an assembly. The assembly for a class library is a DLL file, or just DLL. This is a file with the dll extension that contains the executable code for the class library. By default, this file includes debugging information and is stored in the bin\Debug folder beneath the project folder for the project. Because you don't want the final version of a class library to include debugging information, though, you'll want to create a DLL file without this information when you're done testing the class library. To do that, you change the solution configuration from Debug to Release as described in this figure before you build the class library. Then, the DLL file is stored in the bin\Release folder, and you can include a reference to this file in other projects as described in the next topic.

As you're developing a class library, it's often useful to create the class library as a project in a solution that also has a Windows Forms project. That way, you can use the Windows Forms project to test the class library. To add a new class library project to an existing solution, right-click the solution in the Solution Explorer, then choose Add➤New Project. You can also add an existing class library project to a solution by choosing Add➤Existing Project. If you do that, though, keep in mind that you're working with the original class library project, not a copy of it. So any changes you make affect the original class library.

## A class library project

![](img/71238040e6ebdb807ff663de9d2d2b61_546_0.png)

## Description

- To create a class library project, display the New Project dialog box. Then, select the Class Library template and enter a name and location for the project.
- By default, a class library project includes a single class named Class1. You can modify this class any way you want or delete it from the project. You can also add new classes using the Project→Add Class command, and you can add classes from another project using the Project→Add Existing Item command.
- You should create a namespace for your class library that indicates the purpose of the classes contained in the library. In this example, the namespace is Murach.Validation.
- To compile a class library project, select the Release option from the Solution Configurations combo box in the Standard toolbar. Then, select the Build→Build Solution command. The class library is compiled into a DLL file that’s stored in the bin\Release folder for the project.

## Note

- The Validator class shown above requires the System.Windows.Forms namespace so it can use the MessageBox class to display error messages. Because class libraries don’t have access to this namespace by default, a reference to this namespace has been added to the project. See figure 16-8 for information on how to add a reference to a project.

## How to add a reference to a class library

Figure 16-8 shows how to add a reference to a class library so you can use its classes in an application. To add a reference to a class library in a project, you use the Reference Manager dialog box. From this dialog box, you can use the Browse page to locate the DLL file for the class library you want to refer to. Then, when you select that file and click the OK button, a reference to this file is added to the References folder in the Solution Explorer. After that, you can use the classes in the referenced class library.

If you have created a class library as a project in the same solution with a Windows Forms application, you can add a reference to the class library by selecting the project from the Projects page of the Reference Manager dialog box instead of locating the DLL for the project. Then, when you have the application working the way you want it, you can remove the class library project from the solution and add a reference to the DLL file for this project.

You can also use the Reference Manager dialog box to add references to namespaces defined by the .NET Framework. To do that, you display the Assemblies page and then check the namespaces you want to add.

## How to use the classes in a class library

Once you have added a reference to a class library to your project, you can use the classes in the class library the same way you use the .NET Framework classes. First, you can add a using directive at the beginning of a C# class that specifies the namespace used by the class library to make it easier to refer to the classes it contains. The code example in figure 16-8, for example, shows a using directive for the Murach.Validation namespace.

After you add the using directive, you can use the classes in the library as if they were part of the same project. A compilation arises, however, if the class you want to refer to in the class library has the same name as a class in another namespace in the project or has the same name as the namespace that contains the project (which is usually the same as the project name). In that case, you have to qualify the name of the class so C# knows where to look for it.

## A project that includes a reference to a class library

![](img/71238040e6ebdb807ff663de9d2d2b61_548_0.png)

## A using directive that simplifies access to the validation class library

```
using Murach.Validation;
```

## How to use a class library

- Add a reference to the class library to your project by right-clicking the References folder in the Solution Explorer and selecting the Add Reference command. In the Reference Manager dialog box, display the Browse page, click the Browse button, locate the DLL for the class library, select it, and click the OK button.
- If the class library project is included in the same solution as the client project, that project will appear in the list on the Projects page. Then, you can add a reference for the class library by double-clicking the project name.
- Once you have added a reference to the class library, you can include a using directive for the class library’s namespace in any class that uses it. You can then use the classes in the class library without qualification. Alternatively, you can qualify the class names with the namespace name you assigned to the library.

## Perspective

This chapter completes the skills that you need to develop object-oriented programs in C#. With these skills, you will be able to implement the types of classes that are commonly used in business applications. Although C# provides some additional features that aren't presented in this book, chances are you'll never need to use them.

## Terms

- nested classes
- partial classes
- partial methods
- namespace
- XML documentation
- documentation element
- XML tag
- start tag
- end tag
- class library
- DLL file

## Exercise 16-1 Add XML documentation to a class

1. Open the application in the C:\C# 2015\Chapter 16\CustomerMaintenance directory. Then, add XML documentation for each member of the Customer class.
2. Open the Add Customer form, and activate IntelliSense for each constructor, property, and method of the Customer class. Note how Visual Studio automatically displays the XML documentation in the screen tip.
3. Continue experimenting until you're comfortable with how XML documentation works. Then, close the solution.

## Exercise 16-2 Create and use a class library

In this exercise, you'll create a class library that contains the Validator class. Then, you'll use that class library with the CustomerMaintenance application.

1. Create a new Class Library project named ValidationLib. Then, delete the empty Class1.cs file, and add the Validator.cs file from the CustomerMaintenance project that you worked on in the previous exercise.
2. Change the namespace in the Validator class to Murach.Validation, and add a reference to the System.Windows.Forms namespace. Then, use the Build→Build Solution command to build the class library, and close the solution.
3. Open the application that you used in the previous exercise, delete the Validator.cs file, and add a reference to the ValidationLib assembly you created in step 2. Then, open the Add Customer form and add a using directive for the Murach.Validation namespace.
4. Run the project and test it to make sure the validation works correctly.
