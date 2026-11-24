+   b. Fail

+   6. Build the solution and correct any errors.

# Task 3: Retrieve the enumeration values

+   1. In the TestHarness project, display the MainWindow.xaml window.

The purpose of the TestHarness project is to enable you to display the values from each of the enumerations. When the application runs, the three lists are populated with the values that are defined for each of the enumerations. The user can select an item from each list, and the application will construct a string from the corresponding enumerations.

+   2. In the task list, locate the TODO - Retrieve user selections from the UI task, and then double-click this task. This task is located in the MainWindow.xaml.cs class.

+   3. Remove the comment, and add code to the selectionChanged method to perform the following tasks:

+   a. Create a Material object called selectedMaterial and initialize it to the value of the SelectedItem property in the materials list box.

+   b. Create a CrossSection object called selectedCrossSection and initialize it to the value of the SelectedItem property in the crosssections list box.

+   c. Create a TestResult object called selectedTestResult and initialize it to the value of the SelectedItem property in the testresults list box.

Hint: The SelectedItem property of a ListBox control has the object type. You must cast this property to the appropriate type when you assign it to an enumeration variable.

# Task 4: Display the selection results

+   1. In the selectionChanged method, after the code that you added in the previous task, add a statement to create a new StringBuilder object named selectionStringBuilder.

+   2. Add a switch statement to evaluate the selectedMaterial variable. In the switch statement, add case statements for each potential value of the Material enumeration. In each case statement, add code to append the text "Material: <selectedMaterial>." to the selectionStringBuilder object. Substitute the text