9. The __________ program can be used to generate keys needed to create a strong name for an assembly.

10. The __________ of an assembly contains information such as version and identity of the assembly.

# Multiple Choice

Circle the letter that corresponds to the best answer.

+   1. You work as a software developer for a large infrastructure company. You are writing a component that will be shared across several applications throughout the company. You want to place the assembly named CommonComponents.dll in the global assembly cache. You have already stored the company's public key in the assembly manifest for CommonComponents.dll. Which of the following commands should you run to accomplish your task?
+   a. sn.exe -Vr CommonComponents.dll
+   b. sn.exe -Vc CommonComponents.dll
+   c. gacutil.exe /i CommonComponents.dll
+   d. gacutil.exe /u CommonComponents.dll

+   2. You have written a component that will be shared among multiple applications. You want to prepare the component so that it can be added to the global assembly cache. You have assigned a version number and culture. Next, you want to add the public key information to the assembly manifest for the assembly. Which of the following tools should you use?
+   a. sn.exe
+   b. gacutil.exe
+   c. installutil.exe
+   d. al.exe

+   3. You have written a component that will be shared among multiple applications. You may have multiple versions of this component and each application that might use this component might refer to a specific version of the component. You need to make sure that applications can correctly use the component and you want to minimize deployment efforts. Where should you deploy this component?
+   a. Store the component in the application folder for each application.
+   b. Add the component to the global assembly cache.
+   c. Add the component to the Windows System directory.
+   d. Store the component anywhere that you like and specify the location by using the <codebase> element in the application configuration file.

+   4. Which of the following portions of the common language infrastructure defines the rules that a programming language must comply with in order to interoperate with other programming languages?
+   a. Common Type System (CTS)
+   b. Common Language Specification (CLS)
+   c. metadata
+   d. Virtual Execution System (VES)

+   5. Which of the following portions of the common language infrastructure defines the rules for declaring, using, and managing data types and their operations?
+   a. Common Type System (CTS)
+   b. Common Language Specification (CLS)
+   c. metadata
+   d. Virtual Execution System (VES)

+   6. You are working with a set of .NET Framework components that your application will use. You have access to the component assemblies but you don't have access to the