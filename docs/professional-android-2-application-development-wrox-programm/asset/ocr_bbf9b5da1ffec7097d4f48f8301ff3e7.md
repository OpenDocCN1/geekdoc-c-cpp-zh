Exact dimensions will vary depending on hardware, but in general the supported screen sizes match resolutions as follows:

+   > smallScreens Screens with a resolution smaller than traditional HVGA — typically QVGA screens.
+   > normalScreens Used to specify typical mobile phone screens of at least HVGA, including WVGA and WQVGA.
+   > largeScreens Screens larger than normal. In this instance a large screen is considered to be significantly larger than a mobile phone display.
+   > anyDensity Set to true if your application can be scaled to accommodate any screen resolution.

As of SDK 1.6 (API level 4), the default value for each attribute is true. Use this node to specify screen sizes you do not support.

```
<supports-screens
    android:smallScreens="[false|true]"
    android:normalScreens="[true|false]"
    android:largeScreens="[true|false]"
    android:anyDensity="[false|true]" />
```

> Where possible you should optimize your application for different screen resolutions and densities using the resources folder, as shown later in this chapter. If you specify a supports-screen node that excludes certain screen sizes, your application will not be available to be installed on devices with unsupported screens.

+   > application A manifest can contain only one application node. It uses attributes to specify the metadata for your application (including its title, icon, and theme). During development you should include a debuggable attribute set to true to enable debugging — though you may wish to disable this on your release builds.

The <application> node also acts as a container that includes the Activity, Service, Content Provider, and Broadcast Receiver tags used to specify the application components. You can also define your own implementation of the Application class. Later in this chapter you'll learn how to create and use your own Application class extension to manage application state.

```
<application
    android:icon="@drawable/icon"
    android:theme="@style/my_theme"
    android:name="MyApplication"
    android:debuggable="true" >
    ... application nodes ... ]
</application]
```

+   > activity An <activity> tag is required for every Activity displayed by your application. Using the android:name attribute to specify the Activity class name.