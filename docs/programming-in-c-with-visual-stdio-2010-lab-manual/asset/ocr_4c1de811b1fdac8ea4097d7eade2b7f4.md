# Lab 13: Building and Enumerating Custom Collection Classes

# Exercise 1: Implementing the IList<TItem> Interface

# Task 1: Open the CustomCollections solution

+   1. Log on to the 10266A-GEN-DEV virtual machine as Student with the password Pa$$w0rd.
+   
+   2. Open Microsoft Visual Studio 2010:
+      • Click Start, point to All Programs, click Microsoft Visual Studio 2010, and then click Microsoft Visual Studio 2010.
+   
+   3. Open the CustomCollections solution in the E:\Labfiles\Lab 13\Ex1\Starter folder:
+      a. In Visual Studio, on the File menu, point to Open, and then click Project/Solution.
+      b. In the Open Project dialog box, move to the E:\Labfiles\Lab 13\Ex1\Starter folder, click CustomCollections.sln, and then click Open.

# Task 2: Modify the Tree class to implement the IList<TItem> interface

+   1. Review the task list:
+      a. If the task list is not already visible, on the View menu, click Task List.
+      b. If the Task List is displaying User Tasks, in the drop-down list box click Comments.
+   
+   2. In the task list, locate the TODO - Implement the generic IList<TItem> interface task, and then double-click this task. This task is located in the Tree class.
+   
+   3. Remove the TODO - Implement the generic IList<TItem> interface comment, and then modify the class definition to implement the generic IList interface. Specify the value TItem as the type parameter (this is the type parameter that the Tree class references). Your code should resemble the following code example.