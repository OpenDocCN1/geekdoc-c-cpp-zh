# The Settings Application

The Settings application lets the user enter and change preferences for any applications that have a settings bundle. A settings bundle is a group of files built into an application bundle that tells the Settings application what preferences the application wishes to collect from the user.

Figure 8-2 shows the Settings application open, where users can set preferences for their iPhone or for specific applications.

The Settings application acts as a common user interface for the iPhone’s User Defaults mechanism. User Defaults is the part of Application Preferences that stores and retrieves preferences and is implemented by the NSUserDefaults class. Your applications use NSUserDefaults to read and store preference data using a key value, just as you would access keyed data from an NSDictionary. The difference is that NSUserDefaults data is persisted to the file system rather than stored in an object instance in memory.

If you use a settings bundle with your app, you get a UI for free from the Settings application. You create a property list defining your application’s available settings, and the Settings application creates the interface for you.

There are limits to what you can do with the Settings application, however. Any preference that the user might need to change while your application is running should not be limited to the Settings application. If you have built an immersive application, you generally want to provide a preference view from within your application so that the user doesn’t have to quit in order to make a change. This is especially true in games; however, there are times that even utility and productivity applications might have preferences that a user should be able to change without leaving the application. Later in the chapter you learn how to collect preferences from the user right in your application and store those in iPhone’s User Defaults.

![](bbox=[0.625, 0.202, 0.88, 0.515])

FIGURE 8-2 Settings change because your user defaults are updated.

# Adding Your App to the Settings Application

The first thing that you want to do is implement a settings bundle so that when the user launches the Settings application, he or she finds an entry for your application. Once inside the Settings application, if a user selects your application, he or she then drills down into a view that shows the preferences that are relevant only to your app. The Settings application can use lots of UI elements from the iPhone to gather input from your users.

# Working with the Settings Bundle

The Settings application bases the display of preferences for a given application on the contents of the settings bundle inside that application. Each settings bundle must have a property list, called Root.plist, which defines the root-level preferences view. This property list must follow a very precise format. When the Settings application finds a settings bundle with an appropriate Root.plist file, the Settings application builds a settings view for your application based on the contents of the