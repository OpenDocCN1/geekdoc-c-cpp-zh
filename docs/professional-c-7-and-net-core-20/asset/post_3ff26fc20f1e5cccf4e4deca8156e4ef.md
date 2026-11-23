
![](img/f39ef1cbdb002552be11a83e02969baf_569_0.png)

### FIGURE 18-21

Using the NuGet Package Manager, you can not only select the package source, but you can also select a filter to see all packages that are installed, or where an upgrade is available, and search for packages on the server.

> NOTE With ASP.NET Core, JavaScript libraries are no longer used from NuGet server. Instead, JavaScript package managers, such as NPM and Bower, are directly supported from within Visual Studio 2017. This is discussed in Chapter 30.

Another option you have with dependencies or references is the menu Add Connected Service. This opens the dialog as shown in Figure 18-22, which allows easily adding specific features to your applications. Selecting one of these packages adds NuGet packages, makes some configuration changes in the app, and usually opens a web page to help what needs to be done next. You can access more Connected Services via the Find More Services... link in this dialog.

![](img/f39ef1cbdb002552be11a83e02969baf_570_0.png)

### FIGURE 18-22

![](img/f39ef1cbdb002552be11a83e02969baf_570_1.png)

### FIGURE 18-23

## Working with the Code Editor

The Visual Studio code editor is where most of your development work takes place. This editor increased in size in Visual Studio after the removal of some toolbars from the default configuration, and the removal of borders from the menus, toolbars, and tab headers. The following sections look at some of the most useful features of this editor.

## The Folding Editor

One notable feature of Visual Studio is its use of a folding editor as its default code editor. Figure 18-23 shows the code for the console application that you generated earlier. Notice the little minus signs on the left-hand side of the window. These signs mark the points where the editor assumes that a new block of code (or documentation comment) begins. You can click these icons to close the view of the corresponding block of code just as you would close a node in a tree control (see Figure 18-24).

![](img/f39ef1cbdb002552be11a83e02969baf_571_0.png)

This means that while you are editing you can focus on just the areas of code you want to look at, hiding the bits of code you are not interested in working with at that moment. If you do not like the way the editor has chosen to block off your code, you can indicate your own blocks of collapsible code with the C# preprocessor directives, #region and #endregion. For example, to collapse the code inside the Main method, you would add the code shown in Figure 18-25.

![](img/f39ef1cbdb002552be11a83e02969baf_571_1.png)

The code editor automatically detects the #region block and places a new minus sign by the #region directive, enabling you to close the region. Enclosing this code in a region enables the editor to close it (see Figure 18-26), marking the area with the comment you specified in the #region directive. The compiler, however, ignores the directives and compiles the Main method as normal.

![](img/f39ef1cbdb002552be11a83e02969baf_572_0.png)

### FIGURE 18-26

## Navigating Within the Editor

On the top line of the editor are three combo boxes. The right combo box enables you to navigate between members of the type you’re in. The middle combo box enables you to navigate between types. The left combo box enables you to navigate between different applications or frameworks. For example, if you are working on the source code of a shared project, in the left combo box of the editor you can select one of the projects where the shared project is used to see the code that is active for the selected project. The code that is not compiled for the selected project is dimmed. You can create code segments for different platforms using C# preprocessor commands.

## IntelliSense

In addition to the folding editor feature, Visual Studio’s code editor also incorporates Microsoft’s popular IntelliSense capability, which not only saves you typing but also ensures that you use the correct parameters. IntelliSense remembers your preferred choices and starts with these initially instead of at the beginning of the sometimes rather lengthy lists that IntelliSense can now provide.

The code editor also performs some syntax checking on your code, underlining these errors with a short wavy line, even before you compile the code. Hovering the mouse pointer over the underlined text brings up a small box that contains a description of the error.

## CodeLens

Did you ever change a method and wonder, “Did I miss a method calling this?” With the CodeLens it’s easy to find callers. The number of references is directly shown in the editor (see Figure 18-27). When you click the references link, the CodeLens opens so you can see the code of the callers and navigate to them.

![](img/f39ef1cbdb002552be11a83e02969baf_573_0.png)

### FIGURE 18-27

If the source code is checked into a source control system like Visual Studio Online using Git or TFS, you can also see the authors and changes made. If you’re using unit tests (covered in Chapter 28), you can see the number of successful and failing test runs, and you can immediately switch to detailed information.

> NOTE The CodeLens is not available in the Visual Studio Community edition.

## Using Code Snippets

Great productivity features from the code editor are code snippets. Just by writing cw<tab><tab> in the editor, the editor creates a Console.WriteLine(); Visual Studio comes with many code snippets, including the following:

- do, for, foreach, and while for creating loops
- equals for an implementation of the Equals method
- attribute and exception for creating Attribute- and Exception-derived types

You can see all the code snippets available with the Code Snippets Manager (see Figure 18-28) by selecting Tools ➤ Code Snippets Manager. You can also create custom snippets.

![](img/f39ef1cbdb002552be11a83e02969baf_574_0.png)

### FIGURE 18-28

## EditorConfig

Visual Studio supports different coding styles. With earlier editions of Visual Studio, you could configure your environment for a coding style. However, when you work with different projects, you might need different coding styles. EditorConfig supports different coding styles if you configure the Follow Project Coding Conventions option in Tools ➤ Options ➤ Text Editor ➤ General.

To use EditorConfig you can add .editorconfig files to the project directory or a subdirectory. The configuration applies to all the source code files in this directory and subdirectories. In subdirectories, you can add more .editorconfig files that override the configuration from a parent directory.

The .editorconfig file used by the ASP.NET Core MVC team is shown in the following code snippet. With this file you can define the indent size based on different file extensions, and you can also define coding guidelines—for example, if var should be preferred or disallowed, if the this qualifier should or should not be used, if C# defined types should be preferred to .NET types, if throw expressions should be allowed, and so on. With these settings, you can define whether the editor should generate a suggestion, a warning, or an error:

```
# EditorConfig is awesome:http://EditorConfig.org

# top-most EditorConfig file
root = true

# Don't use tabs for indentation.
[*]
indent_style = space

# [Please don't specify an indent_size here; that has too many unintended
# consequences.]

# Code files
*.{cs,csx,vb,vbxx}
indent_size = 4

# Xml project files
*.{csproj,vbproj,vcxproj,vcxproj.filters,proj,projitems,shproj}
indent_size = 2

# Xml config files
*.{props,targets,ruleset,config,resx,resx,vsixmanifest,vact}
indent_size = 2

# JSON files
{*.json}
indent_size = 2

# Dotnet code style settings:
[*.cs]
# Sort using and Import directives with System.* appearing first
dotnet_sort_system_directives_first = true

# Don't use this. qualifier
dotnet_style_qualification_for_field = false:suggestion
dotnet_style_qualification_for_property = false:suggestion
dotnet_style_qualification_for_method = false:suggestion

# use int x = ... over Int32
dotnet_style_predefined_type_for_locals_parameters_members = true:suggestion

# use Int.MaxValue over Int32.MaxValue
dotnet_style_predefined_type_for_member_access = true:suggestion

# Require var all the time.
csharp_style_var_for_built_in_types = true:suggestion
csharp_style_var_when_type_is_apparent = true:suggestion
csharp_style_var_elsewhere = true:suggestion

# Dealflow throw expressions.
csharp_style_throw_expression = false:suggestion

# Newline settings
csharp_new_line_before_open_brace = all
csharp_new_line_before_else = true
csharp_new_line_before_catch = true
csharp_new_line_before_finally = true
csharp_new_line_before_members_in_object_initializers = true
csharp_new_line_before_members_in_anonymous_types = true
```

Using this .editorconfig file, you can see a suggestion by typing int x = 42 as shown in Figure 18-29. Pay attention because you might need to re-open your source code after changing .editorconfig to have the new configuration activated.

> NOTE You can get details about the file format, plugins for various editors, the editorconfig project page, and more on http://editorconfig.org.

## Learning and Understanding Other Windows

In addition to the code editor and Solution Explorer, Visual Studio provides other windows that enable you to view and/or manage your projects from different points of view.
