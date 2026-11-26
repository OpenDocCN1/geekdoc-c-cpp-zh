
- Mac—The basic membership is $99 per year.

- iOS—The basic membership is $99 per year.

- Safari—This program is free.

The basic membership adds access to beta software, developer discussion boards, and an invitation to purchase tickets for developer events such as Apple's Worldwide Developer Conference (WWDC). In the last several years, basic members have also been able to access videos of most of the WWDC sessions without an additional charge through iTunes.

The Mac OS and iOS programs include the ability to submit apps to the relevant App Store. With the iOS program, it also includes the ability to use the software simulator for iPhone or iPad apps. In addition, two technical support incidents are provided in the annual membership; you can buy more for $50 each. This support is provided by Apple engineers from the Developer Technical Support (DTS) team. They can help you over a technical hurdle as well as give you assistance in finding your way through the vast array of resources on developer.apple.com.

### TIP
DTS Support

It is important to note that DTS does not provide support for prereleased (beta) software. However, the developer discussion boards are particularly helpful with problems of that kind; Apple engineers provide technical support in that forum to all registered developers who are interested in a particular topic. DTS support is separate from bug reporting: It is support for your use of Apple's software.

### TIP
Watch Your DTS Calendar

If you do not use them, your technical support incidents expire at the end of your membership year. You can check your status on http://developer.apple.com in the Member Section. If you find yourself with an unused technical support incident, you might want to ask one of those questions you have always thought of asking someday, even if it is not relevant to a project you are working on at the moment.

## Selecting Your Membership Category

The Mac OS and iOS programs let you register in various categories. The categories change from time to time; you can find an overview of the current categories and programs at developer.apple.com/programs/. These are the categories as of the writing of this book:

- Personal—This is the category most people use. It registers you as a person. As noted, you must be over the age of majority in the country where you live. You are able to build apps and submit them to the appropriate App Store. You also get the resources that let you test your app on iOS devices rather than just on the software simulator that runs on your Mac. To install your test app on an iOS device with a personal membership, that device’s identification must be entered into your Xcode environment.

- Business—A business membership enables you to add other registered developers to your team so that they can install test apps through their own accounts. This solves the problem of working with someone who is far away when you both are working on the same iOS app. Note that the teams you set up are for each app you work on; you give access to other developers only to the app you want them to use. The cost is $99 per year. You can convert a personal membership to a business membership if you are eligible. This requires additional documentation and review by Apple as described on developer.apple.com.

### NOTE

### Eligibility for Business Memberships

Check with developer.apple.com to see if you are eligible for a business membership. In the United States at this time, businesses that are organized as sole proprietorships (doing business as or DBA businesses) are not eligible for business memberships. Partnerships and corporations (including Subchapter-S corporations) are eligible.

- University Team (iOS only)—This program allows an instructor at a university to set up a team for up to 200 students. It is available to degree-granting institutions of higher learning. The program is free.

### TIP

This is the route to follow if you are under the age of majority (in most countries, younger than 18).

- Enterprise Program (iOS only)—This program enables you to develop and distribute apps within your organization without going through the App Store. The cost is $299 per year.

## Registering for Your Apple ID

You need an Apple ID to identify yourself. If you have an iTunes account, you have an Apple ID. You have an Apple ID if you had a MobileMe account or now have an iCloud account. There is no charge for an Apple ID. You can have multiple Apple IDs. In fact, you may be required to do so: if you publish on iBooks, you need an Apple ID—and you cannot use it for the App Store so you will need to create a separate one.

## Setting Up the Development Environment

The heart of your development environment for Objective-C is Xcode, the Integrated Development Environment (IDE) running on your Mac. Even if you have not registered for a developer program, you can freely download it from the Mac App Store. (If you want unreleased beta versions of Xcode, you must be a registered developer, but much of the documentation is available in the public sections of developer.apple.com.)

Your development environment includes Xcode and its Objective-C language. It also includes frameworks such as Cocoa (on OS X) and Cocoa Touch (on iOS). This book focuses specifically on Objective-C, so although examples often use the various frameworks, they are not described in any detail except for their use in Objective-C code.

### Talking Xcode

You build projects with Xcode. A project is normally a fully contained set of files that can be moved from one location or computer to another. You can see this as you explore developer.apple.com with its sample code projects. You can download each one and place it anywhere you want on your computer, build it, and run it. You can change settings to make a project access specific files in your environment, but that comes at the expense of portability.

If you need to manage your source code, Xcode has a subset of Git and Subversion commands integrated into its interface. You cannot do every detailed task that Git or Subversion provides with the Xcode commands, but you can certainly do the important source version control tasks. In fact, many people do not even know what is not implemented in the Xcode interface to Git because they simply do not use commands beyond the basics.

### NOTE

### About Git

As noted on the Git website at http://git-scm.com/, Git is a fast version control system. It is free and open source, supporting distributed development, branching and merging, and other modern source code version control tools.

Xcode comes with a variety of project templates for iOS and Mac OS. These are built in and are separate from the examples you can download from developer.apple.com. Whereas the examples downloadable from developer.apple.com are fully implemented projects you can use as models, the built-in templates are starting points. Many of them work without any further effort on your part, but what they do is provide a starting place for you to build on. For example, the Cocoa Application template for OS X puts up an empty window and a menu bar with basic commands.

## Project Info

Every project has basic information about the project that includes the following:

- Deployment target—This is the earliest version of the SDK for which the project is targeted.
- Configurations—Most projects have at least a debug and release configuration from the start. You can add or delete others.
- Localizations—You can use localization to translate your project into various languages. Localization is built into the Cocoa and Cocoa Touch frameworks.

## Targets

Each project starts with a single target; you can add new ones. A target is usually an app. Each target can have its own identifier and version number along with its own icons, bundles, and so forth. Some of the Mac OS templates provide a target for users along with another target that is built for Spotlight to use. In many cases, there is no need to distinguish between a project and its target if there is only one target.

For iOS projects, you can specify the device (or universal to build for both iPad and iPhone). On OS X as well as iOS, you specify the user interface for the target.

An increasingly common use of targets is to create an Xcode project with one target for iOS and another for OS X. Both targets can share some common code so that you can easily maintain a project with apps for both platforms.

## Introducing the Xcode Workspace

Xcode uses a complex workspace window that packs a great deal of information into a compact and flexible interface. On Mavericks OS X 10.9, the full-screen option from the View menu or the full-screen button at the top right of a traditional window is a good choice with Xcode 5—at least at the beginning.

Because the Xcode workspace window can be configured in many different ways, the first step to understanding the tool that you will be working with is to look at the workspace window components. This section begins with an introduction to those components and then continues with a Try It Yourself activity for you to experiment with.
