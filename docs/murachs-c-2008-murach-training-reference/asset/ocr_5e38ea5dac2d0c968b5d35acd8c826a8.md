# The Solution Explorer

![](bbox=[0.25, 0.11, 0.51, 0.4])

# Description

+   - You use the Solution Explorer to manage and display the files and projects in a solution. The Solution Explorer lists all of the projects for the current solution, as well as all of the files that make up each project.
+   - Plus (+) and minus (-) signs in the Solution Explorer indicate groups of files. You can click these signs to expand and collapse the groups.
+   - You can perform most of the functions you need by using the buttons at the top of the Solution Explorer window. The buttons you'll use most are the View Code and View Designer buttons, which open or switch to the Code Editor and Form Designer windows.

# Project files

+   - The Solution Explorer uses different icons to distinguish between source code files that define forms and source code files that don't define forms.
+   - Each form is defined by a header file (.h) and a source file (.cpp). The header file contains automatically generated code along with code supplied by the programmer that implements the form. The source file contains #include directives that effectively include the code in the stdafx.h file and the matching header file in the source file.
+   - The form that's created by default when you create a Windows application can be referred to as the main form. The source file for the main form includes code that creates an instance of the form and runs the application.
+   - In addition to the files for the forms of a project, a Windows application includes a variety of support files that are created by default.