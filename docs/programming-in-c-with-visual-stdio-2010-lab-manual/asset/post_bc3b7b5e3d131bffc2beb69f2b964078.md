
## Lab: Creating New Types

- Exercise 1: Using Enumerations to Specify Domains
- Exercise 2: Using a Struct to Model a Simple Type
- Exercise 3: Using a Class to Model a More Complex Type
- Exercise 4: Using a Nullable Struct

Logon information

| Virtual machine | 10266A-GEN-DEV |
| User name | Student |
| Password | Pa$$w0rd |

Estimated time: 60 minutes

## Objectives

After completing this lab, you will be able to:

- Use enumerations to specify domains.
- Use a struct to model a simple type.
- Use a class to model a more complex type.
- Use a nullable struct.

## Introduction

In this lab, you will define an enumeration and then use this type to create variables. You will also define a struct. Finally, you will define a class and use the struct as the type of a data member in the class.

## Lab Setup

For this lab, you will use the available virtual machine environment. Before you begin the lab, you must:

- Start the 10266A-GEN-DEV virtual machine, and then log on by using the following credentials:
- User name: Student
- Password: Pa$$w0rd

## Lab Scenario

![](img/58e665958d3e4db56638a29e85f2aad9_97_0.png)

Fabrikam, Inc. produces a range of highly sensitive measuring devices that can repeatedly measure objects and capture data.

You are building an application that supports a machine that stress-tests girders for constructing high-rise buildings, bridges, and other critical structures.

## Exercise 1: Using Enumerations to Specify Domains

In this exercise, you will define enumerations that represent different materials under stress (stainless steel, aluminum, reinforced concrete, and titanium) and the cross-section of the girders (I-Beam, Box, Z-Shaped, and C-Shaped). You will also define another enumeration called TestResult that represents the results of a stress test.

The main tasks for this exercise are as follows:

- 1. Open the Enumeration solution.
- 2. Add enumerations to the StressTest namespace.
- 3. Retrieve the enumeration values.
- 4. Display the selection results.
- 5. Test the solution.

### Task 1: Open the Enumerations solution

- 1. Log on to the 10266A-GEN-DEV virtual machine as Student with the password Pa$$w0rd.
- 2. Open Visual Studio 2010.
- 3. Open the Enumerations solution in the E:\\Labfiles\\Lab 6\\Ex1\\Starter folder.

### Task 2: Add enumerations to the StressTest namespace

- 1. Review the task list.
- 2. Locate the TODO - Implement Material, CrossSection, and TestResult enumerations task, and then double-click this task. This task is located in the StressTestType.cs file.
- 3. In the StressTest namespace, define a new enumeration named Material. The enumeration should have the following values:
  - a. StainlessSteel
  - b. Aluminum
  - c. ReinforcedConcrete
  - d. Composite
  - e. Titanium
- 4. Below the Material enumeration, define a new enumeration named CrossSection. The enumeration should have the following values:
  - a. IBeam
  - b. Box
  - c. ZShaped
  - d. CShaped
- 5. Below the CrossSection enumeration, define a new enumeration named TestResult. The enumeration should have the following values:
  - a. Pass
  - b. Fail
- 6. Build the solution and correct any errors.

### Task 3: Retrieve the enumeration values

- 1. In the TestHarness project, display the MainWindow.xaml window.

The purpose of the TestHarness project is to enable you to display the values from each of the enumerations. When the application runs, the three lists are populated with the values that are defined for each of the enumerations. The user can select an item from each list, and the application will construct a string from the corresponding enumerations.

- 2. In the task list, locate the TODO - Retrieve user selections from the UI task, and then double-click this task. This task is located in the MainWindow.xaml.cs class.

- 3. Remove the comment, and add code to the selectionChanged method to perform the following tasks:

  - a. Create a Material object called selectedMaterial and initialize it to the value of the SelectedItem property in the materials list box.
  - b. Create a CrossSection object called selectedCrossSection and initialize it to the value of the SelectedItem property in the crosssections list box.
  - c. Create a TestResult object called selectedTestResult and initialize it to the value of the SelectedItem property in the testresults list box.

Hint: The SelectedItem property of a ListBox control has the object type. You must cast this property to the appropriate type when you assign it to an enumeration variable.

### Task 4: Display the selection results

- 1. In the selectionChanged method, after the code that you added in the previous task, add a statement to create a new StringBuilder object named selectionStringBuilder.

- 2. Add a switch statement to evaluate the selectedMaterial variable. In the switch statement, add case statements for each potential value of the Material enumeration. In each case statement, add code to append the text "Material: <selectedMaterial>." to the selectionStringBuilder object. Substitute the text "<selectedMaterial>" in this string with the corresponding value for the selectedMaterial variable that is shown in the following table.

| Material enumeration value | <selectedMaterial> string |
|---|---|
| Material.StainlessSteel | Stainless Steel |
| Material.Aluminum | Aluminum |
| Material.ReinforcedConcrete | Reinforced Concrete |
| Material.Composite | Composite |
| Material.Titanium | Titanium |

- 3. Add another switch statement to evaluate the selectedCrossSection variable. In this switch statement, add case statements for each potential value of the CrossSection enumeration. In each case statement, add code to append the text "Cross-section: <selectedCrossSection>" to the selectionStringBuilder object. Substitute the text "<selectedCrossSection>" in this string with the corresponding value for the selectedCrossSection variable that is shown in the following table.

| Material enumeration value | <selectedCrossSection> string |
|---|---|
| CrossSection.IBeam | I-Beam |
| CrossSection.Box | Box |
| CrossSection.ZShaped | Z-Shaped |
| CrossSection.CShaped | C-Shaped |

- 4. Add a final switch statement to evaluate the selectedTestResult member. In the switch statement, add case statements for each potential value of the TestResult enumeration. In each case statement, add code to append the text "Result: <selectedTestResult>" to the selectionStringBuilder object. Substitute the text "<selectedTestResult>" in this string with the corresponding value for the selectedTestResult variable that is shown in the following table.

| Material enumeration value | <selectedTestResult> string |
|---|---|
| TestResult.Pass | Pass |
| TestResult.Fail | Fail |

- 5. At the end of the selectionChanged method, add code to display the string that is constructed by using the selectionStringBuilder object in the Content property of the testDetails label.

### Task 5: Test the solution

- 1. Build the application and correct any errors.
- 2. Run the application.
- 3. In the MainWindow window, in the Material list, click Titanium, in the CrossSection list, click Box, and then in the Result list, click Fail.
      At the bottom of the window, verify that the label updates with your selections.
- 4. Experiment by selecting further values from all three lists, and verify that with each change, the label updates to reflect the changes.
- 5. Close the application, and then return to Visual Studio.

## Exercise 2: Using a Struct to Model a Simple Type

In this exercise, you will define a type called TestCaseResult that holds the result of a stress test. It will have the following public fields:

- Result : TestResult
- ReasonForFailure: string

This type is small, so it is best implemented as a struct. You will provide a constructor that initializes these fields.

The main tasks for this exercise are as follows:

- 1. Open the Structures solution.
- 2. Add the TestCaseResult structure.
- 3. Add an array of TestCaseResult objects to the user interface project.
- 4. Fill the results array with data.
