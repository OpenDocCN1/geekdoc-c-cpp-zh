# XCode

XCode comes for free as part of Mac OS X, but by default, XCode is not actually installed. You can either find XCode on your Mac OS X DVD, or you can download the latest version. The download that includes documentation is very large, so you should try to find Xcode on your Mac OS X CD if you have a slow network connection. Note that even the basic compilers, such as gcc and g++, which you normally have installed by default on a Linux environment, are not installed by default on Mac OS X; to get them, you must download the Xcode Developer Tools.

Note: As of this writing, there are now two versions of Xcode that you may be interested in: Xcode 3 and the newer Xcode 4. Xcode 3 is free to download, whereas Xcode 4 costs a small amount of money ($4.99). I’ve included setup instructions for both Xcode 3 and Xcode 4.

# Installing Xcode 3

To download Xcode 3:

+   - Register as an Apple developer at http://developer.apple.com/programs/register/
+   - Registering as an Apple developer is free. The Apple website may make it seem like you have to pay, but the link above should take you directly to the free signup page. You will have to fill out some basic personal information as part of signing up.
+   - Go to http://developer.apple.com/technologies/xcode.html and select “Log in” in the section that says “Download Xcode 4 for Free”. You’ll be prompted to log in to your Apple account, at which point you will receive a message indicating that you aren’t eligible for the free version. That’s OK, you can see get Xcode 3 by clicking on “Mac Dev Center”.
+   - At this time, you will have only one option for the download, Xcode 3.2.6 and iOS SDK 4.3, which combined take up 4.1GB.

XCode 3 comes as a standard disk image file that you can open. Open this disk image, and run the file Xcode.mpkg.

The installation process will ask you to agree to a licensing agreement, and then present you with a list of components to install. The default components should be fine. Go ahead and accept all the defaults and run the rest of the installer.

# Running Xcode

Once you’ve run the installer, you can find Xcode in Developer | Applications | Xcode. Go ahead and run the Xcode application. Xcode comes with extensive documentation, and you may wish to take some time and go through the “Getting Started with Xcode” tutorial. However, the rest of this section will not assume that you have read any other documentation.

# Creating your first C++ program in Xcode

So let’s get started—from the main Xcode window that comes up when you start Xcode, choose “Create a new Xcode project”. (You can also go to “File | New Project...” or press Shift-#-N).