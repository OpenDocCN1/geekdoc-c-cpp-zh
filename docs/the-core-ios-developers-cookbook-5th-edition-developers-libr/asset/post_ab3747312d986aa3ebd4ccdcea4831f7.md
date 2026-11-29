
| Source | Offered Activity |
| :--- | :--- |
| UIPrintPageRenderer, UIPrintFormatter, and UIPrintInfo | Print. |
| NSDictionary Dictionaries | If objects are supported, the activities for those objects. Sadly, the same does not hold true for arrays, which are unsupported. |
| Unsupported items | For example, AVAsset, NSData, NSArray, NSDate, or NSNumber. Nothing, a blank view controller. |
| Various items | Union of all supported types (for example, for string plus image, you get Message, Mail, Twitter, Facebook, Save image, Assign to Contact, Copy, Print). |

These activities may vary based on locale. As you see in the recipes that follow, preview controller support expands beyond these foundation types:

- iOS's Quick Look framework integrates activity controllers into its file previews. The Quick Look-provided activity controller can print and e-mail many kinds of documents. Some document types support other activities as well.
- Document interaction controllers offer “Open in...” features that enable you to share files between applications. The controller adds activities into its “options”-style presentation, combining activities with “Open in...” choices.

## Excluding Activities

You can specifically exclude activities by supplying a list of activity types to the excludedActivityTypes property:

```
UIActivityViewController *activity =
[[UIActivityViewController alloc]
initWithActivityItems:items
applicationActivities:@[appActivity]];
activity.excludedActivityTypes = @[UIActivityTypeMail];
```

## Recipe: The Quick Look Preview Controller

The Quick Look preview controller class enables users to preview many document types. This controller supports text, images, PDF, RTF, iWork files, Microsoft Office documents (Office 97 and later, including DOC, PPT, XLS, and so on), and CSV files. You supply a supported file type, and the Quick Look controller displays it for the user. An integrated system-supplied activity view controller helps share the previewed document, as you can see in Figure 11-6.

Either push or present your preview controllers. The controller adapts to both situations, working with navigation stacks and with modal presentation. Recipe 11-5 demonstrates both approaches.

![](img/7fb1770b24e24978c260ab0c4aeba5d4_498_0.png)

Figure 11-6 This Quick Look controller is presented modally and shows the screen after the user has tapped the Action button. Quick Look handles a wide range of document types, enabling users to see the file contents before deciding on an action to apply to them.

## Implementing Quick Look

Implementing Quick Look requires just a few simple steps:

1. Declare the QLPreviewControllerDataSource protocol in your primary controller class.
2. Implement the numberOfPreviewItemsInPreviewController: and previewController:previewItemAtIndex: data source methods. The first of these methods returns a count of items to preview. The second returns the preview item referred to by the index.
3. Ensure that preview items conform to the QLPreviewItem protocol. This protocol consists of two required properties: a preview title and an item URL. Recipe 11-5 creates a conforming QuickItem class. This class implements an absolutely minimal approach to support the data source.

Once these requirements are met, your code is ready to create a new preview controller, set its data source, and push or pop it.

## Recipe 11-5 Quick Look

```
@interface QuickItem : NSObject <QLPreviewItem>
@property (nonatomic, strong) NSString *path;
@property (readonly) NSString *previewItemTitle;
@property (readonly) NSURL *previewItemURL;
@end
```

```
@implementation QuickItem

// Title for preview item
- (NSString *)previewItemTitle
{
    return [_path lastPathComponent];
}

// URL for preview item
- (NSURL *)previewItemURL
{
    return [NSURL fileURLWithPath:_path];
}

@end
```

```
#define FILE_PATH [NSHomeDirectory() \
stringByAppendingPathComponent:@"/Documents/PDFSample.pdf"]

@interface TestBedViewController : UIViewController
<QLPreviewControllerDataSource>
@end
```

```
@implementation TestBedViewController
- (NSInteger)numberOfPreviewItemsInPreviewController:
    (QLPreviewController *)controller
{
    return 1;
}

- (id <QLPreviewItem>)previewController:
    (QLPreviewController *)controller
    previewItemAtIndex:(NSInteger)index
{
    QuickItem *item = [[QuickItem alloc] init];
    item.path = FILE_PATH;
    return item;
}
```

```
// Push onto navigation stack
// (void)push
{
    QLPreviewController *controller =
    [[QLPreviewController alloc] init];
    controller.dataSource = self;
    [self.navigationController
     pushViewController:controller animated:YES];
}
```

```
// Use modal presentation
// (void)present
{
    QLPreviewController *controller =
    [[QLPreviewController alloc] init];
    controller.dataSource = self;
    [self presentViewController:controller
                   animated:YES completion:nil];
}
```

```
- (void)loadView
{
    self.view = [[UIView alloc] init];
    self.view.backgroundColor = [UIColor whiteColor];

    self.navigationItem.rightBarButtonItem =
    BARBUTTON(@"Push", @selector(push));
    self.navigationItem.leftBarButtonItem =
    BARBUTTON(@"Present", @selector(present));
}
@end
```

## Get This Recipe's Code

To find this recipe's full sample project, point your browser to https://github.com/erica/iOS-7-Cookbook and go to the folder for Chapter 11.

## Recipe: Using the Document Interaction Controller

The UIDocumentInteractionController class enables applications to present interaction options to users, enabling them to use document files in a variety of ways. With this class, users can take advantage of the following:

- iOS application-to-application document sharing (that is, “Open this document in... some app”)
- Document preview using Quick Look
- Activity controller options such as printing, sharing, and social networking

You’ve already seen the latter two features in action in the activity view controller earlier in this chapter. In both presentation and behavior, UIDocumentInteractionController is actually very similar to UIActivityViewController. The document interaction class adds a powerful app-to-app sharing capability.

The controller offers two styles, as shown in Figure 11-7. The “Open in...” style offers only “Open in” choices. The “options” style provides a list of interaction options, including “Open in...”. Quick Look, and any supported actions. It’s essentially all the good stuff you get from a standard Actions menu, along with “Open in...” extras. You do have to explicitly add Quick Look callbacks, but doing so takes little work.

![](img/7fb1770b24e24978c260ab0c4aeba5d4_501_0.png)

Figure 11-7 The UIDocumentInteractionController shown in its “Open in...” style (left) and options style (right).

## Creating Document Interaction Controller Instances

Each document interaction controller is specific to a single document file. This file is typically stored in the user's Documents folder, represented by the fileURL in this snippet:

```
dic = [UIDocumentInteractionController interactionControllerWithURL:fileURL];
```

You supply a local file URL and present the controller using either the “options” variation (basically the Action menu) or the “Open in...” style. Present the Options menu in one of these two styles from a bar button or an onscreen rectangle:

- presentOptionsMenuFromRect:inView:animated:
- presentOptionsMenuFromBarButtonItem:animated:
- presentOpenInMenuFromRect:inView:animated:
- presentOpenInMenuFromBarButtonItem:animated:

The iPad uses the bar button or rect you pass to present a popover. On the iPhone, the implementation presents a modal controller view. As you would expect, more bookkeeping takes place on the iPad, where users may tap on other bar buttons, may dismiss the popover, and so forth.

Disable each iPad bar button item after presenting its associated controller and re-enable it after dismissal. This is important because you don’t want your user to re-tap an in-use bar button and need to handle situations where a different popover needs to take over. Basically, there are a variety of unpleasant scenarios that can happen if you don’t carefully monitor which buttons are active and what popover is in play. Recipe 11-6 guards against these scenarios.

## Document Interaction Controller Properties

Each document interaction controller offers a number of properties, which can be used in your controller delegate callbacks:

- **URL**—This property enables you to query the controller for the file it is servicing. This is the same URL you pass when creating the controller.
- **UTI**—This property is used to determine which apps can open the document. It uses the system-supplied functions discussed earlier in the chapter to find the most preferred UTI match, based on the filename and metadata. You can override this in code to set the property manually.
- **name**—This property provides the last path component of the URL, offering a quick way to provide a user-interpretable name without having to manually strip the URL yourself.
- **icons**—Use this property to retrieve an icon for the file type that’s in play. Applications that declare support for certain file types provide image links in their declaration (as you’ll see shortly, in the discussion about declaring file support). These images correspond to the values stored for the kUTTypeIconFileKey key, as mentioned earlier in this chapter.
