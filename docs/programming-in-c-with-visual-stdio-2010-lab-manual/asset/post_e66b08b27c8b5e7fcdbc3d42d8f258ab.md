
2. Delete the comment, and then modify the line of code that calls the TextFileOperations.ReadTextFileContents method to call the TextFileOperations.ReadAndFilterTextFileContents method instead. Pass the fileName field as the parameter, and then save the result in the Text property of the editor TextBox control.

Your code should resemble the following code example.

```
...
if (filename != string.Empty)
{
    // Call the new read file contents method
    editor.Text =
    TextFileOperations.ReadAndFilterTextFileContents(filename);
}
...
```

3. Build the solution and correct any errors:

On the Build menu, click Build Solution.

4. Start the application without debugging:

On the Debug menu, click Start Without Debugging.

5. In the MainWindow window, click Open.

6. In the Open dialog box, move to the E:\Labfiles\Lab 5\Ex2\Starter folder, click Commands.txt, and then click Open.

7. In the MainWindow window, verify that the text in the following code example is displayed in the editor TextBox control.

```
Move x, 10
Move y, 20
If x &lt; y Add x, y
If x &gt; y &amp; x &lt; 20 Sub x, y
Store 30
```

This is the text from the Commands.txt file. Notice that the <, >, and & characters have been replaced with the text &lt;, &gt;, and &amp;.

8. Close the MainWindow window and return to Visual Studio.

## Task 4: Implement test cases

1. In the task list, locate the TODO - Complete Unit Tests task. Double-click this task.

This task is located in the TextFileOperationsTest class.

2. Examine the ReadAndFilterTextFileContentsTest method, and then uncomment the commented line.

This method creates three strings:

- a. The filename string contains the path of a prewritten file that contains specific content.
- b. The expected string contains the contents of the prewritten file, including formatting and escape characters.
- c. The actual string is initialized by calling the ReadAndFilterTextFileContents method that you just implemented.

The test method then uses an Assert statement to verify that the expected and actual strings are the same.

This method is complete, and requires no further work:

- • Uncomment the fourth line of code, to enable the method to call the FileEditor.TextFileOperations.ReadAndFilterTextFileContents method.

3. Run all tests in the solution, and verify that all tests execute correctly:

- a. On the Build menu, click Build Solution.
- b. On the Test menu, point to Run, and then click All Tests in Solution.
- c. Wait for the tests to run, and then in the Test Results window, verify that all tests passed.

## Module 6

## Lab Answer Key: Creating New Types

- Contents:
- Exercise 1: Using Enumerations to Specify Domains ... 2
- Exercise 2: Using a Struct to Model a Simple Type ... 9
- Exercise 3: Using a Class to Model a More Complex Type ... 12
- Exercise 4: Using a Nullable Struct ... 25

## Lab 6: Creating New Types

### Exercise 1: Using Enumerations to Specify Domains

### Task 1: Open the Enumerations solution

1. Log on to the 10266A-GEN-DEV virtual machine as Student with the password Pa$$w0rd.

2. Open Microsoft Visual Studio 2010:
  - Click Start, point to All Programs, click Microsoft Visual Studio 2010, and then click Microsoft Visual Studio 2010.

3. Open the Enumerations solution in the E:\Labfiles\Lab 6\Ex1\Starter folder:
  - a. In Visual Studio, on the File menu, point to Open, and then click Project/Solution.
  - b. In the Open Project dialog box, move to the E:\Labfiles\Lab 6\Ex1\Starter folder, click Enumerations.sln, and then click Open.

### Task 2: Add enumerations to the StressTest namespace

1. Review the task list:
  - a. If the task list is not already visible, on the View menu, click Task List.
  - b. If the Task List is displaying User Tasks, in the drop-down list box click Comments.

2. Locate the TODO - Implement Material, CrossSection, and TestResult enumerations task, and then double-click this task. This task is located in the StressTestType.cs file.

3. In the StressTest namespace, define a new enumeration named Material. The enumeration should have the following values:
  - a. StainlessSteel
  - b. Aluminum
  - c. ReinforcedConcrete
  - d. Composite
  - e. Titanium

Your code should resemble the following code example.

```csharp
namespace StressTest
{
    public enum Material
    {
        StainlessSteel,
        Aluminum,
        ReinforcedConcrete,
        Composite,
        Titanium
    }
}
...
```

4. Below the Material enumeration, define a new enumeration named CrossSection. The enumeration should have the following values:

- a. IBeam
- b. Box
- c. ZShaped
- d. CShaped

Your code should resemble the following code example.

```csharp
namespace StressTest
{
    ...
    public enum CrossSection
    {
        IBeam,
        Box,
        ZShaped,
        CShaped
    }
}
...
```

5. Below the CrossSection enumeration, define a new enumeration named TestResult. The enumeration should have the following values:

- a. Pass
- b. Fail

Your code should resemble the following code example.

```csharp
namespace StressTest
{
    ...
    public enum TestResult
    {
        Pass,
        Fail
    }
    ...
}
```

6. Build the solution and correct any errors:

- • On the Build menu, click Build Solution. Correct any errors.

### Task 3: Retrieve the enumeration values

1. In the TestHarness project, display the MainWindow.xaml window:

- • In Solution Explorer, expand the TestHarness project, and then double-click MainWindow.xaml.

The purpose of the TestHarness project is to enable you to display the values from each of the enumerations. When the application runs, the three lists are populated with the values that are defined for each of the enumerations. The user can select an item from each list, and the application will construct a string from the corresponding enumerations.

2. In the task list, locate the TODO - Retrieve user selections from the UI task, and then double-click this task. This task is located in the MainWindow.xaml.cs class.

3. Remove the comment, and add code to the selectionChanged method to perform the following tasks:

- a. Create a Material object called selectedMaterial and initialize it to the value of the SelectedItem property in the materials list box.
- b. Create a CrossSection object called selectedCrossSection and initialize it to the value of the SelectedItem property in the crosssections list box.
- c. Create a TestResult object called selectedTestResult and initialize it to the value of the SelectedItem property in the testresults list box.

Hint: The SelectedItem property of a ListBox control has the object type. You must cast this property to the appropriate type when you assign it to an enumeration variable.

Your code should resemble the following code example.

```csharp
if (materials.SelectedIndex == -1 ||
crosssections.SelectedIndex == -1 ||
testresults.SelectedIndex == -1)
{
    return;
}

Material selectedMaterial = (Material)materials.SelectedItem;
CrossSection selectedCrossSection =
(CrossSection)crosssections.SelectedItem;
TestResult selectedTestResult = (TestResult)testresults.SelectedItem;
...
```

### Task 4: Display the selection results

1. In the selectionChanged method, after the code that you added in the previous task, add a statement to create a new StringBuilder object named selectionStringBuilder.

Your code should resemble the following code example.

```csharp
TestResult selectedTestResult = (TestResult)testresults.SelectedItem;
StringBuilder selectionStringBuilder = new StringBuilder();
...
```

2. Add a switch statement to evaluate the selectedMaterial variable. In the switch statement, add case statements for each potential value of the Material enumeration. In each case statement, add code to append the text "Material: <selectedMaterial>: * to the selectionStringBuilder object. Substitute the text <selectedMaterial>" in this string with the corresponding value for the selectedMaterial variable that is shown in the following table.

| Material enumeration value | <selectedMaterial> string |
|---|---|
| Material.StainlessSteel | Stainless Steel |
