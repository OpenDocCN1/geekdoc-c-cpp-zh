
- string—Sets or retrieves the string of the first pasteboard item
- string—Sets or retrieves an array of all strings on the pasteboard
- image—Sets or retrieves the image of the first pasteboard item
- images—Sets or retrieves an array of all images on the pasteboard
- URL—Sets or retrieves the URL of the first pasteboard item
- URLs—Sets or retrieves an array of all URLs on the pasteboard
- color—Sets or retrieves the first color on the pasteboard
- colors—Sets or retrieves an array of all colors on the pasteboard

## Retrieving Data

When using one of the four special classes listed previously, simply use the associated property to retrieve data from the pasteboard. Otherwise, you can fetch data using the dataForPasteboardType: method. This method returns the data from the first item in the pasteboard. Any other items in the pasteboard are ignored.

If you need to retrieve all matching data, recover an itemSetWithPasteboardTypes: and then iterate through the set to retrieve each dictionary. Recover the data type for each item from the single dictionary key and the data from its value.

Modified pasteboards issue a UIPasteboardChangedNotification, which you can listen to via a default NSNotificationCenter observer. You can also watch custom pasteboards and listen for their removal via UIPasteboardRemovedNotification.

### Note

If you want to successfully paste text data to Notes or Mail, use public.utf8-plain-text as your UTI of choice when storing information to the pasteboard. Using the string or strings properties automatically enforces this UTI.

## Passively Updating the Pasteboard

iOS's selection and copy interfaces are not, frankly, the most streamlined elements of the operating system. There are times when you want to simplify matters for your user while preparing content that's meant to be shared with other applications.

Consider Recipe 11-2. It enables the user to use a text view to enter and edit text, while automating the process of updating the pasteboard. When the watcher is active (toggled by a simple button tap), the text updates the pasteboard on each edit. This is accomplished by implementing a text view delegate method (textViewDidChange:) that responds to edits by automatically assigning changes to the pasteboard (updatePasteboard).

This recipe demonstrates the relative simplicity involved in accessing and updating the pasteboard.

## Recipe 11.2 Automatically Copying Text to the Pasteboard

```
-(void)updatePasteboard
{
	// Copy the text to the pasteboard when the watcher is enabled
	if (enableWatcher)
		[UIPasteboard generalPasteboard].string = textView.text;
}

-(void)textViewDidChange:(UITextView *)textView
{
	// Delegate method calls for an update
	[self updatePasteboard];
}

-(void)toggle:(UIBarButtonItem *)bbi
{
	// switch between standard and auto-copy modes
	enableWatcher = !enableWatcher;
	bbi.title = enableWatcher ? @"Stop Watching" : @"Watch";
}
```

**Get This Recipe's Code**
To find this recipe’s full sample project, point your browser to https://github.com/erica/iOS-7-Cookbook and go to the folder for Chapter 11.

## Recipe: Monitoring the Documents Folder

iOS documents aren’t trapped in their sandboxes. You can and should share them with your users. Offer users direct control over their documents and access to any material they may have created on-device. A simple Info.plist setting enables iTunes to display the contents of a user’s Documents folder and enables those users to add and remove material on demand.

At some point in the future, you may use a simple NSMetadataQuery monitor to watch your Documents folder and report updates. At this writing, that metadata surveillance is not yet extended beyond iCloud for use with other folders. Code ported from OS X fails to work as expected on iOS. At this writing, there are precisely two available search domains for iOS: the ubiquitous data scope and the ubiquitous documents scope (that is, iCloud and iCloud). Until general functionality arrives in iOS, use kqueues. This older technology provides scalable event notification. With kqueue, you can monitor, add, and clear events. This roughly equates to looking for files being added and deleted, which are the primary kinds of updates you want to react to. Recipe 11-3 presents a kqueue implementation for watching the Documents folder.

## Enabling Document File Sharing

To enable file sharing, add an Application Supports iTunes File Sharing key to the application’s Info.plist and set its value to YES. You can edit the plist directly or use the Xcode-provided editor. The editor is accessible in the Custom iOS Target Properties of the application target in the Project > Target > Info screen, as shown in Figure 11-2. When working with raw keys and values, this item is called UIFileSharingEnabled. iTunes lists all applications that declare file-sharing support in each device’s Apps tab, as shown in Figure 11-3.

![](img/7fb1770b24e24978c260ab0c4aeba5d4_482_0.png)

Figure 11-2 Enable Application Supports iTunes File Sharing to allow user access to the Documents folder via iTunes.

## User Control

You cannot specify which kinds of items are allowed to be in the Documents folder. Users can add any materials they like, and they can remove any items they want to remove. What they cannot do, however, is navigate through subfolders using the iTunes interface. Notice the Inbox folder in Figure 11-3. This is an artifact left over from application-to-application document sharing, and it should not be there. Users cannot manage that data directly, and you should not leave the subfolder there to confuse them.

![](img/7fb1770b24e24978c260ab0c4aeba5d4_483_0.png)

Figure 11-3 Each installed application that declares UIFileSharingEnabled is listed in iTunes in the device’s Apps tab.

Users cannot delete the Inbox in iTunes the way they can delete other files and folders. Nor should your application write files directly to the Inbox. Respect the Inbox’s role, which is to capture any incoming data from other applications. When you implement file-sharing support, always check for an Inbox on resuming active status and process that data to clear out the Inbox and remove it whenever your app launches and resumes. Best practices for handling incoming documents are discussed later in this chapter.

## Xcode Access

As a developer, you have access not only to the Documents folder but also to the entire application sandbox. Use the Xcode Organizer (Command-Shift-2) > Devices tab > Device > Applications > Application Name to browse, upload, and download files to and from the sandbox.

Test basic file sharing by enabling the UIFileSharingEnabled property to an application and loading data to your Documents folder. After those files are created, use Xcode and iTunes to inspect, download, and delete them.

## Scanning for New Documents

Recipe 11-3 works by requesting kqueue notifications in its beginGeneratingDocumentNotificationsInPath: method. Here, it retrieves a file descriptor for the path you supply (in this case, the Documents folder) and requests notifications for add and clear events. It adds this functionality to the current run loop, enabling notifications whenever the monitored folder updates.

Upon receiving that callback, it posts a notification (for example, the custom kDocumentChanged, in the kqueueFired method) and continues watching for new events. This all runs in the primary run loop on the main thread, so the GUI can respond and update itself upon receiving the notification.

The following snippet demonstrates how you might use Recipe 11-3’s watcher to update a file list in your GUI. Whenever the contents change, an update notification allows the app to refresh those directory contents listings:

```
- (void)scanDocuments
{
    NSString *path = [NSHomeDirectory() stringByAppendingPathComponent:@"Documents"];
    items = [[NSFileManager defaultManager] contentsOfDirectoryAtPath:path error:nil];
    [self.tableView reloadData];
}
```

```
- (void)viewDidLoad
{
    [super viewDidLoad];
    [self.tableView registerClass:[UITableViewCell class] forCellReuseIdentifier:@"cell"];
    [self scanDocuments];
    // React to content changes
    [[NSNotificationCenter defaultCenter] addObserverForName:kDocumentChanged object:nil queue:[NSOperationQueue mainQueue] usingBlock:^ (NSNotification *notification) {
        [self scanDocuments];
    }];
    // Start the watcher
    NSString *path = [NSHomeDirectory() stringByAppendingPathComponent:@"Documents"];
    helper = [DocWatchHelper watcherForPath:path];
}
```

Test this recipe by connecting a device to iTunes. Add and remove items using the iTunes App tab interface. The device’s onboard file list updates to reflect those changes in real time.

There are some cautions to be aware of when using Recipe 11-3. First, for larger documents, you shouldn’t be reading the file immediately after you’re notified of their creation. You might want to poll file sizes to determine that data has stopped being written. Second, iTunes File Sharing transfer can, upon occasion, stall. Code accordingly.
