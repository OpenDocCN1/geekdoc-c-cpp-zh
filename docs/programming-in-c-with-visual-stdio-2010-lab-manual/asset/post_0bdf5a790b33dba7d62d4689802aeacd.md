
- On the Build menu, click Build Solution. Correct any errors.

### Task 7: Examine the CreateQuery method

- In the task list, locate the TODO - Examine the CreateQuery method task, and then double-click this task. This task is located in the CreateQuery method.

This method is the starting point for the lambda expression generation. The method accepts parameters that indicate which query criteria the lambda expression should include and the upper and lower ranges for each of these criteria.

The method first calls the BuildLambdaExpressionForQueryCriteria method to construct a lambda expression that incorporates the query criteria. It then calls the BuildLambdaExpressionForOrderBy method to construct the lambda expression that defines the sort order for retrieving the data. Note that, at this point, it is possible that either of these expressions may still be null if the user either did not specify any criteria or did not specify a sort key.

After the method creates the expression objects, it creates an IEnumerable generic collection named query that is based on the TestResult type, and it initializes the object with the data in the stressData parameter.

If the lambda expression that specifies the query criteria is not null, the method then filters the data in the IEnumerable collection by invoking the Where LINQ extension method on the collection. The parameter to the Where method is the lambda expression that contains the query criteria. Note that the Compile method of an Expression<TDelegate> object converts expression tree into a compiled lambda expression that the common language runtime (CLR) can execute.

If the lambda expression that defines the sort order is not null, this method then applies this lambda expression to the IEnumerable collection by using the OrderBy LINQ extension method. As a result, the Compile method converts the expression tree that defines the sort key into code that can be executed by using the CLR.

If the user specifies that the query should return a limited number of rows, the Take LINQ extension method is applied to the IEnumerable collection with the limit that the user specifies.

Finally, the IEnumerable collection is returned to the caller. Note that this method does not run the LINQ query. This action occurs in the DisplayResults_Click method, when the code calls the Count method of the IEnumerable collection.

### Task 8: Test the solution

- 1. Run the application:
  - On the Debug menu, click Start Without Debugging.
- 2. In the Stress Data Analyzer window, click Display to display all results with no query criteria, sort key, or limit to the number of items that are returned. Note the time that it takes to execute the query.

> Note: This test is different from the test that you performed at the end of the first exercise. In the original application, the LINQ query used a lambda expression that contained criteria for all properties, whereas this test does not use any criteria. Therefore, the operation should be faster.

- 3. Select the Test Date and Temperature check boxes, modify the search criteria to the values in the following table, and then click Display again.

| Criteria | Value |
|---|---|
| Test Date | From 02/01/2009 To 02/28/2009 |
| Temperature | From 250 to 450 |

- 4. When the query is complete, examine the contents of the box in the lower part of the window. The search should return 1,676 values, as in the test in Exercise 1. However, the time it takes to execute the query should again be less than the time that you recorded in Exercise 1.

- 5. Clear the Test Date and Temperature check boxes, and then select the Limit? check box. Set the limit value to 2,000, and then click Display.
  - Note that when the number of rows is reduced, the time it takes to execute the query is substantially reduced.

- 6. In the Order By section, select Temperature, and then click Display again.
  - Note that the expression takes substantially longer to execute when a sort key is included in the expression.

- 7. Close the Stress Data Analyzer window, and then return to Visual Studio.
- 8. Close Visual Studio:
  - In Visual Studio, on the File menu, click Exit.

## Module 15

## Lab Answer Key: Integrating Visual C# Code with Dynamic Languages and COM Components

## Contents:

- Exercise 1: Integrating Code Written by Using a Dynamic Language into a Visual C# Application 2
- Exercise 2: Using a COM Component from a Visual C# Application 16

## Lab 15: Integrating Visual C# Code with Dynamic Languages and COM Components

## Exercise 1: Integrating Code Written by Using a Dynamic Language into a Visual C# Application

### Task 1: Examine the Python and Ruby code

- 1. Log on to the 10266A-GEN-DEV virtual machine as Student with the password Pa$$word.
- 2. Open Microsoft Visual Studio 2010:
  - Click Start, point to All Programs, click Microsoft Visual Studio 2010, and then click Microsoft Visual Studio 2010.
- 3. Using Notepad, open the Shuffler.py file in the E:\Labfiles\Lab 15\Python folder:
  - a. Using Windows Explorer, move to the E:\Labfiles\Lab 15\Python folder.
  - b. Right-click Shuffler.py, and then click Open.
  - c. In the Windows dialog box, click Select a program from a list of installed programs, and then click OK.
  - d. In the Open with dialog box, click Notepad, and then click OK.

In Notepad, examine the Python code.

The Shuffler.py file contains a Python class called Shuffler that provides a method called Shuffle. The Shuffle method takes a parameter called data that contains a collection of items. The Shuffle method implements the Fisher-Yates-Durstenfeld algorithm to randomly shuffle the items in the data collection.

The Python class also exposes a function called CreateShuffler that creates a new instance of the Shuffler class. You will use this method from Microsoft Visual C# to create a Shuffler object.

- 4. Close Notepad.

- 5. Using Notepad, open the Trapezoid.rb file in the E:\Labfiles\Lab 15\Ruby folder:
  - a. Using Windows Explorer, move to the E:\Labfiles\Lab 15\Ruby folder.
  - b. Right-click Trapezoid.rb, and then click Open.
  - c. In the Windows dialog box, click Select a program from a list of installed programs, and then click OK.
  - d. In the Open with dialog box, click Notepad, and then click OK.

- 6. In Notepad, examine the Ruby code.

The Trapezoid.rb file contains a Ruby class called Trapezoid that models simple trapezoids. The constructor expects the angle of the lower-left vertex, the length of the base, the length of the top, and the height of the trapezoid. The lengths of the remaining sides and angles are calculated.

> **Note:** The Trapezoid class models a subset of possible trapezoids. The length of the base must be greater than the length of the top, and the specified vertex must be an acute angle.

The lengths of the sides, the angles of each vertex, and the height are exposed as properties.

The to_s method returns a string representation of the trapezoid.

> **Note:** The to_s method is the Ruby equivalent of the ToString method in the Microsoft .NET Framework. The Ruby binder in the dynamic language runtime (DLR) automatically translates a call to the ToString method on a Ruby object to a call to the to_s method.

The area method calculates the area of the trapezoid.

The Ruby file also provides a function called CreateTrapezoid that creates a new instance of the Trapezoid class.

- 7. Close Notepad.

### Task 2: Open the starter project

- Open the DynamicLanguageInterop solution in the E:\Labfiles\Lab 15\Starter\DynamicLanguageInterop folder:
  - a. On the File menu, point to Open, and then click Project/Solution.
  - b. In the Open Project dialog box, move to the E:\Labfiles\Lab 15\Starter\DynamicLanguageInterop folder.
  - c. Click DynamicLanguageInterop.sln, and then click Open.

### Task 3: Create a Python object and call Python methods

- 1. Examine the InteropTestWindow.xaml file:
  - In Solution Explorer, expand the DynamicLanguageInterop project, and then double-click the InteropTestWindow.xaml file.

This window contains two tabs, labeled Python Test and Ruby Test.

The Python Test tab enables you to type values into the Data box and specify whether this is text or numeric data. When you click Shuffle, the data will be packaged up into an array and passed to the Shuffle method of a Python Shuffler object. The shuffled data will be displayed in the Shuffled Data box.

The functionality to create the Python object and call the Shuffle method has not yet been implemented; you will do this in this task.

- 2. Add references to the assemblies listed in the following table. The DLR uses these assemblies to provide access to the IronPython runtime.

| Assembly | Path |
| :--- | :--- |
| IronPython | C:\Program Files\IronPython 2.6 for .NET 4.0\IronPython.dll |
| IronPython.Modules | C:\Program Files\IronPython 2.6 for .NET 4.0\IronPython.Modules.dll |
| Microsoft.Dynamic | C:\Program Files\IronPython 2.6 for .NET 4.0\Microsoft.Dynamic.dll |
| Microsoft.Scripting | C:\Program Files\IronPython 2.6 for .NET 4.0\Microsoft.Scripting.dll |

- a. In Solution Explorer, right-click References, and then click Add Reference.
- b. In the Add Reference dialog box, click Browse.
- c. Move to the C:\Program Files\IronPython 2.6 for .NET 4.0 folder.
