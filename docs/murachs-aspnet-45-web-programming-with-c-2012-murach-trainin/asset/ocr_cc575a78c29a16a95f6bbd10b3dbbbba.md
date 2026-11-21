# # How to work with multi-page web sites

To create a multi-page web site, you need to learn some new skills like how to change the starting page for a web site, how to transfer from one form to another, and how to add classes to your site. Before you learn these skills, though, you'll learn how to create a web site that includes starting folders and files.

# # How to create a web site that has starting folders and files

All of the web sites in this book are started from the ASP.NET Empty Web Site template. However, there is another template called the ASP.NET Web Site template that you should be aware of. When you start a web site from this template, it generates a multi-page web application that has Default, About, Contact, Register, and Login pages, including the folders and files shown in figure 4-3.

Although this template produces far more folders and files than you need for most web sites, it is a useful source of ideas and code. If you run this application, you can see how it works. Then, you can study the code for its pages to see how they are implemented. Note, however, that much of this code won't make sense until you get further into this book. For instance, you won't understand the App_Code and App_Data folders and files until you complete this chapter. And you won't understand the Site.master file until you read chapter 9.

One feature of Visual Studio that's illustrated by the folders and files of this template is the use of NuGet packages. NuGet is a Visual Studio feature that makes it easy to install the third-party libraries and tools that are in the NuGet Gallery. The NuGet Gallery is the central package repository for the Microsoft development community and is hosted by CodePlex. Codeplex, in turn, is an open source development community hosted by Microsoft. You can see what's in the NuGet Gallery by using the WEBSITE=>Manage NuGet Packages command in Visual Studio or by going to http://nuget.org.

When you install a NuGet package using the Manage NuGet Packages command, NuGet adds the folders and files for the package to your solution plus any required references and any required changes to your web.config file. Later, if you decide to uninstall the package, NuGet removes the folders and files and undoes any changes it made.

In figure 2-13 of chapter 2, you learned how to install a NuGet package called AspNet.ScriptManager.jQuery that provides for unobtrusive validation. If you open the packages.config file in a site that's created by the Web Site template, you'll see that this NuGet package is installed by default, along with several other packages. The packages.config file also shows the other NuGet packages that Microsoft thinks you might need for your web site.