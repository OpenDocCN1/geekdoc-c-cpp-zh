
As you can see from Figure 14.1, this hierarchy exactly mirrors the solution/project hierarchy that we first discussed in Chapter 4, “Solutions and Projects.”

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_639_0.png)

FIGURE 14.1 Mapping the solution/project hierarchy.

There are some mismatches here (solution folders, for instance, are treated as projects), but for the most part, the object model tree closely resembles the solution project tree that you are used to.

The Solution object and members enable you to interact with the current solution to perform common tasks such as these:

- Determining the number of projects in the solution (Count property)
- Adding a project to the solution based on a project file (AddFromFile method)
- Creating a new solution or closing the current one (Create and Close methods)
- Saving the solution (SaveAs method)
- Removing a project from the solution (Remove method)

You can directly retrieve a reference to any of the projects within the currently loaded solution by iterating over the Solution.Projects collection. As an example of interacting with the Solution and Project objects, this C# code snippet removes the first project from the current solution.

Click here to view code image

```
Solution solution = _applicationObject.Solution;
Project project = solution.Projects.Item(0) as Project;

if (project.Saved)
{

solution.Remove(project);
}
else
{
    //
}
```

> **Note**
> 
> Most of the code snippets you see in this chapter are merely meant to reinforce how you would access the API component being discussed. We get into the specifics of exactly how to leverage these concepts within the next chapter. If you want to get a head start by playing with the code as we go along, you need to skip ahead to Chapter 15, create a Visual Studio package project, and then return here to follow along.

Table 14.3 provides the combined list of the most commonly used properties and methods implemented by the `Solution` objects.

| Property | Description |
| :--- | :--- |
| AddIns | Returns a collection of AddIn objects associated with the current solution. |
| Count | Indicates the count of the project within the solution. |
| DTE | Refers to the parent DTE object. |
| FullName | Indicates the full path and name of the solution file. |
| Globals | Returns the Globals object, a cache of variables used across the solution. |
| IsOpen | Indicates whether a solution is open. |
| Projects | Returns a collection of Project objects representing all the projects within the solution. |
| Properties | Returns a collection of Property objects that expose all the solution's properties. |
| Saved | Indicates whether the solution has been saved since the last modification. |
| SolutionBuild | Returns a reference to a SolutionBuild object. This is the entry point to the build automation objects applicable for the current solution. |

| Method | Description |
| :--- | :--- |
| AddFromFile | Adds a project to the solution using an existing project file. |
| AddFromTemplate | Takes an existing project, clones it, and adds it to the solution. |
| AddFromTemplateEx | Adds an existing project to a solution using the solution name. |
| AddSolutionFolder | Creates a new solution folder in the solution. |
| Close | Closes the solution. |
| Create | Creates an empty solution. |
| FindProjectItem | Initiates a search for a given item in one of the solution's projects. |
| GetProjectItemTemplate | Returns the path to the template used for the referenced project item. |
| GetProjectTemplate | Returns the path to the template used for the referenced project. |
| Item | Returns a Project instance. |
| Open | Opens a solution (using a specific view). |
| Remove | Removes a project from the solution. |
| SaveAs | Saves the solution. |

TABLE 14.3 Primary Solution/Solution2/Solution3 Type Members

## Controlling Projects in a Solution

One of the things that the `Solution` object is good for is retrieving references to the various projects that belong to the solution. Each `Project` object has its own set of useful members for interacting with the projects and their items. By using these members, you can interact with the projects in various, expected ways, such as renaming a project, deleting a project, and saving a project.

See `Table 14.4` for a summary of the most common `Project` members.

| Property | Description |
|---|---|
| CodeModel | Returns the `CodeModel` object associated with this project. |
| Collection | Returns a collection of `Project` objects for the current `Solution`. |
| DTE | Provides a reference to the parent DTE object. |
| FullName | Provides the full path and name of the solution file. |
| Kind | Returns a string globally unique identifier (GUID) indicating the type of project. Each project type is registered with Visual Studio using a GUID; consult the Visual Studio software development kit (SDK) documentation for a list that maps the project type GUIDs to their text description. |
| Name | Returns the name of the project. |
| ParentProjectItem | Returns an instance of the parent `Project`. Some project types within Visual Studio are able to host or contain other project types; this property can be used to identify the host project for the current project (if there is one). |
| ProjectItems | Returns a `ProjectItems` collection containing each object within the current project. |
| Properties | Returns a collection of `Property` objects that expose all the project's properties. |
| Saved | Indicates whether the project has been saved since the last modification. |
| Method | Description |
| Delete | Removes the current project instance from the solution. |
| Save | Saves the project. |
| SaveAs | Saves the project. This method enables you to provide a new name for the project. |

TABLE 14.4 Primary Project Object Members

### Accessing Code Within a Project

Beyond the basic project attributes and items, one of the cooler things that can be accessed via a `Project` instance is the actual code within the project's source files. Through the `CodeModel` property, you can access an entire line of proxy objects representing the code constructs within a project. For instance, the `CodeClass` interface enables you to examine and edit the code for a given class in a given project.

> **Note**
> Support for the different `CodeModel` entities varies from language to language. The Microsoft Developer Network (MSDN) documentation for each `CodeModel` type clearly indicates the source language support for that element.

After grabbing a `CodeModel` reference from a `Project` instance, you can access its `CodeElements` collection (which is, not surprisingly, a collection of `CodeElement` objects). A `CodeElement` is nothing more than a generic representation of a certain code structure within a project. The `CodeElement` object is generic, but it provides a property: `Kind`. This property is used to determine the exact native type of the code object contained within the `CodeElement`.

The `CodeElement.Kind` property is an enumeration (of type `vsCMElement`) that identifies the specific type of code construct lurking within the CodeElement object. Using the Kind property, you can first determine the true nature of the code element and then cast the CodeElement object to its strong type. Here is a snippet of C# code that does just that.

Click here to view code image

```
if (element.Kind == vsCMElement.vsCMElementClass)
{
    CodeClass myClass = (CodeClass)element;
}
```

For a better grasp of the code model hierarchy, consider the C# code presented in Listing 14.1; this is a “shell” solution that merely implements a namespace, a class within that namespace, and a function within the class.

### LISTING 14.1 A Simple Namespace and Class Implementation

Click here to view code image

```
using System;
using System.Collections.Generic;
using System.Text;

namespace MyNamespace
{
    class MyClass
    {
        public string SumInt(int x, int y)
        {
            return (x + y).ToString();
        }
    }
}
```

If you map the code in Listing 14.1 to the code object model, you end up with the structure shown in Figure 14.2.
