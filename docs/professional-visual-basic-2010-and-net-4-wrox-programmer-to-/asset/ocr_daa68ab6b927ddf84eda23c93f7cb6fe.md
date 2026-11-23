.NET 3.0, NET 3.5 or .NET 4 with your application. In order to leverage this targeting at the compiler, you want to ensure that your library references match the framework target you intend to support. Attempting to support .NET 2.0 while referencing something like the WPF libraries isn't going to work.

The <supportedRuntime> element is meant for .NET Framework versions 1.1 and later. If you are going to utilize the .NET Framework version 1.0, then you should use the <requiredRuntime> element.

The <supportedRuntime> element contains two possible attributes: version and safeMode. Both attributes are optional. The attribute version enables you to specify the specific version you want your application to run against, whereas safeMode specifies whether the registry should be searched for the particular framework version. The safeMode attribute takes a Boolean value, and the default value is false, meaning the framework version is not checked.

Finally, note that in order to leverage this setting, you'll need to test your application against these various .NET versions.

# SIMPLE STEPS TO COMPILATION

To show how the Visual Basic compiler works in the simplest manner, we can begin by looking at how to compile a single-class file.

+   1. Create a module file called MyModule.vb. We will keep the module simple, as this example is meant to show you how to compile the items using the vbc.exe compiler:
+   ```vbnet
+   Module Module1
+       Sub Main()
+           Console.WriteLine("Howdy there!")
+           Console.ReadLine()
+       End Sub
+   End Module
+   ```

+   2. Once your file is in place, it is time to use the Visual Basic compiler. If you have Visual Studio on the computer, then you can open the Visual Studio command prompt (found at Start ➤ All Programs ➤ Microsoft Visual Studio 2010 ➤ Visual Studio Tools ➤ Visual Studio Command Prompt (2010). Once open, just navigate to the location of the file and then run the compiler against the file (shown shortly).

+   3. In most cases, you are probably going to be using the Visual Basic compiler on computers that do not have Visual Studio on them. In those cases, one option is to copy and paste the vbc.exe, vbc.exe .config, and vbc.rsp files to the folder where the class file you wish to compile is located. Then you can open a command prompt by selecting Run from the Start menu and typing cmd in the text box. Another option is to add the compiler to the path itself. This is done by typing the following at the command prompt:
+   ```text
+   path %path%;C:\WINDOWS\Microsoft.NET\Framework\v4.0.*
+   Now you can work with the compilation normally, and the vbc.exe compiler will be available from any folder. You can also compile work from the Windows folder, using an explicit reference to the file to be compiled. However, this option is frowned upon, as you are likely to start creating project-specific files within your .NET Framework folder hierarchy.
+   ```

+   4. Once the command prompt is open, navigate to the folder that contains the class file that needs compiling. From this location, type the following command at the command prompt:
+   ```text
+   vbc.exe MyModule.vb
+   ```

Items can be compiled in many ways using the Visual Basic compiler, but this is the simplest way to compile this module. This command compiles the .vb file so that it can be utilized by your applications. Running the preceding command produces the following:
```text
C:\CoolStuff\vbc.exe MyModule.vb
Microsoft (R) Visual Basic Compiler version 10.0.*
Copyright (c) Microsoft Corporation. All rights reserved.
```