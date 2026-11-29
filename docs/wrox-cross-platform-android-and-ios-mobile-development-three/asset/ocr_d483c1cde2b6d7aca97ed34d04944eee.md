This hides the status bar, but only after the application has, well, finished launching. So your splash screen will come with a status bar for the majority of its appearance. However, if you use the `Info .plist` setting, your status bar will always be hidden.

# UIInterfaceOrientation

This is a key with a string value. The available options are the orientation options for the iPhone. This is the key you need to set if you want the application to launch in landscape mode. The default value here is standard portrait.

If you want to launch the application in landscape mode, use `UIInterfaceOrientationLandscapeLeft` or `UIInterfaceOrientationLandscapeRight`.

You can also launch upside down using `UIInterfaceOrientationPortraitUpsideDown`.

These values are the available orientations for the phone throughout the application.

# UIRequiresPersistentWiFi

This is a Boolean key that, when set to `true`, will operate a Wi-Fi connection when the application launches. Use this if your application doesn’t work without Wi-Fi. This is especially helpful with displaying an error to users when no Wi-Fi is available.

> Apple wants you to notify your users if Wi-Fi isn’t available (in other words, they’ll reject your app if you’re don’t), and because this key opens the connection on launch, it takes care of user notification for you.

If this value is set to `false`, which is the default, the OS closes any active connection after 30 minutes.

# UIPrerenderedIcon

When you put your 57×57 icon in the application, you’ll notice that when it gets to the springboard, it has an added shine effect and looks glossy. Well, sometimes you don’t want that. If you want your icon to show up how you designed it, without the shine and gloss, set this Boolean key to `true`, and it turns off the render effect.

# PEEKING IN THE SETTINGS BUNDLE

Users are used to all the programs and web sites they have providing them with a preferences window where they can set application-specific options. The iPhone OS provides users with a dedicated application called Settings that allows users to control preferences for their iPhone and the individual apps installed on it. This section shows you how to add settings for your application to the Settings application and shows you how to access those settings from within your application.