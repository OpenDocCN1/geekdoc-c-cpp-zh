
In .NET, the generic List type is declared as List<T>, or List(Of T) in VB. The T is a type placeholder, where you can specify any type you want. For example, you could create a List<int> for integers or a List<string> for strings, which would be List(Of Integer) and List(Of String) in VB, respectively. In Listing 4-8, you can see that checkActs is declared as List<Checking> (List(Of Checking) in VB). Since a list grows dynamically to accommodate any number of elements, you use the Add method to add elements to the List. Once elements are in the list, you can use element access syntax, as shown in the for loop, to access the elements one at a time. Collections such as List are convenient because they have multiple convenience methods, such as Clear, Contains, Remove, and more.

In addition to List, the System.Collections.Generic namespace has several other generic collections, such as Dictionary, Queue, and Stack. Each generic is initialized by replacing the type parameters with the types you want to work with and then by using the specialized methods of that collection. Whenever you see the type parameter syntax, you should recognize that a generic is being used and you will have an idea of what the code means and how to read it in the documentation.

## Summary

What you learned in this chapter were essential skills for upcoming chapters in the rest of the book. Knowing how delegates and events work helps you with event-driven development that is common to GUI application development. Understanding interfaces directly relates to being able to build Web services, among other uses. You’ll also make regular usage of arrays and generics, and this chapter gave you the essentials to know what collections are.

Remember that this was only an introduction to C# and VB and that there is much more to learn about these languages. Of course, this book is about VS and not languages, so the next chapter is where you’ll learn to build VS projects.

## Part II

## Learning the VS 2010 Environment

## Chapter 5 Creating and Building Projects

### Key Skills & Concepts

- Work with Projects and Solutions
- Set Properties in the Properties Window
- Reference and Use Class Libraries
- Compile and Run Projects
- Use the Class Designer

Projects and solutions are VS's way of helping you organize your code for both development and deployment. For development, you have a hierarchical structure that is flexible and allows you to organize your code in a way that makes sense for you and your team. For deployment, you can build different project types that will result in executable or library files (often referred to as assemblies) that run your program when executed.

While reading this chapter, you'll learn how to use solutions and projects. You'll learn how to find settings and options for customizing projects, how to reference assemblies, and different options for compiling code. As an extra bonus, you'll learn how the Class Designer allows you to obtain a high-level visualization of your code and perform some design work. We'll begin with learning about solutions and projects.

### Constructing Solutions and Projects

With VS, you can build applications that range in size and sophistication. At the most basic level, you can start a console project that contains one or more files with code, which is very simple. At higher levels of complexity, you can build enterprise-scale applications consisting of many projects of various types, organized to support large teams of developers working in unison.

VS uses a hierarchical model to help you organize your code and gives you flexibility in how a project is set up. Some features, such as solutions and projects, are well defined, but you have the freedom to add folders that help customize the arrangement of files to meet your needs.

Two organizing principles of solution and project organization will always be true: you will work with only one solution at a time and that solution will always have one or more projects. For simplicity, I'll use the term "project," but that still means that we have a project inside of a solution. Different project types have unique settings and options, but we'll start by creating a Console application, which will reduce unnecessary detail and help focus on the common features of all project types.

### Creating a New Project

As a shortcut, press CTRL+SHIFT+N to open the New Project window, shown in Figure 5-1. CTRL+N will only open a single file, which you can't compile, so don't forget the shift key. Of course, you can always use the menu to created a new project.

Chapter 2 describes the features of the New Project window. The process is the same any time you create a new project. VS remembers your last project type, which could be helpful if you are creating multiple projects of the same type. Make sure you select Console Application as your project type.

The way you create and name VB and C# projects are different in that all of the decisions for C# projects are made at one time, but VB divides creation into initial project creation and then saves additional information when you save the project for the first time.

C# projects allow you to configure Name, Location, Solution, and Solution Name as shown in Figure 5-1. In C#, the Name field is the name of the project you are creating, and the Solution Name field is the name of the solution. While typing the project name,

![](img/57f8685d8b653269d84a489497e4dd61_138_0.png)

Figure 5-1 The New Project window

VS will update the Solution Name with the same name. In a multiproject solution, this might not make sense. So, first type the project name and then you can provide a name for the solution that is more appropriate. In Figure 5-1, you can see that the project is named ProjectDemo and the solution is named SolutionDemo. VS allows you to put spaces in the names. A consequence of this is that the default namespace for a project will use the project name with spaces translated to underscores; something to be aware of if your coding conventions don’t allow underlines in identifier names.

If you have a very simple project and want all project files in the same folder, uncheck Create Directory For Solution. However, most applications you build will have multiple projects and leaving this box checked makes more sense because it maintains consistency between folder and solution organization. In any case, when an additional project is added to your solution, VS will always put the new project into a separate subfolder.

If you check Add To Source Control, VS will open a window for you to configure source control. Source control is a repository for you to check code into. This is especially useful for teams where each developer can check in his or her code for a common repository of source code for this solution when you create the solution. Click OK to create the solution.

**TIP**

If you accidentally start a project type that you didn’t intend, select File ➤ Close Solution and then delete the solution folders from the file system. VS will often put OS locks on files, so it’s important to close the solution so that you will be able to delete files. The VS Recent Projects list will have an entry with the name of the solution you just deleted, but you can click that entry and VS will recognize that the solution no longer exists, prompting you to remove the entry from the list. After that, you can start over again and use the same solution/project name you intended, but with the right project type.

Starting a new Console project in VB, you only need to provide a Name parameter, which is the name of the project to create. Once the project is created, the first time you create the project, you’ll receive a window that asks you for Name, Solution Name, Location, Create Directory, and Add To Source Control options that work the same as described for the previous C# example. You’ve accomplished the same task, regardless of language, but in different ways.

### Navigating the Solution Explorer

VS creates a new project in the Solution Explorer window, shown in Figure 5-2. While other VS windows provide specialized views into specialized parts of an application, the Solution Explorer window is where you can find all of the artifacts of an application.

One of the first features of the project shown in Figure 5-2 is the hierarchical relationships. You will have only one solution. VB doesn’t show the solution file by default, but you can
