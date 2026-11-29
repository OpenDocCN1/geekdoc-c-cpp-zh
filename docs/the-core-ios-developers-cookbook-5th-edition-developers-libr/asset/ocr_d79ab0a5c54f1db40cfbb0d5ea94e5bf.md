Adding custom activities allows your app to expand its data-handling possibilities while integrating features into a consistent system-supplied interface. It's a powerful iOS feature. The strongest activity choices integrate with system services (such as copying to the pasteboard or saving to the photo album) or provide a connection to off-device APIs, such as Facebook, Twitter, Dropbox, and FTP.

This example, which simply lists items, represents a weak use case. There's no reason the same feature couldn't be provided as a normal in-app screen. When you think actions, try to project outside the app. Connect your user's data with sharing and processing features that expand beyond the normal GUI.

![](bbox=[0.35, 0.29, 0.68, 0.72])

Figure 11-5 Adding your own custom application activities.

# Listing 11-1 Application Activities

```
// All activities present a view controller. This custom controller
// provides a full-sized text view.
@interface TextViewController : UIViewController
@property (nonatomic, readonly) UITextView *textView;
@property (nonatomic, weak) id<Activity> activity;
@end
```