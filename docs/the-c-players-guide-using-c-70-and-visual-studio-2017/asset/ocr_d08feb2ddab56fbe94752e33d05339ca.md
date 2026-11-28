+   1. Adding a reference to a plain DLL, including one of the .NET Platform DLLs.

+   2. Adding a reference to a NuGet package, which is the preferred way to package code for reuse, and the preferred way to reference this existing code (rather than directly referencing a DLL that you downloaded from the Internet or something).

You can also split a solution into multiple projects. This allows you group related code together into high-level sections. When you do this, you can reuse chunks of your code in other programs you make. This chapter will discuss how to add separate projects to your solution and then cross-reference them.

# Adding DLL References

The starting point for adding any reference is the project’s References node in the Solution Explorer:

![](bbox=[0.335, 0.275, 0.605, 0.495])

Each project in your solution will contain a References node. You can expand this to see what your project is currently referencing. (There are a number of things that are referenced by default for each different project template.)

This node is the starting point for adding any type of reference to your project. Once something has been referenced, you will be able to start using it in your code.

To add a reference to a DLL, right-click on this References node and choose Add Reference... This will open a dialog window that will allow you to locate the DLL you are interested in adding as a dependency:

![](bbox=[0.145, 0.665, 0.805, 0.885])

On the left side, you can pick from a number of categories of ways to add a reference. For example, if there is a library that you want to add that is a part of the .NET Platform itself, you can click on