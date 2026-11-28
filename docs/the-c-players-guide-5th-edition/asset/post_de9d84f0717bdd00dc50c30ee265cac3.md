
might say that we want to add SpaceDude.Common as a dependency of SpaceDudeRPG. To add SpaceDude.Common as a dependency, right-click on SpaceDudeRPG in the Solution Explorer and choose Add > Project Reference. This opens the Reference Manager, allowing you to add all kinds of dependencies, including the kind we want. If you select the Projects tab on the left side, you will see a list of the other projects in the solution, including SpaceDude.Common. By each project is a checkbox, which you can click to add the dependency. Once you're done, you can press the OK button and close the dialog.

![](img/9ce8c0e963fe8294e46e67b61b01d03b_414_0.png)

You can confirm that the project was added by expanding SpaceDudeRPG's Dependencies node in the Solution Explorer. The new dependency should show up under the Projects node. After doing this, the project will gain access to the code in its new dependency. You can repeat this for any other dependency that you want to add.

## Step 5: Use the shared project code.

At this point, you can start using the code from the shared project. If you moved a class that you were using and changed namespaces, you may need to update (or add) using directives.

Dependencies are one-way. SpaceDudeRPG knows about SpaceDude.Common, but SpaceDude.Common does not know about SpaceDudeRPG. The system enforces that. You cannot create two projects that reference each other (or three that form a loop). That is necessary because Visual Studio must figure out what to build first. There must be a definite ordering for which projects to compile first, and circular dependencies would prevent that.

Dependency structure can be as complex as necessary. A project can have a thousand dependencies or a chain of dependencies a thousand links long.

So how do we go about letting the new SpaceDudeRTS game use SpaceDude.Common? We could add SpaceDudeRTS as a third project in the same solution. Building the solution would then compile both games. This configuration is more common for situations like building the iOS and Android versions of the same game, but it could work here as well.

A second approach is to make a new solution for SpaceDudeRTS and then add SpaceDude.Common as an existing project to the solution. Do this by choosing File > Add > Existing Project from the menu, then browsing to find the .csproj file for the shared project. SpaceDude.Common would show up in each solution, and changing the code in one would affect the other. That can be problematic because you may not realize you just broke the other game with a change in the common code. The other game's unique aspects are out of sight in another solution. A second limitation is that everybody on your team will need matching folder structures.

A third approach is to treat the shared code as an independently deployable package (see the NuGet section later in this level) and have each of the other two games reuse the compiled .dll instead of sharing its source code. This is the gold standard if you can manage building, testing, and deploying shared libraries.

## NuGET PACKAGES

Having a project depend on compiled code in the form of a .dll is often cleaner than gathering and recompiling all source code from scratch every time. C# projects can reference a compiled code library in the form of a plain .dll (open the Reference Manager dialog, hit the Browse button, and find the .dll file). However, a more popular approach is to use NuGet.

NuGet is a package manager. Package managers are a type of program that knows about reusable components called packages. You can think of a package as a combination of a .dll file and metadata about the .dll, most notably its version number. Each NuGet package is in a .nupkg file (essentially a .zip file containing the .dll and the metadata). Using NuGet, you can configure a project to use some specific version of a package.

We could take our SpaceDude.Common project and turn it into a NuGet package. We would work on it until we have a version worth releasing, then put it in the NuGet package. We put this package on a NuGet server or host, allowing other projects to reference it when they want to reuse it.

The most popular NuGet host is the website nuget.org. This is a public server full of hundreds of thousands of unique packages. If you intend to release something publicly and freely, this is the place to publish it. SpaceDude.Common is probably not something we want to share publicly, so we would avoid putting it there and find an alternative solution. There are many other NuGet hosts out there, and NuGet also supports deploying them to the file system on a computer your whole team has access to. The details of NuGet hosting are beyond this book, but NuGet is a pretty straightforward system.

You will eventually find value in making and publishing NuGet packages as you build larger programs. For now, it will be far more common to use existing NuGet packages than to post your own.

The website nuget.org has a package for almost everything. If you think someone else might have solved it before, you’re usually right, and nuget.org contains their solution. For instance, in Level 39, we learned about the CSV file format. A search for “CSV” finds 1033 packages related to CSV. One of these is bound to help. For example, the CsvHelper package looks far superior to our hand-made version in virtually every way.

Using a NuGet package often gives us something that instantly works better and in less time than doing it ourselves. The drawback is that we don’t control the code and can’t easily change the parts we don’t like. Plus, we need to learn how to use the classes and other types contained in the library. Most widely used NuGet packages have plentiful documentation and sample code, so this usually isn’t painful.

Adding a NuGet package to a project is easy. Right-click on the project in the Solution Explorer and choose Manage NuGet packages. This opens a tabbed window that lets you see what NuGet packages are currently added to a project, search for new packages to add to the project, and point out which NuGet packages have an update you could upgrade to:

![](img/9ce8c0e963fe8294e46e67b61b01d03b_416_0.png)

The Browse tab lets you add NuGet packages. You can search to find the package you want, review its license, dependencies, and other metadata, and install it on that same page. The Installed tab lets you check what packages the project currently depends on. You can use either tab to uninstall or update a NuGet package.

A project with a dependency on a NuGet package can use the code contained in it. You will likely need to add using directives or fully qualified names to take advantage of it.

The internal accessibility modifier deserves to be revisited in light of this level. If something is public, other projects will be able to use it. When you make code libraries like this, that is often precisely your intent. But if there are things in a project that are merely details of how the project gets its job done and not meant for reuse, those things should be internal. If something is internal, you know you can change it without breaking somebody else's code.

| Challenge | Colored Console | 100 XP |

## Objectives:

- Create a new console project from scratch.
- Add a second Class Library project to the solution.
- Add a static class, ColoredConsole, to the library project.
- Add the method public static string Prompt(string question) that writes question to the console window, then switches to cyan to get the user's response all on the same line.
- Add the method public static void WriteLine(string text, ConsoleColor color) that writes the given text on its own line in the given color.
- Add the method public static void Write(string text, ConsoleColor color) that writes the given text without a new line in the given color.
- Add the right references between projects so that the main program can use the following code:

```
string name = ColoredConsole.Prompt("What is your name?");
ColoredConsole.WriteLine("Hello " + name, ConsoleColor.Green);
```
