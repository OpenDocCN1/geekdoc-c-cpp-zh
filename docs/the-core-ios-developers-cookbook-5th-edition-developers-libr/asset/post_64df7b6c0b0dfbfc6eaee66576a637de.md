
## Recipe: Posting Social Updates

The Social framework offers a unified API for integrating applications with social networking services. The framework currently supports Facebook, Twitter, and the China-based Sina Weibo and Tencent Weibo. As with mail and messaging, start by testing whether the service type you want to support is supported:

```
[SLComposeViewController isAvailableForServiceType:SLServiceTypeFacebook]
```

If it is, you can create a composition view controller for that service:

```
SLComposeViewController *fbController = [SLComposeViewController composeViewControllerForServiceType:SLServiceTypeFacebook];
```

You customize a controller with images, URLs, and initial text. Recipe 8-9 demonstrates the steps to create the interface shown in Figure 8-5.

Note

With the introduction of SLComposeViewController in iOS 6, the original TWTweetComposeViewController introduced in iOS 5 was deprecated. While the APIs are nearly identical, the deprecated version has quirks worth avoiding. Use the SLComposeViewController variant when Twitter sharing is needed.

![](img/7fb1770b24e24978c260ab0c4aeba5d4_374_0.png)

Figure 8-5 Composing Twitter messages.

## Recipe 8.9 Posting Social Updates

```
- (void)postSocial:(NSString *)serviceType
{
    // Establish the controller
    SLComposeViewController *controller = [SLComposeViewController
        composeViewControllerForServiceType:serviceType];

    // Add text and an image
    [controller addImage:[UIImage imageNamed:@"*BookCover*"]];
    [controller setInitialText:
        @"I'm reading the iOS Developer's Cookbook"];

    // Define the completion handler
    controller.completionHandler =
        ^(SLComposeViewControllerResult result) {
            switch (result)
            {
                case SLComposeViewControllerResultCancelled:
                    NSLog(@"Cancelled");
                    break;
                case SLComposeViewControllerResultDone:
                    NSLog(@"Posted");
                    break;
                default:
                    break;
            }
        };

    // Present the controller
    [self presentViewController:controller];

}

- (void)postToFacebook
{
    [self postSocial:SLServiceTypeFacebook];
}

- (void)postToTwitter
{
    [self postSocial:SLServiceTypeTwitter];
}

- (void)loadView
{
    self.view = [[UIView alloc] init];
    self.view.backgroundColor = [UIColor whiteColor];
    if ([SLComposeViewController
        isAvailableForServiceType:SLServiceTypeFacebook])
        self.navigationItem.leftBarButtonItem =
        BARBUTTON(@"Facebook", @selector(postToFacebook));
    if ([SLComposeViewController
        isAvailableForServiceType:SLServiceTypeTwitter])
        self.navigationItem.rightBarButtonItem =
        BARBUTTON(@"Twitter", @selector(postToTwitter));
}
```

## Get This Recipe's Code

To find this recipe's full sample project, point your browser to https://github.com/erica/iOS-7-Cookbook and go to the folder for Chapter 8.

## Data Sharing and Viewing

The previous recipes represent individualized methods of sharing information via e-mail, text message, and specific social networks. iOS provides controllers that simplify the sharing and viewing of data for a vastly larger set of data types and sharing targets. UIActivityViewController centralizes the sharing of data, including many built-in activities, such as e-mail, social sharing, printing, and many more, as well as the ability to extend the controller to your own custom activities. QLPreviewController allows the viewing of many types of data that your app likely could not handle itself. Both of these classes are covered fully in Chapter 11.

## Summary

This chapter introduces a number of ready-to-use controllers that you can prepare and present to good effect. System-supplied controllers simplify programming for common tasks like tweeting and sending e-mail. Here are a few parting thoughts about the recipes you just encountered:

- You can roll your own versions of a few of these controllers, but why bother? System-supplied controllers are the rare cases where enforcing your own design takes a back seat to a consistency of user experience across applications. When a user sends an e-mail, he or she expects that e-mail compose screen to look basically the same, regardless of application. Go ahead and leverage Apple system services to mail, tweet, and interact with the system media library.

- The image picker controller has grown to be a bit of a Frankenclass. It has long deserved a proper refresh and redesign. From controlling sources at a fine grain to reducing its memory overhead, the class deserves some loving attention from Apple. Now that so many great media processing classes have made the jump to iOS, we’d love to see better Integration with AV Foundation, Core Media, and other key technologies—and not just through a visual controller. Although preserving user privacy is critical, it would be nice if the library opened up a more flexible range of APIs (with user-directed permissions, of course).

- The Social framework can do a lot more than post Facebook updates and tweets. The class lets you submit authenticated and unauthenticated service requests using appropriate security. Use the Accounts framework along with Social to retrieve login information for placing credentialed requests.

## Creating and Managing Table Views

Tables provide a scrolling list–based interaction class that works particularly well for small GUI elements. Many apps that ship natively with the iPhone and iPod touch center on table-based navigation, including Contacts, Settings, and iPod. On these smaller iOS devices, limited screen size makes using tables, with their scrolling and individual item selection, an ideal way to deliver information and content in a simple, easy-to-manipulate form. On the larger iPad, tables integrate with larger detail presentations, providing an important role in split view controllers. In this chapter, you’ll discover how iOS tables work, what kinds of tables are available to you as a developer, and how you can use table features in your own programs.

## iOS Tables

A standard iOS table consists of a simple vertical scrolling list of individual cells. Users may scroll or flick their way up and down until they find an item they want to interact with. On iOS, tables are ubiquitous. Several built-in iOS apps are based entirely on table views, and they form the core of numerous third-party applications.

Most tables you see in iOS are built using UITableView and customized with options provided by its delegate and data source protocols. In addition to a standard scrolling list of cells, which provides the most generic table implementation, you can create specialized tables with custom art, background, labels, and more.

Specialized tables include the kind of tables you see in the Preferences application, with their white cells over a gray background; tables with sections and an index, such as the ones used in the Contacts application; and related classes of wheeled tables, such as those used to set appointment dates and alarms. And, when you need to move beyond tables and their scrolling lists to more grid-like presentations, you can use the related class of collection views, which are introduced in Chapter 10, “Collection Views.”

No matter what type of table you use, they all work in the same general way. Tables are built around the Model-View-Controller (MVC) paradigm. They present cells provided from a data source and respond to user interactions by calling well-defined delegate methods.

A data source provides a class with on-demand information about a table’s contents. It represents the underlying data model and mediates between that model and the table’s view. A data source tells the table about its structure. For example, it specifies how many sections to use and how many items each section includes. Data sources provide individual table cells on-demand and populate those cells with model data that matches each cell’s position within the table.

Data sources express a table’s model; delegates act as controllers. Delegates manage user interactions, letting applications respond to changes in table selections and user-directed edits. For example, users might tap on a new cell to select it, reorder a cell to a new position, or add and delete cells. Delegates monitor these user interaction requests, react by allowing and disallowing them, and update the data model in response to successful actions.

The view, data source, and delegate work together to express an MVC development pattern. This pattern is not limited to table views. You see this view/data source/delegate approach used in a number of key iOS classes. Picker views, collection views, and page view controllers all use data sources and delegates.

## Delegation

Table view data sources and delegates are examples of delegation, assigning responsibility for specific activities and information to a secondary object. Several UIKit classes use delegation to respond to user interactions and to provide content. For example, when you set a table’s delegate, you tell it to pass along any interaction messages and let that delegate take responsibility for them.

Table views provide a good example of delegation. When a user taps on a table row, the UITableView instance has no built-in way of responding to that tap. The class is general purpose, and it provides no native semantics for taps. Instead, it consults its delegate—usually a view controller class—and passes along the selection change. You add meaning to the tap at a point of time completely separate from when Apple created the table class. Delegation allows classes to be created without specific meaning while ensuring that application-specific handlers can be added at a later time.

The UITableView delegate method tableView:didSelectRowAtIndexPath: provides a typical delegation example. A delegate object defines this method and specifies how the app should react to a selection change initiated by the user. You might display a menu or navigate to a subview or place a check mark on the tapped row. The response depends entirely on how you implement the delegated selection change method. None of this was known at the time the table class was implemented.

To set an object’s delegate or data source, assign its delegate or dataSource property. This instructs your application to redirect interaction callbacks to the assigned object. You
