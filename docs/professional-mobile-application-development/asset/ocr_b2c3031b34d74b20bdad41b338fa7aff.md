![](bbox=[0.095, 0.105, 0.75, 0.375])

# FIGURE 12-13: MonoTouch project types

# iOS Simulator

Build configurations allow developers to create different build settings for different build scenarios. Every newly created MonoTouch app preconfigures four different build configurations, two for deploying to the iOS simulator and two for deploying to a physical device. Figure 12-14 shows the build configurations for a MonoTouch iPhone-only app.

When the iOS simulator is selected as an option in the build configuration, MonoDevelop/MonoTouch will launch the iOS simulator that was installed when the iOS SDK/xCode was installed and push your app to the simulator for you to test.

![](bbox=[0.69, 0.525, 0.89, 0.6])

# FIGURE 12-14: MonoTouch build configurations

# Interface Builder

Interface Builder is the tool included with xCode that enables developers to create user interfaces for iOS applications. Interface Builder provides tools with which a developer can lay out the interface, and also map the controls to the events/functions that will be called. Interface Builder can open storyboard and XIB files. To work with Interface Builder from MonoDevelop, simply click your storyboard or XIB file and Interface Builder will be launched.

This interaction between MonoDevelop and xCode/Interface Builder can be somewhat fragile. Behind the scenes, MonoDevelop generates a temporary Xcode project that contains stubbed-out Objective-C functions that match the C# classes, which allow the classes to be accessed from Interface Builder and synchronized back to MonoDevelop.

# Mono for Android Specifics

When Mono for Android is installed, a set of tools specific to working with the Android platform is installed, and linked within the MonoDevelop IDE. The most notable of these tools are the tools pertaining to the Android emulator. MonoDevelop can deploy your newly created Mono