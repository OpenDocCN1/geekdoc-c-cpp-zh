```
<PropertyGroup>
<PostBuildEvent>"$ (TargetDir) $ (TargetFileName) "
</PostBuildEvent>
</PropertyGroup>
```

When you finish editing the project file's XML, you need to re-enable it in the solution by right-clicking the project's entry in the Solution Explorer and selecting the Reload Project command. If you still have the project file open, Visual Studio asks if you want to close it to proceed.

# The MSBuild Schema

An extended discussion on the MSBuild engine is beyond the scope of this book. However, it's useful to understand the different components that make up the MSBuild project file so that you can look at and update your own projects.
Four major elements form the basis of the project file: items, properties, targets, and tasks. Brought together, you can use these four node types to create a configuration file that describes a project in full, as shown in the previous sample C# project file.

# Items

Items are those elements that define inputs to the build system and project. They are defined as children of an ItemGroup node, and the most common item is the Compile node used to inform MSBuild that the specified file is to be included in the compilation. The following snippet from a project file shows an Item element defined for the Form1.cs file of a Windows Application project:

```
<ItemGroup>
<Compile Include="Form1.cs">
<SubType>Form</SubType>
</Compile>
</ItemGroup>
```

# Properties

PropertyGroup nodes are used to contain any properties defined to the project. Properties are typically key/value pairings. They can contain