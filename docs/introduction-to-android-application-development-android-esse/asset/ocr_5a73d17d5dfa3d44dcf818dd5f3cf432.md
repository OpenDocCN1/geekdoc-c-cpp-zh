```
(Continued)
applicationId 'com.introtoandroid.simplegradlebuild.free'
versionName '1.0-free'
}
paid {
applicationId 'com.introtoandroid.simplegradlebuild.paid'
versionName '1.0-paid'
}
}
--
```

# ## Configuring Different Build Types

The Build Types tab allows you to add, remove, and configure different build types such as debug and release. Figure E.7 shows the debug build type displaying the available options for configuration.

When editing the Build Types from the Project Structure dialog, you will notice both a debug and release entry, but when editing the build.gradle file directly, you will not see the debug entry listed under the buildTypes section.

![](bbox=[0.24, 0.53, 0.8, 0.88])

Figure E.7 Editing the Build Types of the build.gradle file from the Project Structure dialog.