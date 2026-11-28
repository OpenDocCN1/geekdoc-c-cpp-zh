A third approach is to treat the shared code as an independently deployable package (see the NuGet section later in this level) and have each of the other two games reuse the compiled .dll instead of sharing its source code. This is the gold standard if you can manage building, testing, and deploying shared libraries.

# NuGET PACKAGES

Having a project depend on compiled code in the form of a .dll is often cleaner than gathering and recompiling all source code from scratch every time. C# projects can reference a compiled code library in the form of a plain .dll (open the Reference Manager dialog, hit the Browse button, and find the .dll file). However, a more popular approach is to use NuGet.

NuGet is a package manager. Package managers are a type of program that knows about reusable components called packages. You can think of a package as a combination of a .dll file and metadata about the .dll, most notably its version number. Each NuGet package is in a .nupkg file (essentially a .zip file containing the .dll and the metadata). Using NuGet, you can configure a project to use some specific version of a package.

We could take our SpaceDude .Common project and turn it into a NuGet package. We would work on it until we have a version worth releasing, then put it in the NuGet package. We put this package on a NuGet server or host, allowing other projects to reference it when they want to reuse it.

The most popular NuGet host is the website nuget.org. This is a public server full of hundreds of thousands of unique packages. If you intend to release something publicly and freely, this is the place to publish it. SpaceDude .Common is probably not something we want to share publicly, so we would avoid putting it there and find an alternative solution. There are many other NuGet hosts out there, and NuGet also supports deploying them to the file system on a computer your whole team has access to. The details of NuGet hosting are beyond this book, but NuGet is a pretty straightforward system.

You will eventually find value in making and publishing NuGet packages as you build larger programs. For now, it will be far more common to use existing NuGet packages than to post your own.

The website nuget.org has a package for almost everything. If you think someone else might have solved it before, you’re usually right, and nuget.org contains their solution. For instance, in Level 39, we learned about the CSV file format. A search for “CSV” finds 1033 packages related to CSV. One of these is bound to help. For example, the CsvHelper package looks far superior to our hand-made version in virtually every way.

Using a NuGet package often gives us something that instantly works better and in less time than doing it ourselves. The drawback is that we don’t control the code and can’t easily change the parts we don’t like. Plus, we need to learn how to use the classes and other types contained in the library. Most widely used NuGet packages have plentiful documentation and sample code, so this usually isn’t painful.

Adding a NuGet package to a project is easy. Right-click on the project in the Solution Explorer and choose Manage NuGet packages. This opens a tabbed window that lets you see what NuGet packages are currently added to a project, search for new packages to add to the project, and point out which NuGet packages have an update you could upgrade to: