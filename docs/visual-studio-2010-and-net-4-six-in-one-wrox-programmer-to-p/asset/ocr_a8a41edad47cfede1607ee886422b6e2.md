files, and seeing what the other team sees. Of course, it is good practice to use a source control in order to do check-ins, and avoid editing the same physical file. Subversion or Team Foundation Server both work great — Team Foundation Server is even integrated into Blend to help with source control. Even if there is only a single person working on a project, both Visual Studio and Expression Blend offer hooks to easily switch to the other tool, and continue working there. For example, right-clicking an XAML file in the Solution Explorer of Visual Studio offers the option to open the XAML (and the entire solution) in Blend — and similarly, Blend can open the project in Visual Studio, as shown in Figure 8-46. If a project is already open in the other tool, switching between the two tools with Alt-Tab prompts for loading the changes.

![](bbox=[0.565, 0.102, 0.885, 0.425])

FIGURE 8-46: Right-clicking on a file in Blend offers to open the solution in Visual Studio

# Blendability

Even though Blend can use the same project as Visual Studio, it does not automatically mean that the project is editable in Blend. For example, there may be a user control or a data object that accesses the server for some data in its constructor. Because the server may not be available in design time, but property accessors and bindings are run when initializing the visual designer, this will result in an error, even if running the project works perfectly. Both Blend and Visual Studio 2010 display useful error information in this case, as shown in Figure 8-47 and Figure 8-48.

![](bbox=[0.095, 0.635, 0.655, 0.885])

FIGURE 8-47: Design time error in Visual Studio