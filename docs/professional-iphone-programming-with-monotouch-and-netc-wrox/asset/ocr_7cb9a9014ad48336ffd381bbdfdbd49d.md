Pick the Ad-Hoc provisioning profile that you have created for your application that you obtained from Apple's iPhone Developer portal. MonoDevelop only lists the provisioning profiles that are associated with the identity you have selected.

# ## Custom Entitlements.plist

One way that an Ad-Hoc build differs from a build for the App Store is the need for an Entitlements.plist file. Add a new Entitlements.plist file to your project by choosing File ➤ New ➤ File ➤ iPhone ➤ iPhone Entitlements. You will then need to open Entitlements.plist and disable the get-task-allow entitlement. This prevents the debugger from attaching to your application, which is required for Ad-Hoc distribution.

# ## Reviewing Bundle Settings

Before you actually build this app you need to review the bundle settings to ensure that they are correct for this app. To do this:

+   1. Select the iPhone Application pane.
+   2. While you are here you want to ensure that you have set a display name and version number, and that the bundle identifier matches the bundle identifier that is part of the provisioning profile. You also specify your 57x57 app icon on this screen.
+   3. Now you need to switch over to the iPhone Build Signing pane and add the Entitlements.plist file that you created in the previous step to the Custom Entitlements field in the code signing options. Make sure that you do this only for the Ad-Hoc distribution configuration.

# ## Building the Project

After completing the preceding steps you can now proceed to making your Ad-Hoc build. Before starting the build process in MonoDevelop, switch your active build configuration to the new profile you set up earlier (AdHoc).

Then build the project. You can then find the build bundle by going to the project folder /bin (the default location) or where you have pointed the output for your Ad-Hoc configuration. This will be shown in the Output pane of MonoDevelop. You will need to send both the app and the Ad-Hoc provisioning profile that you created to anyone that you want to test this app.

# ## Packaging Your Ad-Hoc Build

You have your Ad-Hoc build ready to go; now you need to actually get it to your testers. Your testers will need both the app and your Ad-Hoc provisioning profile. You have two options: You can make an .ipa of your app, where iTunes will handle the unzipping, or you can make a .zip of your app.

> > If you have testers that are on Windows machines, including an .ipa is the preferred method because iTunes handles the decompression.