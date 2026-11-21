# The Solution Explorer

![](bbox=[0.15, 0.1, 0.38, 0.4])

View Code button

Project

Namespace references

C# source files for a form

# Description

+   - You use the Solution Explorer to manage and display the files and projects in a solution. The Solution Explorer lists all of the projects for the current solution, as well as all of the files that make up each project.
+   - The > and v symbols in the Solution Explorer indicate groups of files. You can click these symbols to expand and collapse the groups.
+   - You can use the buttons at the top of the Solution Explorer window to perform a variety of functions, including viewing the code in a file in the Code Editor.

# Project files

+   - The Solution Explorer uses different icons to distinguish between source code files that define forms and source code files that don’t define forms.
+   - Each form is defined by two C# source files where each file contains a partial class. The file with the cs extension contains the code that’s entered by the programmer, and the file with the Designer.cs extension contains the code that’s generated when the programmer works with the Form Designer. When the project is compiled, these partial classes are combined into a single class that determines the appearance and operation of the form.
+   - A source code file that doesn’t define a form is usually stored in a single C# source file that contains a single class.
+   - The Program.cs and app.config files are created automatically. The Program.cs file contains the C# code that starts the application and runs the first form in the application. The app.config file contains configuration information for the application.
+   - The References folder contains references to the assemblies for the namespaces that the application can use. These namespaces contain the classes that the project requires. In most cases, all the references that you need are included when the project is created.