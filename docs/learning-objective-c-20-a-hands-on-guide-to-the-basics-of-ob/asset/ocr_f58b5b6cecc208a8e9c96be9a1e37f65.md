# Third-Party Frameworks

Some companies and individual developers offer Objective-C or C frameworks for doing specialized tasks. These frameworks may be either commercially licensed or one of the various degrees of “free.” You can use these frameworks the same way that you use any of the Apple-supplied frameworks—you link against a third-party framework by adding it to the Frameworks folder in the project window of your Xcode project.

There’s only one complication. If you link an application against a framework, a copy of that framework must be available at run time on any system on which that application runs. This isn’t a problem with the Apple-supplied frameworks. Those frameworks are guaranteed to be installed on any functional Mac OS X system. But that isn’t the case for third-party frameworks.

If the OS can’t find a copy of a framework that is used by an application, the application will crash at startup:

```
Dyld Error Message:
Library not loaded:
@executable_path/.../Frameworks/VitalStuff.framework/Versions/A/VitalStuff
Referenced from: /Applications/KillerApp.app/Contents/MacOS/KillerApp
Reason: image not found
```

To prevent a crash, you must add a copy phase to the application’s Xcode project to copy any third-party frameworks into the Frameworks directory of the application’s bundle.

> Note
> If you are creating multiple applications that use the same framework, your application’s install procedure should copy the framework to /Library/Frameworks, so that it can be shared.

It is possible to create your own frameworks. You might do this if you develop a set of classes that you are going to use in more than one application. You would design, code, and test the classes, and then build them into a framework using Xcode. After you have built your framework, you can use it like any other third-party framework—add the new framework to your application’s Xcode project and make sure that the framework is copied to the application’s bundle.

# Under the Hood

Technically, frameworks are versioned bundles. The directory structure of a versioned bundle is set up so that different versions of the content can co-exist. This allows the maintainer of the framework to add to the framework, but still have the original version of the framework available for use by older code. Here is the structure of a typical framework directory: