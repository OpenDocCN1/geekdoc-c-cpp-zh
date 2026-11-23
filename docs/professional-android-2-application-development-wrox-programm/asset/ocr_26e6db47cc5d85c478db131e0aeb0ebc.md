You can download the latest version of the SDK for your development platform from the Android development homepage at http://developer.android.com/sdk/index.html

> Unless otherwise noted, the version of the Android SDK used for writing this book was version 2.1 r1.

The SDK is presented as a ZIP file containing only the latest version of the Android developer tools. Install it by unzipping the SDK into a new folder. (Take note of this location, as you’ll need it later.)

Before you can begin development you need to add at least one SDK Platform; do this on Windows by running the “SDK Setup.exe” executable, or on MacOS or Linux by running the “android” executable in the tools subfolder. In the screen that appears, select the “Available Packages” option on the left panel, and then select the SDK Platform versions you wish to install in the “Sources, Packages, and Archives” panel on the right. The selected platform will then be downloaded to your SDK installation folder and will contain the API libraries, documentation, and several sample applications.

The examples and step-by-step instructions provided are targeted at developers using Eclipse with the Android Developer Tool (ADT) plug-in. Neither is required, though — you can use any text editor or Java IDE you’re comfortable with and use the developer tools in the SDK to compile, test, and debug the code snippets and sample applications.

If you’re planning to use them, the next sections explain how to set up Eclipse and the ADT plug-in as your Android development environment. Later in the chapter we’ll also take a closer look at the developer tools that come with the SDK, so if you’d prefer to develop without using Eclipse or the ADT plug-in you’ll particularly want to check that out.

> The examples included in the SDK are well documented and are an excellent source for full, working examples of applications written for Android. Once you’ve finished setting up your development environment it’s worth going through them.

# Developing with Eclipse

Using Eclipse with the ADT plug-in for your Android development offers some significant advantages.

Eclipse is an open-source IDE (integrated development environment) particularly popular for Java development. It’s available for download for each of the development platforms supported by Android (Windows, MacOS, and Linux) from the Eclipse foundation homepage: www.eclipse.org/downloads/

There are many variations available; the following is the recommended configuration for Android:

+   * Eclipse 3.4 or 3.5 (Galileo)
+       * Eclipse JDT plug-in
+       * WST

WST and the JDT plug-in are included in most Eclipse IDE packages.