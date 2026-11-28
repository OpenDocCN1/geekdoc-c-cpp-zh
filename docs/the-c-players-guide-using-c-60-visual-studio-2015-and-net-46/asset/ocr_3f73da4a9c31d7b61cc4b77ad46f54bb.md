![](bbox=[0.16, 0.05, 0.84, 0.35])

While this window is pretty straightforward, I want to point out that at the top of the window, just under the tabs to select which file to view, there are two drop down boxes that you can use to quickly jump to a specific type or member of a type in the current file. The left drop down box lets you jump to a specific type within the file (you'll usually only have one) and the second one lets you jump to a member of the type, like a method or instance variable.

Speaking of jumping to a type or member, there are a few keyboard shortcuts that are well worth knowing here, as you work on code. If you select something and press F12, you'll automatically jump to where that thing is defined. If that happens to be in another file, that file will be opened.

Going the other way, if you press Shift + F12, Visual Studio will find all of the places in the code where the current selection is used. This works for any type, method, variable, or nearly anything else. These two shortcuts are convenient for quickly navigating through your code.

# The Solution Explorer

This shows a high level view of how your solution and projects are organized. The Code Window and the Solution Explorer are the two most commonly used windows.

![](bbox=[0.65, 0.6, 0.95, 0.9])

At the top of the Solution Explorer, you will see an item for your entire solution. A Solution can contain multiple projects, but by default, when you create a new project you will get a solution with one project, and both will have the same name. You can always add more projects to a solution if you need.

Under each project, you'll see a Properties node, which you can use to modify a variety of properties about your project.

You'll also see that each project has its own References node, which you can use to manage the other projects or DLLs that the project needs access to. (This is described in detail in Chapter 42.)