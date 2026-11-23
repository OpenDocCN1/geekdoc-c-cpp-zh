
## Downloading and Configuring the Eclipse ADT Plug-in

After you have installed the Android SDK you need the ADT plug-in. What this does is add the features necessary to create Android Projects (and Android Test Projects), because they are not bundled with the base Eclipse install. Additionally, the plug-in adds debugging tools to Eclipse to help during the Android development process. Figure 6-4 shows the interface for installing the ADT plug-in. You will also use this interface when upgrading ADT. The tooling generally gets a revision when a new version of the Android OS is released.

![](img/a2ee65fa12dec630c30eee1873b57f84_184_0.png)

FIGURE 6-4: Installing the ADT plug-in

Use the Update Manager feature of your Eclipse installation to install the latest revision of ADT on your development computer. Follow these steps:

- 1. Start Eclipse and select Help > Install New Software.
- 2. Click Add in the top-right corner.
- 3. In the Add Repository dialog box that appears, enter ADT plug-in for the name and the following URL for the location: https://dl-ssl.google.com/android/eclipse/.
- 4. Click OK. If you have trouble acquiring the plug-in, try using “http” in the Location URL instead of “https” (“https” is preferred for security reasons).
- 5. In the Available Software dialog box, select the checkbox next to Developer Tools and click Next.
- 6. The next window shows a list of the tools to be downloaded. Click Next.
- 7. Read and accept the license agreements and then click Finish. If you get a security warning saying that the authenticity or validity of the software can't be established, click OK.
- 8. When the installation completes, restart Eclipse.

Once you have downloaded the ADT plug-in you need to set it up to talk to the Android SDK that you downloaded earlier. This allows Eclipse to build, run, and debug Android applications without needing to open a terminal or command shell. Figure 6-5 shows where you need to add the link to the Android SDK in the Eclipse preferences.

After you've successfully downloaded the ADT, the next step is to modify your ADT preferences in Eclipse to point to the Android SDK directory (see Figure 6-5):

- 1. Select Window ➤ Preferences to open the Preferences panel. In Mac OS X, click Eclipse ➤ Preferences.
- 2. Select Android from the left panel.
- 3. You may see a dialog box asking whether you want to send usage statistics to Google. If so, make your choice and click Proceed. You cannot continue with this procedure until you click Proceed.
- 4. For the SDK Location in the main panel, click Browse and locate your downloaded SDK directory.
- 5. Click Apply and then click OK.

![](img/a2ee65fa12dec630c30eee1873b57f84_185_0.png)

FIGURE 6-5: ADT configuration screen

## Installing Additional SDK Components

The last step in preparing your development environment for Android is to download additional Android OS packages. This enables you to build applications that target that OS, and also gives you the tools you need to emulate a device running that OS on which to test all of your applications, whether or not they have been targeted to that OS version. Figure 6-6 shows just how many options you have when looking to target Android OS versions.

![](img/a2ee65fa12dec630c30eee1873b57f84_186_0.png)

FIGURE 6-6: Working with the SDK Manager

Correctly configuring and using this tool will ensure that you have all the latest SDKs and utilities afforded to you. Note that you will not necessarily need all of the versions of the SDKs listed in Figure 6-6; this was merely to illustrate the full breadth of your options.

Loading the Android SDK Manager in Eclipse takes only a few steps:

- 1. Open Eclipse.
- 2. Select Window ➤ Android SDK and AVD Manager.
- 3. Select Available Packages in the left panel. This reveals all of the components that are currently available for download from the SDK repository.
- 4. Select the component(s) you'd like to install and click Install Selected.
- 5. Verify and accept the components you want (ensure each one is selected with a green checkmark) and click Install. The components will now be installed into your existing Android SDK directories.

> I recommend that you download and install an Android 2.2.x, Android 2.3.x, and Android 3.x version. This will give you the latest two handset-specific versions of Android, and the current tablet version of Android. As Android 4.0 is so new, you may choose to get it, but understand that you may need to purchase a newer device to test apps targeted to that version.

## Development

The following sections discuss the application layout and Android app development.

## Creating a New Project

First things first — you want to create a new Android project. The line highlighted in Figure 6-7 is the type of project you want.

![](img/a2ee65fa12dec630c30eee1873b57f84_187_0.png)

FIGURE 6-7 Creating a new Android project

First you need to name your application and add it to a workspace. Think of a workspace as the folder in which your application resides. Figure 6-8 illustrates what the New Android Project screen looks like.

After you have named your application you will need to give it a package name, set the minimum SDK required to run your application, and name the initial Activity that will run when your application runs. If you want to add a test project to your workspace, you can do so at this time. Figure 6-9 shows a completed Application Info step in the new project wizard.

An important note at this point: Make sure that your package name is unique. The standard format for package names is com.companyName.applicationName. This must be unique because that is how it is known on the Android device and in the Android Market. When you make updates you can make them only within your package name. If you change your package name there will be no upgrade path between versions.

The minimum SDK required is generally set when you are leveraging a permission or piece of functionality that did not exist when the core Android version was released, or if you want to target a specific type of device (tablet versus handset). The major jumps are between 1.6 and 2.1, 2.3 and 3.x, and 3.x and 4.x. Figure 6-10 shows you all of the SDKs that you have installed that you can target when creating your application. Please note that the reason this screen is full of SDKs is because I took the time to download them all for demonstration purposes.

![](img/a2ee65fa12dec630c30eee1873b57f84_188_0.png)

FIGURE 6-8: Naming your project

![](img/a2ee65fa12dec630c30eee1873b57f84_188_1.png)

FIGURE 6-9: Configuring application information

![](img/a2ee65fa12dec630c30eee1873b57f84_189_0.png)

FIGURE 6-10: Choosing the SDK version for your app

This text is also very important when building your application. The minimum SDK version you set specifies the lowest possible version of the SDK in which your application will run, and it is the primary version in which your application will run. Android 1.5 is the lowest version of the SDK still supported, and Android 4.0.3 (at the time of this writing) is the highest.

> Figure 6-10 shows a Google version of the SDK alongside all of the versions I have installed on my machine. The Google APIs add additional functionality to each API Level. Please use your best judgment when deciding whether to use the Google APIs, and research if you need the functionality they provide.

## Project Structure

The major sections to note in Figure 6-11 are the `src` and `res` folders and the `AndroidManifest.xml` file. It shows the project layout for the application that I have been building in the previous steps.

All of your code lives within your src folder, under your Package Namespace. The res folder holds layouts and resources for different hardware specs. HDPI, LDPI, and MDPI are the resolutions for which you can create images. The layout subfolder holds all of your XML layouts. These are how your application gets rendered. The code will be how to populate these layouts. All of your XML layouts are stored in the layout subfolder of res, and your code will be linked under the namespace in your src folder of the project view.

![](img/a2ee65fa12dec630c30eee1873b57f84_190_0.png)

FIGURE 6-11: Basic project structure

The Android Manifest is the heart of your application. It holds the entire configuration of your app (Figure 6-12) — the permissions you request (Figure 6-14), the application attributes (Figure 6-13), and links to instrumentation to be attached to your app. You can edit this in Eclipse’s Manifest Editor or in XML (Figure 6-15) because that is how it is saved.

![](img/a2ee65fa12dec630c30eee1873b57f84_190_1.png)

FIGURE 6-12: Main Manifest Editor
