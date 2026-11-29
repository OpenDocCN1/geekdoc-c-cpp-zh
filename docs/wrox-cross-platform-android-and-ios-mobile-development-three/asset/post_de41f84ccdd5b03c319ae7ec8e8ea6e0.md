
Figure 7-18 shows the `Geocoder` at work. It should successfully locate any search string that you would otherwise type into Google Maps.

## SUMMARY

In this chapter you have learned about the two different frameworks that provide location-based services and mapping functionality to iPhone OS devices: `CoreLocation` and `MapKit`.

You have built samples to:

- Determine the current location of a device, the heading it is facing, and the nearest address to that location.
- Track movement with different levels of accuracy.
- Display a map and change the imagery from road to hybrid or satellite photography.
- Add pin markers to the map.
- Customize the pin markers to display informational text, images, and buttons and add functionality to those buttons.
- Use standard .NET Framework classes to build a simple geocoder using a Google web service and `MKMapKit`.

In the process you learned about some of the unique issues around MonoTouch's implementation of `MapKit` (such as the addition of .NET events to the `MKMapKit` class) and also the strategies for dealing with varying accuracy of location data in your applications.

![](img/8f0825854326e68f873b72966000c7ec_201_0.png)

FIGURE 7-18

## Application Settings

### WHAT'S IN THIS CHAPTER?

- Exploring the Info.plist
- Peeking in the settings bundle
- Reading and updating your settings

This chapter focuses on application settings, and looks at two aspects of settings for your MonoTouch app: the `Info.plist` and your settings bundle.

- The `Info.plist` contains some basic information about your app and how it should look and behave.
- Your settings bundle is where you would keep data that you need to persist from session to session.

This chapter looks at what settings you might want to set in your `Info.plist` and why, and then looks at what code it takes to read and use the settings that you save in the settings bundle.

This chapter also takes you through the building of the settings that you might have in a social media-type application. Going through each step, you will examine the `Root.plist` inside the Property List Editor and see the settings dialog that will result from it.

### EXPLORING THE INFO.PLIST

`Info.plist` is short for information property list, and it is a structured text file that contains essential configuration information for your app. The file itself is encoded using the Unicode UTF-8 encoding and the contents are structured using XML. The root XML node is called “<plist>” and inside that you have the dictionary node “<dict>,” whose contents are a set of keys and values describing different aspects of your app bundle. The iPhone OS uses these keys and values to obtain information about your application and how it is configured and how it will initially display your user interface by determining what XIB is loaded. The `Info.plist` name is case sensitive and must have an initial capital letter I. In iPhone applications, this file resides in the top level of the bundle directory.

The contents of a typical Info.plist file convey the following information to the system:

- The user-visible name to display for the app
- A unique identifier string (typically in the form com.yourcompany.appname) that can be used to locate the bundle at runtime
- Version information
- Information about how the application presents content initially

In most cases you won’t really need to edit this file or manipulate the values. MonoDevelop handles these tasks in the iPhone Application Settings options dialog, shown in Figure 8-1, which can be found by right-clicking on your iPhone project and selecting Options and then iPhone Application Settings.

![](img/8f0825854326e68f873b72966000c7ec_203_0.png)

The following sections look at some of the values that you might need to edit and what they do.

### UIStatusBarHidden

This is a Boolean value that, when set to true, launches the application with the status bar hidden. Another way to do this is under the FinishedLaunching event in the application delegate. In this method, you can add the line:

```
// Hide the StatusBar
UIApplication.SharedApplication.StatusBarHidden = true;
```

This hides the status bar, but only after the application has, well, finished launching. So your splash screen will come with a status bar for the majority of its appearance. However, if you use the `Info.plist` setting, your status bar will always be hidden.

### UIInterfaceOrientation

This is a key with a string value. The available options are the orientation options for the iPhone. This is the key you need to set if you want the application to launch in landscape mode. The default value here is standard portrait.

If you want to launch the application in landscape mode, use `UIInterfaceOrientationLandscapeLeft` or `UIInterfaceOrientationLandscapeRight`.

You can also launch upside down using `UIInterfaceOrientationPortraitUpsideDown`.

These values are the available orientations for the phone throughout the application.

### UIRequiresPersistentWiFi

This is a Boolean key that, when set to `true`, will operate a Wi-Fi connection when the application launches. Use this if your application doesn’t work without Wi-Fi. This is especially helpful with displaying an error to users when no Wi-Fi is available.

> Apple wants you to notify your users if Wi-Fi isn’t available (in other words, they’ll reject your app if you’re don’t), and because this key opens the connection on launch, it takes care of user notification for you.

If this value is set to `false`, which is the default, the OS closes any active connection after 30 minutes.

### UIPrerenderedIcon

When you put your 57×57 icon in the application, you’ll notice that when it gets to the springboard, it has an added shine effect and looks glossy. Well, sometimes you don’t want that. If you want your icon to show up how you designed it, without the shine and gloss, set this Boolean key to `true`, and it turns off the render effect.

### PEEKING IN THE SETTINGS BUNDLE

Users are used to all the programs and web sites they have providing them with a preferences window where they can set application-specific options. The iPhone OS provides users with a dedicated application called Settings that allows users to control preferences for their iPhone and the individual apps installed on it. This section shows you how to add settings for your application to the Settings application and shows you how to access those settings from within your application.

### The Settings Application

The Settings application lets the user enter and change preferences for any applications that have a settings bundle. A *settings bundle* is a group of files built into an application bundle that tells the Settings application what preferences the application wishes to collect from the user.

Figure 8-2 shows the Settings application open, where users can set preferences for their iPhone or for specific applications.

The Settings application acts as a common user interface for the iPhone’s User Defaults mechanism. User Defaults is the part of Application Preferences that stores and retrieves preferences and is implemented by the `NSUserDefaults` class. Your applications use `NSUserDefaults` to read and store preference data using a key value, just as you would access keyed data from an `NSDictionary`. The difference is that `NSUserDefaults` data is persisted to the file system rather than stored in an object instance in memory.

If you use a settings bundle with your app, you get a UI for free from the Settings application. You create a property list defining your application’s available settings, and the Settings application creates the interface for you.

![](img/8f0825854326e68f873b72966000c7ec_205_0.png)

FIGURE 8-2

There are limits to what you can do with the Settings application, however. Any preference that the user might need to change while your application is running should not be limited to the Settings application would be forced to quit your application to change those values. If you have built an immersive application, you generally want to provide a preferences view from within your application so that the user doesn’t have to quit in order to make a change. This is especially true in games; however, there are times that even utility and productivity applications might have preferences that a user should be able to change without leaving the application. Later in the chapter you learn to how to collect preferences from the user right in your application and store those in iPhone’s User Defaults.

### Adding Your App to the Settings Application

The first thing that you want to do is implement a settings bundle so that when the user launches the Settings application, he or she finds an entry for your application. Once inside the Settings application, if a user selects your application, he or she then drills down into a view that shows the preferences that are relevant only to your app. The Settings application can use lots of UI elements from the iPhone to gather input from your users.

### Working with the Settings Bundle

The Settings application bases the display of preferences for a given application on the contents of the settings bundle inside that application. Each settings bundle must have a property list, called `Root.plist`, which defines the root-level preferences view. This property list must follow a very precise format. When the Settings application finds a settings bundle with an appropriate `Root.plist` file, the Settings application builds a settings view for your application based on the contents of the
