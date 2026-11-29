
## Recipe 11-3 Using a kqueue File Monitor

```
#import <fcntl.h>
#import <sys/event.h>

#define kDocumentChanged \
    @"DocumentsFolderContentsDidChangeNotification"

@interface DocWatchHelper : NSObject
@property (strong) NSString *path;
+ (id)watcherForPath:(NSString *)aPath;
@end

@implementation DocWatchHelper
{
    CFFileDescriptorRef kqref;
    CFRunLoopSourceRef rls;
}

- (void)kqueueFired
{
    int     kq;
    struct kevent   event;
    struct timespec timeout = { 0, 0 };
    int     eventCount;

    kq = CFFileDescriptorGetNativeDescriptor(self->kqref);
    assert(kq >= 0);

    eventCount = kevent(kq, NULL, 0, &event, 1, &timeout);
    assert((eventCount >= 0) && (eventCount < 2));

    if (eventCount == 1)
    {
        [[NSNotificationCenter defaultCenter]
            postNotificationName:kDocumentChanged
            object:self];
    }

    CFFileDescriptorEnableCallbacks(self->kqref,
        kCFFileDescriptorReadCallback);
}

static void KCallBack(CFFileDescriptorRef kqRef,
    CFOptionFlags callBackTypes, void *info)
{
    DocWatchHelper *helper =
    (DocWatchHelper *)(__bridge id)(CFTypeRef) info;
    [helper kqueueFired];
}
```

```
-(void)beginGeneratingDocumentNotificationsInPath:
(NSString *)docPath
{
    int dirFD;
    int kq;
    int retVal;
    struct kevent eventToAdd;
    CFFileDescriptorContext context =
    { 0, (void *) (__bridge CFTypeRef) self,
        NULL, NULL, NULL };
    dirFD = open([docPath fileSystemRepresentation], O_EVTONLY);
    assert(dirFD > 0);
    kq = kqueue();
    assert(kq > 0);
    eventToAdd.ident = dirFD;
    eventToAdd.filter = EVFILT_VNODE;
    eventToAdd.flags = EV_ADD | EV_CLEAR;
    eventToAdd.fflags = NOTE_WRITE;
    eventToAdd.data = 0;
    eventToAdd.udata = NULL;
    retVal = kevent(kq, &eventToAdd, 1, NULL, 0, NULL);
    assert(retVal == 0);
    self->kqref = CFFileDescriptorCreate(NULL, kq,
        true, KCallBack, &context);
    rls = CFFileDescriptorCreateRunLoopSource(
        NULL, self->kqref, 0);
    assert(rls != NULL);
    CFRunLoopAddSource(CFRunLoopGetCurrent(), rls,
        kCFRunLoopDefaultMode);
    CFRelease(rls);
    CFFileDescriptorEnableCallbacks(self->kqref,
        kCFFileDescriptorReadCallback);
}
```

```
-(void)dealloc
{
    self.path = nil;
    CFRunLoopRemoveSource(CFRunLoopGetCurrent(), rls,
        kCFRunLoopDefaultMode);
    CFFileDescriptorDisableCallbacks(self->kqref,
        kCFFileDescriptorReadCallback);
}
```

```
+ (id)watcherForPath:(NSString *)aPath
{
    DocWatchHelper *watcher = [[self alloc] init];
    watcher.path = aPath;
    [watcher beginGeneratingDocumentNotificationsInPath:aPath];
    return watcher;
}
@end
```

## Get This Recipe's Code

To find this recipe’s full sample project, point your browser to https://github.com/erica/iOS-7-Cookbook and go to the folder for Chapter 11.

## Recipe: Activity View Controller

Introduced in iOS 6, the activity view controller integrates data activities into the interface shown in Figure 11-4. With minimal development cost on your part, this controller enables your users to copy items to the pasteboard, post to social media, share via e-mail and texting, and more. Built-in activities include Facebook, Twitter, Weibo, SMS, mail, printing, copying to pasteboard, assigning data to a contact, and saving to the Camera Roll. iOS 7 adds a new set of activities, including adding to the Reading List, Flickr, Vimeo, Weibo, and AirDrop. Apps can define their own current services as well, which you’ll read about later in this section. The comprehensive list of current activity types includes the following:

- UIActivityTypePostToFacebook
- UIActivityTypePostToTwitter
- UIActivityTypePostToWeibo
- UIActivityTypeMessage
- UIActivityTypeMail
- UIActivityTypePrint
- UIActivityTypeCopyToPasteboard
- UIActivityTypeAssignToContact
- UIActivityTypeSaveToCameraRoll
- UIActivityTypeAddToReadingList
- UIActivityTypePostToFlickr
- UIActivityTypePostToVimeo
- UIActivityTypePostToTencentWeibo
- UIActivityTypeAirDrop

Significantly missing from this list are two important activities: Open in... for sharing documents between applications and Quick Look for previewing files. These two features are discussed later in this chapter, with recipes that show you how to support these features independently and, in the case of Quick Look, integrated with the activity view controller.

![](img/7fb1770b24e24978c260ab0c4aeba5d4_488_0.png)

Figure 11-4 The UIActivityViewController class offers system and custom services.

## Presenting the Activity View Controller

How you present the controller varies by device. Show it modally on members of the iPhone family and in a popover on tablets. The UIBarButtonSystemItemAction icon provides the perfect way to populate bar buttons linking to this controller.

Best of all, almost no work is required on your end. After users select an activity, the controller handles all further interaction, such as presenting a mail or Twitter composition sheet, adding a picture to the onboard library, or assigning it to a contact.

## Activity Item Sources

Recipe 11-4 creates and presents the activity view controller from code. This implementation has its main class adopt the UIActivityItemSource protocol and adds self to the items array passed to the controller:

```
UIActivityViewController *activity =
[[UIActivityViewController alloc] initWithActivityItems:@[self]
applicationActivities:nil];
[self presentViewController:activity];
```

The UIActivityItemSource—self in this case—represents the data that is being acted upon.

The protocol’s two mandatory methods supply the item to process (the data that will be used for the activity) and a placeholder for that item. The item corresponds to an object that’s appropriate for a given activity type. You can vary which item you return based on the kind of activity that’s passed to the callback. For example, you might tweet “I created a great song in App Name,” but you might send the actual sound file through e-mail.

The placeholder for an item is typically the same data returned as the item unless you have objects that you must process or create. In that case, you can create a placeholder object without real data.

Both callbacks run on the main thread, so keep your data small. If you need to process your data, consider using a provider described in the next section instead.

Optional methods introduced in iOS 7 allow the delegate to configure further options on your data. Delegate methods are provided to return the thumbnail preview image, subject text, and a UTI for the specified activity type. These elements can be used by activity services that support them.

## Item Providers

Extending the previous approach, the UIActivityItemProvider class conforms to the UIActivityItemSource protocol and enables you to delay passing data. It’s a type of operation (NSOperation) that offers you the flexibility to manipulate data before sharing. For example, you might need to process a large video file before it can be uploaded to a social sharing site, or you might need to subsample some audio from a larger sequence.

Subclass the provider class and implement the item method. This takes the place of the main method you normally use with operations. Generate the processed data, safe in the knowledge that the method will run asynchronously without blocking your user’s interactive experience.

## Item Source Callbacks

Recipe 11-4 passes self to the controller as part of its items array. self adopts the source protocol (UIActivityItemSource), so the controller understands to use callbacks when retrieving data items. The callback methods enable you to vary your data based on each one’s intended use. Use the activity types (such as Facebook or Add to Contacts; they’re listed earlier in this section) to choose the exact data you want to provide. This is especially important when selecting from resolutions for various uses. When printing, keep your data quality high. When tweeting, a low-res image may do the job instead.

If your data is invariant—that is, you’ll be passing the same data to e-mail as you would to Facebook—you can directly supply an array of data items (typically strings, images, and URLs) instead of UIActivityItemSource objects. For example, you could create the controller like this, using a single image:

```
UIActivityViewController *activity = [[UIActivityViewController alloc]
initWithActivityItems:@[imageView.image]
applicationActivities:nil];
```

This direct approach is far simpler. Your primary class need not declare the item source protocol; you do not need to implement the extra methods. It’s a quick and easy way to manage activities for simple items.

You’re not limited to passing single items, either. Include additional elements in the activity items array as needed. The following controller might add its two images to an e-mail or save both to the system Camera Roll, depending on the user’s selection:

```
UIImage *secondImage = [UIImage imageNamed:@"Default.png"];
UIActivityViewController *activity = [[UIActivityViewController alloc]
initWithActivityItems:@[imageView.image, secondImage]
applicationActivities:nil];
```

Broadening activities to use multiple items enables users to be more efficient while using your app.

## Recipe 11-4 The Activity View Controller

```
- (void)presentViewController:(UIViewController *)viewControllerToPresent {
    if (popover) [popover dismissPopoverAnimated:NO];
    if (IS_IPHONE)
    {
        [self presentViewController:viewControllerToPresent
                         animated:YES completion:nil];
    }
    else
    {
        popover = [[UIPopoverController alloc]
                   initWithContentViewController:viewControllerToPresent];
        popover.delegate = self;
        [popover presentPopoverFromBarButtonItem:
                                 self.navigationItem.leftBarButtonItem
                   permittedArrowDirections:UIPopoverArrowDirectionAny
                   animated:YES];
    }
}
```
