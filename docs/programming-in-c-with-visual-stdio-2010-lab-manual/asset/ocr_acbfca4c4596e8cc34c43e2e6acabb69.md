# Task 1: Open the starter project

+   • Open the SimpleEditor solution in the E:\Labfiles\Lab 5\Ex2\Starter folder.

This project is a completed version of the SimpleEditor project from Exercise 1.

# Task 2: Add a new method to filter XML characters to the TextFileOperations class

+   1. Review the task list.
+   2. In the task list, locate the TODO - Implement a new method in the TextFileOperations class task. Double-click this task. This task is located in the TextFileOperations class.
+   3. Remove the comment, and then add a new public static method named ReadAndFilterTextFileContents. The method should accept a string parameter named fileName, and return a string.
+   4. In the ReadAndFilterTextFileContents method, add the following local variables:
+      a. A StringBuilder object named fileContents, initialized to a new instance of the StringBuilder class.
+      b. An integer variable called charCode.
+   5. Add a statement that instantiates a StreamReader object, named fileReader, by using the fileName parameter.
+   6. Add a while statement that reads each character in the StreamReader object until the end of the file is reached.

> Hint: Use the Read method of the StreamReader class to read the next character from a stream. This method returns -1 if there is no more data.

+   7. In the while block, add a switch statement that evaluates the charCode variable.

In the switch statement, add case statements for each of the characters in the following table. In each statement, append the fileContent StringBuilder object with the alternative representation shown in the table.