running on a Mac. Of course, you can develop the same Cordova apps directly on a Mac.

**Note**
For more details on the Cordova build process inside Visual Studio, see “How the Cordova Build Process Works in Visual Studio” on msdn.microsoft.com.

# Selecting Your Target Run Environment

There are a large number of options in Visual Studio for deploying your device for debugging and verification. These many options mimic the variety of devices, sizes, versions, and types available on the market. You will want to run and debug your application on each platform you intend to support, the version of the operating system (OS) you intend to support, and the device type (phone, tablet, PC).

Figure 25.6 illustrates the run options for Cordova applications in Visual Studio. The Debug menu should be familiar; this is where you select what type of compilation you want to execute. Debug is used for debugging because it allows you to step through your code. Release allows you to run your code in a full release mode. Distribution creates the packages required to distribute your application to an app store.

![](bbox=[0.11, 0.46, 0.88, 0.8])

FIGURE 25.6 Use the debug options to select a compilation, target platform, and target device/simulator when running your application in debug mode.

Notice the second menu option in Figure 25.6. This is where you pick your target platform. The options are Android, iOS, and the many configurations of Windows. The Windows options are there to support both Phone 8 and Phone 8.1 (universal apps) as well as Windows 10 universal apps. The other