
## 456 Chapter 20 Introduction to Cocoa

![](img/baa6a987bf81f56f303131b940ee64a8_466_0.png)

Figure 20.1 The application hierarchy

Directly below your application sits the Cocoa layer. As noted, Cocoa includes the Foundation and AppKit frameworks. Foundation offers classes for working with collections, strings, memory management, the file system, archiving, and so on. AppKit provides classes for managing views, windows, documents, and the rich user interface for which Mac OS X is well known.

From this description, there seems to be duplication of functionality between some of the layers. Collections exist in both the Cocoa and Core Services layers. However, the former builds on support of the latter. Also, in some cases, a layer can be bypassed. For example, some Foundation classes, such as those that deal with file system, rely directly on functionality in the Core Services layer and so bypass the Application Services layer. In many cases, the Foundation framework defines an object-oriented mapping of data structures defined in the lower-level Core Services layer (which is written primarily in the procedural C language).

### Cocoa Touch

The iPhone contains a computer that runs a scaled-down version of Mac OS X. Some features in the iPhone's hardware, such as its accelerometer, are unique to the phone and are not found in other Mac OS X computers, such as MacBooks or iMacs.

> > Note
> > Actually, Mac notebooks contain an accelerometer so that the hard drive can be parked if the computer gets dropped; however, you can't access this accelerometer directly from your programs.

Whereas the Cocoa frameworks are designed for application development for Mac OS X desktop and notebook computers, the Cocoa Touch frameworks are for applications targeted for the iPhone and iTouch.

Both Cocoa and Cocoa Touch have the Foundation framework in common. However, the UIKit replaces the AppKit framework under Cocoa Touch, providing support for many of the same types of objects, such as windows, views, buttons, text fields, and so on.

In addition, Cocoa Touch provides classes for working with the accelerometer, triangulating your location with GPS and WiFi signals, and the touch-driven interface, and also eliminates classes that aren't needed, such as those that support printing.

That concludes this brief overview of Cocoa. In the next chapter, you learn how to write an application for the iPhone, using the simulator that is part of the iPhone SDK.

## 21 Writing iPhone Applications

In this chapter, you'll develop two simple iPhone applications. The first illustrates some fundamental concepts to familiarize you with using Interface Builder, making connections, and understanding delegates, outlets, and actions. For the second iPhone application, you'll build a fraction calculator. It combines what you learned while developing the first application with what you'll learned throughout the rest of the book.

### The iPhone SDK

To write an iPhone application, you have to install Xcode and the iPhone SDK. This SDK is available free of charge from Apple’s Web site. To download the SDK, you’ll need to first register to be an Apple Developer. That process is also free. To get the appropriate links, you can start at developer.apple.com and navigate to the appropriate point. It’s a great idea to become familiar with this site. Appendix D, “Resources,” lists some direct links to particular spots on this site that might be of interest to you.

The discussions in this chapter are based on Xcode 3.1.1 and the iPhone SDK for iPhone OS 2.1. Later versions of either should be compatible with what’s described here.

### Your First iPhone Application

The first application shows you how can put a black-colored window on the iPhone’s screen, allow for the user to press a button, and then display some text in response to the pressing of that button.

> Note The second application is more fun! You use the knowledge gained from your first application to build a simple calculator that does operations with fractions. You can use your Fraction class that you worked with earlier in the book, as well as a modified calculator class. This time, your calculator needs to know how to work with fractions.

Let's dive right into the first program. The pedagogy used in this chapter is not to cover all the details; as noted, there's simply not enough space to do that here. Instead, we walk you through the steps to give you the necessary foundation (no pun intended!) for you to explore and learn more concepts on your own with a separate Cocoa or iPhone programming text.

Figure 21.1 shows the first application you develop for the iPhone, running on the iPhone simulator (more about that shortly).

![](img/baa6a987bf81f56f303131b940ee64a8_470_0.png)

Figure 21.1 First iPhone application.

This application is designed so that when you press the button labeled “1” the corresponding digit appears in the display (see Figure 21.2). That’s all it does! This simple application lays the groundwork for the second fraction calculator application.

You’ll create your application using Xcode and your user interface using Interface Builder. By this point in the book, you should be quite comfortable using Xcode if you’ve been using it throughout to enter and test your programs. Interface Builder, as noted, is the tool that lets you design your user interface by placing UI elements such as tables, labels, and buttons in a window that resembles the iPhone’s screen. Using Interface Builder, like any powerful development tool, takes some getting used to.

Apple distributes an iPhone simulator as part of the iPhone SDK. The simulator replicates much of your iPhone environment, including its home screen, Safari web browser,

![](img/baa6a987bf81f56f303131b940ee64a8_471_0.png)

Figure 21.2 iPhone application results.

Contacts application, and so on. The simulator makes it much easier to debug your applications; you don't have to download each iteration of your application to an actual iPhone device and then debug it there. This can save you a lot of time and effort.

To run applications on the iPhone device, you need to register for the iPhone developer program and pay a $99 fee (as of the time of this writing) to Apple. In turn, you will receive an activation code that will allow you to get an iPhone Development Certificate to enable you to test and install applications on your iPhone. Unfortunately, you cannot develop applications even for your own iPhone without going through this process. Note that the application we develop in this chapter will be loaded and tested on the iPhone simulator and not on an iPhone device.

### Creating a New iPhone Application Project

Let's return to developing your first application. After you install the iPhone SDK, start up the Xcode application. Select New Project from the file menu. Under iPhone OS (and if you don't see this in the left pane, you haven't installed the iPhone SDK), click on Application. You should see a window, as shown in Figure 21.3.

Here you see templates that provide starting points for different types of applications, as summarized in the Table 21.1.

![](img/baa6a987bf81f56f303131b940ee64a8_472_0.png)

Figure 21.3 Starting a new iPhone project.

Table 21.1 iPhone Application Templates

| Application Type | Description |
|---|---|
| Navigation-Based | For an application that uses a navigation controller. Contacts is a sample application of this type. |
| OpenGL ES | For OpenGL graphics-based applications such as games. |
| Tab Bar | For applications that use a tab bar. An example would be the iPod application. |
| Utility | For an application that has a flipside view. The Stock Quote application is an example of this type. |
| View-Based | For an application that has a single view. You draw into the view and then display that view in the window. |
| Window-Based | For an application that starts with just the main iPhone window. You can use this as the starting point for any application. |
