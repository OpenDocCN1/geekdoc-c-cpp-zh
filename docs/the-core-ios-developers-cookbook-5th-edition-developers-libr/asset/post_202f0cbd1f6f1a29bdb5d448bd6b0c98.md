
- annotation—This property provides a way to pass custom data along with a file to any application that will open the file. There are no standards for using this property, however, the item must be set to some top-level property list object—namely dictionaries, arrays, data, strings, numbers, and dates. Because there are no community standards, use of this property tends to be minimal except where developers share the information across their own suite of published apps.

## Providing Document Quick Look Support

Add Quick Look support to the controller by implementing a trio of delegate callbacks:

```
#pragma mark QuickLook
- (UIViewController *)
documentInteractionControllerViewControllerForPreview:
(UIDocumentInteractionController *)controller
{
	return self;
}

- (UIView *)documentInteractionControllerViewForPreview:
(UIDocumentInteractionController *)controller
{
	return self.view;
}

- (CGRect)documentInteractionControllerRectForPreview:
(UIDocumentInteractionController *)controller
{
	return self.view.frame;
}
```

These methods declare which view controller will be used to present the preview, which view will host it, and the frame for the preview size. You may have occasional compelling reasons to use a child view controller with limited screen presence on tablets (such as in a split view, with the preview in just one portion), but for the iPhone family, there’s almost never any reason not to allow the preview to take over the entire screen.

## Checking for the Open Menu

When you use a document interaction controller, the Options menu almost always provides valid menu choices, especially if you implement the Quick Look callbacks. You may or may not, however, have any “Open in...” options to work with. These options depend on the file data you provide to the controller and the applications users install on their devices.

A no-open-options scenario happens when there are no applications installed on a device that support the file type you are working with. This may be caused by an obscure file type, but more often it occurs because the user has not yet purchased and installed a relevant application. This is a common occurrence when using the iOS simulator.

Always check whether to offer an “Open in...” menu option. Recipe 11-6 performs a rather ugly test to see if external apps will offer themselves as presenters and editors for a given URL. This is what it does: It creates a new temporary controller and attempts to present it. If it succeeds, conforming file destinations exist and are installed on the device. If not, there are no such apps, and any “Open in...” buttons should be disabled.

On the iPad, you must run this check in viewDidAppear: or later—that is, after a window has been established. The method immediately dismisses the controller after presentation. Your end user should not notice it, and none of the calls use animation.

This is obviously a rather dreadful implementation, but it has the advantage of testing as you lay out your interface or when you start working with a new file. File an enhancement request at bugreport.apple.com.

One further caution: Although this test works on primary views (as in Recipe 11-6), it can cause headaches in nonstandard presentations in popovers on the iPad.

> **Note**
> 
> You rarely offer users both option and “Open in...” items in the same application. Recipe 11-6 uses the system-supplied Action item icon for the Options menu. You may want to use this in place of “Open in...” text for apps that exclusively use the open style.

## Recipe 11-6 Document Interaction Controllers

```
@implementation TestBedViewController

{
    NSURL    *fileURL;
    UIDocumentInteractionController *dic;
    BOOL    canOpen;
}

#pragma mark QuickLook
- (UIViewController *)
documentInteractionControllerViewControllerForPreview:
    (UIDocumentInteractionController *)controller
{
    return self;
}

- (UIView *)documentInteractionControllerViewForPreview:
    (UIDocumentInteractionController *)controller
{
    return self.view;
}

- (CGRect)documentInteractionControllerRectForPreview:(UIDocumentInteractionController *)controller
{
    return self.view.frame;
}

#pragma mark Options / Open in Menu
// Clean up after dismissing options menu
- (void)documentInteractionControllerDidDismissOptionsMenu:
(UIDocumentInteractionController *)controller
{
    self.navigationItem.leftBarButtonItem.enabled = YES;
    dic = nil;
}

// Clean up after dismissing open menu
- (void)documentInteractionControllerDidDismissOpenInMenu:
(UIDocumentInteractionController *)controller
{
    self.navigationItem.rightBarButtonItem.enabled = canOpen;
    dic = nil;
}

// Before presenting a controller, check to see if there's an
// existing one that needs dismissing
- (void)documentInteractionControllerDidDismissOpenInMenu:
(UIDocumentInteractionController *)controller
{
    if (dic)
    {
        [dic dismissMenuAnimated:YES];
        self.navigationItem.rightBarButtonItem.enabled = canOpen;
        self.navigationItem.leftBarButtonItem.enabled = YES;
    }
}

// Present the options menu
- (void)action:(UIBarButtonItem *)bbi
{
    [self dismissIfNeeded];
    dic = [UIDocumentInteractionController interactionControllerWithURL:fileURL];
    dic.delegate = self;
    self.navigationItem.leftBarButtonItem.enabled = NO;
    [dic presentOptionsMenuFromBarButtonItem:bbi animated:YES];
}

// Present the open-in menu
- (void)open:(UIBarButtonItem *)bbi
{
    [self dismissIfNeeded];

    dic = [UIDocumentInteractionController
           interactionControllerWithURL:fileURL];
    dic.delegate = self;

    self.navigationItem.rightBarButtonItem.enabled = NO;
    [dic presentOpenInMenuFromBarButtonItem:bbi animated:YES];
}

#pragma mark Test for Open-ability
- (BOOL)canOpen:(NSURL *)aFileURL
{
    UIDocumentInteractionController *tmp =
    [UIDocumentInteractionController
     interactionControllerWithURL:aFileURL];

    BOOL success =
    [tmp presentOpenInMenuFromRect:CGRectMake(0, 0, 1, 1)
                          inView:self.view animated:NO];
    [tmp dismissMenuAnimated:NO];

    return success;
}

- (void)viewDidAppear:(BOOL)animated
{
    [super viewDidAppear:animated];

    // Only enable right button if the file can be opened
    canOpen = [self canOpen:fileURL];
    self.navigationItem.rightBarButtonItem.enabled = canOpen;
}

#pragma mark View management
- (void)loadView
{
    self.view = [[UIView alloc] init];

    self.view.backgroundColor = [UIColor whiteColor];
    self.navigationItem.rightBarButtonItem =
    BARBUTTON(@"Open in ...", @selector(open:));
    self.navigationItem.leftBarButtonItem =
    SYSBARBUTTON(UIBarButtonSystemItemAction,
                 @selector(action:));

    NSString *filePath = [NSHomeDirectory()
                          stringByAppendingPathComponent:@"/Documents/DICImage.jpg"];
    fileURL = [NSURL fileURLWithPath:filePath];
}
@end
```

## Get This Recipe's Code

To find this recipe's full sample project, point your browser to https://github.com/erica/iOS-7-Cookbook and go to the folder for Chapter 11.

## Recipe: Declaring Document Support

Application documents are not limited to files an application creates or downloads from the Internet. As you discovered in Recipe 11-6, applications may handle certain file types. They may open items passed from other apps. You have already seen document sharing from the sending point of view, using the “open in” controller to export files to other applications. Now it’s time to look at it from the receiver’s end.

Applications declare their support for certain file types in their Info.plist property list. The Launch Services system reads this data and creates the file-to-app associations that the document interaction controller uses.

Although you can edit the property list directly, Xcode offers a simple form as part of the Project > Target > Info screen. Open the Document Types section, which is below the Custom iOS Target Properties. Click + to add a new supported document type. Figure 11-8 shows what this looks like for an app that accepts JPEG image documents.

![](img/7fb1770b24e24978c260ab0c4aeba5d4_507_0.png)

Figure 11-8 Declare supported document types in Xcode’s Target > Info screen.

This declaration contains three minimal details:

- Name—The name is both required and arbitrary. It should be descriptive of the kind of document in play, but it’s also somewhat of an afterthought on iOS. This field makes more sense when used on a Macintosh (it’s the “kind” string used by Finder), but it is not optional.
