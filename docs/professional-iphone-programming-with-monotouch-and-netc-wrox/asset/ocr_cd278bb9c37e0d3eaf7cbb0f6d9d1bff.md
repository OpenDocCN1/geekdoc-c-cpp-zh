# # Changing the Signing Options for the Configuration

In the Project Options dialog, select the iPhone Bundle Signing panel, and using the drop-downs at the top of the panel, select the configuration for which you wish to edit signing settings. This should be the configuration you created in your previous step, in this case _Distribution_.

Pick an identity for signing your application. This should be the Distribution identity that you obtained from Apple’s iPhone Developer portal when you created your distribution certificate. Choose Distribution (Automatic) if you want MonoDevelop to select the correct identity automatically.

Pick the distribution provisioning profile that you have created for your application that you obtained from Apple’s iPhone Developer portal. MonoDevelop only lists the provisioning profiles that are associated with the identity you have selected.

# # Reviewing Bundle Settings

Before you actually build the app you need to review the bundle settings to ensure that they are correct for this app. To do this, select the iPhone Application pane. While you are here, ensure that you have set a display name and version number, and that the bundle identifier matches the bundle identifier that is part of the provisioning profile. You also need to specify your 57x57 app icon on this screen.

# # Building the Project

After completing the preceding steps you can now proceed to making your distribution build. Before starting the build process in MonoDevelop, switch your active build configuration to the new profile you set up earlier (_Distribution_).

Then build the project. You can then find the build bundle by going to the project folder /bin. All that you need to submit to Apple is the app compressed in a .zip file.

> > Once again, the app could be somewhere other than the /bin folder: It will be wherever you decided to put it, shown on the Output pane in the project options.

# # Presubmission Checklist

The following checklist covers the basic steps you need to address prior to submitting your app.

+   1. Complete all Ad-Hoc testing.
+   2. In an Xcode app, this is where you need to make sure that you update the `Info.plist` file in your app. Luckily MonoDevelop handles all of this for you, with the information that you fill out in the Application Bundle and Application Signing Panes.
+   3. Set the bundle identifier (if you haven't already) to YourAppName. The identifier should not contain spaces or special characters — alphanumeric characters and dashes are okay.