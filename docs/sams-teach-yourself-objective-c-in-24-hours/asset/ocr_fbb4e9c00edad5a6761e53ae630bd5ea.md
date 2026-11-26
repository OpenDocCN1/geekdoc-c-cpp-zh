# # Setting Up the Development Environment

The heart of your development environment for Objective-C is Xcode, the Integrated Development Environment (IDE) running on your Mac. Even if you have not registered for a developer program, you can freely download it from the Mac App Store. (If you want unreleased beta versions of Xcode, you must be a registered developer, but much of the documentation is available in the public sections of developer.apple.com.)

Your development environment includes Xcode and its Objective-C language. It also includes frameworks such as Cocoa (on OS X) and Cocoa Touch (on iOS). This book focuses specifically on Objective-C, so although examples often use the various frameworks, they are not described in any detail except for their use in Objective-C code.

# ## Talking Xcode

You build projects with Xcode. A project is normally a fully contained set of files that can be moved from one location or computer to another. You can see this as you explore developer.apple.com with its sample code projects. You can download each one and place it anywhere you want on your computer, build it, and run it. You can change settings to make a project access specific files in your environment, but that comes at the expense of portability.

If you need to manage your source code, Xcode has a subset of Git and Subversion commands integrated into its interface. You cannot do every detailed task that Git or Subversion provides with the Xcode commands, but you can certainly do the important source version control tasks. In fact, many people do not even know what is not implemented in the Xcode interface to Git because they simply do not use commands beyond the basics.

# ### NOTE

# ### About Git

As noted on the Git website at http://git-scm.com/, Git is a fast version control system. It is free and open source, supporting distributed development, branching and merging, and other modern source code version control tools.

Xcode comes with a variety of project templates for iOS and Mac OS. These are built in and are separate from the examples you can download from developer.apple.com. Whereas the examples downloadable from developer.apple.com are fully implemented projects you can use as models, the built-in templates are starting points. Many of them work without any further effort on your part, but what they do is provide a starting place for you to build on. For example, the Cocoa Application template for OS X puts up an empty window and a menu bar with basic commands.