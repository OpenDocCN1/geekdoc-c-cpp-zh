
## GETTING THE TOOLS YOU NEED

Getting the tools to develop Titanium is a pretty simple process. The sign-up process is relatively painless, and after completing the free registration you have immediate access to all the support forums and plug-in marketplace. Everything is handled at the Appcelerator site, and the install is a single package.

## Installing Titanium Studio

Titanium Studio can be installed on Mac or PC. Chapter 7 discussed installing the tools for iOS development. If you have not already installed this development environment, and the Android Development Environment as discussed in Chapter 6, please review those chapters for getting everything necessary to develop for those platforms. They are a prerequisite for developing those platforms using Titanium. Please note that because the iOS SDK is available only on Mac OSX, you can create iOS apps in Titanium Studio only on a Mac.

Go to http://www.appcelerator.com and click the Download Titanium button. You are prompted to sign up for an account. Although the Titanium Mobile Framework is free to use, it requires an active developer account. This also allows you access to the forums, support center, and marketplace.

Once Titanium is installed, you need to do minimal configuration the first time you run it.

The first step in configuring Titanium is picking a workspace. Workspace is just a fancy word for a folder to house a project. By default, Titanium puts this folder in your Users Documents folder (see Figure 10-4), but feels free to move it to wherever you want.

![](img/a2ee65fa12dec630c30eee1873b57f84_316_0.png)

You will see this workspace launcher when you open a project for the first time. Once you select a place for the workspace, mark it to use as the default.

FIGURE 10-4: Choosing your workspace

> > Adding the Titanium Studio package has made the development process much easier for the amateur or hobbyist programmer and the professional programmer alike, because it is easy to see parallels to modern IDEs.
> > 
> > When the Titanium project was first launched, developers had to use their own text editor with the Titanium Developer application. It acted as a wrapper for some Python scripts that did the builds and launched the emulators. Titanium Studio is a wholly new animal.
> > 
> > People familiar with the look and feel of Eclipse should be right at home in Titanium Studio, because Aptana is a wrapper over Eclipse. That being said, Eclipse must be installed to do Titanium development and native Android development.

Out of the box, you need to add a link to the Android SDK to build your project for Android. Go to Preferences ➤ Titanium Studio ➤ Titanium, as shown in Figure 10-5.

![](img/a2ee65fa12dec630c30eee1873b57f84_317_0.png)

FIGURE 10-5: Configuring the Android SDK

Titanium handles the configuration of the link to the iOS SDK (in Mac OS X) based on queries it can make against the OS. Once you have selected the Android SDK you want to build for, you are ready to create your first project. Creating a project is relatively simple. First choose a workspace and then click the Create Project button on the App Explorer window — by default it is docked to the left, as shown in Figure 10-6.

![](img/a2ee65fa12dec630c30eee1873b57f84_317_1.png)

FIGURE 10-6: Titanium Studio dashboard

Fill out the new project form shown in Figure 10-7.

Make sure to fill in the project information as it pertains to your application. Be sure to use the App Id format scheme com.companyname.project.applicationname.

When picking your App Id, please note the name will be known in perpetuity. It is possible to change this App Id, but you don't want to change the name of your app after you have signed your build or published to the App Markets. The App Id is the unique identifier that Titanium, Google Play, and the iTunes App Store use to determine if you have versioned your product, and if you change the App Id subsequent to release, you can prevent people who have downloaded your app from getting updates.

If you have the iOS SDK installed, and you have added your link to the Android SDK to Titanium Studio, then the iPad, iPhone, and Android are all available as selectable options at this point.

Once you have completed the new project form, the wizard builds your workspace and drops developers into the TiApp Editor; this enables you to fully customize the Application Configuration file in either a nice graphical interface (see Figure 10-8) or in the XML editor (see Figure 10-9).

![](img/a2ee65fa12dec630c30eee1873b57f84_318_0.png)

FIGURE 10-7: Creating a new Titanium mobile project

![](img/a2ee65fa12dec630c30eee1873b57f84_318_1.png)

FIGURE 10-8: TiApp GUI editor

Figure 10-8 shows the GUI version of the TiApp Editor. This is an easy point-and-click way to set the values in the TiApp XML file. It exposes the basic options of the configuration file, but for the full feature set you must edit the XML file by hand, as shown in Figure 10-9.

![](img/a2ee65fa12dec630c30eee1873b57f84_319_0.png)

FIGURE 10-9: TiApp XML Editor

At this point you have a “Hello World!” application that can be deployed to any of the target’s respective emulators.

## Downloading the Kitchen Sink

You can use the Samples tab to import the Kitchen Sink project to get code samples for different UI elements. It takes a second to fetch the latest version of the Kitchen Sink from the Git repository.

Otherwise, you can get it yourself from the Appcelerator GitHub repository (https://github.com/appcelerator/KitchenSink).

In the Kitchen Sink application you can get an example of all of the UI elements afforded in Titanium with an application you can run in the emulator to test how it will render. This is invaluable when starting, because it can quickly demonstrate the basic navigation as it is handled in the different platforms, and provide the code to account for it.

## Development

From this point on the chapter discusses the application layout and gives an explanation of Titanium as a whole.

### Project Structure

The layout of the project is displayed in the Application Explorer tab as shown in Figure 10-9. The options are:

- Resources: All project elements go in this folder. Each separate app pane can be held in a single JavaScript file, to include later. I recommend creating a separate folder for images, styles, and database scripts under this folder.
- android: This is the folder to use when building specifically for Android. It holds your Android-specific UI elements.
- iPhone: This is the folder to use specifically when building for iPhone. It holds all of your iPhone-specific UI elements.
- app.js: This runs when the application is started. It contains all your references to other classes, views, UI elements, and databases, and is where all of your global variables are declared. This is where you include your windows from the resources folder.

Covered next are the basics of Titanium and how you will use it to develop your mobile applications.

### Titanium Basics

When you mention JavaScript to most web developers, they cringe. Most times, in fact, it’s not JavaScript they hate, it’s the document object model (DOM) of most web browsers that causes cross-browser inconsistencies. When it comes down to it, JavaScript is a beautiful language with many advanced programming concepts, taking many concepts from the functional world but staying true to its roots as an OO language. JavaScript was initially created to add interactivity to web pages. Titanium handles UI events and builds the UI as well. JavaScript is a loosely typed language, so all variables and function references are declared with the var keyword.

Variables, classes, and functions are global unless properly namespaced: be sure to remember this when you are naming elements in your application.

Namespaces are how you prevent naming collisions due to the global nature of JavaScript. A namespace is a wrapper that persists your scope.

The following code shows two examples of creating a namespace around a variable and creating a function. The first is the simplest form, directly and specifically creating each part of the object. The second is a more elegant form, initializing the namespace with the intended field and function.

```
var testNS = {};
testNS.name = "Namespace Test";
testNS.hello = new function(){
    return 'Hello from ' + testNS.name;
};
```
