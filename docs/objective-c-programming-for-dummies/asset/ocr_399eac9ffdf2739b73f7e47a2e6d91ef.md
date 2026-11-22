Your new plist file is placed in a folder on the Desktop of your machine, which means that the path describing the location of your AppData.plist file is different (unless your name is also Karl), so you have to change the path in main.m to reflect your unique configuration.

You change the path every time you change the location or name of a folder your AppData.plist file is in.

When you start programming with either the AppKit (for the Mac) or the UIKit (for the iPhone), you won’t have to specify the path so precisely. You will generally have your plist files in what’s called a *bundle* or in your home directory. An application bundle contains the application executable and any resources used by the application. It includes, for example, the application icon, other images, localized content, and *plist* files. You will also store your files in your home directory — generally of the form */Users/your_account_name_* — or in some other place where you will be able to find them by using Cocoa functionality available in your program — you won’t have to “hard-code” the location as I have here. In the case of a Foundation Command Line Tool, however, you need to specify exactly where the plist file is.

This is a great opportunity to introduce bugs, as you move this code from project to project. So, if something doesn’t seem to be working right, the location of the plist file is one of the first places to check to see whether it’s the cause of the problem.

# Creating a mutable dictionary

Next you create a mutable dictionary and read the file into it, using the initWithContentsOfFile: method (it needs to be mutable because I show you how to modify it in the section “Updating the dictionary,” later in this chapter):

```
NSMutableDictionary *appDictionary = [NSMutableDictionary alloc] initWithContentsOfFile:appDataPath];
```

You specified where the file was located (appDataPath) and then sent a message to the NSMutableDictionary to initialize itself with that file.

NSDictionary, NSMutableDictionary, NSArray, and NSMutableArray all have the methods initWithContentsOfFile: and writeToFile:atomically: that read themselves in from a file and write themselves out to a file, respectively. This is one of the things that makes property list objects so useful.