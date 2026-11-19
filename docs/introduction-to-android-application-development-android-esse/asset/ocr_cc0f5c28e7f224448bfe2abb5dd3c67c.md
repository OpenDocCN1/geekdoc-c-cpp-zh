For more information about applications and how they can enforce their own permissions, check out the <permission> manifest tag SDK documentation at http://d.android.com/guide/topics/manifest/permission-element.html.

# Exploring Other Manifest File Settings

We have now covered the basics of the Android manifest file, but many other settings are configurable within the Android manifest file using different tag blocks, not to mention attributes within each tag that we have already discussed.

Some other features you can configure within the Android manifest file include

+   - Setting application-wide themes within the <application> tag attributes
+   - Configuring unit-testing features using the <instrumentation> tag
+   - Aliasing activities using the <activity-alias> tag
+   - Creating broadcast receivers using the <receiver> tag
+   - Creating content providers using the <provider> tag, along with managing content-provider permissions using the <grant-uri-permission> and <path-permission> tags
+   - Including other data within your activity, service, or receiver-component registrations with the <meta-data> tag

For more detailed descriptions of each tag and attribute available in the Android SDK (and there are many), please review the Android SDK Reference on the Android manifest file at http://d.android.com/guide/topics/manifest/manifest-intro.html.

# Summary

Each Android application has a specially formatted XML configuration file called AndroidManifest.xml. This file describes the application’s identity in great detail. Some information that you must define within the Android manifest file includes the application’s package and name information, what application components it contains, which device configurations it requires, and what permissions it needs to run. The Android manifest file is used by the Android operating system to install, upgrade, and run the application package. Some details of the Android manifest file are also used by third parties, including the Google Play publication channel. In addition, the new Android Marshmallow permission model allows users to grant access to permissions at runtime and revoke access to particular permissions.

# Quiz Questions

+   1. What is the manifest XML tag for specifying the input methods your application supports?
+   2. What is the manifest XML tag for specifying the required device features for your application?