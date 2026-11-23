+   2. (Optional) You are going to use the class `NSUserDefaults` to handle the communication with your saved preferences, so you need to create a reference to this class:
+   
+   `var prefs = NSUserDefaults.standardUserDefaults();`

+   3. After you have an instance of `NSUserDefaults` you can make some very simple calls to get the value for the key that you want. You will read in the settings that you created in the previous section of the chapter; notice there is a method for each type of variable that you may need: `StringForKey`, `IntForKey`, `BoolForKey`, `FloatForKey`, `DoubleForKey`, `DictionaryForKey`, and `ArrayForKey`. You just need to use the method that corresponds to the variable type that you are expecting:
+   
+   ```
+   string username = prefs.StringForKey("username");
+   string password = prefs.StringForKey("password");
+   string sharingService = prefs.StringForKey("share");
+   string shareEnabled = prefs.StringForKey("share");
+   int refreshRate = prefs.IntForKey("refreshRate");
+   ```

# # Updating Your Settings

You now know how to read your settings, but what if you need to make a change from inside of your app?

+   1. (Optional) Again, you need to make sure that you have a reference to `MonoTouch.Foundation`. This gives you access to the `NSUserDefaults` class that does all of the heavy lifting for you. Just as before, you need to create a reference to this class:
+   
+   `var prefs = NSUserDefaults.StandardUserDefaults;`

+   2. After you have an instance of `NSUserDefaults` you simply use the key for the setting to set the value and call the `Synchronize` method as illustrated here:
+   
+   ```
+   prefs["username"] = new NSString(username.ToString());
+   prefs["password"] = new NSString(password.ToString());
+   prefs["share"] = new NSString(sharingService.ToString());
+   prefs["shareEnabled"] = new NSString(shareEnabled.ToString());
+   prefs["refreshRate"] = prefs.IntForKey("refreshRate");
+   prefs.Synchronize();
+   ```

You can take this knowledge along with the knowledge that you have learned about the screen controls in previous chapters and make an in-app settings view for settings that the user might need to adjust while in the application.

# # SUMMARY

This chapter introduced you to the `NSUserDefaults` class and the `Settings.bundle` so that you can allow your users to easily change the preferences for your application. You have also learned how easy it is to read and change these settings from inside your own app. Together with concepts and code you have learned in other chapters you can provide both an in-app settings view and also a settings view inside the Settings application.