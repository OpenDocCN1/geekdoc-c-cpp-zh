
selected for installation. On the right side, details about moment are visible, including a dropdown showing the versions and a button that will install the package. There is also a checkbox that, when selected, will update the bower.json file. More on this file momentarily (pun intended).

You can also update packages that have already been installed in your project to more current versions. To do this, click on the Update Available header. Now the left side contains those installed packages where updates are available and, when you select a package, the details and the button that can be used to update the package appear. Also, next to the search text box is a checkbox used to indicate that you are interested in seeing pre-release versions as well as stable or released versions. By default, only stable versions are displayed. However, if this checkbox is checked, then the list of available versions includes both beta and alpha version of the package.

Besides the graphical interface, there is also a manual way to indicate the packages that you would like to include with your project. This involves directly editing the bower.json file. The file contains a list of the dependencies and, as was described earlier, can be updated through the graphic Bower Package Manager. Following are the contents of the bower.json file as included in the ASP.NET Core templates.

```
{
 "name": "asp.net",
 "private": true,
 "dependencies": {
 "bootstrap": "3.3.7",
 "jquery": "2.2.0",
 "jquery-validation": "1.14.0",
 "jquery-validation-unobtrusive": "3.2.6"
 }
}
```

As you can see, this is a relatively straightforward JSON file that contains a list of the dependent packages and the version that the project requires. Editing it is pretty simple. To add moment, for example, just add the following line to the list of dependencies.

```
"moment": "2.18.1"
```

If that were all Visual Studio 2017 offered, that would be okay. However, the bower.json file also includes IntelliSense support (see Figure 18-12).

![](img/4b094f2fedf2a850ca45ab75a3c83389_627_0.png)

### FIGURE 18-12

When you start typing the name of the package, a list of the packages that match what you type appears. Once you have selected a package, the second component shows a list of the matching versions. One thing to notice in Figure 18-12 is that the contents of the value after the package name is not just limited to a specific version. If the version number is prefixed with a caret (^), then any version that matches the major version is considered acceptable. For example, if the value is “^2.18.2”, then the latest version with a major version of 2 will be downloaded. If the version number is prefixed with a tilde (~), then the most recent minor version will be downloaded. For example, with a value of “~2.18.2”, the latest version that starts with 2.18 will be downloaded.

## SUMMARY

ASP.NET Core provides a platform that allows you to develop web applications that can be deployed onto a wider variety of machines than ever before. To help with that deployment, the ASP.NET Core project templates provide built-in support for some of the more commonly used web development tools. Visual Studio 2017 has integrated a number of features to provide an interesting and productive step forward for those people who are currently taking advantage of the ecosystem that has built up around the modern web.

## Node.js Development

- Understanding what Node.js is
- Creating a Node.js application
- Installing packages using Node Package Manager
- Working with task runners

### WROX.COM CODE DOWNLOADS FOR THIS CHAPTER

The wrox.com code downloads for this chapter can be found at www.wrox.com by searching for this book's ISBN number (978-1-119-40458-3). The code and any related support files are located in their own folder for this chapter.

For many web developers, what is about to be suggested might seem, well, bizarre. But what if you could take the client-side programming language that you know and love (JavaScript) and use it to develop the server side of your web application? That is exactly what node.js (also known as just Node) enables you to do. What's more, Visual Studio 2017 includes a number of features that are aimed at increasing the productivity of Node developers. Those features are covered in this chapter.

### GETTING STARTED WITH NODE.JS

Node.js (Node) is server-side JavaScript. To people who are used to seeing JavaScript running in a browser, this might seem a little odd. But when you get right down to it, JavaScript is just a language. There is nothing inherent in the language specification to suggest that it couldn’t be used in a web server.

What makes Node something worth looking at is that it’s light-weight and performs very well. The performance is the result of, among other things, some design decisions that distinguish it from other web servers. Probably the biggest choice was to make the server single-threaded. Instead of spinning up a new thread for each incoming request, the requests are handled by one thread, using events to launch the various parts of the web application as required. This reduces the memory footprint (every thread, and thus every request, takes up memory) and allows for an event-driven environment that takes advantage of non-blocking (otherwise known as asynchronous) processing. Every connection request fires an event. Data received when a form is submitted fires an event.

Practically speaking, this means that Node is designed to excel in web applications where there are a large number of requests that don't perform massive amounts of calculations and return small bundles of data as a result. It never locks up. It can support thousands of concurrent users. While a “regular” web server that has these characteristics is nice, Node really shines when it comes to supporting a RESTful API. And RESTfulness is at the heart of the modern web.

Integration between Node and Visual Studio comes through an open-source project known as Node.js Tools for Visual Studio (NTVS). It has been available for a number of years, but with the introduction of workloads in the installation and update process, you can now include NTVS in Visual Studio without a separate installation.

Assuming that you have included the Node workload, creating and executing a Node project is fairly simple. First, launch the New Project dialog using the File > New > Project menu option (see Figure 19-1). Then navigate to the Node project templates through the JavaScript and Node.js nodes in the treeview.

![](img/4b094f2fedf2a850ca45ab75a3c83389_631_0.png)

### FIGURE 19-1

There are several project templates that are available. However, they are just variations on a couple of different themes. First, you can create either a Node web application or a Node console application. The difference between the two is pretty much what you’d expect: the web application services HTTP requests, while the console application is a command-line application which responds to commands entered through the keyboard. Or you can create a blank Node application, which supports minimal “Hello World” functionality, or an Express Node.js application, which provides a very nice starting point for a Node web application. Finally, you can choose a template that will run on your local Node instance or can be published to Azure and run (on Node, naturally) in an Azure Web Application. There is also a template that allows you to create a project that uses existing Node files. For this template, you will be prompted for the location of the existing files and then be able to select which files you wish to include in the new project.

For the purposes of this discussion, create a Basic Azure Node.js Express 4 Application. Once you have provided a name and click OK, the project is created. There is one additional (and, for most project templates, relatively unusual) step that needs to be performed. Node provides the functionality of a web server and listens on port 80 for incoming requests. For security reasons, Windows doesn’t allow incoming requests on port 80 without requiring administrator approval. Therefore, you need to approve that functionality before it will work. So you will see a warning dialog similar to that shown in Figure 19-2. Click the Allow access button to allow Node to do its web request processing thing.

![](img/4b094f2fedf2a850ca45ab75a3c83389_632_0.png)

### FIGURE 19-2

Now that you have created a Node project (using Express 4), you will be presented with a project that contains various components. The Solution Explorer for the project can be seen in Figure 19-3.
