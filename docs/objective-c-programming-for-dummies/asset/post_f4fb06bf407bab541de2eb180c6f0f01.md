
## Framework or library?

What is the difference between a library and a framework? A library is a set of reusable functions or data structures that are yours to use. A framework, on the other hand, has an architecture or programming model that requires an application to be designed (divided into modules) in a certain way (application architecture) to use it. I like to think that whereas you use a library, a framework uses you.

Now, two excellent books explain the use of frameworks on the Mac and iPhone. One is Mac Application Development For Dummies, by Karl Kowalski. The other is iPhone Application Development For Dummies, 4th Edition, by Neal Goldstein (both published by John Wiley & Sons, Inc.).

## Your suite of development tools

The main development tool you will use is Xcode. I explain Xcode in Chapter 2, and you use it throughout this book. In addition, when it's time to add a user-interface front end to your application, you'll make use of a tool within Xcode called Interface Builder. I talk a little about Interface Builder in Chapters 17 and 18, but again, pick up copies of iPhone Application Development For Dummies and Mac Application Development For Dummies to really understand the frameworks.

## Using Xcode 4.4

You will use the Xcode 4.4 developer tools package that is available at the Mac App Store. This version of Xcode requires Mac OS X 10.7.3 (Lion) or later, and it is a major improvement over previous versions of Xcode.

## Using Objective-C Version 2.0

You will find out about Version 2.0 of the Objective-C language, which was released with Mac OS X 10.5, and yes, you should care. I provide you examples of some of the very useful features of Objective-C 2.0, such as declared properties, fast enumeration, and Automatic Reference Counting, which greatly simplify memory management. All these features are available in the latest versions of Mac OS X and iOS. If possible, I'll also indicate some workarounds if you need to write applications that run under earlier versions of the OS, but in general, writing applications that run under earlier versions of the OS will be up to you.

## Chapter 2

## Creating Your First Program

### In This Chapter

- Becoming familiar with the Software Development Kit
- Setting up your first project
- Building and running your first program
- Getting up and running with the Xcode Development Environment
- Becoming familiar with the Xcode text editor
- Getting help with Xcode

In Chapter 1, I provide some of the background context you need to know to write computer programs, and I complete that discussion in Chapter 3. Although you still need to know more to write good programs, it’s time for a break. In this chapter, you get a taste of what programming is all about.

But before you do that, you need to go through some administrative matters, such as downloading the Software Development Kit (SDK) that you use to write programs.

### Getting Started with the Software Development Kit

Everything you need to program in Objective-C for the Mac or iOS devices is included in something known as a _Software Development Kit_, or _SDK_. It contains Xcode (and some tools), frameworks and libraries, and iOS, Mac OS X, and Xcode documentation — in short, everything you need to develop applications for the Mac and iOS devices. After you have it installed on your computer, you are ready to begin developing that killer app you have been thinking of.

## To register or not to register

When this book was originally published, the Mac App Store had not yet made its splash. Now, Xcode 4 is available for free from the App Store on your Macintosh. You still need to provide your Apple ID to download Xcode, but you no longer need to register with Apple as a developer. However, as a registered Apple Developer, you will be able to access a great deal more information through the Apple Developer website. And you will need to be a registered Apple Developer to load your apps onto iPhones and iPads, and to submit your apps to either the iOS App Store or the Mac App Store. You definitely have benefits to becoming an officially registered, card-carrying Apple Developer, but you can also just dip your toes into the waters of development to master Objective-C.

![](img/c8314d682c4965b9dbd970a67d5e0ed1_43_0.png)

This book is designed to teach you how to use Objective-C to write both Mac OS X and iOS applications. I try to alternate which comes first in each discussion (just to be fair). Deciding which platform you want to develop for is a decision only you can make. Fortunately, the two are not mutually exclusive when it comes to the SDK.

To download the SDK, though, you need to register with Apple, so I take you through the process.

## Downloading Xcode

It's now time to download Xcode, which contains everything you need to develop for iOS (which you do in Chapter 17) and Mac OS X (which you do in Chapter 18), or even both.

To get the complete set of tools to start mastering Objective-C, follow these steps:

- 1. Go back to the iOS Dev Center, and under Resources for iOS 5, click Downloads (shown in Figure 2-1).

![](img/c8314d682c4965b9dbd970a67d5e0ed1_44_0.png)

Figure 2-1: Resources for iOS 5.

This step takes you to the bottom of the page, where you can choose the download you want (see Figure 2-2).

![](img/c8314d682c4965b9dbd970a67d5e0ed1_45_0.png)

Figure 2-2: Choose a download.

- 2. Click Download Xcode 4.

You are taken to the Xcode 4 page, as shown in Figure 2-3. Apple now provides Xcode through the App Store on your Macintosh, and that's where you need to go next to download Xcode.

![](img/c8314d682c4965b9dbd970a67d5e0ed1_46_0.png)

Figure 2-3: Xcode 4 is downloaded through the App Store.

- 3. Click View in Mac App Store.

The App Store app launches and shows you Xcode 4 (see Figure 2-4).

![](img/c8314d682c4965b9dbd970a67d5e0ed1_47_0.png)

Figure 2-4: Xcode available for free in the Mac App Store.

- 4. Click the Free button and then click Install App.

The App Store downloads and installs Xcode for you.

- 5. Follow the instructions, and in no time, you'll have Xcode installed and ready to code.

As I said, Apple continually updates the look and feel of its website, so the pages may look different when you see them, and the site's functionality may be slightly different.

> You can also download Xcode 4 by launching App Store on your Macintosh and searching for Xcode. There's only one, made by Apple, and it's free.

## Creating Your Xcode Project

To develop a Mac OS X or iPhone application, you work on an Xcode project. Here's how to start your foray into Xcode:

- 1. Launch Xcode.

After you have installed Xcode, it's easy to launch. By default, Xcode was downloaded to /Applications, where you can find and launch it.

Because you use Xcode a lot, you can also drag the icon for the Xcode application onto the Dock so that you can launch it from there.

When you first launch Xcode, you see the Welcome screen shown in Figure 2-5. It has some links that you can explore on your own. You may want to leave this screen up to make it easier to get to those links, but I usually close it. If you don't want to be bothered with the Welcome screen in the future, deselect the Show This Window When Xcode Launches check box. You can always show it again by selecting Welcome to Xcode from the Window menu.

![](img/c8314d682c4965b9dbd970a67d5e0ed1_48_0.png)

Figure 2-5: Xcode welcomes you.

- 2. Start the New Project Assistant by choosing File>New Project to create a new project.

You can also just press Shift-⌘-N.

Either way, you see the New Project window, which looks something like Figure 2-6, depending on the kind of project you created previously.

The New Project window is where you get to choose what kind of project you want to create. Note that the leftmost pane has two sections: one for iOS and the other for Mac OS X.

- 3. In the New Project window, click Application under the Mac OS X heading.

The main pane of the New Project window refreshes, revealing several choices, as shown in Figure 2-7. Each of these choices is actually a
