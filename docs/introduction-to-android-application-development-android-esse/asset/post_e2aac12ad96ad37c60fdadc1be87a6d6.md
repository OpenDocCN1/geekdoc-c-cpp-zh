

| Directory Qualifier | Example Values | Description |
|---|---|---|
| Touchscreen type | notouch finger | Resources for devices without touchscreens should use the notouch option. |
| | | Resources for devices with finger-style (capacitive) touchscreens should use the finger option. |
| Keyboard type and availability | keysexposed keyshidden keysoft | Use the keysexposed option for resources when a keyboard is available (hardware or soft keyboard). |
| | | Use the keyshidden option for resources when no hardware or software keyboard is available. |
| | | Use the keysoft option for resources when the soft keyboard is available. |
| Text input method | nokeys qwerty 12key | Use the nokeys option for resources when the device has no hardware keys for text input. |
| | | Use the qwerty option for resources when the device has a QWERTY hardware keyboard for text input. |
| | | Use the 12key option for resources when the device has a 12-key numeric keypad for text input. |
| Navigation key availability | navexposed navhidden | Use navexposed for resources when the navigational hardware buttons are available to the user. |
| | | Use navhidden for resources when the navigational hardware buttons are not available to the user (such as when the phone case is slid shut). |
| Navigation method | nonav dpad trackball wheel | Use nonav if the device has no navigation buttons other than a touchscreen. |
| | | Use dpad for resources where the primary navigation method is a directional pad. |
| | | Use trackball for resources where the primary navigation method is a trackball. |
| | | Use wheel for resources where the primary navigation method is a directional wheel. |
| Android platform | v3 (Android 1.5) | Load resources based on the Android platform version, as specified by the API level. This qualifier will load resources for the specified API level or higher. Note: There are some known issues with this qualifier. See the Android documentation for details. |
| | v4 (Android 1.6) | |
| | v7 (Android 2.1.X) | |
| | v8 (Android 2.2.X) | |
| | v9 (Android 2.3.2-2.3) | |
| | v10 (Android 2.3.3-2.3.4) | |
| | v12 (Android 3.1.X) | |
| | v13 (Android 3.2.X) | |
| | v14 (Android 4.0.X) | |
| | v15 (Android 4.0.3) | |
| | v16 (Android 4.1.2) | |
| | v17 (Android 4.2.2) | |
| | v18 (Android 4.3) | |
| | v19 (Android 4.4) | |
| | v20 (Android 4.4W.2) | |
| | v21 (Android 5.0) | |
| | v22 (Android 5.1) | |
| | v22 (MNC preview) | |
| | v23 (Android 6.0) | |

The first bad example does not work because you can have only one qualifier of a given type, and this one violates that rule by including both -v5 and -v8b. The second bad example violates the rule that qualifiers (with the exception of the region) are always lowercase. The third bad example includes a custom attribute defined by the developer, but these are not currently supported. The last bad example violates the order in which the qualifiers must be placed: language first, then region, and so on.

## Providing Resources for Different Orientations

Let's look at a very simple application that uses alternative resources to customize screen content for different orientations. The SimpleAltResources application (see the sample code for this chapter found on the book's website, http://introandroid.blogspot.com, for a complete implementation) has very little custom code to speak of (check the Activity class if you don't believe us); there were two lines of code written for adding the Android Design Support library Toolbar as the ActionBar, and rather than SimpleAltResourcesActivity extending Activity, we extend AppCompatActivity. Here are the two lines of code we added to the onCreate() method:

```
toolbar = (Toolbar) findViewById(R.id.toolbar);
setSupportActionBar(toolbar);
```

The interesting functionality depends on the resource folder qualifiers. These resources are as follows:

- The default resources for this application include the application icon in the res/mipmap/ directory; a picture graphic stored in the res/drawable/ directory; the layout file stored in the res/layout/ directory; and the color, dimension string, and style resources stored in the res/values/ directory. These resources are loaded whenever a more specific resource is not available to load. They are the fallbacks.

- There is a portrait-mode alternative picture graphic stored in the res/drawable-port/ directory. There are also portrait-mode-specific string and color resources stored in the res/values-port/ directory. If the device is in portrait orientation, these resources—the portrait picture graphic, the strings, and the colors—are loaded and used by the default layout.

- There is a landscape-mode alternative picture graphic stored in the res/drawable-land/ directory. There are landscape-mode-specific string and color (basically reversed background and foreground colors) resources stored in the res/values-land/ directory as well. If the device is in landscape orientation, these resources—the landscape picture graphic, the strings, and the colors—are loaded and used by the default layout.

Figure 13.4 (left) shows the Android project view of Android Studio, with the res/ directory fully expanded, revealing the different symbolic resource file names and subdirectories for different configurations. Note that these directories are only symbolic representations of their names, not their actual file system location. The Android project view shows how easy it is to determine what configuration a particular resource is for by displaying the appropriate resource qualifiers to the right of the filename in parentheses, even though these are only symbolic representations of the project hierarchy. For example, we see three pic.jpg files—the first has no qualifier, so that is the default pic.jpg resource, the second pic.jpg has the (land) qualifier to the right, and the third pic.jpg has the (port) qualifier to the right. Figure 13.4 (right) shows the traditional Project view of Android Studio, expanded to reveal the res/ directory showing the actual file system names and locations of these directories. Rather than displaying a symbolic (land) file representation, the actual directory name contains the qualifier—for example, values-land and values-port—each of which contains a colors.xml file and strings.xml file (those files not shown by the traditional Project view).

Figure 13.5 illustrates how SimpleAltResources loads different resources based on the portrait orientation of the application at runtime. This figure shows the rendered resources, with a unique blue, white, and black color palette for the status bar, TextView, ToolBar, and navigation bar, and a unique image for the ImageView.

Figure 13.6 illustrates how SimpleAltResources loads different resources based on the landscape orientation of the application at runtime. This figure shows the rendered resources, with a unique red and black color palette for the status bar, ToolBar, TextView, and navigation bar, and a unique image for the ImageView.

![](img/931f28a06e14c31e8292242490ebd567_368_0.png)

Figure 13.4 An expanded Android project view of Android Studio reveals the alternative resource files within the res/ subdirectories by their symbolic name and project hierarchy location (left), and shows the traditional Project view that displays the res/ subdirectories with their actual file system name and location (right).

## Using Alternative Resources Programmatically

Currently, there is no easy way to request resources of a specific configuration programmatically. For example, the developer cannot programmatically request the French or English version of the string resource. Instead, the Android system determines the resource at runtime, and developers refer only to the general resource variable name.

![](img/931f28a06e14c31e8292242490ebd567_369_0.png)

Figure 13.5 Using alternative resources for portrait orientation in the SimpleAltResources application.

## Organizing Application Resources Efficiently

It's easy to go too far with alternative resources. You could provide custom graphics for every different permutation of device screen, language, or input method. However, each time you include an application resource in your project, the size of your application package grows.

There are also performance issues with swapping out resources too frequently—usually when runtime configuration transitions occur. Each time a runtime event such as an orientation or keyboard state change occurs, the Android operating system restarts the underlying activity and reloads the resources. If your application is loading a lot of resources and content, these changes come at a cost to application performance and responsiveness.

Choose your resource organization scheme carefully. Generally, you should make the most commonly used resources your defaults and then carefully overlay alternative resources only when necessary. For example, if you are writing an application that routinely shows videos or displays a game screen, you might want to make landscape-mode resources your defaults and provide alternative portrait-mode resources because they are not as likely to be used.

