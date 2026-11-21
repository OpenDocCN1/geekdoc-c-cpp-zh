
Normally, a full rebuild ensures that you have the most up-to-date outputs available. You could also perform a clean operation to ensure all outputs were removed and then perform a build to see which outputs were created. This might give you insight into whether the build on a solution was including all of the projects. In normal circumstances, VS manages all of your dependencies for you, as described in the next section. However, in advanced scenarios, some developers might occasionally change these dependencies. Cleaning is a tool to help you know whether a project is really being built. From a practical perspective, this is rare and you could inspect file dates to tell the same thing, but cleaning is another path you can take.

A more common use of clean is to remove outputs from the project to make it smaller. You might want to compress a project or solution and e-mail it to another person, requiring that you minimize the size of the attachment. While code files normally compress very well, *.dll and *.exe files can take up some file space, even when added to a compressed file. If you perform a clean before compressing the files, you will use much less file space.

## Managing Dependencies and Build Order

A dependency describes to VS which other projects a given project depends on to operate properly. For the example in this chapter, the ProjectDemo project references ClassLibraryDemo and uses the code in ClassLibraryDemo. Therefore, ProjectDemo has a dependency on ClassLibraryDemo. VS adds this dependency automatically, which is good because when VS builds your solution, it will keep all projects up-to-date. VS manages a tree of dependencies. Whenever you perform a rebuild, VS looks at the dependency tree and builds all projects that don’t have dependencies. Then, VS builds all projects that depend on the last set of projects that were rebuilt. This process continues until the entire solution is rebuilt and all projects at the top of the tree reference updated versions of all referenced projects.

You can manually manage dependencies by right-clicking a project or the solution in Solution Explorer and selecting Project Dependencies. Figure 5-8 shows the Project Dependencies window.

In the Project Dependencies window, you can select (from the drop-down list) the project to set dependencies upon. There is a list of projects that you can set dependencies on. As shown in Figure 5-8, the ProjectDemo project has a dependency on ClassLibraryDemo. VS created this dependency automatically.

Project dependencies directly affect the build order of a project. If you recall from the previous discussion, projects that have dependencies upon them will be built before the depending projects. From the Project Dependencies window, shown in Figure 5-8, you can click the Build Order tab to manage the order of the build. You could also get to the Build Order tab by right-clicking a project or the solution in Solution Explorer and selecting Project Build Order. You can see the Build Order tab in Figure 5-9.

![](img/57f8685d8b653269d84a489497e4dd61_155_0.png)

## Figure 5-8 Project Dependencies window

![](img/57f8685d8b653269d84a489497e4dd61_155_1.png)

## Figure 5-9 The Project Build Order tab

## CAUTION

Don't alter project dependencies unless you really know what you are doing. The results could be severe in that it can take a long time to fix dependencies in a large project. The automatic dependency management provided by VS is very dependable, and you should rely upon it whenever possible.

## Managing Compilation Settings

The project property pages include a tab for compiler settings. You set compiler settings for each individual project. Figure 5-10 shows the C# tab, which you can open by double-clicking the Properties folder on a project. Some of these settings are advanced topics that are out of the scope of this book. For example, this book doesn't discuss COM Interop, unsafe code generation, or serialization assemblies. I'll simply mention the setting with a quick explanation so that you'll know it's there if you ever run into one of these scenarios in the future.

The DEBUG and TRACE compilation constants enable you to use the Debug and Trace classes, respectively, that are members of the .NET Framework System.Diagnostics

![](img/57f8685d8b653269d84a489497e4dd61_156_0.png)

Figure 5-10 C# Compiler Options

namespace. You can also build code that depends on your own custom constants by adding your own constants to the Conditional Compilation Symbols box as a comma-separated list of strings.

C# allows you to write code that is classified as unsafe, meaning that you can use pointers and other features in an unsafe context. Unsafe code is still managed code (managed by the CLR). However, the CLR can’t verify that the code is safe because unsafe code can contain pointers. This is an advanced feature and the box is unchecked, ensuring that you must check it to opt in to enable this type of coding.

All warning messages are associated with a level, and the Warning level is set to 4 by default, which includes all compiler warnings. Setting this to a lower level would suppress the display of all warnings at that level or higher. You can also suppress specific warnings by adding them to a comma-separated list in the Suppress Warnings box. You really shouldn’t suppress warnings, as this setting could cover up an error that would be hard to detect otherwise.

When you build an application, your program will run even if warnings are present but will not run if the compiler encounters errors. Sometimes warnings are so important that you might want to treat them as errors, and the Treat Warnings As Errors section gives you flexibility in handling warning-as-error scenarios.

The output path of an application defaults to bin\Debug under the project folder for Debug builds and bin\Release for release builds. You can change this location if you like. Checking the XML Documentation file will cause XML Documentation comments to be extracted from your code into an XML file that you specify. Checking this box increases the time of your build process, so you won’t necessarily want to leave it on during Debug builds, when you are doing most of your coding. The XML documentation file can be input into third-party tools that automatically build technical documentation for you.

You would only check the Register For COM Interop box if you were building a .NET Assembly that was being called from a COM application.

If you’re doing XML serialization of types in an assembly, you can turn on the Generate Serialization Assembly to speed the serialization process.

C# has another group of settings on the Build Events tab. You can run code before or after the build for each project. You can set the conditions upon when the build occurs, which could be always, on a successful build, or only when an update occurs. The build events have a set of macros you can access that give you information on the current build process.

VB has options that are specific to the VB compiler on its Compile page, shown in Figure 5-11.

![](img/57f8685d8b653269d84a489497e4dd61_158_0.png)

## Figure 5-11 The VB Compile Options page

Most of the VB and C# compiler options are similar, except for Option Explicit, Option Strict, Option Compare, and Option Infer. In VB, variable declaration before use can be turned off. When Option Explicit is on, you must declare any variables before use. You can also assign any type to another by default, but Option Strict, if turned on, will force you to use code that performs a conversion from a larger type to a smaller type, often referred to as a narrowing conversion.

Option Compare causes comparison of strings to be done in a binary fashion. However, when working with different languages, you'll want to consider changing Option Compare to text so that the comparison will consider culture-specific issues affecting string comparisons. Option Infer will allow a variable to assume its type based on what is being assigned to the variable, rather than explicitly declaring the variable type. Here's an example of inferred type on a variable:

```
Dim studentName = "Joe"
```

In this example, the type of "Joe" is clearly a String. Since Option Infer is turned on, this syntax is valid and studentName becomes a String because that is the type of the value being assigned.
