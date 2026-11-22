
```
//8. Add the Text field
self.textfield = [[UITextField alloc]initWithFrame:
CGRectMake(0, 100, 100, 30)];
self.textfield.borderStyle =
UITextBorderStyleRoundedRect;
self.textfield.
translatesAutoresizingMaskIntoConstraints = NO;
[self.view addSubview:self.textfield];

//9. The Text field Constraints
NSLayoutConstraint *textFieldTopConstraint =
[NSLayoutConstraint
constraintWithItem:self.textfield
attribute:NSLayoutAttributeTop
relatedBy:NSLayoutRelationGreaterThanOrEqual
toItem:superview
attribute:NSLayoutAttributeTop multiplier:1.0
constant:60.0f];
NSLayoutConstraint *textFieldBottomConstraint =
[NSLayoutConstraint
constraintWithItem:self.textfield
attribute:NSLayoutAttributeTop
relatedBy:NSLayoutRelationGreaterThanOrEqual
toItem:self.rightButton
attribute:NSLayoutAttributeTop multiplier:0.8
constant:-60.0f];
NSLayoutConstraint *textFieldLeftConstraint =
[NSLayoutConstraint
constraintWithItem:self.textfield
attribute:NSLayoutAttributeLeft
relatedBy:NSLayoutRelationEqual toItem:superview
attribute:
NSLayoutAttributeLeft multiplier:1.0
constant:30.0f];
NSLayoutConstraint *textFieldRightConstraint =
[NSLayoutConstraint
constraintWithItem:self.textfield
attribute:NSLayoutAttributeRight
relatedBy:NSLayoutRelationEqual toItem:superview
attribute:
NSLayoutAttributeRight multiplier:1.0
constant:-30.0f];
```

[superview addConstraints:@
[textFieldBottomConstraint,
textFieldLeftConstraint, textFieldRightConstraint,
textFieldTopConstraint]];
}
- (void)didReceiveMemoryWarning {
[super didReceiveMemoryWarning];
// Dispose of any resources that can recreate.
}
@end

Important notes: In steps 1, 5, and 8, we simply created two buttons and a text field programmatically.

In the following stages, we set constraints and applied them to the relevant super views, essentially self-views. The restrictions of one of the left buttons are depicted here.

```
NSLayoutConstraint *leftButtonXConstraint =
[NSLayoutConstraint
constraintWithItem:self.leftButton attribute:NSLayoutAttributeCenterX
relatedBy:NSLayoutRelationGreaterThanOrEqual
toItem:superview attribute:
NSLayoutAttributeCenterX multiplier:1.0
constant: -70.0f];
```

We have constraintWithItem and toItem, which determine the UI components we want to limit. The attribute determines how the two items are connected. “relatedBy” determines how much influence the characteristics have on the components. The multiplier is the multiplication factor, and the constant is added.

In the above example, the X of leftButton is always bigger than or equal to –60 pixels concerning the super view’s center. Other limitations are defined in the same way.

## TWITTER AND FACEBOOK ON iOS

Twitter is now included in iOS 5.0, while Facebook is integrated into iOS 6.0. The classes given by Apple are used in our tutorial, and the deployment targets for Twitter and Facebook are iOS 5.0 and iOS 6.0, respectively.

## Steps required

- Step 1: Develop a basic view-based application.
- Step 2: Select your project file, then targets, and add Social.framework and Accounts.framework to the frameworks list.
- Step 3: Create ibActions for two buttons named facebookPost and twitterPost.
- Step 4: Make the following changes to ViewController.h:

```objc
#import <Social/Social.h>
#import <Accounts/Accounts.h>
#import <UIKit/UIKit.h>

@interface ViewController : UIViewController

- (IBAction)twitterPost :(id) sender;
- (IBAction)facebookPost :(id) sender;

@end
```

- Step 5: Make the following changes to ViewController.m:

```objc
#import "ViewController.h"

@interface ViewController ()

@end

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
}

- (void)didReceiveMemoryWarning {
    [super didReceiveMemoryWarning];
    // Dispose of any resources that can recreate.
}

- (IBAction)facebookPost :(id) sender {
    SLComposeViewController *controller =
    [SLComposeViewController
    composeViewControllerForServiceType:SLServiceTypeFacebook];
    SLComposeViewControllerCompletionHandler
    myBlock =
    ^(SLComposeViewControllerResult result) {
    if (result ==
    SLComposeViewControllerResultCancelled) {
    NSLog(@"Cancelled");
    } else {
    NSLog(@"Done");
    }
    [controller dismissViewControllerAnimated:
    YES completion:nil];
    };
    controller.completionHandler = myBlock;

    //Adding Text to the facebook post value from iOS
    [controller setInitialText:@"My test post"];

    //Adding the URL to the facebook post value from the iOS
    [controller addURL:[NSURL
    URLWithString:@"http://www.test.com"]];

    //Adding Text to the facebook post value from the iOS
    [self presentViewController:controller
    animated:YES completion:nil];
}

-(IBAction)twitterPost:(id) sender {
    SLComposeViewController *tweetSheet =
    [SLComposeViewController
    composeViewControllerForServiceType:SLServiceTypeTwitter];
    [tweetSheet setInitialText:@"My test tweet"];
    [self presentModalViewController:tweetSheet
    animated:YES];
}
@end
```

## MEMORY MANAGEMENT IN IOS

Initially, iOS's memory management was non-ARC (Automatic Reference Counting), requiring us to retain and release objects. Now that it supports ARC, we no longer need to retain and release objects. Compilation time is handled automatically by Xcode.

## MEMORY MANAGEMENT CHALLENGES

According to Apple documentation, the two most significant memory management issues are:

- Releasing or erasing data that is currently in use. It typically results in an application crash or corrupted user data.
- Memory leaks are caused by not releasing inactive data. Memory leaks occur when allocated memory is not released even though it is not used again. Leaks cause your application to consume ever-increasing amounts of memory, which may lead to poor system performance or (in iOS) the termination of our application.

## RULES FOR MEMORY MANAGEMENT

- We are responsible for releasing the items we generate when they are no longer required.
- Retain is used to acquire ownership of an object you did not create. You must also release these things when they are no longer required.
- Do not release the items we do not possess.

## DEALING WITH MEMORY IN ARC

In ARC, we do not need to employ release and retain. Therefore, all of its associated objects will be freed when the view controller is deleted. Similarly, sub-objects of any object are released when their parent object is released. Note that the whole class will not be released if other classes hold a strong reference to an object of a class. Therefore, poor qualities are advised for delegates.

## MEMORY MANAGEMENT TOOLS

With the use of Xcode instrumentation, memory utilization is analyzed. It has features like Activity Monitor, Allocations, Leaks, and Zombies.

## ANALYTICAL METHODS FOR MEMORY ALLOCATIONS

- Step 1: Launch an existing application.
- Step 2: Select Product and then Profile.
- Step 3: On the following page, pick Allocations and then Profile.
- Step 4: We’ll look at memory allocation for various objects.
- Step 5: We can switch between view controllers to see if the memory is appropriately released.
- Step 6: Similarly, we may utilize Activity Monitor instead of Allocations to observe the total Memory assigned to the application.
- Step 7: We can access our memory use and pinpoint any leaks using these tools.

## APPLICATION DEBUGGING IN iOS

While developing an application, we may make mistakes that lead to many faults. We must debug the program to correct these issues or flaws.

## CHOOSING A DEBUGGER

Xcode includes two debuggers, notably GDB and LLDB. GDB is the default database type. LLDB is a debugger included in the open-source LLVM compiler project. The “edit active schemes” option allows you to modify the debugger.

## HOW TO LOCATE CODING ERRORS

We must construct our application and compile the code to identify coding-related issues. If the code includes errors, the compiler will show all messages, errors, warnings, and potential causes. Click Product followed by Analyze to spot possible flaws in an application.

## SET BREAKPOINTS

Breakpoints enable us to determine the various states of our application’s objects, facilitating the identification of several problems, including logical errors. Simply clicking on the line number will establish a breakpoint. To remove a breakpoint, click and drag it out of the document.
