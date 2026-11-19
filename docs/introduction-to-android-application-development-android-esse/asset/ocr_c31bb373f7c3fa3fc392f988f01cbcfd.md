# Defining the Manifest

Android projects use a special configuration file called the Android manifest file to determine application settings, such as the application name and version, as well as what permissions the application requires to run and what application components it is composed of. In this chapter, you explore the Android manifest file in detail and learn how applications use it to define and describe application behavior.

# Configuring Android Applications Using the Android Manifest File

The Android application manifest file is a specially constructed XML file that must accompany each Android application. This file contains important information about the application’s identity. Here, you define the application’s name and version information as well as what application components the application relies on, what permissions the application requires to run, and other application configuration information.

The Android manifest file is named AndroidManifest.xml. The easiest way to find this file is by making the 1: Project tab the Active Tool Window of Android Studio and then selecting the Android tab from the drop down list (see Figure 5.1 left), so that the app folder is shown as the root for navigating your project structure. You should see a manifests folder inside the app folder that includes the AndroidManifest.xml file (see Figure 5.1, right).

The information in this file is used by the Android system to

+   - Install and upgrade the application package
+   - Display the application details to users, such as the application name, description, and icon
+   - Specify application system requirements, including which Android SDKs are supported, what device configurations are required (for example, D-pad navigation), and which platform features the application relies on (for example, multitouch capabilities)
+   - Specify what features are required by the application for app store–filtering purposes
+   - Register application activities and when they should be launched