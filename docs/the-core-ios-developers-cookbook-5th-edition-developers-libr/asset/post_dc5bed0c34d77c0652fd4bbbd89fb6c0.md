
```
} }

// Popover was dismissed
// (void)popoverControllerDidDismissPopover:
// (UIPopoverController *)aPopoverController
{
    popover = nil;
}
```

```
// Return the item to process
- (id)activityViewController:
    (UIActivityViewController *)activityViewController
    itemForActivityType:(NSString *)activityType
{
    return imageView.image;
}
```

```
// Create and present the view controller
- (void)action
{
    UIActivityViewController *activity =
    [[UIActivityViewController alloc]
        initWithActivityItems:@[self]
        applicationActivities:nil];
    [self presentViewController:activity];
}
```

### Get This Recipe's Code

To find this recipe’s full sample project, point your browser to https://github.com/erica/iOS-7-Cookbook and go to the folder for Chapter 11.

## Adding Services

Each app can provide application-specific services by subclassing the `UIActivity` class and passing that activity to the `UIActivityViewController` on initialization. These custom activities are available in the presented activity view controller alongside the system-provided activities.

When selected, the custom activity presents a view controller allowing the user to interact with the passed data or service in some way, such as entering credentials or manipulating the data.

Listing 11-1 introduces a skeletal `UIActivity` subclass that presents a simple text view. This custom activity is shown in Figure 11-5 as the List Items (Cookbook) option. When this icon is tapped, a custom view controller is presented, displaying a view that lists the items passed to it by the activity controller. It displays each item’s class and description. The view controller includes a handler that updates the calling `UIActivity` instance by sending `activityDidFinish:` when the user taps Done.

Adding a way for your activity to complete is important, especially when your controller doesn’t have a natural ending point. When your action uploads data to an FTP server, you know when it completes. If it tweets, you know when the status posts. In this example, it’s up to the user to determine when this activity finishes. Make sure your view controller contains a weak property pointing back to the activity so that you can send the did-finish method after your work concludes.

The activity class contains a number of mandatory and optional items. You should implement all the methods shown in the following list. The methods to support a custom activity include the following:

- **activityType**—Returns a unique string that describes the type of activity. One of this string’s counterparts in the system-supplied activities is `UIActivityTypePostToFacebook`. Use a similar naming scheme. This string identifies a particular activity type and what it does. Listing 11-1 returns “@CustomActivityTypeListItemsAndTypes”, which describes the activity.

- **activityTitle**—You supply the text you want to show in the activity controller. The custom text in Figure 11-5 was returned by this method. Use active descriptions when describing your custom action. Follow Apple’s lead and use, for example, Save to Camera Roll, Print, and Copy. Your title should finish the phrase “I want to…”—for example, “I Want to Print,” “I Want to Copy,” or, in this example, “I Want to List Items.” Use header case and capitalize each word except for minor ones like to or and.

- **activityImage**—Returns an image for the controller to use. The controller converts your image to a one-value bitmap. Use simple art on a transparent background to build the contents of your icon image.

- **canPerformWithActivityItems:**—Scans the passed items and decides whether your controller can process them. If so, returns YES.

- **prepareWithActivityItems:**—Stores the passed items for later use (here, the passed activity items are assigned to a local instance variable) and performs any necessary preprocessing.

- **activityViewController**—Returns a fully initialized presentable view controller, using the activity items passed earlier. This controller is automatically presented to the user, and he or she can customize options before performing the promised action.

Adding custom activities allows your app to expand its data-handling possibilities while integrating features into a consistent system-supplied interface. It's a powerful iOS feature. The strongest activity choices integrate with system services (such as copying to the pasteboard or saving to the photo album) or provide a connection to off-device APIs, such as Facebook, Twitter, Dropbox, and FTP.

This example, which simply lists items, represents a weak use case. There's no reason the same feature couldn't be provided as a normal in-app screen. When you think actions, try to project outside the app. Connect your user's data with sharing and processing features that expand beyond the normal GUI.

![](img/7fb1770b24e24978c260ab0c4aeba5d4_493_0.png)

Figure 11-5 Adding your own custom application activities.

## Listing 11-1 Application Activities

```
// All activities present a view controller. This custom controller
// provides a full-sized text view.
@interface TextViewController : UIViewController
@property (nonatomic, readonly) UITextView *textView;
@property (nonatomic, weak) id<Activity> activity;
@end
```

```
@implementation TextViewController

// Make sure you provide a done handler of some kind, such as this
// (or an integrated button that finishes and wraps up
// (void)done
{
    [_activity activityDidFinish:YES];
}

// Just a super-basic text view controller
// - (instancetype)init
{
    self = [super init];
    if (self) {
        _textView = [[UITextView alloc] init];
        _textView.font = [UIFont fontWithName:@"*Futura*" size:16.0f];
        _textView.editable = NO;

        [self.view addSubview:_textView];
        PREPCONSTRAINTS(_textView);
        STRETCH_VIEW(self.view, _textView);

        // Prepare a Done button
        self.navigationItem.rightBarButtonItem =
            BARBUTTONITEM(@"*Done*", @selector(done));
    }

    return self;
}

@end
```

```
// A custom activity subclass to display a list of source items
@interface MyActivity : UIActivity
@end
```

```
@implementation MyActivity
{
    NSArray *items;
}
```

```
// A unique type name
- (NSString *)activityType
{
    return @"CustomActivityTypeListItemsAndTypes";
}
```

```
// The title listed on the controller
- (NSString *)activityTitle
{
    return @"List Items (Cookbook)";
}
```

```
// A custom image that says "iOS" with a rounded rect edge
// (UIImage *)activityImage
{
    CGRect rect = CGRectMake(0.0f, 0.0f, 75.0f, 75.0f);
    UIGraphicsBeginImageContext(rect.size);
    rect = CGRectInset(rect, 15.0f, 15.0f);
    UIBezierPath *path = [UIBezierPath
        bezierPathWithRoundedRect:rect cornerRadius:4.0f];
    [path stroke];
    rect = CGRectInset(rect, 0.0f, 10.0f);
    NSMutableParagraphStyle *paragraphStyle =
    [[NSMutableParagraphStyle alloc] init];
    paragraphStyle.lineBreakMode = NSLineBreakByWordWrapping;
    paragraphStyle.alignment = NSTextAlignmentCenter;
    NSDictionary *attributes =
    @{NSParagraphStyleAttributeName : paragraphStyle,
      NSFontAttributeName : [UIFont fontWithName:@"Futura"
      size:18.0f]};
    [@"iOS" drawInRect:rect withAttributes:attributes];
    UIImage *image = UIGraphicsGetImageFromCurrentImageContext();
    UIGraphicsEndImageContext();
    return image;
}
```

```
// Specify if you can respond to these items
// (BOOL)canPerformWithActivityItems: (NSArray *)activityItems
{
    return YES;
}
```

```
// Store the items locally for later use
// (void)prepareWithActivityItems: (NSArray *)activityItems
{
    items = activityItems;
}
```

```
// Return a view controller, in this case one that lists
// its items and their classes
- (UIViewController *)activityViewController
{
    TextViewController *tvc = [[TextViewController alloc] init];
    tvc.activity = self;
    UITextView *textView = tvc.textView;

    NSMutableString *string = [NSMutableString string];
    for (id item in items) {
        [string appendFormat:@"%@\n%@", (item class), (item description)];
    }
    textView.text = string;

    // Make sure to provide some kind of done: handler in
    // your main controller.
    UINavigationController *nav = [[UINavigationController alloc]
        initWithRootViewController:tvc];
    return nav;
}
@end
```

## Items and Activities

The activities presented for each item vary by the kind of data you pass. Table 11-1 lists offered activities by source data type on a U.S. phone:

### Table 11-1 Activity Types for Data Types

| Source Type | Description | Offered Activity |
| :--- | :--- | :--- |
| NSString | String, single or multiple | Message, Mail, Twitter, Facebook, Copy. |
| NSAttributedString | Attributed string | Message, Mail, Twitter, Facebook, Copy. |
| UIImage | Image, single | Message, Mail, Twitter, Facebook, Save Image, Assign to Contact, Copy, Print. |
| UIImage | Image, multiple | Message, Mail, Facebook, Save Images, Copy, Print. |
| UIColor | Colors | Copy. |
| NSURL | URLs | Message, Mail, Twitter, Facebook, Add to Reading List, Copy. URLs using the assets-library: scheme can be used with Facebook. The mailto: scheme is valid with Mail activities, and sms: works with Message. |
