# # Lesson 1
Integrating Visual C# Code with Ruby and Python

+   - What Is the Dynamic Language Runtime?
+   - Using the dynamic Keyword
+   - Instantiating a Dynamic Object
+   - Invoking and Using a Dynamic Object
+   - Demonstration: Calling Python Code from Visual C#

The .NET Framework enables you to build solutions that can combine components and services together that have been developed by using different languages and technologies. If you build Visual C# applications, this feature enables you to reuse existing code—you do not have to rewrite this code as C# components and services. Previous versions of the .NET Framework provided support, through the CLR, for simple integration between Visual C# and the other managed languages that the .NET Framework supports. For example, you can write a class in Microsoft Visual Basic®, compile it into an assembly, and then reference this assembly and use the class in a Visual C# application. The Visual C# application is not aware of the language used to build the class. The compilers for each of the managed languages (Visual C#, Visual Basic, Microsoft Visual C++®, Microsoft Visual F#, and so on) all convert code written by using these languages into common intermediate language (CIL). When you run an application, the .NET Framework runtime converts the CIL code into machine instructions and then runs them.