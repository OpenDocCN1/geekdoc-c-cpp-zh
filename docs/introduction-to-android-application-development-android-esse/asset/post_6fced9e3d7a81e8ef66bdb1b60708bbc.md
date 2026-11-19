
![](img/931f28a06e14c31e8292242490ebd567_78_0.png)

Figure 2.6 Android features on the Android Studio toolbar.

![](img/931f28a06e14c31e8292242490ebd567_78_1.png)

Figure 2.7 The Android Virtual Device Manager.

## Android SDK and AVD Managers

In Figure 2.6, note the left-most icon within the red border that looks like a tiny phone with an Android head in the lower-right corner; this will launch the Android Virtual Device Manager (see Figure 2.7). The second Android toolbar icon within the red border, with the little green Android head at the top and the down arrow, will launch the built-in Android SDK Manager (see Figure 2.8) that also includes a link to launch the stand-alone SDK Manager (see Figure 2.9).

These tools perform two major functions: management of the developer’s AVD configurations and management of Android SDK components installed on the development machine.

Much like desktop computers, different Android devices run different versions of the Android operating system. Developers need to be able to target different Android SDK versions with their applications. Some applications target a specific Android SDK, whereas others try to provide simultaneous support for as many versions as possible.

The Android Virtual Device Manager organizes and provides tools to create and edit AVDs. To manage applications in the Android emulator, you must configure different AVD profiles. Each AVD profile describes what type of device you want the emulator to simulate, including which Android platform to support as well as what the device specifications should be. You can specify different screen sizes and orientations, and you can specify whether the emulator has an SD card and, if so, what its capacity is, among many other device configuration settings.

The Android SDK Manager facilitates Android development across multiple platform versions simultaneously. When a new Android SDK is released, you can use this tool to

![](img/931f28a06e14c31e8292242490ebd567_79_0.png)

![](img/931f28a06e14c31e8292242490ebd567_79_1.png)

Figure 2.8 The built-in Android SDK Manager shows the currently installed Android SDK Platforms (top) and SDK Tools (bottom).

download and update your tools while still maintaining backward compatibility and use older versions of the Android SDK.

## Android Emulator

The Android emulator is one of the most important tools provided with the Android SDK. You will use this tool frequently when designing and developing Android applications. The emulator runs on your computer and behaves much as a mobile device would. You can load Android applications into the emulator, test, and debug them.

The emulator is a generic device and is not tied to any one specific phone configuration. You describe the hardware and software configuration details that the

![](img/931f28a06e14c31e8292242490ebd567_80_0.png)

emulator is to simulate by providing an AVD configuration. Figure 2.10 shows what the emulator might look like with a typical Android 5.1 smartphone-style AVD configuration.

Figure 2.11 shows what the emulator might look like with a typical Android 5.1 tablet-style AVD configuration. Both Figures 2.10 and 2.11 show how the Settings application behaves differently on different devices.

> **Tip**
> 
> You should be aware that the Android emulator is a substitute for a real Android device, but it's an imperfect one. The emulator is a valuable tool for testing, but cannot fully replace testing on actual target devices.

## Exploring the Android Sample Applications

The Android SDK provides many samples and demo applications to help you learn the ropes of Android development. These demo applications are not provided as part of the

![](img/931f28a06e14c31e8292242490ebd567_81_0.png)

Figure 2.10 The Android emulator (Nexus 5 smartphone-style, Android API 22 AVD configuration).

![](img/931f28a06e14c31e8292242490ebd567_81_1.png)

Figure 2.11 The Android emulator (Nexus 9 tablet-style, Android API 22 AVD configuration).

Android SDK by default. Android Studio provides a dialog for importing the sample applications—from GitHub—as a project.

![](img/931f28a06e14c31e8292242490ebd567_82_0.png)

To learn how to import an Android SDK sample application using Android Studio, in Chapter 3, “Creating Your First Application,” read the section titled “Importing the BorderlessButtons Sample into Android Studio.”

Many sample applications are available to demonstrate different aspects of the Android SDK. Some focus on generic application development tasks while others focus on demonstrating specific APIs.

As of API 23, some of the sample code that you should look into further is categorized as follows:

- **Getting started**: includes samples demonstrating common Android components such as the action bar, floating action button, and more
- **Background**: includes samples demonstrating common tasks that should be run in the background
- **Input**: includes samples demonstrating common input methods such as gestures, multitouch, and swipes
- **Media**: includes samples demonstrating media-related features such as the camera, recording, effects, and others
- **Connectivity**: includes samples demonstrating various networking methods such as Bluetooth and HTTP
- **Notification**: includes samples demonstrating various Notification APIs
- **Wearable**: includes many samples demonstrating the various features available to developers for wearable devices

The examples above are just a few of the many categories of applications that are available as samples that demonstrate various features of the Android APIs.

![](img/931f28a06e14c31e8292242490ebd567_82_1.png)

We discuss how to import a sample application in Chapter 3, “Creating Your First Application.” Once Android Studio is installed, to add a sample project from the “Welcome to Android Studio” screen, select Import an Android Code Sample, select the sample application to import, click Next, then click Finish and you should now be in the editor with your sample project ready for editing. Proceed as you normally would, compiling and running the application in the emulator or on a device. You will see these steps performed in detail in the next chapter when you test your development environment and write your first application.

## Summary

In this chapter, you installed, configured, and began to explore the tools you will need to start developing Android applications, including the appropriate JDK, the Android SDK, and Android Studio. You also learned that there are alternative development environments you can choose from, such as IntelliJ IDEA Community or Ultimate Edition. You learned how to configure your Android hardware for debugging. In addition, you explored many of the tools provided with the Android SDK and now understand their basic purposes. Finally, you perused the sample applications provided with the Android SDK. You should now have a reasonable development environment configured to write Android applications. In the next chapter, you’ll be able to take advantage of all this setup and write an Android application.

## Quiz Questions

- 1. What version of the Java JDK is required for Android development?
- 2. What security option must be selected on an Android hardware device for installing your own applications without using an Android marketplace?
- 3. What option must be enabled on your hardware device to debug your applications?
- 4. What is the name of the .jar file that comprises the Android application framework?
- 5. What is the top-level package name for unit-testing support?
- 6. Which optional Android SDK is provided by Google for integrating advertising in your applications?

## Exercises

- 1. Open a local copy of the Android documentation provided with the Android SDK.
- 2. Launch the Android Studio SDK Manager of Android Studio and install at least one other version of Android.
- 3. Name five sample applications provided with the Android SDK.

## References and More Information

- Google’s Android Developers Guide:
- http://d.android.com/guide/components/index.html
- Android SDK download site:
- http://d.android.com/sdk/index.html
- Android SDK License Agreement:
- http://d.android.com/sdk/terms.html
