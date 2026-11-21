# The Debug page of the Project Properties window

![](bbox=[0.149, 0.102, 0.792, 0.484])

# A procedure for using XCopy deployment

+   1. Select the Release option from the Solution Configurations combo box that's available from the Standard toolbar.
+   2. Remove the check mark from the Enable the Visual Studio Hosting Process option on the Debug page of the Project Properties window.
+   3. Build or run the project to create the bin\Release folder.
+   4. Use the XCopy command to copy the Release folder contents to the user's hard drive.

# An example of the XCopy command

```
C: \>xcopy "M: \C# 2015\FutureValue\FutureValue\bin\Release\*"
"C:\Murach\FutureValueV1.0\" /S
M: \C# 2015\FutureValue\FutureValue\bin\Release\FutureValue.exe
M: \C# 2015\FutureValue\FutureValue\bin\Release\FutureValue.exe.config
M: \C# 2015\FutureValue\FutureValue\bin\Release\FutureValue.pdb
3 File(s) copied
```

# Description

+   - If the files for all of the assemblies needed by the application are stored in the Release folder, the application should run correctly. No configuration or registration is required.
+   - If the application uses features of version 4.5.1, 4.5.2, or 4.6 of the .NET Framework, you need to install that Framework before the user can run the application.
+   - To automate the deployment, you can create a DOS batch file for the XCopy command. Then, you can run the batch file any time you make changes to the application and want to deploy the updated code.