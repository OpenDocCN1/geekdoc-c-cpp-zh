As you can see from Figure 14.1, this hierarchy exactly mirrors the solution/project hierarchy that we first discussed in Chapter 4, “Solutions and Projects.”

![](bbox=[0.11, 0.13, 0.88, 0.47])

FIGURE 14.1 Mapping the solution/project hierarchy.

There are some mismatches here (solution folders, for instance, are treated as projects), but for the most part, the object model tree closely resembles the solution project tree that you are used to.

The Solution object and members enable you to interact with the current solution to perform common tasks such as these:

+   - Determining the number of projects in the solution (Count property)
+   - Adding a project to the solution based on a project file (AddFromFile method)
+   - Creating a new solution or closing the current one (Create and Close methods)
+   - Saving the solution (SaveAs method)
+   - Removing a project from the solution (Remove method)

You can directly retrieve a reference to any of the projects within the currently loaded solution by iterating over the Solution.Projects collection. As an example of interacting with the Solution and Project objects, this C# code snippet removes the first project from the current solution.

Click here to view code image

```
Solution solution = _applicationObject.Solution;
Project project = solution.Projects.Item(0) as
Project;

if (project.Saved)
{

```