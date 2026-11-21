# Perspective

This chapter completes the skills that you need to develop object-oriented programs in C#. With these skills, you will be able to implement the types of classes that are commonly used in business applications. Although C# provides some additional features that aren't presented in this book, chances are you'll never need to use them.

# Terms

+   nested classes
+   partial classes
+   partial methods
+   namespace
+   XML documentation
+   documentation element
+   XML tag
+   start tag
+   end tag
+   class library
+   DLL file

# Exercise 16-1 Add XML documentation to a class

+   1. Open the application in the C:\C# 2012\Chapter 16\CustomerMaintenance directory. Then, add XML documentation for each member of the Customer class.
+   
+   2. Open the Add Customer form, and activate IntelliSense for each constructor, property, and method of the Customer class. Note how Visual Studio automatically displays the XML documentation in the screen tip.
+   
+   3. Continue experimenting until you're comfortable with how XML documentation works. Then, close the solution.

# Exercise 16-2 Create and use a class library

In this exercise, you'll create a class library that contains the Validator class. Then, you'll use that class library with the CustomerMaintenance application.

+   1. Create a new Class Library project named ValidationLib. Then, delete the empty Class1.cs file, and add the Validator.cs file from the CustomerMaintenance project that you worked on in the previous exercise.
+   
+   2. Change the namespace in the Validator class to Murach.Validation, and add a reference to the System.Windows.Forms.dll assembly. Then, use the Build→Build Solution command to build the class library, and close the solution.
+   
+   3. Open the application that you used in the previous exercise, delete the Validator.cs file, and add a reference to the ValidationLib assembly you created in step 2. Then, open the Add Customer form and add a using statement for the Murach.Validation namespace.
+   
+   4. Run the project and test it to make sure the validation works correctly.