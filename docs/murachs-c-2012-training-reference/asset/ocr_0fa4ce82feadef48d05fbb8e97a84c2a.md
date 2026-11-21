# How a C# application is compiled and run

![](bbox=[0.145, 0.108, 0.842, 0.535])

# Operation

+   1. The programmer uses Visual Studio to create a *project*, which includes C# *source files*. In some cases, a project will also contain other types of files, such as graphic image, sound, or text files.
+   
+   2. The C# *compiler* builds (translates) the C# source code for a project into *Microsoft Intermediate Language (MSIL)*, or just *Intermediate Language (IL)*. This language is stored on disk in an *assembly* that also contains references to the required classes. An assembly is an executable file that has an *.exe* or *.dll* extension.
+   
+   3. The assembly is run by the .NET Framework's Common Language Runtime. The CLR manages all aspects of how the assembly is run, including converting the Intermediate Language to native code that can be run by the operating system, managing memory for the assembly, and enforcing security.

# About projects and solutions

+   - A *solution* is a container that can hold one or more projects.