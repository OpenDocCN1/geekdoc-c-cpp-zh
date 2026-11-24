+   3. Build the project and correct errors.
+   4. Update unit tests to resolve errors.

# Task 1: Open the StressTesting solution

+   1. Log on to the 10266A-GEN-DEV virtual machine as Student with the password Pa$$w0rd.
+   2. Open Microsoft Visual Studio® 2010.
+   3. Open the StressTesting solution in the E:\Labfiles\Lab 7\Ex1\Starter folder.

# Task 2: Declare fields in the StressTestCase class as private

+   1. Review the task list.
+   2. In the task list, locate the TODO - Modify the StressTestCase class to make members private task, and then double-click this task. This task is located in the StressTestCase class.
+   3. In the StressTestCase class, remove the TODO - Modify the StressTestCase class to make members private comment, and then modify each field definition to make all of the fields private.

# Task 3: Build the project and correct errors

+   1. Build the project, and then review the error list.
+   The project should fail to build because the code in the doTests_Click method in the test harness project attempts to access the fields in the StressTestCase class that are now private.
+   2. Comment out the code that caused the errors that are shown in the error list. These errors are caused by six statements in the doTests_Click method.

# Task 4: Update unit tests to resolve errors

+   1. On the Build menu, click Build Solution. There should still be some errors.
+   The remaining errors are located in the unit test project.