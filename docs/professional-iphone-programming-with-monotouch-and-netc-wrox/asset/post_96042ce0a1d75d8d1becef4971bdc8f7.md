
## Adding a Slider

Your last item type is the slider like the one for the iPod volume control.

- 1. The slider does allow you to place a small graphic at the beginning and end of the slider, but not a label, so generally it’s a best practice to put a slider in its own PSGroupSpecifier with the Title key explaining to the users what setting they are changing. To save a little time you can just copy and paste the PSGroupSpecifier item that you created before. Now all you need to do is change the Title; for this example, change it to Refresh Rate.

- 2. You now need to add a sibling row to your newly created PSGroupSpecifier. Make sure that it is closed and click the plus button at the end of the row. Like with all items that hold your specifiers you need to change the type to a Dictionary.

- 3. Then add a child to this item, set its key to Type, and set the value to PSSliderSpecifier. This lists the Settings application know that it needs to use a UISlider to gather the input from the user for this setting.

- 4. You also need to add another child item with the key Key so that you can retrieve and update the value later. Set its value to refreshRate.

- 5. You can allow your user to select a value between a range of values you specify. For this instance, let the user select a value between 1 and 10. The PSSliderSpecifier also requires a default value. All of these values need to be stored as numbers instead of strings. So you need three more rows to handle all of these values. Give the first one a key of DefaultValue and a value of 6. Give the second one a key of MinimumValue and a value of 1, and give the final one a key of MaximumValue and a value of 10.

- 6. As mentioned earlier there is one more bit of customization that you can do to the PSSliderSpecifier: providing images for the MinimumValue and MaximumValue. You need two more child rows: one MinimumValueImage and another MaximumValueImage. For their keys you put the image name. You need to copy these image files into your Settings.bundle directory with your Root.plist.

![](img/8b5a616556444d23bb432b7d662a9d57_214_0.png)

FIGURE 8-15

Figure 8-16 shows the Property List Editor with a PSGroupSpecifier that displays the label “Refresh Rate” for the PSSliderSpecifier, which allows the users to select at what rate they want their data refreshed. Figure 8-17 shows the visual result.

![](img/8b5a616556444d23bb432b7d662a9d57_215_0.png)

FIGURE 8-16

![](img/8b5a616556444d23bb432b7d662a9d57_215_1.png)

FIGURE 8-17

Now that you have gotten your settings all done, take a look at the final XML.

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/
PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
<key>Title</key>
<string>AppSettings</string>
<key>StringsTable</key>
<string>Root</string>
<key>PreferenceSpecifiers</key>
<array>
<dict>
<key>Type</key>
<string>PSGroupSpecifier</string>
<key>Title</key>
<string>Optional Title</string>
</dict>
<dict>
<key>Type</key>
<string>PSTextFieldSpecifier</string>
<key>Title</key>
<string>Username</string>
<key>Key</key>
<string>username</string>
<key>AutocapitalizationType</key>
<string>None</string>
<key>AutocorrectionType</key>
<string>No</string>
</dict>
<dict>
<key>Type</key>
<string>PSTextFieldSpecifier</string>
<key>Title</key>
<string>Password</string>
<key>Key</key>
<string>password</string>
<key>IsSecure</key>
<true/>
</dict>
<dict>
<key>Type</key>
<string>PSMultiValueSpecifier</string>
<key>Title</key>
<string>Service</string>
<key>Key</key>
<string>service</string>
<key>DefaultValue</key>
<string>Twitter</string>
<key>Titles</key>
<array>
<string>Twitter</string>
<string>Facebook</string>
<string>Email</string>
</array>
<key>Values</key>
<array>
<string>Twitter</string>
<string>Facebook</string>
<string>Email</string>
</array>
<key>Titles</key>
</array>
<string>Twitter</string>
<string>Facebook</string>
<string>Email</string>
</array>
</dict>
<dict>
<key>Type</key>
<string>PSToggleSwitchSpecifier</string>
<key>Title</key>
<string>Share With Friends</string>
<key>Key</key>
<string>share</string>
<key>DefaultValue</key>
<true/>
<key>Key</key>
<string>enabled</string>
<key>DefaultValue</key>
<false/>
<key>Key</key>
<string>Enabled</string>
</dict>
<dict>
<key>Type</key>
<string>PSGroupSpecifier</string>
<key>Title</key>
<string>Refresh Rate</string>
</dict>
<dict>
<key>Type</key>
<string>PSSliderSpecifier</string>
<key>Key</key>
<string>rate</string>
<key>DefaultValue</key>
<string>1</string>
<key>DefaultValue</key>
<integer>6</integer>
<key>MinimumValue</key>
<integer>1</integer>
<key>MaximumValue</key>
<integer>10</integer>
</dict>
</array>
</dict>
</plist>
```

## Reading Your Settings

Now that you have all of your specifiers set up and users can access your settings through the Settings application, you need a way to access those settings in your own application. Turns out this is really easy to do.

- 1. First, you need to make sure that you have a reference to MonoTouch.Foundation. You do this just like you do with any other class:

```
using MonoTouch.Foundation;
```

- 2. (Optional) You are going to use the class `NSUserDefaults` to handle the communication with your saved preferences, so you need to create a reference to this class:

`var prefs = NSUserDefaults.standardUserDefaults();`

- 3. After you have an instance of `NSUserDefaults` you can make some very simple calls to get the value for the key that you want. You will read in the settings that you created in the previous section of the chapter; notice there is a method for each type of variable that you may need: `StringForKey`, `IntForKey`, `BoolForKey`, `FloatForKey`, `DoubleForKey`, `DictionaryForKey`, and `ArrayForKey`. You just need to use the method that corresponds to the variable type that you are expecting:

```
string username = prefs.StringForKey("username");
string password = prefs.StringForKey("password");
string sharingService = prefs.StringForKey("share");
string shareEnabled = prefs.StringForKey("share");
int refreshRate = prefs.IntForKey("refreshRate");
```

## Updating Your Settings

You now know how to read your settings, but what if you need to make a change from inside of your app?

- 1. (Optional) Again, you need to make sure that you have a reference to `MonoTouch.Foundation`. This gives you access to the `NSUserDefaults` class that does all of the heavy lifting for you. Just as before, you need to create a reference to this class:

`var prefs = NSUserDefaults.StandardUserDefaults;`

- 2. After you have an instance of `NSUserDefaults` you simply use the key for the setting to set the value and call the `Synchronize` method as illustrated here:

```
prefs["username"] = new NSString(username.ToString());
prefs["password"] = new NSString(password.ToString());
prefs["share"] = new NSString(sharingService.ToString());
prefs["shareEnabled"] = new NSString(shareEnabled.ToString());
prefs["refreshRate"] = prefs.IntForKey("refreshRate");
prefs.Synchronize();
```

You can take this knowledge along with the knowledge that you have learned about the screen controls in previous chapters and make an in-app settings view for settings that the user might need to adjust while in the application.

## SUMMARY

This chapter introduced you to the `NSUserDefaults` class and the `Settings.bundle` so that you can allow your users to easily change the preferences for your application. You have also learned how easy it is to read and change these settings from inside your own app. Together with concepts and code you have learned in other chapters you can provide both an in-app settings view and also a settings view inside the Settings application.

## Programming with Device Hardware

### WHAT'S IN THIS CHAPTER?

- Programming accelerometer, device orientation, and proximity detection support
- Supporting networking
- Developing with battery life in mind

The iPhone has a vast amount of exciting hardware within the device. Although this hardware in and of itself doesn’t interest users, the excitement is when the application presents the users with information in a way that makes sense to them. This hardware is very interesting to developers building apps; it allows for applications to provide extraordinary features based on top of this hardware. This chapter looks at the accelerometer, device orientation, proximity detection, networking, and the battery. Some example uses of this hardware are as follows:

- A program can test that a network connection over any connection (WiFi, 3G, or EDGE) is available. If a connection does not exist, instead of displaying an error message when attempting to upload information, the user can be notified that there is no connection to a service.
- The accelerometer can be used to pull random data from a data source. When the device is shaken, the application can respond by reading random data from a data source.
- When the user changes the device from portrait to landscape, the application can change how it displays content to the user.

Most of this device support comes from the MonoTouch.UIKit.UIDevice class. The UIDevice class exposes the CurrentDevice instance, which represents the current device. CurrentDevice is a static, read-only member of the UIDevice class. The UIDevice class allows a developer to obtain information about the current device, such as its unique id (used
