a dropdown, with a lightbulb icon. All of these UI elements are strongly inspired by those commercial extensions.

![](bbox=[0.105, 0.13, 0.885, 0.305])

Figure 2: Available code fixes and a preview window with code changes

The user interface is not limited to built-in static analyzers and code fixes, but is also used for displaying results of third party diagnostic analyzers, such as Refactoring Essentials and Code Cracker, which use the Roslyn API to implement their own static analyzers and refactorings. They can be installed in two ways:

+   - As Visual Studio extensions, which makes these analyzers available in all projects, but limited to those Visual Studio installations with the extension installed.
+   
+   - As NuGet packages in the project, which restricts these analyzers to that specific project, but makes them available to anyone who opens the project in their installation of Visual Studio, whether they have the extension installed or not. These analyzers can also be executed at build time, even on the build server.

Since Roslyn APIs do all the hard work of parsing the source code into the abstract syntax trees and generating the changed code after refactoring, writing your own diagnostic becomes much easier if you have at least a basic understanding of compilers. That's why there are so many open source diagnostic analyzers of varying scope and quality available.

You might want to create your own diagnostic analyzer that provides a functionality specific to your code base, e.g. to validate best practices of using your internal APIs or to enforce design or style guidelines. To get you going, there are Visual Studio project templates available for download with sample code included.