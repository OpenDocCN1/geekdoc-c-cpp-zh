
there actually is a match found in the path? Any of these can cause problems that are challenging to diagnose.

In Visual Studio, you can define the search paths that are to be used by your project. This means that you are adding the paths intentionally. This eliminates a lot of the challenges, because Visual Studio can assume that you're aware of whether the references are appropriate for your project.

To add a search path to your project, right-click on the Search Paths item in the Solution Explorer and select Add Folder to Search Path. The standard Open File dialog appears. You choose a directory and it appears underneath the Search Paths node. Or you can add a .zip file by choosing the Add Zip Archive to Search Path option from the context menu.

## COOKIECUTTER EXTENSION

The idea behind a template in the Python world is to provide a mechanism to automatically generate code that is reused frequently within or across projects. To help support this productivity, Visual Studio 2017 includes support for the Cookiecutter template extension.

To get started with this workflow, launch the Cookiecutter window with the View . Cookiecutter Explorer option. The pane shown in Figure 20-8 appears.

![](img/4b094f2fedf2a850ca45ab75a3c83389_663_0.png)

### FIGURE 20-8

There is a text box at the top that allows you to search for the template you desire to install. The search results are divided into these groups:

- **Installed:** Templates that have already been installed on your local machine. Once you use a template from any of the other groups, it is installed and will appear in this group in the future.
- **Recommended:** A curated (by Microsoft) list of templates, although it is possible to customize this feed.
- **GitHub:** The results of the search using the provided term on GitHub. If there are too many results, then there is a Load More link at the bottom of this section to load more results.
- **Custom:** A path to a GitHub repository or a local folder containing the template.

When you select a template and click Next, the template is cloned to your local machine and it is ready to go. Once installed locally, you are presented with a dialog that contains the options for the template. Figure 20-9 illustrates an example.

![](img/4b094f2fedf2a850ca45ab75a3c83389_664_0.png)

### FIGURE 20-9

The specific options depend entirely on the template that you choose. At a minimum you’ll be able to specify the location for the project to be placed. Click on Create and the template will be used to generate a Python project.

## SUMMARY

Visual Studio 2017 includes a number of features aimed at making sure that Python developers can be productive. You can manage your Python environments, manage templates, and develop and debug your applications. This is part of Microsoft’s push to embrace all types of developers and to find ways to make Visual Studio a productive environment for more and diverse groups.

## PART VI

### Mobile Applications

- CHAPTER 21: Mobile Applications Using .NET
- CHAPTER 22: Mobile Applications Using JavaScript

## 21 Mobile Applications Using .NET

### WHAT’S IN THIS CHAPTER?

- Creating a Xamarin project for cross-platform applications
- Segregating UI and business logic concerns
- Debugging your app in Android and iOS

### WROX.COM CODE DOWNLOADS FOR THIS CHAPTER

The wrox.com code downloads for this chapter can be found at www.wrox.com by searching for this book’s ISBN number (978-1-119-40458-3). The code and any related support files are located in their own folder for this chapter.

Developing cross-platform applications is a tricky business. It might sound like a cliché, but there’s a reason why there is no single, universal way to create applications that run on the iPhone, iPad, Android, and Windows platforms. In every case, there are trade-offs that have to be made, choices that will either limit the functionality that your application has or increase the complexity of the development effort.

Having painted that rosy picture, Visual Studio 2017 offers a couple of different approaches to creating mobile applications. In this chapter, we look at how the cross-platform development environment of Xamarin is integrated into Visual Studio. In Chapter 22, “Mobile Applications Using JavaScript,” we look at how HTML, JavaScript, and Apache Cordova can be used for cross-platform development.

### USING Xamarin

Xamarin is a tool that is used to create cross-platform applications, which is to say that it strives to provide the kind of “write-once, run anywhere” productivity that is the holy grail of mobile development. Naturally, that goal is not particularly realistic. There are numerous differences between the platforms that need to be taken into account when creating applications. But Xamarin tries to minimize the differences so as to maximize code reuse. To accomplish this, Xamarin brings several components to the table.

- **C# compiler:** Depending on the platform that you target, the output from a Xamarin project is native code (for iOS devices) or a .NET application that can then be integrated with a platform-specific runtime (Android, Universal Platforms). The result is that you can write C# code, complete with familiar syntax and libraries (such as Generics and the Parallel Task Library), and have it compile to the target platform of your choice.
- **Mono:** For years, Mono has been **the** cross-platform implementation of the .NET Framework. Xamarin takes advantage of Mono to provide the runtime needed for your application on non-iOS devices.
- **Integration with Visual Studio:** Now that Xamarin is part of Microsoft, the integration with Visual Studio has become quite deep. You can add Xamarin as a separate workload. Then, once it has been installed, you can develop and debug applications using Android and iPhone emulators, or even on a physical device.

If you’re the type of developer who wants to know all of the nitty, gritty details, you should be aware that the implementation of your application will vary significantly between the different platforms. So while your code will look the same, what happens to it at build, deploy, and runtime is very different. For iOS devices, your C# code is compiled to ARM assembly language modules. The .NET Framework classes that you use are included in your application directly. For Android, the C# is compiled to Intermediate Language (IL) code and packaged with Mono. This is similar to what happens when Xamarin is used to create Windows Phone applications, with the exception of the Mono part as the .NET runtime is already available. When it comes to allowing access to the native capabilities of the individual platforms, Xamarin takes a multi-tiered approach. First, there are SDKs for each of the platforms that are exposed as namespaces that can be referenced from C#. For iOS, there are the CocoaTouch SDK and the UIKit. For Android, Google's Android SDK is exposed. For Windows, Windows Forms, WPF, WinRT, and the Universal Windows Platform (UWP) are available.

But the real power of Xamarin is that, despite all of the differences, your business logic can be written once and reused, along with access to services, common functionality, and almost anything that doesn't relate to platform-specific features. That's not quite the holy grail that developers would hope for, but it's not bad for practical purposes.

### CREATING A Xamarin FORMS PROJECT

The initial steps for creating a Xamarin project are similar to the steps used to create any other type of project in Visual Studio. Start by clicking on the File . New . Project menu item. Or, if you have an existing solution, right-click on the solution in the Solution Explorer and select Add New Project from the context menu. Either one of these actions takes you to the New Project dialog, where you navigate to Visual C# . Cross-Platform. A list of templates appears in the center of the dialog, as shown in Figure 21-1.
