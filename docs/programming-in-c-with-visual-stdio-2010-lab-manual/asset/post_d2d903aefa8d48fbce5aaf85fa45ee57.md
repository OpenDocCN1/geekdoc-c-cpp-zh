
## Module 5

## Lab Instructions: Reading and Writing Files

- Contents:
- Exercise 1: Building a Simple File Editor 4
- Exercise 2: Making the Editor XML Aware 10

## Lab: Reading and Writing Files

- Exercise 1: Building a Simple File Editor
- Exercise 2: Making the Editor XML Aware

### Logon information

| Virtual machine | 10266A-GEN-DEV |
|---|---|
| User name | Student |
| Password | Pa$$w0rd |

**Estimated time: 45 minutes**

### Objectives

After completing this lab, you will be able to:

- Read and write data by using the File class.
- Read and write data by using a FileStream class.

### Introduction

In this lab, you will use the File class in the System.IO namespace to read and write data to a file on the file system. You will then use a stream class to process this file.

### Lab Setup

For this lab, you will use the available virtual machine environment. Before you begin the lab, you must:

- Start the 10266A-GEN-DEV virtual machine, and then log on by using the following credentials:
- User name: Student
- Password: Pa$$w0rd

## Lab Scenario

![](img/58e665958d3e4db56638a29e85f2aad9_84_0.png)

Fabrikam, Inc. produces a range of highly sensitive measuring devices that can repeatedly measure objects and capture data.

Many of the robotic devices that Fabrikam, Inc. builds are controlled by using instructions that are held in a text file that is stored on the device. You have been asked to write a simple application that a user can use to open, display, and edit one of these text files (the device will not have Notepad installed). The application will run on the device, and make use of a small screen and keypad that is built into the device. The application must be easy to use, and include full exception handling.

## Exercise 1: Building a Simple File Editor

In this exercise, you will add functionality to a simple WPF application that can be used to edit text files. The WPF application expects the user to enter the name and path of a text file by using the Open File common dialog box. The application will then open this file and display its contents in a text box on the WPF form. The user can edit this text, and then save the amended text back to the file.

The user interface for this application has already been completed, but you will implement the logic to enable the user to specify the file to edit, and to load and save the file.

The main tasks for this exercise are as follows:

- 1. Open the SimpleEditor project.
- 2. Display a dialog box to accept a file name from the user.
- 3. Implement a new class to read and write text to a file.
- 4. Update the MainWindow event handlers to consume the TextFileOperations class.
- 5. Implement test cases.

## Task 1: Open the SimpleEditor project

- 1. Log on to the 10266A-GEN-DEV virtual machine as Student with the password Pa$$w0rd.
- 2. Open Microsoft Visual Studio® 2010.
- 3. Open the SimpleEditor solution in the E:\Labfiles\Lab 5\Ex1\Starter folder.

## Task 2: Display a dialog box to accept a file name from the user

- 1. Display the MainWindow.xaml window.

  The MainWindow window implements a very simple text editor. The main part of the window contains a text box that a user can use to display and edit text. The Open button enables the user to open a file, and the Save button enables the user to save the changes to the text back to a file. You will add the code that implements the logic for these two buttons.
- 2. Review the task list.
- 3. Locate the task TODO - Implement a method to get the file name. Double-click this task.

  This task is located in the MainWindow.xaml.cs class file.
- 4. Delete the comment, and then define a new private method named GetFileName that accepts no parameters and returns a string value that holds the file name that the user specified.
- 5. In the method body, declare a new string member named `fname`, and then initialize it with the `String.Empty` value.
- 6. At the end of the collection of using statements at the top of the file, add a statement to bring the `Microsoft.Win32` namespace into scope.
- 7. In the `GetFileName` method, after the statement that declares the `fname` variable, add code to method to perform the following actions:
    - a. Create a new instance of the `OpenFileDialog` dialog box, named `openFileDlg`.
    - b. Set the `InitialDirectory` property of `openFileDlg` to point to the `E:\Labs\Lab 5\Ex1\Starter` folder.

> Note: When including file paths in code, you should prefix the string with the `@` symbol. This symbol instructs the C# compiler to treat any `\` characters as literals rather than escape characters.

    - c. Set the `DefaultExt` property of `openFileDlg` to `".txt"`;
    - d. Set the `Filter` property of `openFileDlg` to `"Text Documents (.txt)|*.txt"`.
- 8. Add code to perform the following tasks:
    - a. Call the `ShowDialog` method of `openFileDlg`, and then save the result.

> Note: The value that `ShowDialog` returns is a nullable Boolean value, so save the result in a nullable Boolean variable.

    - b. If the result is `true`, assign the value of the `FileName` property of `openFileDlg` to the `fname` variable.
- 9. At the end of the method, return the value in the `fname` variable.

## Task 3: Implement a new class to read and write text to a file

- 1. Add a new class named `TextFileOperations` to the `FileEditor` project.

You will use this class to wrap some common file operations. This scheme enables you to change the way in which files are read from or written to without affecting the rest of the application.

- 2. At the top of the class file, add a statement to bring the System.IO namespace into scope.
- 3. In the TextFileOperations class, add a public static method named ReadTextFileContents. The method should accept a string parameter named fileName, and return a string object.
- 4. In the ReadTextFileContents method, add code to return the entire contents of the text file whose path is specified in the fileName parameter.

Hint: Use the static ReadAllText method of the File class.

- 5. Below the ReadTextFileContents method, add a public static method named WriteTextFileContents. The method should not return a value type, and should accept the following parameters:
    - a. A string parameter named fileName.
    - b. A string parameter named text.
- 6. In the WriteTextFileContents method, add code to write the text that is contained in the text parameter to the file that is specified in the fileName parameter.

Hint: Use the static WriteAllText method of the File class.

- 7. Build the solution and correct any errors.

## Task 4: Update the MainWindow event handlers to consume the TextFileOperations class

- 1. In the task list, locate the task TODO - Update the OpenButton_Click method. Double-click this task.

  This task is located in the OpenButton_Click method of the MainWindow class.
- 2. Remove the comment, and then add code to perform the following tasks:
    - a. Invoke the GetFileName method. Store the result of the method in the fileName member.
- 3. In the task list, locate the TODO - Update the SaveButton_Click method. Double-click this task.

  This task is located in the SaveButton_Click method of the MainWindow class.
- 4. In the SaveButton_Click method, remove the comment, and then add code to perform the following tasks:
    - a. Check that the fileName member is not an empty string.
    - b. If fileName is not an empty string, call the static WriteTextFileContents method of the TextFileOperations class. Pass fileName and the Text property of the editor TextBox control as the parameters.
- 5. Build the solution and correct any errors.
- 6. Start the application without debugging.
- 7. In the MainWindow window, click Open.
- 8. In the Open dialog box, move to the E:\Labfiles\Lab 5\Ex1\Starter folder, click Commands.txt, and then click Open.
- 9. In the MainWindow window, verify that the text in the following code example is displayed in the editor TextBox control.

```
Move x, 10
Move y, 20
If x < y Add x, y
If x > y & x < 20 Sub x, y
Store 30
```

This is the text from the Commands.txt file.

- 10. Change the Store 30 line to Save 50, and then click Save.
- 11. Close the MainWindow window.
- 12. Using Windows Explorer, move to the E:\Labfiles\Lab 5\Ex1\Starter folder.
- 13. Open the Commands.txt file by using Notepad.
- 14. In Notepad, verify that the last line of the file contains the text Save 50.
