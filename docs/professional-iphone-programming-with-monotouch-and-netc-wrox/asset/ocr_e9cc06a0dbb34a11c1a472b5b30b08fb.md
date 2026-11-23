shows the API being used and the download material contains the extra arguments in the project added in with the static library.

# LISTING 11-18: Using the created Flurry API in a project

![](bbox=[0.11, 0.17, 0.14, 0.23])

```
using MonoTouch.Binding;
using MonoTouch.Foundation;
using MonoTouch.UIKit;
...
public override bool FinishedLaunching (UIApplication app,
NSDictionary options)
{
// API Key from ProjectAPIKey.txt
var apiKey = "Your API Key here";
// Call the Flurry API to start the session.
FlurryAPI.StartSession(apiKey);
window.MakeKeyAndVisible ();
return true;
}
```

Although this shows how to bind to a third-party Objective-C library with brotch, there is still a lot that cannot be covered in this book, which you can find on the MonoTouch web site here, http://bit.ly/objc-binding. Hopefully this example is useful in getting you started with converting third-party libraries for use with MonoTouch.

# SUMMARY

Allowing applications to talk to each other is great way of allowing communication between the native Apple applications to keep a consistent and intuitive user experience. Allowing access to the user’s address book and music collection can enable unique application experiences and allow your application to make a much more personal connection with the user.